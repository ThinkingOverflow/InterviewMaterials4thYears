# Nginx-Sphere 项目问题及解答（新版）

> 说明：本版整合了旧版问答、面试回答版、JVM 调优文档，并根据项目代码快照做了事实修正。标注「代码验证」的问题可给出文件路径与行号；标注「设计/后续」的问题需说明代码快照中未完整保留，按设计意图回答。

---

## 目录

1. [项目整体与架构设计](#1-项目整体与架构设计)
2. [控制台 lb-sphere](#2-控制台-lb-sphere)
3. [NATS 与 Agent](#3-nats-与-agent)
4. [鉴权与权限同步](#4-鉴权与权限同步)
5. [JVM 调优实战](#5-jvm-调优实战)
6. [服务化与 K8s](#6-服务化与-k8s)
7. [其他通用问题](#7-其他通用问题)
8. [Rust 语言相关问题](#8-rust-语言相关问题)
9. [面试速查：30 秒 / 1 分钟 / 3 分钟版本](#9-面试速查)

---

## 1. 项目整体与架构设计

### Q1：请整体介绍一下 Nginx-Sphere 项目

**回答**：

Nginx-Sphere 是美的内部自研的企业级 Nginx 全生命周期管理平台。背景是公司有大量 Nginx 实例分散在南海、贵安及多个公有云区域的 VM 和 K8s 集群中，数量约 5000+，传统运维靠登录机器手动改配置，缺乏版本管理、统一下发、回滚和服务化纳管能力。

系统整体拆为三层：
- **管控层** `lb-sphere`（Java 21 / Spring Boot 3）：负责控制台、配置编辑、任务编排、Agent 安装升级、权限与审计。
- **下发层** NATS：替代 SSH，做异步、跨区域、高并发的指令下发与结果回调。
- **执行层** `nginx-agent`（Rust / Tokio）：部署在宿主机或 K8s Sidecar 中，执行配置写入、`nginx -t` 预检、reload、回滚、心跳上报等本地操作。

同时支持两种部署形态：
- **VM 模式**：通过 Agent 纳管传统宿主机上的 Nginx，适合存量系统平滑收编。
- **K8s 服务化模式**：Nginx + Agent Sidecar 同 Pod 部署，接入公司 MWFE 底座，实现一键购买、自动拉起、弹性扩缩容。

核心价值是把 Nginx 从"机器级人工运维"升级为"平台级统一管控"。

---

### Q2：你的架构设计思路是什么？为什么拆成这三层？

**回答**：

拆成三层的核心考虑是**把"业务编排"和"本地执行"彻底解耦**：

1. **管控层无状态化**：只负责发意图、管理数据、展示状态，不直接碰机器。这样控制台可以横向扩容、跨机房双活，任意 Pod 故障都能被摘流。
2. **下发层异步解耦**：NATS 作为消息总线，让控制台和 Agent 不需要保持长连接，也能穿越 DMZ/防火墙，支持海量 Agent 并发连接。
3. **执行层贴近数据面**：Agent 在目标机器/Pod 内执行具体操作，对本地进程、文件系统有天然访问权；Rust 保证轻量、低资源占用、长期稳定运行。

这种分层让 VM 和 K8s 两种形态可以复用同一套上层的配置管理、任务单、diff、回滚能力，只在执行层做少量适配。

---

### Q3：控制台双活 + 同地域多 Pod，如何避免定时任务重复执行？

**回答**：

Spring 的 `@Scheduled` 只感知单个 JVM，多个 Pod 同时跑就会重复。我们引入 **Shedlock + JDBC Provider** 做分布式锁。

代码证据：`lb-sphere/lb-service/src/main/java/com/midea/lbservice/config/ShedlockConfig.java:27-76`
```java
@EnableSchedulerLock(defaultLockAtMostFor = "1h")
...
JdbcTemplateLockProvider.Configuration.builder()
    .withJdbcTemplate(jdbcTemplate)
    .withTableName("shedlock")
    .usingDbTime()
    .build();
```

在 `CmdbSyncJob` 上显式加锁：`@SchedulerLock(name="initCmdbData", lockAtLeastFor="10m")`。

但是要注意，代码快照中**只有 `CmdbSyncJob` 加了 `@SchedulerLock`**，其余 `NginxAgentUpgradeJob`、`HeartBeatTimeOutJob`、`InitNotRootNginxState`、`RefreshAgentInstallResultJob` 都没有显式加锁。好在这些任务大多是幂等 UPDATE（如心跳超时扫描），重复执行不会导致严重数据错误。面试中可以诚实讲："早期只给关键同步任务加了锁，其他任务靠幂等兜底，后续计划全部补齐"。

---

### Q4：单节点演进为多 Pod 集群部署还会出现哪些问题？

**回答**：

除了定时任务重复，主要还有三类问题：

1. **本地缓存/会话状态不一致**：之前存在 HashMap 或 HttpSession 里的数据，被负载均衡到另一个 Pod 后找不到。解决：状态外置到 Redis，应用层无状态化。
2. **单机锁失效**：`synchronized` 控制不了另一个 Pod。解决：对关键资源（如同一配置同时被多人编辑）改用乐观锁或 Redis 分布式锁。
3. **全局 ID 冲突**：单机自增序列器会重复。解决：NATS 请求 UID、订单号等改用雪花算法/UUIDv7，保证全局唯一。

代码证据：lb-sphere 使用 `UuidCreator.getTimeOrderedEpoch()` 生成 NATS 请求 UID（`NatsPublisher.java`）。

---

### Q5：后端多实例部署，控制台和 NATS 交互会出现响应错乱吗？怎么解决？

**回答**：

会，这是典型的分布式异步回调路由问题。如果固定 Topic，Pod-A 发请求、Pod-B 可能收到响应。

我们的方案是**基于 UUIDv7 的一次性 inbox（Request-Reply）**：

1. 控制台发指令前，先用 `natsTemplate.subscribe(uid)` 订阅一个唯一主题。
2. 把 `uid` 作为 reply-to 发给目标 Agent。
3. Agent 执行完后把结果 publish 回 `uid` 主题。
4. 控制台 `CompletableFuture.get(15s)` 等待。

代码证据：`lb-sphere/lb-3rd/src/main/java/com/midea/lb3rd/nats/NatsPublisher.java:39-78`
```java
Flux<Message> messageFlux = natsTemplate.subscribe(request.getUid());
...
natsTemplate.requestReply(request.getNginxInstanceId(), request.getUid(), ...);
NginxAgentCommandResponse r = responseFuture.get(15, TimeUnit.SECONDS);
```

这样无论控制台扩多少 Pod，响应都会精准回到最初发起请求的 Pod 和线程。

---

### Q6：控制台双活架构是怎么做的？数据库和 Redis 怎么设计？

**回答**：

**当前代码中的架构**（`application-prd.yml`、`FilterConfig` 等）：

- 控制台：南海 + 贵安双活，APISIX 网关统一接入，两侧 Pod 同时对外服务。
- MariaDB：贵安机房同城主从，控制台跨机房读写主库；从库只做热备。
- Redis：贵安机房云托管 1 主 1 从，提供自动故障转移；两侧控制台共享同一套 Redis 做 Session/缓存/分布式锁。

风险点：
- 南海完全依赖贵安专线，专线故障时南海丧失写能力。
- MySQL 无自动主备切换，主节点故障需人工介入。
- Redis 只有 1 从节点，从节点故障后缺少热备。

优化方向：
- 开启 MySQL 只读地址分流读请求；
- 南海部署 Redis 只读从节点，缓存读本地化；
- MySQL 半同步复制 + MHA，把 RTO 从手动几十分钟压到分钟级。

---

### Q7：如何保证系统高可用？

**回答**：

从四个维度保障：

1. **控制面无状态多活**：lb-sphere 无本地状态，多 Pod + 双机房；APISIX 统一入口自动摘流。
2. **数据底座高可用**：MariaDB 主从、Redis 主从 + 自动切换；关键业务表幂等写入。
3. **异步总线解耦**：NATS 自带断线重连和集群路由，控制台掉线不影响 Agent 执行。
4. **故障感知与隔离**：Agent 周期性心跳，控制台超时 5 分钟未收到则标离线，避免向失联节点下发指令；同时触发监控告警。

---

### Q8：项目目前最大的技术债或不足是什么？

**回答**：

可以从几个层面讲：

1. **代码快照与生产演进不同步**：仓库内的 nginx-agent 是 0.1.0 早期版本，部分服务化/性能优化能力在后续分支；lb-sphere 快照也没有 MWFE 回调、Go 解析服务等。
2. **安全**：yml 中大量凭据明文；HTTP `/actuator/operate` 无鉴权；Agent 路径白名单未 canonicalize。
3. **并发与可靠性**：在线下发路径串行逐主机、无重试；Agent 订阅循环串行执行，慢命令阻塞后续指令；替换配置非原子。
4. **工程**：存在 EventBus 死代码、ANTLR 解析器未上线、Redisson 声明未使用、多处硬编码等。

这些都是真实可讲的技术债，反而比"没有不足"更可信。

---

## 2. 控制台 lb-sphere

### Q9：控制台接口是怎么鉴权的？

**回答**：

鉴权分三层：

1. **环境信息 Filter**：`DefaultLoginAuthenticationFilter` 从 APISIX 注入的 Header 提取系统、环境、区域信息，存到 ThreadLocal。
2. **用户身份 Filter**：`LbAuthenticationFilter` 从 Header 取 `X-Mc-Mip-Uid` 等，查询 DB 构造用户对象，写入 ThreadLocal。
3. **数据权限 AOP**：`@VerifyUserPerm` 注解 + `VerifyUserPermHandler` 切面，从 ThreadLocal 取用户 MIP，查 Redis 权限缓存 `PermAuthDataDto`，按系统/服务分组/服务/环境做匹配；不通过抛 403。

代码证据：
- `lb-sphere/lb-controller/src/main/java/com/midea/lbcontroller/filter/config/FilterConfig.java:33-64`
- `lb-sphere/lb-service/src/main/java/com/midea/lbservice/auth/handler/VerifyUserPermHandler.java:66-233`
- `lb-sphere/lb-service/src/main/java/com/midea/lbservice/auth/impl/cache/UserCacheServiceImpl.java:44-226`

---

### Q10：日志全链路追踪怎么做的？

**回答**：

使用 SLF4J MDC + `TraceIdFilter`：

1. 请求进来时生成 UUID traceId + 当前用户名，写入 MDC。
2. Logback 配置 `%X{traceId}`，本请求线程产生的所有日志自动带 traceId。
3. finally 块 `MDC.clear()`，防止线程池污染。
4. traceId 同时写入响应头 `X-Trace-ID`，可与前端、网关日志联动。

代码证据：`lb-sphere/lb-controller/src/main/java/com/midea/lbcontroller/filter/TraceIdFilter.java:29-44`

---

### Q11：执行一条 reload 指令，从控制台到 Agent 返回的完整流程是什么？

**回答**：

1. 控制台校验 Agent 和 Nginx 状态为 RUNNING/UP。
2. 生成 UUIDv7 作为 `uid`；先 `subscribe(uid)`，再向目标 Agent 的 `nginxInstanceId` 主题发 `Reload` 指令，reply-to = uid。
3. NATS 根据订阅表路由到 Agent 连接的节点，推送给 Agent。
4. Agent 读取 `message.reply`，执行 `nginx -s reload`。
5. Agent 把结果 publish 回 uid 主题。
6. 控制台收到响应，解除 `CompletableFuture` 阻塞，更新 `alter_sub_task` 状态，返回前端。

超时 15 秒未收到则标记失败。

代码证据：`NatsPublisher.java:39-78`、`NginxOperationService.executeNginxOperation`。

---

### Q12：控制台向 Agent 下发哪些命令？Agent 端实际执行什么？

**回答**：

枚举定义：`lb-sphere/lb-model/.../nginx/enums/NginxOperationStates.java`

| 指令 | Agent 端实际执行 |
|---|---|
| Test | `sudo <nginx> -t -c /apps/conf/nginx/nginx.conf` |
| Reload | `sudo /apps/sh/nginx.sh reload` 或 cache 覆盖后 reload |
| Restart | `sudo /apps/sh/nginx.sh restart` 或 cache 覆盖后 restart |
| Start | `sudo /apps/sh/nginx.sh start` |
| Stop | `sudo /apps/sh/nginx.sh stop` |
| Quit | `sudo <nginx> -s quit` |
| ReadConfigFiles | 递归读 `/apps/conf/nginx/` gzip 返回 |
| UpdateConfigFiles | 写隔离 cache + `nginx -t` 预检 |
| RollBackConfigFiles | tar 备份还原 + reload |
| ReadUpstream | `curl localhost:27822/status?format=json` |

代码证据：`nginx-agent/registration/src/nginx/nginx_operrate.rs:168-242`、`nginx-agent/registration/src/command_util.rs:17-95`。

---

### Q13：配置下发为什么是"两阶段提交"？

**回答**：

为了保证"要么变更成功，要么现网不受破坏"：

- **阶段一 UpdateConfigFiles**：Agent 把新配置写到隔离目录 `/apps/nginx-agent/config-cache/{order}/`，然后执行 `nginx -t -c <隔离目录>/nginx.conf` 做语法预检。如果失败，直接返回错误，现网配置完全不受影响。
- **阶段二 Reload/Restart**：控制台确认阶段一全部成功后，才下发 Reload。Agent 把隔离目录覆盖到真实目录 `/apps/conf/nginx/`，再执行 reload。

代码证据：`nginx-agent/registration/src/nginx/nginx_operrate.rs:101-132`、`nginx-agent/registration/src/command_util.rs:127-142`。

---

### Q14：配置回滚是怎么实现的？

**回答**：

三层回滚依据：

1. **Agent 本地 tar 备份**：下发前 `tar -zcf /apps/nginx-agent/bak/{order}-previous.tar.gz -C /apps/conf/nginx .`。
2. **控制台主机级快照**：`alter_sub_task.before_dispatch_metadata` 存储下发前该主机的实时配置 GZIP 快照。
3. **控制台模块级版本**：`lb_config_info.save_content_v1/v2` 保存模块的历史/当前版本。

回滚流程：控制台下发 `RollBackConfigFiles`，Agent 找到对应 tar 包，清空现网目录，解压还原，再 reload。

代码证据：`nginx-agent/registration/src/command_util.rs:156-175`、`lb-sphere/lb-service/.../nginx/service/NginxDispatcher.java:514-678`。

---

### Q15：配置版本管理是怎么做的？能回滚到任意历史版本吗？

**回答**：

不是任意多版本列表。版本管理通过两个字段实现：
- `save_content_v2`：当前编辑态/发布态；
- `save_content_v1`：上一有效版本。

每次成功变更后，`save_content_v1 ← save_content_v2 ← 新 FoldModule`。回滚只能回到"本单下发前"的状态（即 `save_content_v1` 或 `before_dispatch_metadata`），不能选择更早的任意版本。

---

### Q16：控制台使用了哪些设计模式？

**回答**：

| 模式 | 落点 |
|---|---|
| 策略模式 | `IpExtractor` 接口 + `IpExtractors` 注册表，按请求类型提取 IP 做校验 |
| 外观模式 | `MonitorAgentFacade`、`CmdbService` 封装第三方复杂调用 |
| 观察者/事件 | Spring `ApplicationEventPublisher` 触发 Agent 安装/升级事件；greenrobot EventBus（遗留） |
| 模板方法/状态机 | `DispatchTaskStates` 驱动 dispatch → change → rollback 流转 |
| AOP 横切 | `VerifyUserPermHandler`、`ValidationAspect` |
| 缓存旁路 | `UserCacheServiceImpl` Redis 权限缓存 |
| 仓储模式 | `*Repository extends ServiceImpl<Mapper, PO>` |

---

### Q17：Agent 安装流程是怎样的？

**回答**：

1. 控制台从 `lb_basic_info` 取 `hostId`，调用 xops Monitor-Agent 接口检查目标机 Monitor-Agent 状态。
2. 读取 classpath 下的 `nginx-agent-install.sh`，替换版本号和下载 URL。
3. 调用 Monitor-Agent 远程执行脚本（30s 超时，用户 apps）。脚本本质是 `curl .../install_and_run.sh | bash`。
4. 保存 `agent_install_result` 记录为 installing，异步轮询任务状态。
5. 安装完成后 Agent 发心跳，控制台感知上线。

代码证据：`lb-sphere/lb-service/.../nginx/service/NginxAgentService.java:66-110`、`lb-sphere/lb-3rd/.../monitor/agent/MonitorAgentFacade.java`。

---

### Q18：跨区域 Agent 安装包分发是怎么做的？

**回答**：

代码快照中**没有 mock OSS 或跨区域分发代理接口**。lb-sphere 的实现是按目标机的 `region#az` 三选一：

- 普通区域 → `oss.download-url`（佛山 OSS）；
- 佛山 DMZ → `nginx-agent.dmz-download-url`（`http://172.18.1.149`）；
- 贵阳/贵安 DMZ → `nginx-agent.ga-dmz-download-url`（`http://172.22.0.107`）。

代码证据：`lb-sphere/lb-service/.../nginx/service/NginxAgentService.java:133-147`。

面试中如果想讲"跨区域分发代理"，应说明是**设计/后续演进方向**，例如：
- DMZ 区复用 NATS 机器作为 HTTP 文件中继；
- CI/CD 流水线自动 rsync 新包到中继节点；
- 更理想的方案是用 NATS Leaf Node 做统一消息透传，消除手工同步。

---

### Q19：Agent 升级策略是什么？有没有灰度？

**回答**：

代码快照中的升级很简单：`NginxAgentUpgradeJob` 每 5 分钟扫描 `lb_basic_info` 中 `nginxAgentVersion` 低于目标版本的运行中主机，分页（每页 100）发送 `NginxAgentUpgradeEvent`，复用安装流程重装。

代码证据：`lb-sphere/lb-service/.../nginx/job/NginxAgentUpgradeJob.java:30`、`NginxAgentService.java:190-204`。

**没有灰度、批次、暂停策略**。面试中可以诚实讲："早期是版本号轮询全量重装，后续在生产中补齐了灰度分组和审批流程"。

---

## 3. NATS 与 Agent

### Q20：为什么选型 NATS，而不是 Kafka/RocketMQ？

**回答**：

选型 NATS 主要基于三个匹配点：

1. **场景匹配**：我们的指令下发是低频、即时、点对点的，要求低延迟（<1s），不需要 Kafka 那种高吞吐流处理、Consumer Group、消息积压重消费。
2. **运维轻量**：NATS 单二进制很小，K8s Helm 部署简单；Kafka/RocketMQ 需要 ZooKeeper/NameServer/Broker，运维复杂。
3. **云原生与跨网络**：NATS 支持 Leaf Node，DMZ 区 Agent 可以通过一条出站 TCP 连接接入内网主集群，天然适配多防区部署。

代码证据：`lb-sphere/lb-3rd/pom.xml` 使用 `nats-spring-boot-starter 0.2.1`；`application-prd.yml` 配置多节点 NATS 集群。

---

### Q21：NATS 用的是哪种模式？Request-Reply 怎么实现？

**回答**：

用的是 **NATS Core 的 Request-Reply 模式**，但不是用 `natsTemplate.request()` 的阻塞 API，而是手动实现：

1. 控制台 `subscribe(uid)` 订阅一次性回包主题；
2. `requestReply(instanceId, uid, payload)` 发指令；
3. Agent 读取 `message.reply`（即 uid），`publish(uid, result)` 回包；
4. 控制台 `CompletableFuture.get(15s)` 等待。

代码证据：`NatsPublisher.java:39-78`、`nginx-agent/registration/src/nats/subscribe.rs:8-33`。

---

### Q22：NATS 怎么避免重复消费？

**回答**：

两个维度：

1. **控制台侧**：每次请求用唯一 uid 作为回调主题，只有发起请求的线程订阅该主题，不会串包。
2. **Agent 侧**：每个 Agent 订阅自己独占的 `instance_id` 主题，天然 1:1；仓库内代码用的是普通 `subscribe`，不是 `queue_subscribe`（因为主题唯一，不需要负载均衡）。

> 注意：老文档中说"queue_subscribe"，但 nginx-agent 0.1.0 快照中是 `nats_client.subscribe(instance_id)`。面试中应实事求是。

---

### Q23：Agent 如何实现 NATS 断连秒级自愈？

**回答**：

代码快照中**没有显式配置**重连策略，依赖 `async-nats` 客户端默认行为：默认无限重连、订阅由客户端内部在重连后恢复。

但有两个隐患：
1. 首次连接失败被 `let _ = BaseNatsClient::build().await;` 吞掉，Agent 仍启动但不再处理 NATS 消息。
2. 订阅循环中 `message.reply.unwrap()` 或 `msg.unwrap()` panic 会导致任务退出，Agent 进程活着但不再响应指令。

改进方向：加 `event_callback` 监控断连、启用 `retry_on_initial_connect`、捕获 panic 后重新 spawn 订阅任务。

---

### Q24：配置"三层安全沙箱"具体指什么？

**回答**：

这是设计层面的表述，代码快照中对应实现为：

1. **第一层：隔离目录写入**。`UpdateConfigFiles` 先写到 `/apps/nginx-agent/config-cache/{order}/`，不碰现网目录。
2. **第二层：nginx -t 语法预检**。在隔离目录执行 `nginx -t -c ...`，失败直接拦截。
3. **第三层：tar 备份 + 回滚**。下发前把 `/apps/conf/nginx` 打成 tar.gz；失败时通过 `RollBackConfigFiles` 还原。

但要诚实说明：路径白名单使用 `starts_with` 未 canonicalize，存在路径穿越隐患；回滚需要控制台/人工触发，reload 失败后不会自动回滚。

---

### Q25：Agent 内存 < 10MB、CPU < 1% 怎么来的？

**回答**：

- Rust 没有 GC、没有运行时，编译出的单一静态二进制启动后只占用实际需要的内存。
- Tokio async/await 让 IO 等待期间不占用 CPU；Agent 主要工作就是等 NATS 消息、执行 shell 命令、周期性心跳，资源开销很低。
- 资源数据来自 Agent 自身 `/actuator/metrics` 或 `/actuator/self-health` 接口，使用 `sysinfo` 库采集。

代码证据：`nginx-agent/registration/src/metrics/metrics.rs`、`nginx-agent/actuator/src/endpoint/self_health.rs`。

---

### Q26：为什么 Agent 用 Rust 而不是 Java/Go？

**回答**：

Agent 是部署在每台 Nginx 宿主机上的常驻边缘进程，对资源、稳定性、部署便利性要求高：

1. **资源占用低**：无 JVM/无 GC，内存 8~10MB，无随机停顿。
2. **部署简单**：静态链接二进制，直接拷贝运行，不依赖宿主机 JRE 或 glibc 版本。
3. **内存安全**：所有权系统在编译期避免空指针、悬垂引用、数据竞争。
4. **Tokio 适配 IO 密集场景**：等待 NATS/shell 时线程释放，对宿主 Nginx 干扰小。

---

### Q27：Agent 为什么同时支持 HTTP REST 和 NATS？

**回答**：

- **NATS 是主命令通道**：控制台下发 Reload、UpdateConfigFiles 等变更操作，适合跨网络、异步回调。
- **REST 是状态查询/调试通道**：`/actuator/health`、`/actuator/metrics`、`/actuator/agentlog-grep`、`/actuator/nginx-details`、`/actuator/operate` 等，便于 K8s 探针、监控采集、本地调试，不需要经过 NATS。

代码证据：`nginx-agent/agent/src/main.rs:24-45` 路由定义、`nginx-agent/actuator/src/endpoint/operate.rs`。

---

### Q28：Agent 怎么打包？交叉编译要注意什么？

**回答**：

代码快照中的打包（`nginx-agent/scripts/build.sh`）：

1. `cargo build --release --target x86_64-unknown-linux-gnu`；
2. 把二进制和 `nginx-agent.yaml` 一起 `tar -zcf`；
3. 用美的内部 `mj` 工具同步到 OSS。

为了消除 glibc 版本依赖，最好使用 musl 静态链接目标 `x86_64-unknown-linux-musl`。

代码证据：`nginx-agent/scripts/build.sh:1-37`、`nginx-agent/agent/Cargo.toml` 针对 linux-gnu/linux-aarch64 启用 vendored OpenSSL。

---

### Q29：Agent 的 instance_id 是怎么生成的？为什么这样设计？

**回答**：

`instance_id = "{hostname}.{md5(hostname-ip)}"`。

这样设计的目的是让控制台可以**确定性寻址**，不需要注册中心：只要知道主机名和 IP，就能算出 NATS 主题。Agent 启动时把 `instance_id` 作为订阅主题，控制台按 IP 从 `nginx_heartbeat_info` 查出 `nginxInstanceId` 后发指令。

代码证据：`nginx-agent/registration/src/client_config/mod.rs:98-103`、`nginx-agent/registration/src/nats/subscribe.rs:18`。

---

## 4. 鉴权与权限同步

### Q30：控制台的鉴权缓存是怎么做的？

**回答**：

标准 Cache-Aside（旁路缓存）模式：

1. 请求进来后，filter 提取用户 MIP 存 ThreadLocal。
2. 用 MIP 去 Redis 查 `lb_sphere:user_auth_cache:{mip}`。
3. 命中则直接返回 `PermAuthDataDto`；未命中则多表联查组装权限树，写入 Redis（TTL 1 天）。
4. 权限变更时，dashboard 主动删除对应 key，下次请求重建。

代码证据：`UserCacheServiceImpl.java:44-226`。

---

### Q31：为什么要把权限获取服务单独拆成 lb-gnc-k8s-dashboard？

**回答**：

两个原因：

1. **职责分离**：lb-sphere 专注 Nginx 运维管控，不应该耦合 K8s API Watch 逻辑。
2. **稳定性隔离**：访问 K8s API Server 拉取权限数据时，List-Watch 初始化会一次性加载大量资源，可能造成 CPU/内存飙升。拆成独立服务后，不会影响控制台核心调度。

---

### Q32：为什么公司鉴权数据要用 K8s 管理？

**回答**：

这是公司 GNC 平台选定的"统一权限注册中心"。当运维人员在 GNC 权限平台授权时，GNC 会在 K8s 内自动创建 RoleBinding/Namespace/Service CRD，Labels/Annotations 编码了用户 ID、系统、服务分组、角色、环境等权限信息。

我们的 dashboard 通过 K8s Informer Watch 这些资源变化，解析后写入 MariaDB 权限表，并刷新 Redis 缓存。

---

### Q33：AK/SK 是怎么生成和使用的？

**回答**：

- 生成：每个系统 × 每个环境（DEV/SIT/UAT/VER/PET/PRD）各生成一对。AK 是时间戳前缀 + UUID 片段；SK 是 AES 加密后的随机串。
- 存储：`lb_auth_info` 表，`unq_sys_env` 唯一键，已存在则跳过。
- 使用：提供一种机器对机器（M2M）的 OpenAPI 鉴权，调用方带 AK/SK 签名访问控制台 API，控制台验证签名后按系统+环境权限边界放行。

代码证据：`AuthInfoServiceImpl.java:40-62`、`AccessKeySecretGeneratorUtil.java`。

---

## 5. JVM 调优实战

### Q34：lb-gnc-k8s-dashboard 遇到什么性能问题？怎么发现的？

**回答**：

随着接入集群从 3 个增长到 10+ 个，监听资源总量突破 10 万，出现：

- 容器内存使用率 > 90%，老年代占用高；
- 30 分钟内 Full GC 5 次，单次停顿 > 500ms，GC 后回收 < 20%；
- API 响应延迟 > 1s，线程池任务拒绝数激增。

通过 Prometheus + Grafana + AlertManager 发现内存阶梯式上升，判断是内存泄漏/无限增长；手动触发 Heap Dump，用 JProfiler 定位到两个大对象：

1. 去重用的 `HashMap` 无界增长；
2. 三个 Listener 的线程池使用大容量队列，大量事件对象堆积。

---

### Q35：具体优化了哪些方面？效果如何？

**回答**：

| 优化点 | 做法 | 效果 |
|---|---|---|
| 线程池 | `LinkedBlockingQueue` → `ArrayBlockingQueue(200)` + `CallerRunsPolicy` | 线程数降低，上下文切换减少 |
| 去重 Map | 普通 `HashMap` → LRU 1000 | 内存占用稳定 |
| DB 写入 | 单条事务 → 批量 20 条合并写入 | DB 写入次数降低约 90% |
| JVM 参数 | G1、MaxGCPauseMillis=200、堆上限 60% 容器内存、GC 日志轮转 | Full GC 从每小时 5~6 次降到每天 1~2 次 |

G1 vs Parallel GC 对比实验：Parallel 吞吐量高 4%，但最大停顿从 350ms 涨到 850ms。因为本服务需要实时响应 K8s Watch 事件和对外鉴权接口，850ms STW 会导致 Watch 连接超时、事件积压，所以选 G1。

---

### Q36：LRU 淘汰会不会影响同步正确性？

**回答**：

不会。这个 Map 只用于去重（防止同一资源被重复处理），存的是 resourceKey → 已处理标记。即使旧 Key 被 LRU 淘汰，最坏结果也只是该资源被重新处理一次；底层写入都是 `saveOrUpdate` 幂等操作，不会产生错误数据。

---

### Q37：CallerRunsPolicy 是什么原理？

**回答**：

当线程池队列满时，CallerRunsPolicy 不丢弃任务，而是让提交任务的线程（调用方）自己执行这个任务。效果是：

1. 任务不丢失；
2. 天然形成背压：调用方被"征用"去干活，无法继续提交新任务，等队列消化完再恢复。

---

## 6. 服务化与 K8s

### Q38：什么是 Nginx 服务化？

**回答**：

把传统运行在 VM 上、需要 SSH 登录改配置的 Nginx，改造成基于 K8s 标准的、数据面与控制面分离的云原生受控组件。具体是：

- Nginx 封装进容器；
- 同 Pod 注入 Rust Agent Sidecar；
- 通过 NATS/HTTP 接收控制台指令；
- 利用共享卷 + 共享 PID Namespace 实现跨容器配置下发与 reload；
- 接入 MWFE 底座，实现一键购买、自动扩缩容。

---

### Q39：为什么容器里还要放 Agent Sidecar？

**回答**：

如果只跑 Nginx，它只是一个普通业务容器，没有纳管能力。平台的核心价值是统一配置管理、下发、回滚、状态采集和弹性变更。VM 时代这些能力由 Agent 完成，服务化后不是重写一套，而是把 Agent 伴生到 Pod 里：

1. 复用 VM 模式成熟的执行逻辑和通信模型；
2. 上层对 VM 和 K8s 的管控能力尽量统一；
3. 扩容、漂移、重建时，Agent 负责配置恢复和本地控制。

---

### Q40：Agent 和 Nginx 在两个容器里，怎么交互？

**回答**：

靠 K8s 两个机制：

1. **共享存储卷（emptyDir）**：Agent 写入配置，Nginx 读取配置；共享 `/apps/svr/run` 让 Agent 读到 `nginx.pid`。
2. **共享进程命名空间**：`shareProcessNamespace: true` 让 Agent 能看到 Nginx master PID，并向其发送 `kill -HUP` 信号实现 reload。

代码证据：`nginxserverless/nginx-serverless-solution/helm-chart/templates/deployment.yaml:30`、`k8s/deployment.yaml:18-20`。

---

### Q41：为什么需要 Init 容器？

**回答**：

Init 容器用 Nginx 镜像启动，在主容器前完成三件事：

1. 把 Nginx 镜像内的默认配置拷贝到共享 emptyDir，避免 Nginx 容器启动时找不到配置 Crash；
2. 把 Nginx 二进制和动态链接库拷贝到共享卷，让瘦 Agent 镜像能执行 `nginx -t`；
3. 修改 `nginx.conf` 的 `pid` 指令，确保 PID 文件写到共享 run 卷。

代码证据：`nginxserverless/nginx-serverless-solution/helm-chart/templates/deployment.yaml:39-74`。

---

### Q42：容器随建随毁，配置如何保证不丢？

**回答**：

核心思路是**控制面作为配置唯一真源（SSOT）**：

- Pod 内使用 emptyDir 临时卷，性能高但 Pod 重建即丢失；
- 所有配置文件的结构化内容持久化在 lb-sphere 的 MariaDB 中；
- 新 Pod 启动后，Agent Sidecar 通过心跳被控制台感知，控制台调用 `syncConfigToNewPods` 把最新全量配置下发到 Pod 的 emptyDir；
- 扩容时新 Pod 同样走这套流程，因此配置 100% 可恢复。

代码证据：服务化交接说明 §7、§10；`nginxserverless/nginx-serverless-solution/helm-chart/templates/deployment.yaml:185-199`。

---

### Q43：服务化场景下 Start/Stop/Restart 怎么做？

**回答**：

Agent **不直接执行** Start/Stop/Restart，因为容器内 kill Nginx 主进程会导致 K8s 判定 Pod 故障并无限重启。

映射为 K8s 原生操作：
- 停止 → `helm upgrade --set replicaCount=0`（缩容到 0）；
- 启动 → `helm upgrade --set replicaCount=N`（扩容到 N）；
- 重启 → `kubectl delete pod` 让 K8s 重新调度。

代码证据：服务化交接说明 §16；`doc/Nginx 容器化 Agent 控制机制详解.md:85-104`。

---

### Q44：管控平台与 MWFE 底座怎么交互？

**回答**：

遵循"**MWFE 两次 Callback + 控制台反查 middleware-info**"的固定模式：

| 阶段 | MWFE | lb-sphere |
|---|---|---|
| 操作发起 | 第一次 callback：`creating/scaling/deleting` | 落库/标记状态，展示"变更中" |
| 操作完成 | 第二次 callback：`completed/update_failed/deleted` | 反查 `middleware-info` 同步最终 Pod/入口/规格 |

这样用户页面不阻塞，MWFE 与业务逻辑解耦。

---

### Q45：服务化下发指令时，怎么确保发到每一个 Pod 而不漏发/不被抢消费？

**回答**：

VM 时代：主题 = `nginxInstanceId`，每台机器唯一，按 IP 从 `nginx_heartbeat_info` 查出后下发。

服务化时代：主题改为 `clusterId_podIp` 组合键，例如 `cluster-xyz_10.12.33.4`。控制台从 MWFE/K8s 拿到实时 Pod IP 列表，用同样规则拼接主题下发。每个 Pod 监听自己的组合主题，天然 1:1，不会抢消费。

> lb-sphere 代码快照中没有这部分实现，按交接文档/设计回答。

---

### Q46：多区域 Agent 的 NATS 配置不同，怎么解决？

**回答**：

遵循"镜像统一 + 配置注入"：

1. Agent 镜像只包含二进制，不硬编码 NATS 地址；
2. 各区域差异写到 Helm 的 environment values 文件（`test-dev.yaml`、`test-sit.yaml`、`prod-prod.yaml` 等）；
3. MWFE 部署时按区域 `helm install -f` 注入对应 values；
4. Helm 渲染生成 ConfigMap，通过 VolumeMount 映射为 `/apps/nginx-agent/nginx-agent.yaml`。

代码证据：`nginxserverless/nginx-serverless-solution/helm-chart/values.yaml:16-21`、各 `test-*.yaml`/`prod-*.yaml`。

---

### Q47：你们尝试过 Operator/CRD 方案吗？为什么放弃？

**回答**：

仓库里有早期探索：`nginxserverless/nginx-operator/` 是用 Kubebuilder 生成的 Operator 原型，定义了 `NginxServer` CRD，控制器通过 ConfigMap hash 注解触发滚动更新。但 `config/samples` 还是空 TODO，README 是脚手架模板，说明原型阶段就被放弃，最终选择了更轻量的 Helm Chart + Agent Sidecar 方案。

代码证据：`nginxserverless/nginx-operator/PROJECT`、`nginx-operator/internal/controller/nginxserver_controller.go:44,269-291`。

---

## 7. 其他通用问题

### Q48：如何保证配置下发的可靠性？

**回答**：

三道防线：

1. **网络层**：NATS Request-Reply + 15s 超时，Agent 必须回 ACK，超时则标记失败。
2. **语法层**：两阶段提交，Update 阶段在隔离目录执行 `nginx -t` 预检，失败不进入 Change 阶段。
3. **灾备层**：下发前 tar 备份现网配置 + 控制台保存 `before_dispatch_metadata` 主机快照；出问题可触发 RollBack。

---

### Q49：Nginx 底层如何实现热加载（Reload）？

**回答**：

Nginx 是 Master-Worker 多进程模型：

1. Master 收到 SIGHUP 信号（`nginx -s reload` 本质就是 `kill -HUP <master_pid>`）；
2. Master 先尝试解析新配置，语法错误则保持原进程运行；
3. 配置合法则 fork 出新 Worker 进程，新 Worker 立即接管端口处理新连接；
4. 老 Worker 停止接收新连接，但继续处理完存量请求后优雅退出。

整个过程流量不中断。

---

### Q50：Nginx 如何实现高并发？

**回答**：

三大基石：

1. **异步非阻塞 IO + epoll**：一个 Worker 单线程可同时处理几万连接，没有数据时挂起，有数据时内核事件通知。
2. **Master-Worker 多进程**：Worker 数与 CPU 核心数一致，绑定 CPU 亲和性，避免锁竞争和上下文切换。
3. **内存池管理**：预先申请大块内存池，请求来时切分使用，减少系统调用和内存碎片。

---

### Q51：项目中遇到的最大挑战是什么？

**回答**：

最大挑战是从 VM 模型迁移到 K8s 服务化模型时，要解决三个被颠覆的前提：

1. **配置持久化**：Pod 是易失的，不能再依赖宿主机磁盘。解决：控制面作为唯一真源，emptyDir 做临时缓存，启动时拉取全量配置。
2. **跨容器控制**：Agent 和 Nginx 被拆到两个隔离容器。解决：共享 PID Namespace + 共享卷，让 Agent 能读 pid、写配置、发信号。
3. **生命周期管理**：Agent 不能再强杀 Nginx 进程。解决：启停/重启交给 MWFE/K8s 原生操作，Agent 只处理配置类指令。

---

## 8. Rust 语言相关问题

### Q52：什么是 Rust 的所有权？

**回答**：

所有权是 Rust 的内存管理核心规则：

1. 每个值有且只有一个所有者变量；
2. 所有者离开作用域时，值自动 Drop；
3. 所有权可以 move，move 后原变量失效。

编译器在编译期就阻止悬空指针、double-free 等错误。

---

### Q53：借用规则是什么？

**回答**：

- 不可变借用 `&T`：同一作用域内可以有多个；
- 可变借用 `&mut T`：同一作用域内只能有一个，且不能与任何不可变借用共存；
- 借用生命周期不能超过被借用值。

---

### Q54：Rust 如何保证并发安全？

**回答**：

- 所有权 + `Send/Sync` trait 在编译期阻止不安全的跨线程转移和共享；
- 借用检查保证同一时刻只有一个可变引用，避免数据竞争；
- 需要共享可变状态时，用 `Mutex/RwLock` 等同步原语提供内部可变性；
- 大多数安全性在编译期完成，运行时无 GC 开销。

---

### Q55：Tokio 的 tokio::spawn 和直接 await 有什么区别？

**回答**：

- `await` 是串行等待，当前任务挂起直到被 await 的 future 完成；
- `tokio::spawn` 创建一个新的并发任务，当前任务继续往下执行，两个任务真正并行。

> 注意：nginx-agent 0.1.0 快照中订阅循环是串行 `await`，不是每条指令 `tokio::spawn`。

---

### Q56：项目里 Rust 让你印象深刻的编译期错误有哪些？

**回答**：

最常见的是借用检查错误，例如同时持有可变借用和不可变借用。Rust 编译器会精确指出冲突行，强迫在写代码时就解决并发/内存问题，而不是等到线上 crash。这种"编译期排雷"对长期运行的 Agent 非常关键。

---

## 9. 面试速查

### 9.1 30 秒版本

> Nginx-Sphere 是美的自研的 Nginx 全生命周期管理平台，管理 5000+ 实例，支持 VM 和 K8s 两种形态。架构分三层：Java 控制台 lb-sphere 做管控，NATS 做异步指令下发，Rust Agent 做边缘执行。核心能力包括配置编辑/下发/回滚、Agent 安装升级、服务化交付。我负责整体架构、Agent 设计、服务化落地和配置解析性能优化。

### 9.2 1 分钟版本

> Nginx-Sphere 解决公司多区域 5000+ Nginx 实例分散运维的问题。控制台 lb-sphere 用 Spring Boot 3 + Java 21 虚拟线程，双活部署；通过 NATS Request-Reply 向 Agent 下发指令，每次请求用 UUIDv7 做一次性 inbox 避免多 Pod 回调串线。Agent 用 Rust + Tokio，内存 10MB 级，负责配置写入、nginx -t 预检、reload、回滚和心跳。K8s 服务化采用 Nginx + Agent Sidecar 同 Pod，共享 PID Namespace 和 emptyDir，配置真源在控制台 DB，Pod 重建后自动拉取。权限数据由 lb-gnc-k8s-dashboard 通过 K8s Informer 同步到 MariaDB/Redis。

### 9.3 3 分钟版本

> （结合上述 1 分钟版本，补充以下内容）
>
> 配置下发采用两阶段提交：先 UpdateConfigFiles 写隔离目录并执行 nginx -t 预检，全部通过后再 Reload 覆盖真实目录；下发前会打 tar 备份并保存主机级快照，支持一键回滚。Agent 安装通过 xops Monitor-Agent 远程执行脚本，按区域三选一下载源；升级由定时任务扫描版本号落后主机并复用安装流程。
>
> 服务化接入公司 MWFE 底座，用户下单后 MWFE 回调 + helm install 拉起 Pod，控制台再反查 middleware-info 同步实例和 Pod 信息。K8s 模式下 Agent 不执行 Start/Stop/Restart，这些操作交给 MWFE 做 scale/delete pod。
>
> 权限同步服务 lb-gnc-k8s-dashboard 监听 K8s Namespace/Service/RoleBinding，通过 Informer + LRU + 批量写入 + G1 JVM 调优，支撑 10 万级资源同步。
>
> 需要说明的是，仓库内的代码快照是项目演进中的某个阶段，部分生产特性（如 MWFE 回调、Go 解析器）在后续分支或另一个仓库中完善。

---

## 附录：常见"过度包装"说法的修正建议

| 原说法 | 建议修正 |
|---|---|
| "Agent 用 queue_subscribe 做负载均衡" | "Agent 主题按 instance_id 唯一，普通 subscribe 即可；服务化 clusterId_podIp 主题也是 1:1" |
| "Agent 每条指令都 tokio::spawn 并发隔离" | "0.1.0 快照是串行处理；服务化版本/后续迭代改为独立任务 + Semaphore" |
| "控制台用 Redisson 分布式锁" | "代码用 Shedlock + JDBC，Redisson 仅 pom 声明" |
| "lb-sphere 已实现 /order/callback" | "代码快照中无此接口，服务化流程见交接文档" |
| "Go 解析器通过 UDS 暴露 /parse" | "本地仅 README，具体接口按设计意图回答，不编细节" |
| "Agent 自动回滚" | "当前是 tar 备份 + 控制台触发 RollBack；reload 失败不会自动回滚" |
| "灰度升级分多批次" | "代码快照中是版本号轮询全量重装；灰度是后续补齐" |

---

*新版 Q&A 完。面试中优先讲"代码已实现 + 可验证"的内容，设计/后续演进类内容要诚实说明阶段，避免被追问露馅。*

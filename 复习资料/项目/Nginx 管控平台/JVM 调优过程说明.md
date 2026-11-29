# JVM 调优过程说明：K8s Informer 监听服务

> 对象：`lb-gnc-k8s-dashboard`（K8s 资源监听同步服务）
> 目的：把「Informer 为什么会占内存」「问题到底出在哪」「优化按什么顺序做」「哪些是代码事实、哪些是历史叙事」讲清楚，既能复习，也能直接支撑面试口述。
>
> **阅读约定**：文中所有 `文件:行号` 均来自当前仓库快照，属于「代码已验证」；标注「历史记录」的内容来自旧版调优文档的生产观测，属于叙事素材；标注「设计/待落地」的内容是优化方向，不能说成已上线。

---

## 目录

- [一、先对齐事实：系统与运行环境](#一先对齐事实系统与运行环境)
- [二、Informer 原理：一次 List + 持续 Watch + 常驻缓存](#二informer-原理一次-list--持续-watch--常驻缓存)
- [三、问题现象（历史记录）](#三问题现象历史记录)
- [四、根因定位：代码级真实原因](#四根因定位代码级真实原因)
- [五、三层去重各管什么](#五三层去重各管什么)
- [六、优化过程：从止血到治根因](#六优化过程从止血到治根因)
- [七、优化效果（历史记录）](#七优化效果历史记录)
- [八、面试口述版](#八面试口述版)
- [九、文档与代码差异对照（面试前必看）](#九文档与代码差异对照面试前必看)
- [十、高频追问](#十高频追问)
- [十一、面试红线与注意事项](#十一面试红线与注意事项)

---

## 一、先对齐事实：系统与运行环境

### 1.1 服务职责

`lb-gnc-k8s-dashboard` 是从 `lb-sphere` 拆出来的独立服务，职责是：

1. 通过 Kubernetes Java Client 的 `SharedInformerFactory` 监听 K8s 资源；
2. 把 Namespace、RoleBinding、Service CRD 的变更翻译成权限数据，落库 MariaDB；
3. 删除/刷新 Redis 中的鉴权缓存，供上层控制台 `lb-sphere` 查询。

监听的三类资源：

| 资源 | API 组/版本 | 资源名 | 代码位置 |
|---|---|---|---|
| Namespace | core/v1 | namespaces | `NamespaceListener.java:54-55` |
| RoleBinding | rbac.authorization.k8s.io/v1 | rolebindings | `RoleBindingListener.java:62-63` |
| Service CRD | app.micnas.midea.com/v1 | mservices | `ServiceListener.java:50-55` |

> 注意：Service 在这里**确实是 CRD**（`mservices`），不是内置的 Service 资源。

### 1.2 真实运行环境

| 项 | 真实值 | 证据 |
|---|---|---|
| 运行镜像 | **JDK 21** | `lb-gnc-k8s-common/docker/Dockerfile-prd:1` `custom-jdk:21` |
| 技术栈 | Java 21 / Spring Boot 3.2.5 / Kubernetes Client 19.0.1 | `README.md` |
| GC | **G1** | `sh/start.sh` `-XX:+UseG1GC` |
| 堆大小 | 按容器内存百分比：初始 40%，最大 60% | `start.sh` `InitialRAMPercentage=40.0` `MaxRAMPercentage=60.0` |
| GC 目标停顿 | 200ms | `start.sh` `MaxGCPauseMillis=200` |
| IHOP | **30** | `start.sh` `InitiatingHeapOccupancyPercent=30` |
| Region 大小 | **8m** | `start.sh` `G1HeapRegionSize=8m` |
| GC 日志 | 5 个文件 × 100M 轮转 | `start.sh` `filecount=5,filesize=100M` |
| OOM 自动 Dump | 开启，落到 `/apps/logs` | `start.sh` `HeapDumpOnOutOfMemoryError` |
| K8s 客户端 | 单份 kubeconfig，按 `deployEnv` 选择 | `K8sClientConfig.java:36-42` |
| Informer resync | **关闭（参数 0）** | `RoleBindingListener.java:65`、`NamespaceListener.java:57`、`ServiceListener.java:57` |

**这里已经出现第一个需要提醒的差异**：旧文档标题写「JDK 17」，但镜像是 JDK 21。面试时如果讲 GC 行为，按 JDK 21 讲更安全，G1 在 17 和 21 上的默认行为也有差别。

---

## 二、Informer 原理：一次 List + 持续 Watch + 常驻缓存

这一节是回答「为什么监听资源会吃内存」的基础，必须先讲准。

### 2.1 一句话结论

**Informer 不是每次资源变化都全量加载，而是一次性全量 List 建立本地缓存，之后通过 Watch 只接收增量事件；但这份全量缓存会一直常驻内存，作为本地状态基线。**

「只加载一次」不等于「只占一次内存」。缓存是设计成本，不是泄漏。

### 2.2 全链路

```mermaid
flowchart LR
    A["API Server<br/>List 全量"] --> B["Reflector<br/>拿到 resourceVersion"]
    B --> C["DeltaFIFO<br/>按 key 合并事件"]
    C --> D["Indexer / Local Store<br/>全量对象常驻内存"]
    D --> E["EventHandler<br/>onAdd / onUpdate / onDelete"]
    A -.->|"Watch 增量事件"| C
    D -.->|"resync 周期重放"| E
```

### 2.3 四个组件各自的职责

| 组件 | 职责 | 内存影响 |
|---|---|---|
| **Reflector** | 先 List 全量，再用 `resourceVersion` 发起 Watch；断链或版本失效时重新 List | 瞬时持有全量列表 |
| **DeltaFIFO** | 按 `namespace/name` 作 key 排队，合并同一对象的多次变化 | 未消费事件会堆积 |
| **Indexer / Local Store** | 保存全量对象，支持按 namespace、name 查询；是 Handler 的 `oldObj` 来源 | **常驻内存，主要成本** |
| **EventHandler** | 收到 Add/Update/Delete 回调，做业务处理 | 回调里创建的对象、排队的任务 |

### 2.4 一次变更的完整流转

以「修改一个 RoleBinding」为例：

1. API Server 通过 Watch 长连接推送一条 `MODIFIED` 事件，payload 是**这一个对象的最新完整内容**，不是全量列表。
2. Reflector 把事件写入 DeltaFIFO，key 是 `namespace/name`。
3. 消费时先从 Indexer 取出旧对象，构造 `oldObj`，再写入新对象，得到 `newObj`。
4. 调用 Handler 的 `onUpdate(oldObj, newObj)`。
5. 你的代码在这一步做过滤、去重、落库、删 Redis 缓存。

所以「新增还是更新」是 **Informer 用本地缓存判断的**：缓存里有这个 key 就是 Update，没有就是 Add。业务代码不需要自己对比。

### 2.5 什么时候会再次全量 List

| 场景 | 行为 | 是否请求 API Server |
|---|---|---|
| 服务启动 / Pod 重启 | 全量 List，然后 Watch | 是 |
| Watch 返回 `410 Gone`（resourceVersion 太旧，etcd 已 compaction） | 重新 List | 是 |
| 断连过久，resourceVersion 失效 | 重新 List | 是 |
| API Server 重启、切主、网关断连 | 重建 Watch；版本有效则续传，无效则 relist | 视情况 |
| Informer 被重新创建 | 全量 List | 是 |
| `resyncPeriod > 0` | 不重新 List，只把缓存对象重放给 Handler | **否** |

最后一行是关键区分，下面单独讲。

### 2.6 resync 与 relist 的区别

| | 触发 | 数据来源 | 是否走网络 | 典型频率 |
|---|---|---|---|---|
| **relist** | Watch 断开 / 410 / 版本失效 | API Server 全量 List | 是 | 事件驱动 |
| **resync** | 定时器 | 本地缓存全量重放 | 否 | 可配置，常见分钟级 |

resync 的表现是：Handler 收到 `onUpdate(oldObj, newObj)`，但 `oldObj` 和 `newObj` 是同一个对象，`resourceVersion` 没变。它的作用是「自愈」：如果之前某个事件漏处理、写库失败，下一轮 resync 会把当前状态再推一遍。

**代价**：每次 resync 都是对全量对象回调一遍。10 万对象、每 30 分钟一次，就是周期性 10 万次回调；如果回调里有 DB 查询或写入，就是周期性尖峰。

**当前代码 resync 是关闭的**：

```java
// RoleBindingListener.java:65
informerFactory.sharedIndexInformerFor(api, V1RoleBinding.class, 0);
//                                                                  ↑ resyncPeriod = 0
```

这意味着：如果采用「队列满就丢事件」的策略，必须自己补周期性对账，否则丢了就真丢了。

### 2.7 内存模型：哪些该占，哪些不该占

| 组成 | 性质 | 说明 |
|---|---|---|
| Informer Local Store | **设计成本** | 10 万对象常驻，含 labels、annotations、managedFields、status，量级在几百 MB 到 GB |
| 业务去重 Map | 视实现 | 有界且可解释就没问题；无界增长就是泄漏 |
| 处理队列中的对象 | **不该长期占** | 消费速度跟不上生产速度时，对象被队列强引用，GC 回收不了 |
| 批量缓冲、临时 List | 可控 | 有界即可，批越大瞬时峰值越高 |
| ThreadLocal、连接池、日志缓冲 | 需排查 | 容易被忽略的隐性占用 |

面试时一定要把「缓存 floor」和「队列增量」分开说。Heap Dump 里看到大量 `V1RoleBinding`，不等于「Informer 缓存有问题」，要看引用链是在 Indexer 里，还是在你的 `workQueue` 里。

---

## 三、问题现象（历史记录）

> 以下数据来自旧版调优文档的生产观测，作为叙事素材使用。引用时说明是「当时监控看到的现象」，不要和当前代码参数混在一起。

| 告警类型 | 现象 |
|---|---|
| 内存 | 容器内存使用率 > 90%，持续 15 分钟；老年代占用率 85% |
| GC | 30 分钟内 Full GC 5 次；单次暂停 > 500ms；GC 后回收 < 20% |
| 性能 | 鉴权查询接口延迟 > 1s；线程池拒绝数上升 |

典型 GC 日志：

```text
[2025-09-18T02:15:26] GC(325) Pause Young (G1 Evacuation)  3072M->2867M(4096M)  756ms
[2025-09-18T02:25:42] GC(342) Pause Full  (G1 Compaction)  3890M->2356M(4096M) 4832ms
```

判断依据：

- 内存**阶梯式上升**，每次 GC 后回落很小，属于「有强引用持有、回收不掉」的特征；
- Full GC 后只回收 1.5G，说明堆里有大量存活对象；
- 队列长度持续上升不下降，说明生产速度大于消费速度。

---

## 四、根因定位：代码级真实原因

旧文档把根因概括为「无界 HashMap + 无界队列」。对着当前代码看，这个说法**不准确**，而且会掩盖真正的问题。真实的原因更偏「消费模型」，具体有六个。

### 4.1 根因一：分发线程上做同步 DB 查询

Informer 的 `onAdd/onUpdate/onDelete` 是在**事件分发线程**上执行的。这个线程一旦被阻塞，Watch 消费就会停。

而代码在分发线程里直接查库：

```java
// RoleBindingListener.java:102
if (roleBindingChangedCallback.hasBeenProcessed(v1RoleBinding)) { ... return; }

// RoleBindingChangedCallbackImpl.java:170-177
public boolean hasBeenProcessed(V1RoleBinding rb) {
    return iVersionTrackingService.checkExistsOrSave(namespace, name, uid, resourceVersion);
}

// VersionTrackingImpl.java:28-41
VersionTrackingEntity entity = repository.findByNsAndUidAndVersion(...); // 1 次 SELECT
if (entity != null) return true;
repository.save(versionTrackingDO);                                    // 1 次 INSERT
return false;
```

每个事件至少一次 `SELECT`，新事件再加一次 `INSERT`。初始化 3.3 万个 Add，就是 3.3 万次「SELECT + INSERT」串行跑在分发线程上。**这才是消费慢、队列堆积的直接原因之一。**

`NamespaceListener.java:82`、`ServiceListener.java:75` 是同样的写法。

### 4.2 根因二：`onUpdate` 根本没有进线程池

Add 和 Delete 走了线程池，Update 却是同步执行：

```java
// RoleBindingListener.java:155
roleBindingChangedCallback.onUpdate(oldV1RoleBinding, newV1RoleBinding);

// NamespaceListener.java:123
namespaceChangedCallback.onUpdate(oldV1Namespace, newV1Namespace);
```

回调内部包含数据库查询与 `saveOrUpdate`、Spring 事件发布；新增和删除路径还会操作 Redis。也就是说，**每一次更新事件都会把分发线程占住一整轮 DB 操作加事件发布**。集群滚动发布、批量改标签时，更新事件密集，分发线程基本没有空闲。

### 4.3 根因三：单条事件的消费成本过高

即使把任务放进线程池，消费速度也上不去，因为单条 Add 的处理链路很长：

```java
// RoleBindingChangedCallbackImpl.java:69
AccountBasicData data = k8sApi.queryAccountBasicDataByUid(userMip);  // 同步 HTTP 调账号中心

// :76-80
iUserInfoRepository.queryUserByUserMip(userMip);                      // DB 查询
iUserInfoRepository.saveOrUpdate(userInfoDO);                         // DB 写入

// :84
redisTemplate.hasKey(cacheKey);                                       // Redis 查询

// :88-101
iUserSystemServiceInfoRepository.queryCondition(...);                 // DB 查询
iUserSystemServiceInfoRepository.save(...);                           // DB 写入
redisTemplate.opsForValue().set(...);                                 // Redis 写入
applicationContext.publishEvent(...);                                 // 事件发布
```

一次 Add 至少有 **1 次外部 HTTP + 3~4 次 DB + 2 次 Redis**。按单次 10~30ms 估算，5 个消费线程每秒只能处理一两百条；初始化 3.3 万条 Add 就是几分钟级别的持续积压，队列 200 的容量瞬间被打满，随后触发 `CallerRunsPolicy`。这条链路才是「生产速度远大于消费速度」的底层原因。

更严重的是，`queryAccountBasicDataByUid` 是对账号中心的同步 HTTP 调用（`K8sApiImpl.java:208-233`），外部依赖一慢，消费线程就集体阻塞在网络上，Thread Dump 里会看到大量线程卡在 HTTP/DB 等待。

### 4.4 根因四：`CallerRunsPolicy` 把背压施加在 Watch 消费线程

```java
// RoleBindingListener.java:50-57
new ThreadPoolExecutor(
    5, 30, 60, TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(200),                 // 注释写“无界队列”，其实是 200 有界
    new ThreadPoolExecutor.CallerRunsPolicy());
```

`CallerRunsPolicy` 的语义是：线程池满了，**提交任务的线程自己执行**。这里的提交者是 Informer 分发线程。于是：

1. 队列 200 满、线程到 30；
2. 分发线程被迫同步执行业务回调；
3. Watch 事件停止消费，服务端和客户端缓冲堆积；
4. Watch 可能超时断开，重连后触发 relist；
5. 内存再出现一次峰值。

**所以问题不是「队列无界」，而是「有界队列 + 错误的背压位置」。** 200 的容量在 3 万级初始化事件面前必然瞬间打满，随后就是分发线程被征用。

另外线程池参数本身也有问题：core=5、max=30、队列 200。`ThreadPoolExecutor` 只有在**队列满之后**才扩到 max，所以前期一直 5 个线程消费，队列先堆满再突然扩到 30，吞吐曲线很抖。

### 4.5 根因五：业务去重 Map 的边界问题

```java
// RoleBindingListener.java:41-48
private final Map<String, String> userMipMap = Collections.synchronizedMap(
    new LinkedHashMap<String, String>(1000, 0.75f, true) {
        @Override
        protected boolean removeEldestEntry(Map.Entry<String, String> eldest) {
            return size() > 1000;
        }
    });
```

这段代码**已经是有界 LRU 1000**，不是旧文档说的「无界 HashMap」。但它仍有四个问题：

1. **它其实是 FIFO，不是 LRU**。`LinkedHashMap` 的访问顺序只在 `get/getOrDefault` 时刷新；这里只调用 `containsKey` 和 `put`，`containsKey` 不会触发 `afterNodeAccess`，所以淘汰的是最早插入的 key，不是最久未使用的。
2. **进程内缓存，多副本不共享**。两个 Pod 各自维护一份，可能同时判定「没处理过」，重复写库。
3. **先 put 后处理**。如果回调失败或线程池拒绝，Map 已标记处理过，DB 却没写，状态不一致。
4. **`onUpdate` 只要 key 已存在就直接 return**，导致已记录的管理员绑定的后续变更永远不会被处理。

### 4.6 根因六：版本表只增不删、没有唯一约束

```sql
-- gnc_lb_sphere_ddl.sql:140-154
CREATE TABLE IF NOT EXISTS `lb_uid_version_tracking`(
    `id` bigint(20) NOT NULL,
    `resource_uid` varchar(64) NOT NULL DEFAULT '',
    `resource_version` varchar(64) NOT NULL DEFAULT '',
    `namespace` varchar(255) NOT NULL DEFAULT '',
    ...
    PRIMARY KEY (`id`)
) COMMENT='k8s资源消费表';
```

问题：

- 只有主键，**没有 `(namespace, resource_uid, resource_version)` 唯一索引**，并发下 `check-then-save` 会插入重复行，两个线程都可能判定「第一次」而重复处理。
- 表是「流水表」，每来一个 resourceVersion 就插一行，**没有清理任务**，长期无限增长。内存泄漏被搬到了数据库。
- 查询条件包含 `namespace + uid + version`，没有联合索引时每次都是范围扫描，数据量上来后 SELECT 本身会变慢，进一步拖住分发线程。

### 4.7 哪些不是根因

- **Informer 缓存本身不是泄漏**。它按设计保存全量对象，10 万对象占几百 MB 到 GB 是正常的。把它当成泄漏去「清理缓存」，会破坏 Informer 的状态基线。
- **Full GC 频繁不是 G1 的问题**。堆里有大量强引用对象时，换任何回收器都只能延长间隔，不能解决存活对象过多。
- **扩容不是根因解决方案**。堆从 8G 扩到 12G 只是把天花板抬高，泄漏和积压仍在。

---

## 五、三层去重各管什么

这是最容易被追问混的地方。三层的 key 和目的完全不同：

| 层 | Key | 解决的问题 | 存储 | 跨重启 | 跨副本 |
|---|---|---|---|---|---|
| Informer Local Store | `namespace/name` | 判断 Add 还是 Update，提供 `oldObj` | JVM 堆 | 否 | 否 |
| `lb_uid_version_tracking` | `namespace + uid + resourceVersion` | 事件重放幂等（resync/relist/重启） | MariaDB | 是 | 是 |
| `userMipMap` | `userMip:envKey` | 业务去重：同一用户同一环境只落一条管理员记录 | JVM 堆，FIFO 1000 | 否 | 否 |

### 5.1 为什么 Informer 缓存不够，还要 `userMipMap`

Informer 只知道「这个 RoleBinding 对象是否存在、是否变化」。它不知道业务上「同一个用户在同一环境被 3 个不同 RoleBinding 授予了平台管理员，数据库里只需要一条记录」。

```java
// RoleBindingListener.java:86-99
if (StringUtils.isBlank(labels.get(SYSTEM_KEY_IN_ROLE_BINDING))) {
    String roleName = labels.get(ROLE_KEY_IN_ROLE_BINDING);
    String userMip  = labels.get(USER_IN_ROLE_BINDING);
    String envKey   = labels.get(ENV_KEY_IN_ROLE_BINDING);
    if (... || !SYS_ADMIN_ROLE.equalsIgnoreCase(roleName)
          || userMipMap.containsKey(userMip + ":" + envKey)) {
        return;
    }
    userMipMap.put(userMip + ":" + envKey, roleName);
}
```

这段只处理「平台管理员」这一类绑定。同一个 `userMip:envKey` 第二次出现时直接跳过，保证 `lb_user_system_service_info` 不出现重复行。

### 5.2 为什么还需要版本表

resync/relist/重启都会让**同一个对象**再次触发 `onAdd` 或 `onUpdate`。Informer 缓存里对象已经存在，但回调照样会执行。版本表用 `uid + resourceVersion` 判断「这个版本的事件处理过没有」，属于事件级幂等。

### 5.3 这三层的正确演进方向

| 层 | 现状 | 建议 |
|---|---|---|
| Local Store | 正常 | 不要动；需要降内存就缩小监听范围或用 metadata-only |
| 版本表 | 只增不删、无唯一索引、同步查 | 加唯一索引 + `INSERT IGNORE`/upsert；按时间分区或定期归档；查询移出分发线程并批量 |
| `userMipMap` | 进程内 FIFO 1000 | 去掉内存去重，改为数据库唯一索引 + upsert；内存只做热点缓存 |

一句话：**幂等应该由存储层保证，而不是靠 JVM 里的一张 Map。**

---

## 六、优化过程：从止血到治根因

推荐按下面的顺序讲，既符合工程实践，也能体现判断力。

### 阶段 0：先止血，不把扩容当根因

- 临时扩容容器内存，避免半夜 OOM 和连续 Full GC；
- 打开/保留 `HeapDumpOnOutOfMemoryError`，在低峰期手动触发一次 Heap Dump；
- 明确告诉面试官：扩容只是争取时间，根因是消费模型和幂等设计。

### 阶段 1：让分发线程只收不算

目标：Handler 里不做任何 DB/Redis 操作，只做过滤和投递。

```java
// 目标形态（设计，当前代码未落地）
public void onUpdate(V1RoleBinding oldRb, V1RoleBinding newRb) {
    if (!needProcess(newRb)) return;
    String key = newRb.getMetadata().getNamespace() + "/" + newRb.getMetadata().getName();
    pending.put(key, newRb);          // 按 key 覆盖，天然合并
    signalConsumer();
}
```

配套动作：

- 把 `hasBeenProcessed` 从 Handler 移到消费者线程，或改成批量查询；
- 把 `onUpdate` 从同步调用改为投递；
- Handler 里禁止出现 `saveOrUpdate`、`redisTemplate.delete`、`publishEvent`。

### 阶段 2：按 key 合并 + 有界缓冲

不要维护 3.3 万个待处理任务，而是维护「最多 N 个 key 的最新状态」：

```java
// 设计示意
ConcurrentHashMap<String, V1RoleBinding> pending = new ConcurrentHashMap<>(4096);
// 同一个 key 再来事件直接覆盖，旧值被 GC
```

好处：

- 中间态被合并，队列长度从「事件数」降为「对象数」；
- 同一对象的处理天然串行（消费时按 key 取最新值）；
- 内存上限可预估：key 数 × 单个对象大小。

K8s 是 **level-triggered** 系统：最终状态正确即可，不需要每个中间事件都处理。这是合并策略成立的前提。

### 阶段 3：溢出策略改为「丢事件 + 对账」

`CallerRunsPolicy` 的本质问题是让分发线程阻塞。正确做法是：

| 策略 | 行为 | 适用 |
|---|---|---|
| `AbortPolicy` + 记录 overflow | 丢弃当前事件，打点告警 | 推荐；配合 resync/对账 |
| 自定义拒绝策略 | 丢弃并把 key 放入「待对账集合」 | 推荐 |
| `CallerRunsPolicy` | 分发线程自己执行 | **不推荐**，会阻塞 Watch |
| `DiscardPolicy` | 静默丢弃 | 不推荐，无法观测 |

丢事件是否安全？安全的前提是**能重新对齐**：

- 开启适度 resync（例如 10~30 分钟），让缓存定期重放；
- 或者起一个低优先级对账任务，按数据库与 K8s 的差异补数据；
- 版本表保证重放时不会重复写。

### 阶段 4：批量落库 + 存储层幂等

- 消费者 `drainTo` 取一批（如 20 条），单事务批量 upsert；
- `lb_uid_version_tracking` 增加唯一索引，使用 `INSERT IGNORE` 或 `ON DUPLICATE KEY UPDATE`；
- `lb_user_system_service_info` 以业务唯一键做 upsert，替代 `userMipMap` 去重；
- 版本表按时间归档，避免无限增长；
- 账号中心查询结果按 `userMip` 做带 TTL 的本地缓存，避免每条 Add 都走一次 HTTP；
- 用户信息、权限行先批量查再批量写，消掉 N+1 往返；
- 外部 HTTP 必须设置连接/读取超时和熔断，避免慢依赖把消费线程拖死。

批量化的收益：DB 往返次数下降约一个数量级，事务开销和连接池压力同步下降。代价是单次失败影响一批，需要逐条降级或重试。

### 阶段 5：JVM 参数

代码和消费模型改完，再调 JVM。当前 `start.sh` 的真实配置：

```bash
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-XX:InitiatingHeapOccupancyPercent=30
-XX:G1HeapRegionSize=8m
-XX:G1ReservePercent=10
-XX:ConcGCThreads=2
-XX:ParallelGCThreads=4
-XX:InitialRAMPercentage=40.0
-XX:MaxRAMPercentage=60.0
-XX:+HeapDumpOnOutOfMemoryError
-Xlog:gc*:file=/apps/logs/gc.log:time,uptime,pid,tid,level,tags:filecount=5,filesize=100M
```

参数解释（按面试可讲的深度）：

| 参数 | 作用 | 取舍 |
|---|---|---|
| `MaxGCPauseMillis=200` | G1 的目标停顿，G1 据此决定每次回收多少 Region | 设太小会导致每次回收少、GC 更频繁 |
| `IHOP=30` | 堆用到 30% 就启动并发标记 | 比默认 45% 更早，避免并发失败转 Full GC，代价是占更多 CPU |
| `G1HeapRegionSize=8m` | Region 大小 | 堆约 4~5G 时 8m 合理，约 600 个 Region |
| `ConcGCThreads=2` | 并发标记线程 | I/O 型服务不宜过多，避免抢业务 CPU |
| `ParallelGCThreads=4` | STW 阶段并行线程 | 与容器核数匹配 |
| `MaxRAMPercentage=60` | 堆上限占容器内存 60% | 留 40% 给 Metaspace、直接内存、线程栈、堆外缓冲 |
| `HeapDumpOnOutOfMemoryError` | OOM 现场保留 | 必开，配合自动上传 |

**为什么保留 G1 而不是 Parallel GC**：

- Parallel GC 吞吐略高，但 STW 更长；
- Watch 连接在 STW 期间无法消费事件，长停顿会导致事件积压，甚至 Watch 超时重连、触发 relist；
- 服务同时对外提供鉴权查询接口，长停顿直接影响响应时间；
- 因此延迟优先，选 G1。

**为什么不是把堆调得越大越好**：

- Informer 缓存 floor 随资源数增长，堆大只是推迟触顶；
- 堆越大，Full GC 的单次停顿越长；
- 泄漏对象不会因为堆大而消失。

### 阶段 6：优化后的消费架构

```mermaid
flowchart TD
    I["Informer 分发线程"] -->|"只做过滤 + 取 key"| Q["按 key 合并的缓冲<br/>上限 N 个 key"]
    Q --> W["消费线程池<br/>批量 drain"]
    W --> DB["MariaDB<br/>批量 upsert"]
    W --> R["Redis<br/>删除或刷新缓存"]
    Q -->|"超过阈值"| O["overflow 标记"]
    O --> RC["周期性对账 / resync"]
    RC --> I
```

关键点：

1. 分发线程永不阻塞；
2. 缓冲按 key 合并，内存有上限；
3. 溢出不阻塞，靠对账恢复；
4. 幂等下沉到数据库；
5. JVM 只负责让 GC 在健康区间工作。

### 6.1 已落地 vs 待落地

| 项 | 状态 | 证据 |
|---|---|---|
| 有界队列 200 + `CallerRunsPolicy` | **已落地** | `RoleBindingListener.java:50-57` |
| `userMipMap` 有界 1000 | **已落地**（实为 FIFO） | `RoleBindingListener.java:41-48` |
| 版本表事件幂等 | **已落地** | `VersionTrackingImpl.java:28-41` |
| G1 + 上述启动参数 | **已落地** | `sh/start.sh` |
| 分发线程只收不算 | **待落地** | Handler 内仍同步查库、同步 Update |
| 批处理 `batchQueue/processBatch` | **待落地** | 全仓库无该类实现 |
| 账号中心 HTTP 缓存与超时熔断 | **待落地** | `K8sApiImpl.java:208-233` 为同步 HTTP，未见超时/缓存 |
| 溢出丢事件 + 对账 | **待落地** | 当前仍是 `CallerRunsPolicy` |
| 版本表唯一索引与归档 | **待落地** | DDL 仅主键 |
| `userMipMap` 改为 DB 幂等 | **待落地** | 仍为进程内 Map |
| resync | **关闭** | 第三个参数为 `0` |

> 面试表述建议：「当前版本已经做了有界队列、缓存上限和版本幂等；分发线程减负、按 key 合并、批量落库是我们正在做的下一步。」这样既真实，又能体现设计能力。

---

## 七、优化效果（历史记录）

> 以下是旧文档记录的生产观测值，引用时说明是「优化后在监控上看到的结果」，不要与当前代码参数强行对应。

| 指标 | 优化前 | 优化后 |
|---|---|---|
| 容器内存使用率 | 峰值 90%+ | 稳定 50~60% |
| CPU 使用率 | 峰值 45% | 25% 左右 |
| Full GC 频率 | 每小时 5~6 次 | 每天 1~2 次 |
| GC 最大暂停 | 4.8s | < 350ms |
| 单节点处理能力 | 约 5 万资源 | 10 万+ 资源 |
| 稳定性 | 每周多次告警 | 数月无告警 |

如果面试官追问「这些数字怎么来的」，回答口径：来自 Prometheus + JMX Exporter 的 GC 次数/停顿、容器内存曲线，以及 Actuator 暴露的线程池队列长度；不是压测估算。

---

## 八、面试口述版

### 8.1 背景（30 秒）

> 我负责一个 K8s 资源监听同步服务，用 Kubernetes Java Client 的 SharedInformer 监听 Namespace、RoleBinding 和 Service CRD 的变更，翻译成权限数据落 MariaDB，同时刷新 Redis 鉴权缓存，供上层控制台查询。接入集群和资源量增长后，出现内存持续上涨和 Full GC 频繁的问题。

### 8.2 发现（30 秒）

> 监控上内存是阶梯式上升，每次 GC 后回落很小，Full GC 单次能到秒级；同时线程池队列长度只涨不降。这个组合说明两个问题：堆里有大量强引用对象，而且消费速度已经跟不上事件产生速度。我在低峰期触发 Heap Dump，用 JProfiler 按对象大小排序，并顺着引用链看对象被谁持有。

### 8.3 根因（60 秒，推荐版本）

> 定位下来不是单一的「内存泄漏」，而是三层问题叠加。
>
> 第一，Informer 的缓存本身是设计成本，10 万个对象常驻几百 MB 到 GB，这部分不能当泄漏处理。
>
> 第二，真正拖慢消费的是分发线程上做了重活：每个事件都要同步查一次版本表，新事件还要插一条；而且 Update 回调根本没进线程池，是同步执行的，里面有写库和事件发布。分发线程被占住，Watch 消费就慢，队列开始堆。
>
> 同时单条事件本身的成本也很高：一次 Add 要同步调账号中心 HTTP 接口，再做三四次 DB 查询/写入和两次 Redis 操作。按单条十几到几十毫秒算，5 个线程每秒只能处理一两百条，初始化 3 万多条 Add 必然持续积压。
>
> 第三，队列满了之后用的是 CallerRunsPolicy，让提交任务的线程自己执行。提交者正好是 Informer 分发线程，于是背压打到了最不该阻塞的地方，事件继续堆，极端情况下 Watch 超时重连，还会触发一次全量 List。
>
> 另外还有两个放大因素：业务去重 Map 是进程内的、多副本不共享；版本表只增不删、没有唯一索引，既会重复处理，也会无限增长。

### 8.4 优化（60 秒）

> 优化顺序是先止血再治根因。
>
> 第一步扩容，避免半夜 OOM，同时保留 Heap Dump。
>
> 第二步改消费模型：分发线程只做过滤和投递，不做 DB；缓冲按 namespace/name 合并，同一个对象只保留最新状态；队列有界，溢出时丢事件并打点，靠周期性对账或 resync 恢复。这样分发线程永远不会被业务阻塞。
>
> 第三步把幂等下沉到存储：版本表加唯一索引，用 INSERT IGNORE 或 upsert；业务权限表用唯一键 upsert，替代进程内 Map。批量写库，降低事务次数。
>
> 最后才是 JVM 参数：G1，目标停顿 200ms，IHOP 30%，堆按容器内存 60% 设置，开 GC 日志和 OOM Dump。保留 G1 而不是 Parallel，是因为 Watch 连接和在线鉴权接口对长停顿更敏感。

### 8.5 总结（15 秒）

> 这次调优让我确认一个顺序：先看内存去哪了，再改对象生命周期和消费模型，最后才调 JVM 参数。参数只能让 GC 跑得更好，解决不了「对象不该活着」和「消费不过来」这两类问题。

### 8.6 危险话术纠正

| 不要这样说 | 问题 | 建议改成 |
|---|---|---|
| 「Informer 每次变化都全量加载」 | 事实错误 | 「启动全量 List，之后增量 Watch，缓存常驻」 |
| 「队列是无界 LinkedBlockingQueue 500」 | 与代码不符，且 500 本身有界 | 「ArrayBlockingQueue 200，有界；问题是 CallerRuns 阻塞分发线程」 |
| 「CallerRunsPolicy 保证任务不丢，是背压」 | 背压位置错误，会阻塞 Watch | 「它把背压施加在分发线程，是这次问题的放大器」 |
| 「userMipMap 是无界 HashMap」 | 代码已是上限 1000 | 「已做上限 1000，但本质是 FIFO、进程内、多副本不共享」 |
| 「hasBeenProcessed 是内存 Map」 | 实际是 DB 版本表 | 「版本表做事件幂等，但同步查库拖慢分发线程」 |
| 「JDK 17」 | 镜像是 JDK 21 | 「JDK 21，G1」 |
| 「堆固定 4G」 | 实际按容器 60% 计算 | 「MaxRAMPercentage=60，按容器规格换算」 |

---

## 九、文档与代码差异对照（面试前必看）

旧文档《JVM 调优实战优化版本.md》与当前仓库存在多处不一致。原因可能是「文档写的是优化前/另一版本，仓库是优化后」，但面试时如果混着讲，一被追问代码就会穿帮。

| 项 | 旧文档 | 当前代码/配置 | 建议口径 |
|---|---|---|---|
| JDK | 17 | 21（`Dockerfile-prd:1`） | 按 21 讲 |
| 容器规格 | 4C8G，后面 8G→12G | 代码无规格；堆按 60% 容器内存 | 讲「8G 起步，后期扩到 12G」时说明是部署配置 |
| 堆参数 | `-Xms2048m -Xmx2560m`；话术又说「统一 4G」 | `InitialRAMPercentage=40`、`MaxRAMPercentage=60` | 按百分比讲，避免自相矛盾 |
| IHOP | 45 | 30 | 按 30 讲，解释「更早并发标记，避免 Full GC」 |
| Region | 4m | 8m | 按 8m 讲 |
| 队列 | 无界 `LinkedBlockingQueue(500)` | `ArrayBlockingQueue(200)` | 按 200 有界讲，重点讲背压位置 |
| 线程池 | 优化后 2/5 | 5/30 | 按 5/30 讲；可补一句「后续会固定 core 减少抖动」 |
| 去重 Map | 无界 HashMap | 上限 1000 的 `LinkedHashMap` | 按有界讲，补多副本与 FIFO 问题 |
| `hasBeenProcessed` | 内存 HashMap | MariaDB 版本表 | 按版本表讲 |
| 批处理 | 已落地，每批 20 | 代码中无 `batchQueue/processBatch` | 标为「设计/下一步」，别说已上线 |
| 集群数 | 10+ | 单份 kubeconfig，按环境选择 | 可说「每个环境/区域一套部署」，别声称单实例 watch 10 个集群 |
| Service CRD | CRD | 确实是 CRD（`mservices`） | 保持「Service CRD」表述 |
| resync | 担心周期重放 | 参数 0，关闭 | 说「当前关闭，靠版本表幂等；若采用丢事件策略需开启对账」 |

### 9.1 两种自洽讲法，选一种，不要混

**讲法 A（推荐，按当前代码）**

> 当前版本是有界队列 200 + CallerRuns，问题不是队列无界，而是背压落到了 Informer 分发线程；同时分发线程上还有同步查版本表和同步 Update 回调。优化方向是分发线程只收不算、按 key 合并、溢出丢事件加对账、幂等下沉到数据库。

优点：代码能对上，追问不慌；体现的是消费模型层面的理解。

**讲法 B（按旧文档的历史版本）**

> 早期版本用的是更大的队列和无上限的去重结构，初始化 3 万事件时队列被打满、Map 无限增长；后来改成有界队列 + 上限 1000 的 Map + 批量写库，仓库里就是优化后的形态。

优点：保留「优化前后对比」的叙事；但必须**主动说明仓库是优化后版本**，否则被要求打开代码时会矛盾。

---

## 十、高频追问

| 追问 | 回答 |
|---|---|
| Informer 是每次变化都全量加载吗？ | 不是。启动 List 一次全量，之后 Watch 增量；全量对象常驻本地缓存，所以内存是「一次加载、长期占用」 |
| 那为什么内存会一直涨？ | 涨的不是缓存本身，而是消费不及时导致的队列积压、业务去重结构、版本流水表；要按引用链区分 |
| resync 会重新请求 API Server 吗？ | 不会。resync 是本地缓存重放；relist 才是重新 List。当前代码 resync=0 |
| 为什么 Watch 会重连、重连后为什么内存又涨？ | 长停顿或网络问题导致 Watch 断开；重连时 resourceVersion 失效会触发全量 List，缓存和事件队列同时出现峰值 |
| CallerRunsPolicy 不是为了不丢任务吗？ | 是，但它让提交者执行。这里的提交者是分发线程，阻塞它就等于停止消费 Watch，属于背压位置错误 |
| 那任务丢了怎么办？ | K8s 是状态型系统，丢中间事件不会导致最终状态错；靠 resync 或周期性对账重新对齐，版本表保证重放幂等 |
| 为什么不用无界队列，简单？ | 无界只是把 OOM 推迟，且会让延迟无限增长；有界 + 明确溢出策略才能可控 |
| 为什么线程池 core=5、max=30 不好？ | 队列满之前不会扩容，前期只有 5 个线程；队列一满又瞬间扩到 30，吞吐抖动。建议固定 core 或调整队列 |
| LRU 1000 会不会导致重复处理？ | 会。淘汰后同一 key 再来会重新处理；如果落库是 upsert 则结果正确，但有冗余写。更稳妥是 DB 唯一键 |
| 多副本部署怎么保证不重复？ | 不能靠 JVM Map；要靠数据库唯一索引 + upsert，或分布式锁。当前 `userMipMap` 是进程内的，这是已知短板 |
| 为什么选 G1 不选 Parallel？ | Parallel 吞吐略高但 STW 长；Watch 消费和在线鉴权接口对长停顿敏感，长 STW 会造成事件积压甚至 Watch 重连 |
| 堆越大越好吗？ | 不是。缓存 floor 随资源增长，堆大只推迟触顶；堆越大 Full GC 停顿越长；泄漏对象不会消失 |
| 怎么验证优化有效？ | 看容器内存曲线是否走平、Full GC 频率、GC 最大停顿、队列长度、DB 事务数、接口 P99；用 Heap Dump 对比对象分布 |
| 为什么先扩容再改代码？ | 扩容是止血，给排查和发版争取时间；根因是消费模型和幂等设计，扩容不解决 |

---

## 十一、面试红线与注意事项

1. **不要把 Informer 缓存说成内存泄漏**。它是设计成本；泄漏在业务结构、队列和流水表。
2. **不要把「有界队列」说成「无界」**。`ArrayBlockingQueue(200)` 是严格有界，注释里的「无界队列」是错的。
3. **不要美化 `CallerRunsPolicy`**。在这个场景里它是问题放大器，不是优雅背压。
4. **不要声称批处理已上线**。当前代码没有 `batchQueue/processBatch`，说成「设计/下一步」。
5. **不要说 JDK 17**。镜像是 21。
6. **不要混用堆参数**。代码按容器百分比，不是固定 `-Xmx`。
7. **不要把「10+ 集群」说成单实例监听**。当前是每环境一份 kubeconfig，按部署单元隔离。
8. **区分「事件幂等」和「业务去重」**。前者靠版本表，后者靠业务唯一键；Informer 缓存两者都不负责。
9. **提数字时带来源**。生产观测值就说监控，设计目标就说目标，不要混成压测结论。
10. **安全问题不要主动展开**。`K8sClientConfig.java:47-64` 关闭了 SSL 校验并信任所有证书，这是测试便利留下的风险；被问到「有什么改进」时可以提「生产应恢复证书校验」。

---

## 附：一页速记

```text
Informer = List 一次 + Watch 增量 + Local Store 常驻
内存     = 缓存 floor（合理） + 队列积压（问题） + 业务结构（问题）
分发线程 = onAdd/onUpdate/onDelete 的执行线程，绝不能阻塞
本次根因 = 分发线程同步查版本表 + 同步 Update + 单事件外部调用多 + CallerRuns 反压 + 进程内去重 + 流水表无限增长
优化顺序 = 扩容止血 → 分发线程只收不算 → 按 key 合并 → 溢出丢事件+对账 → 批量+DB 幂等 → JVM 参数
选 G1    = 低延迟优先；长 STW 会拖垮 Watch 消费和在线鉴权接口
一句话   = 先弄清内存去哪了，再改对象生命周期和消费模型，最后才调参数
```

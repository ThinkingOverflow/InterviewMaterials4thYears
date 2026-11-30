# AIGC 平台补充问题解析（第 1 批）

## Q1：app 转发应用如何处理同步 / 流式 / 标准协议请求，请求信息是怎么转发的

### 1、先澄清一个前提：同步/流式/标准协议不是三个并列的"协议"，而是两个维度

- **同步 vs 流式**：是"响应怎么回"的问题（一次性返回 vs SSE 边生成边返回）。
- **标准协议 vs 厂商专属协议**：是"请求体长什么样"的问题（OpenAI 兼容格式 vs 各家原生格式）。

所以转发链路是：**入口按路径/参数分流 → 统一前置治理 → 选 AigcApi 适配器 → 组装上游请求 → 同步写回或流式 write+flush → 落库计费**。"调度核心一致，协议只是传输形态不同"。

### 2、三类入口的转发方式

| 类型 | 入口 | 分流方式 | 转发方式 |
|---|---|---|---|
| 老接口 | `/external/sync/...`、`/external/stream/...` | **按路径分流**（显式分开） | 两个 Controller 方法 |
| OpenAI 兼容 | `/external/openai/v1/chat/completions` | **按 body 的 `stream` 字段分流** | 同一个方法内部判断 |
| 异步任务 | `/aiDraw/async/{modelKey}/submitTask` 等 | **按业务接口分流** | 提交任务→轮询/回调 |

### 3、同步请求的转发

- 前置治理全部通过后，按模型名从 `Map<String, AigcApi>` 选适配器（策略模式）。
- 适配器组装上游请求：普通厂商是 `HTTP url + Bearer apiKey`；Claude-Bedrock 是 AWS SDK client 调 `converse`。
- **一次性拿完整响应**，封装/归一化后写入 `HttpServletResponse`（一次 write + flush），Java 方法可以是 `void`。
- 方法返回后（或返回前异步）落 `chatgpt_main` 明细，异步算费上报。

### 4、流式请求的转发（SSE）

核心是 `HttpServletResponse.getOutputStream()` 直写：

1. Controller 先 `prepareResponseHeader`：设置 `Content-Type: text/event-stream`、`Cache-Control: no-cache`、关闭缓冲。
2. 适配器对上游发起 `stream=true` 的请求，拿到上游响应输入流。
3. **循环逐行读上游分片 → 解析 → `outputStream.write(chunk)` → `flush()`**，客户端立刻收到增量（打字机效果）。平台只做轻量处理：模型名映射、usage 补 `stream_options.include_usage=true`、tool_calls 兼容。
4. 上游流结束后，把**最后一个（汇总态）streamResponse** 作为 Java 返回值，用于落库保存问答内容和 token。
5. 一句话：**实时回传靠 ServletOutputStream 的 write+flush，Java 返回值只服务于服务端持久化，不承载给客户端的数据。**

### 5、标准协议（OpenAI 兼容）的转发

- 请求体基本不改，**透传**给上游（`BaseOpenAiImpl`）；响应也尽量原样返回，只做少量头/字段增强（如模型名归一化）。
- 与之相对的是 `/external/standard/*` 归一化链路：入口把不同请求 DTO 统一成内部 DTO，出口把不同厂商响应映射成统一结构。
- 标准协议入口内部同时支持同步和流式，靠 body 里的 `stream` 字段决定走上面的哪条写回路径。

---

## Q2：新架构 ai-core 与 Higress 网关的功能划分、架构升级设计

### 1、功能划分（一句话：Higress 管"横切能力"，ai-core 管"调度内核"）

| 能力 | 归属 | 说明 |
|---|---|---|
| 用户认证 / 4A SSO / 用户校验 | **Higress 插件**（`midea-4A-sso`、`midea-4A-user-check`） | 请求第一道闸，无状态、可灰度 |
| 协议代理 / 模型适配 | **Higress 插件**（`midea-ai-proxy`） | OpenAI 兼容协议转换、请求改写 |
| 缓存 | **Higress 插件**（`midea-ai-cache`） | 相同 prompt 的响应缓存，命中直接返回，省 token |
| 负载均衡 | **Higress 插件**（`midea-ai-load-balancer`） | 与路由策略配合 |
| 计量计费埋点 | **Higress 插件**（`midea-ai-billing`） | 请求/响应级计量事件采集 |
| 日志推送 | **Higress 插件**（`midea-log-pusher`） | 请求日志外发 |
| 账户/租户/模型权限校验 | **ai-core** | 有状态逻辑，依赖 DB |
| 候选资源构建、资源预占（席位绑定/抢占）、额度仲裁 | **ai-core** | Redis 运行态 + Postgres 控制面 |
| 上游转发、调用结算 | **ai-core** | 真正调厂商的地方 |
| 指标暴露 | **ai-core** | `/metrics` 供 Prometheus 抓取 |

**划分原则**：无状态、与具体账务无关、每个请求都要做的横切能力 → 下沉网关插件；有状态、需要账户体系/资源池/结算的调度决策 → ai-core 数据面。

### 2、面试版升级叙事

> 老架构把鉴权、限流、缓存、日志、计费埋点、模型适配全部堆在 `mip-chat-app` 一个应用里，Kong 网关只做域名接入和反向代理。新架构我们做了两件事：
> 第一，引入 Higress AI 网关 + WASM 插件体系，把认证、缓存、负载均衡、协议代理、计量日志这类横切能力从业务代码里拆出来，下沉到可插拔的网关插件层，每个插件可以独立发布、独立灰度、独立开关；
> 第二，把原来和业务耦合最深的"账号池调度 + 额度仲裁 + 上游适配 + 结算"沉淀成独立的 `ai-core` 数据面，用 Postgres 做控制面、Redis 做运行态，对外暴露 OpenAI 兼容协议入口。
> 这样网关层无状态、可水平扩展，调度内核专注资源治理，两边各自演进互不阻塞。

### 3、这样做的优点

1. **横切能力复用**：认证/缓存/日志不再每个服务重写一遍，插件一次开发多处挂载。
2. **独立灰度与版本管理**：WASM 插件可按路由/按比例灰度，出问题只回滚单个插件，不用发版整个应用。
3. **控制面与数据面分离**：模型、资源、价格、阈值的配置变更走控制面（Postgres + 配置中心），运行态决策走 Redis，互不干扰。
4. **网关无状态化**：网关只做协议和横切，扛流量横向扩容；有状态调度收敛到 ai-core 单点治理，资源分配一致性更好做。
5. **新模型接入成本下降**：OpenAI 兼容模型接网关配置即可，非兼容模型只需在 ai-core 加一个适配器，不动主流程（策略模式的延续）。
6. **可观测统一**：计量埋点在网关统一出口，指标口径一致，不用每个服务各自埋点。

### 4、新旧架构对比图

**旧架构：**

```mermaid
flowchart LR
    Biz[业务系统] --> Kong[Kong 网关<br/>仅域名接入/反向代理]
    Kong --> App[mip-chat-app<br/>鉴权+治理+模型适配+资源路由+计费埋点<br/>全部耦合在一个应用]
    Biz --> Admin[mip-chat-admin<br/>配置/账单/归因]
    Admin -.配置下发.-> App
    Biz --> MM[aigc-multimedia<br/>异步任务编排]
    MM --> U[外部大模型厂商]
    App --> U
    App --> DB[(MySQL 明细库)]
    App --> R[(Redis 额度/限流)]
    style App fill:#ffd6d6
```

**新架构：**

```mermaid
flowchart LR
    Biz[业务系统] --> HG[Higress AI 网关]
    subgraph GW["Higress 网关 + WASM 插件层（无状态横切能力）"]
        HG --> P1[4A-sso / user-check 认证]
        HG --> P2[ai-proxy 协议适配]
        HG --> P3[ai-cache 缓存]
        HG --> P4[ai-load-balancer 负载均衡]
        HG --> P5[ai-billing 计量计费]
        HG --> P6[log-pusher 日志推送]
    end
    P1 --> Core[ai-core 调度内核]
    P2 --> Core
    P4 --> Core
    Core[ai-core<br/>权限校验/候选资源构建/席位预占<br/>额度仲裁/上游转发/调用结算]
    Core --> PG[(PostgreSQL 控制面<br/>账户/模型/资源/价格)]
    Core --> RD[(Redis 运行态<br/>额度/绑定/限流)]
    Core --> U[外部大模型厂商]
    Core --> PM[Prometheus / Grafana]
    Core --> SD[智数平台 计费上报]
    style GW fill:#d6f5d6
    style Core fill:#d6e5ff
```

---

## Q3：Token 制普通资源池路由细节

### 1、Redis 中资源配额的数据结构：ZSet

平台在 Redis 为**每个模型**维护一个配额 ZSet：

```text
key   = chat:quota:{modelKey}          （如 chat:quota:claude-3-5-sonnet）
member = apiKey                         （一个资源 = 一个 apiKey）
score = 该 apiKey 当前剩余的可用 token 额度
```

- key 含义：某个模型对应的资源配额池。
- member 含义：池里的一条资源（url + apiKey 组合中的 key 标识）。
- score 含义：**当前分钟窗口内该 key 还剩多少 token 额度**。

### 2、每个资源的 TPM 是否一致

**不一致，也不需要一致。**

- 初始额度来自枚举 `AigcModelQuotaEnum`，不同模型上限天然不同（旗舰模型和小模型的 TPM 差一个数量级）。
- 同一模型下不同 apiKey 也可以配置不同额度：不同采购渠道、不同厂商账号等级的配额上限本来就不同。
- 所以 ZSet 里每个 member 的 score 是独立维护的，定时任务 `recoverQuotaJob` 每分钟重建一次（先删后加，TTL 5 分钟）。

### 3、"预估输入 token + 请求的输出上限"怎么算

这个值叫 `maxTokens`，**每次请求都不同**，它是路由前的"占用预估"，不是精确值：

- **预估输入 token（promptTokens）**：取决于本次请求内容——system prompt 长度、历史对话轮数、本次问题长度、图片/工具说明等附加内容。工程上一般两种做法：
  - 用 tokenizer 精确分词估算（最准，有计算开销）；
  - 粗估：中文按字符数 / 1.5~2、英文按字符数 / 4 换算，再加上固定 buffer。
- **输出 token 上限（max_tokens）**：取用户请求里传的值；没传则取模型配置的默认输出上限。
- **maxTokens = 预估输入 + 输出上限**，含义是"这次请求最坏情况要占用多少额度"。

选资源时从 ZSet 查 `score >= maxTokens` 的 key——**用预估值做准入，是为了保证选中的资源大概率能扛住这次请求**；实际调用后按真实 totalToken 扣减。

### 4、选出可用资源集合之后，是随机选一个吗

不是纯随机，是 **"配额筛选 → 粘性路由 → 加权随机"** 三级：

1. **配额筛选**：从 ZSet 取 `score >= maxTokens` 的 member，得到可用集合。
2. **粘性路由（有 userId 时优先）**：`offset = hash(userId + "#" + modelKey) % totalWeight`，同一用户同一模型稳定落在权重区间的同一位置——好处是上游厂商侧有 prompt cache，同一用户命中同一资源，缓存命中率高、延迟低、成本低。
3. **加权随机（无 userId 或粘性失败）**：按配置的 `weight`（默认 1，<=0 视为 1）做加权随机，权重大的资源承接更多流量（比如性能好的通道配更高权重）。

### 5、限流 ZSet 的完整生命周期（面试话术）

> 每个模型在 Redis 有一个配额 ZSet，key 是模型标识，member 是 apiKey，score 是剩余 token 额度。定时任务每分钟按 `AigcModelQuotaEnum` 重建一次各模型的配额池，相当于给每个 key 发一个"分钟额度桶"；请求进来先估算本次所需 maxTokens，从 ZSet 里筛出 score 足够的 key 做粘性/加权选择；调用完成后按真实 totalToken 对该 key 的 score 做负向扣减。这样就把厂商的 TPM 限制在本地模拟成了一层分钟级额度桶。

### 6、"降级回候选集 + 加权/粘性"具体指什么

- **"候选集"= 该 modelKey 在 `chat.resource.config[]` 里 `enable=true` 的全部资源**（不限于额度充足的子集）。
- **为什么降级**：Redis 额度是近实时近似值（重建窗口、多实例扣减延迟），不是厂商的真实剩余额度。如果额度都显示不足就直接拒绝，会把本来能成功的请求挡掉。所以兜底回全量候选集再选一次——**这是可用性优先的软门控，不是硬拒绝**；真要硬控就得在入口 fail-fast，那是另一种策略。
- 降级后的选择逻辑不变：有 userId 走粘性哈希，否则加权随机。
- **权重**就是资源配置里的 `weight` 字段：表示该资源相对其他资源的流量承接比例，用于加权随机和粘性路由的区间计算。
- **调用失败的重试**：Token 制下没有席位制那种"冷却+自动切资源重试"的成熟机制（那是席位池的 `executeWithPoolRetry`）。Token 制的容错主要是：① 额度软门控本身允许打到快超限的资源，靠厂商兜底；② 部分链路（如 PTU 优先）有"专用通道失败回退普通通道"的逻辑（gpt-4o-ptu → gpt-4o）。面试时可以诚实说明：Token 制的重试主要靠厂商侧 429 后的上游容错，平台层的"冷却摘流+重选资源重试"是席位制特有的。

---

## Q4：账号池（席位制）细节

### 1、`appKey + model → poolCode` 的匹配机制是否合理

**结论：当前设计是合理的，userId 不适合做路由键；但可以在 system 维度做一层"默认池"优化。**

理由：

1. **pool 的本质是"一份采购合同/一批资源"**。`huoshan-coding-plan-live-001` 这种 pool 对应一次厂商采购（coding plan），里面有 N 个 seat，每个 seat 的 `model_configs` 声明这批采购覆盖哪些模型。pool 的归属必须回答"**哪个业务系统、用哪批采购的资源**"，这天然是 system 维度的决策。
2. **为什么带 model**：一个系统可能同时接两类资源——通用模型走 token 池，coding 类模型走火山 coding plan 池。如果只按 `appKey → poolCode`，一个系统所有模型都被迫进同一个池，灵活性反而更差。`appKey + model` 表达的是"这个系统申请的**这个模型**路由到哪个池"，粒度正好。
3. **为什么不用 userId**：① 用户数是动态且大量的，不可能为每个 user 配置路由；② 席位调度里 userId 已经在第二步"绑定/抢占"里发挥作用了，路由阶段再掺入 userId 会让缓存和配置复杂度爆炸；③ 业务语义上"这个用户走哪个池"应该是系统管理员决定的事，不是用户自己能选的。
4. **可改进点（面试加分项）**：可以做成两级路由——`appKey → 系统默认 poolCode`（system 级配置），再允许 `appKey + model → poolCode` 覆盖默认。这样只买一个池的系统不用逐模型配置，多池系统保留精细化能力。

### 2、"先复用已绑定 + 亲和复用"的原理

核心数据结构是 `USER_BINDING_KEY`（Redis，记录 `uid -> resourceId`），它的 TTL 分两段设计：

- **活跃租约 `leaseSeconds`**：表示"这个用户当前确实占着这个 seat"。key 存活且资源未冷却、支持当前模型 → **直接续约返回，这就是"优先复用"（= 活跃绑定仍然存在）**。
- **亲和保留 `affinityTtlSeconds`**：活跃租约过期后，user→resource 映射**先不删，再保留一段时间**。

第二步"亲和复用"：活跃租约已过期（用户在 seat 上的占用已释放），但历史映射还在，调度时**优先尝试把原 seat 再分给这个用户**。

> 所以关键判断点：USER_BINDING_KEY 还在 ≠ 活跃占用，要结合 `resource->users` ZSet 里该 uid 是否仍在资源的活跃用户集合里。一句话：**优先复用 = 活跃绑定还在；亲和复用 = 活跃绑定过期但偏好还在，优先回原 seat。**

设计意图：减少 seat 切换抖动——切 seat 意味着厂商侧会话上下文、缓存全丢，成本和延迟都上升。

### 3、抢占为什么用 Lua，能不能用 Redisson

- **Redisson 和写 Lua 不矛盾**：Redisson 是 Redis 客户端封装（分布式锁 `RLock`、限流器 `RRateLimiter` 等），它内部很多原子操作（如 `tryLock`）本身就是执行 Lua 脚本实现的。
- **这里必须用 Lua 的原因**：一次抢占要**同时**做三件事且必须原子——① 检查 seat 当前用户数 < `max_user_count`；② 写 `user->resource`；③ 更新 `resource->users` 和容量 ZSet 计数。这三步涉及多个 key，Redis 单命令做不到跨 key 原子，Redisson 也没有现成的"多 key 条件写入"数据结构，所以要么自己写 Lua（`RScript` 执行），要么用 Redisson 分布式锁把三步包起来（锁 + 多命令，性能差且锁粒度大）。
- **结论**：面试话术——"我们用 Lua 脚本实现 CAS 式原子抢占；Redisson 可以作为客户端和执行 Lua 的载体（`RScript`），但它替代不了 Lua 本身，因为原子性要求是'多 key 条件更新'这一级的。"

### 4、429 冷却与到期恢复

- **触发**：上游返回 429 且判定为"账号级限流"（不是用户级），调用 `cooldownResource(poolCode, resourceId)`。
- **实现**：不删数据，把容量 ZSet `openai:pool:{pool}:cap` 里该 resourceId 的 **score 改写为 `-cooldownExpireAt`**（负数，绝对值 = 冷却到期时间戳）。调度候选只取 `score >= 0` 的资源，所以这个 seat 暂时被排除。冷却默认 5 小时，可配置。
- **恢复**：**不是单独定时任务扫描，而是请求驱动的按需恢复**——每次 pool 发生资源分配时，调度器先执行 `recoverExpiredCooldownResources`：扫描 ZSet 里 score < 0 且 `|score| <= now()` 的资源，把 score 恢复为"当前真实活跃绑定用户数"，重新进入候选池。
- 冷却期间如果该资源上还有老用户的活跃绑定，老请求继续用，只是不再接纳新绑定。

### 5、Token 制 vs 席位制：一段话总结

**Token 制**：按量计费，成本与用量线性，一个厂商 key 可服务大量并发用户，接入简单扩容快，适合通用问答和大流量场景；平台通过分钟级配额桶做软限流，用户没有"占座"的心智负担。

**席位制**：适配厂商"按人头卖 seat"的商业模式，一个 seat 只服务 1 个或少量用户，资源隔离强、并发可控、稳定性可保障，便于做绑定/冷却/回收的池化运营，适合 Coding Agent 这类强资源约束的高价值场景（小龙虾用席位制省了 50% 费用）。

**场景选择**：通用流量、大并发问答 → Token 制；Coding/Agent、厂商按 seat 售卖、需要稳定资源保障的场景 → 席位制。实际双模并存，按 `appKey + model` 路由决定走哪套。

### 6、apiKey 和 accessToken 的作用分别是什么

- **API Key（secretKey，@CheckSecretKey）**：就是"用户名+密码"，长期有效。调用方 `Authorization: Bearer <apiKey>` 直接带上，平台用它查库定位到哪个接入系统（`selectAccessSystemBySecretKey`）。适合 OpenAI 兼容的简单接入。⚠️ 它是静态凭证，泄露风险高，不能控制时效。
- **AccessToken（@CheckAccessToken，最常用）**：是"临时通行证"。算法平台网关把用户的 `apikey + Aimp-Biz-Id` 等转换成一个加密 token（AES 加密的 `AccessKeyDto{appKey, time, aKey}`，aKey = `MD5(secretKey + time)` 签名），**1 小时过期**。平台收到后用 aesKey 解密、验签、验时效，既证明"你是哪个系统"，又证明"这个 token 是刚签发的、没被盗用过期重放"。
- 一句话：**apiKey 回答"你是谁"，accessToken 回答"你是谁 + 这次的凭证是新鲜合法的"**；secretKey 只存在平台侧，用于验签，不随请求传输。

### 7、普通资源池 + 席位制调度流程图（重画版）

```mermaid
flowchart TD
    A["请求 /external/openai/v1/chat/completions<br/>携带 AccessToken/ApiKey + AIGC_USER + model"] --> B["前置治理（两制共用）<br/>鉴权/黑名单/模型白名单/时段限流/费用阈值/断流/次数限流"]

    B --> C{"appKey + model<br/>命中 poolCode?"}

    subgraph TOKEN["Token 制：普通资源池"]
        C -->|否| T1["从 chat.resource 取 modelKey 对应<br/>enable=true 的资源候选集"]
        T1 --> T2["估算 maxTokens = 预估输入 + 输出上限"]
        T2 --> T3{"ZSet 中有 score >= maxTokens 的 key?"}
        T3 -->|有| T4["粘性路由 hash(userId#modelKey)%totalWeight<br/>无 userId 则加权随机"]
        T3 -->|无| T5["降级回全量候选集<br/>再走粘性/加权随机（软门控）"]
        T4 --> T6["调用上游，按真实 totalToken 扣减 ZSet score"]
        T5 --> T6
    end

    subgraph SEAT["席位制：账号池调度"]
        C -->|是| S1{"1. 优先复用：USER_BINDING_KEY 活跃?<br/>且资源未冷却/支持该模型"}
        S1 -->|否| S2{"2. 亲和复用：活跃租约过期但<br/>历史映射还在，尝试回原 seat"}
        S2 -->|否| S3["3. 最空闲窗口抢占：<br/>从容量ZSet取 score 最小前 N 个候选<br/>过滤冷却/停用/不支持模型的"]
        S3 --> S4["Lua 原子占用：校验 max_user_count<br/>更新 user→resource / resource→users / 容量"]
        S4 --> S5{"占用成功?"}
        S5 -->|否| S3
        S1 -->|是| S6["续约返回 ChatGptConfig"]
        S2 -->|是| S6
        S5 -->|是| S6
        S6 --> S7{"上游返回账号级 429?"}
        S7 -->|是| S8["容量ZSet 写负分冷却（默认5h）<br/>抛 OpenAiPoolRetryableException"]
        S8 --> S9["入口 executeWithPoolRetry 重试 1 次<br/>重新调度到其他 seat"]
        S9 --> S1
        S7 -->|否| S10["正常返回"]
    end

    T6 --> E["返回响应 + 落库 chatgpt_main + 异步计费上报"]
    S10 --> E
```

---

## Q5：鉴权、风控、限流、断流的面试串联话术 + 次数/费用存储设计

### 1、串联话术（"先身份、再权限、再预算、再配额"）

> 一个请求进来，我会按四道闸来讲，顺序是从"最便宜、最粗"到"最贵、最细"：
>
> **第一道，身份与开关**：先鉴权（AccessToken 解密验签 / SecretKey 查库）+ 用户识别（AIGC_USER 校验 4A）+ 黑名单，然后立刻查**断流状态**——因为断流只是一个状态位读取，成本最低，系统都停服了后面都不用算。
>
> **第二道，权限**：校验该系统的模型白名单（fdModels），没申请过的模型直接拒绝。
>
> **第三道，预算**：flowControl 做两件事——时段次数限流（该系统对该模型每分钟最多调多少次，Redis 分钟桶计数）+ 费用阈值（该系统对该模型当天累计费用是否超 dailyCostLimit，80% 告警、100% 拦截）。
>
> **第四道，配额**：外部接口次数限流，Redis + Lua 按 `date + system + user + model` 原子计数，控制单用户单模型当天调用次数（支持 system 默认、user 白名单、model 白名单取更宽松值）。
>
> 四道闸全过才进入模型路由和上游调用。概括就是：**断流管"系统还能不能用"，权限管"能不能用这个模型"，flowControl 管"系统级总量和预算"，次数限流管"单个用户能用多少"，四层粒度从粗到细。**

### 2、请求次数：是不是写 Redis 累加

对。次数是**纯计数**，天然适合 Redis：

- 分钟桶：`chat:limiting:{system}:{model}:{HH:mm}`，每请求 incr，与 `rateLimitPerMinute` 比较。
- 天桶（用户配额）：`openai:external:call:limit:{date}:{system}:{user}:{model}`，Lua 原子"判断+计数"。

### 3、费用：是否入库、有没有延迟

费用是"**先调用、后算账**"：请求结束后异步计算本次费用（查 `chatgpt_model_fee` 价格规则 + 计费组件），然后：

1. 落库 `chatgpt_main` 明细（异步）；
2. **累加到 Redis 日维度键** `FEE_SINGLE_DAY_KEY`（system + model + date）——这个 Redis 水位就是下一请求做费用阈值检查的输入；
3. 上报智数平台，再经日/月聚合任务沉淀账单口径。

所以阈值检查读的是 **Redis 累计水位**，不是实时查库；**异步链路有秒级~分钟级延迟**，高并发下同一时刻可能有多个请求同时通过检查，造成预算轻微穿透。

### 4、阈值怎么设计才能避免用户超用

1. **阈值留 buffer**：日预算阈值设为预算的 90%~95%（或告警线 80%、拦截线 100% 但预算本身留有余量），给异步延迟和并发穿透留 headroom。
2. **预扣（最优方案，面试加分）**：请求前按 `maxTokens × 单价` 估算费用，在 Redis **先预扣**（decr）；请求完成后按实际费用**回冲差额**（多退少补）。这样高并发下额度也是被原子扣减的，穿透量从"N 个并发请求全额"降到"估算误差部分"。
3. **原子累计**：费用水位累加也用 Lua 原子执行，避免并发覆盖。
4. **异步对账兜底**：即使实时阈值被穿透，后置的日聚合 + admin 归因账单是准确口径，超用部分在账单层追缴/告警，形成"实时软控 + 离线硬账"。
5. 话术：**"费用控制是最终一致性治理，不是强一致扣款；工程上的取舍是'在线可用优先 + 预扣减穿透 + 离线账单兜底'。"**

### 5、请求次数的真实存储：如何支持"分钟/时段/天"多维度对比

推荐设计：**一次 Lua 脚本同时写多级时间桶**，读取时按维度取对应桶。

```text
# 结构一：string 计数，桶粒度即 key 粒度（简单直观）
chat:limit:{system}:{model}:min:{yyyyMMddHHmm}   → 本分钟次数，TTL 2h
chat:limit:{system}:{model}:hour:{yyyyMMddHH}    → 本小时次数，TTL 48h
chat:limit:{system}:{model}:day:{yyyyMMdd}       → 今日次数，TTL 3d

# 结构二：Hash（一个 key 管一天，field 为桶）
chat:limit:{system}:{model}:{yyyyMMdd}
  field "12:03" = 该分钟次数     （支持"按分钟看任意时段"）
  field "H12"   = 该小时累计
  field "TOTAL" = 当日累计
```

- **写入**：请求进来一次 Lua 原子完成 `INCR` 分钟桶 + `INCR` 小时桶 + `INCR` 天桶（顺带可返回当前各桶值用于比较）。
- **读取/比较**：分钟限流读分钟桶；时段规则（如 08:00-12:00 上限）读该时段覆盖的分钟桶求和或直接读小时桶；"每天 N 次"读天桶。
- **TTL**：分钟桶 2 小时、小时桶 48 小时、天桶 3 天，自动清理避免内存膨胀。
- 费用同理：费用按天累计（FEE_SINGLE_DAY_KEY），若未来要做"小时预算"只需加 hour 桶，模式相同。
- 一句话：**"时间桶分层 + 一次写入多级累加 + 按维度读桶"，用空间换查询简单，Lua 保证并发原子。**

---

## Q6：多模态场景——请求有图文、响应有文字+图片时怎么处理

### 1、请求侧（用户发文字+图片，如 GPT-4V / Qwen-VL 图文理解）

- 调用方把图片以 **URL 或 base64** 放在 OpenAI 兼容协议的 `messages[].content` 里（`type: image_url` 段），平台**组装后直接透传**给上游——这一步不能边传边发，因为请求体必须完整才能发。
- 图片 URL 是公网可访问的，base64 则直接内嵌 JSON。平台只做协议校验和大小限制。
- 响应就是纯文本流式/同步，走 Q1 里正常的文本链路。

### 2、响应侧（一次响应里既有文字又有图片，分三种形态）

**形态 A：图文理解（输入图、输出文）**——最简单，输出只有文字，标准流式 write+flush 即可。

**形态 B：文生图 / 图生图（输出只有图片）**——图片是二进制产物，**没法"流式半个文件"**，所以：

- 同步型（DallE3、Gemini image）：等上游把整张图生成完 → 下载 → **上传 OSS** → 把 OSS URL 一次性写回响应；同时落 `ai_draw_history` / `ai_draw_pic`（库里只存 URL 索引，不存二进制）。
- 异步型（MidJourney、Sd）：submit 返回 taskId → 轮询/回调拿结果 → 上传 OSS → 更新进度（如 103=完成）→ 客户端通过 history 接口读 URL。

**形态 C：混合输出（如 Gemini 返回 text + image 交替的内容块）**——平台解析上游响应的 content parts：

- **text part**：到达即 `write + flush` 实时推给前端（打字机照常）；
- **image part**（inline base64 或 URL）：有两种工程取舍——
  - 上游给的是 base64 分片：攒齐后转存 OSS，**在流末尾补发一个带 OSS URL 的 chunk**（或独立图片事件帧）；
  - 上游给的是异步图片引用：先把占位/引用 chunk 推下去，图好了再补发。
- 流结束后整体落库（问答内容 + 图片 OSS 地址 + token）。

### 3、一句话总结（面试版）

> 文本天然是线性的，所以边读边写边 flush；图片是二进制产物，不能半截展示，所以项目里图片的统一套路是——**生成完整 → 上传 OSS → 返回 URL**，库里只存 URL 索引做追溯。混合响应时文本照常实时推，图片以 URL chunk 的形式在流末尾或独立事件中下发。请求侧的图文输入则是把图片（URL/base64）组装进 OpenAI 兼容协议的 messages 整体透传，不参与流式。

# ServiceLeadOutCoordinator 源码解读

> 文件：`common/agents/edp-agent-java/src/main/java/com/openjiuwen/edp/agent/leadout/ServiceLeadOutCoordinator.java`
> 作用：把「一轮任务全部成功后还能做什么」从规则/业务元数据推导成结构化建议，过滤后以前端事件或响应元数据的形式发布。

## 1. 一句话定位

`ServiceLeadOutCoordinator` 是**服务带出（Lead-out）的编排中枢**：它不生成业务答案，只在 `StagePlan` 进入 `COMPLETED` 时，收集已完成能力、调用 Resolver 推导候选建议、用策略过滤，再把结果落盘为会话状态并对外发布。

它解决三件事：

1. **何时带出**：仅整轮规划成功时触发；
2. **带出什么**：交给可插拔的 `ServiceLeadOutResolver`（规则 / L2 元数据 / Skill）；
3. **能否带出**：`ServiceLeadOutPolicy` 保证不重复推荐已完成或已规划能力、不推荐 TOOL、高风险需白名单、最多 2 条。

## 2. 类结构与依赖

```java
public final class ServiceLeadOutCoordinator {
    public static final String STATE_KEY = "__edp_service_lead_out__";

    private final CandidatePack pack;                    // 当前智能体候选能力目录
    private final ServiceLeadOutResolver resolver;       // 建议推导链
    private final boolean enabled;                       // disabled() 出的空实现开关
    private final ProgressNarrationCoordinator progress; // 进度播报（SERVICE_LEAD_OUT 阶段）
    private final Delivery delivery;                     // FRONTEND | RESPONSE_METADATA
    private final ServiceLeadOutTextProvider textProvider; // 可定制文案
    private final ServiceLeadOutPolicy.Options policy;   // 高风险/可重复/外部能力白名单
    private final ServiceLeadOutFollowUpCoordinator followUp; // 承接快照（token + TTL）
}
```

构造器做了 5 层重载，逐层补默认值：`ProgressNarrationCoordinator.disabled()` → `Delivery.FRONTEND` → 默认 `ServiceLeadOutTextProvider` → `ServiceLeadOutPolicy.Options.DEFAULT` → `ServiceLeadOutFollowUpCoordinator.disabled()`。最终都收敛到私有构造器。

`disabled()` 返回 `enabled=false` 的空协调器：`publish` 直接返回，`clear` 不做事，供不需要带出的 L2 或测试使用（Demo 中 L2 配了 `follow-up.enabled: false`）。

Bean 装配在 [ServiceLeadOutConfiguration.java](file:///D:/work/code-proj/openjiuwen-fin/agent-solution/common/agents/edp-agent-java/src/main/java/com/openjiuwen/edp/service/leadout/ServiceLeadOutConfiguration.java) 与 [EdpRuntimeAutoConfiguration.java](file:///D:/work/code-proj/openjiuwen-fin/agent-solution/common/agents/edp-agent-java/src/main/java/com/openjiuwen/edp/service/orchestration/EdpRuntimeAutoConfiguration.java#L200-L211)，再作为 `StagePlanningRail.Services` 的成员注入。

## 3. 触发入口：publish(session, plan)

调用点只有一处：[StagePlanningRail.java#L1219-L1223](file:///D:/work/code-proj/openjiuwen-fin/agent-solution/common/agents/edp-agent-java/src/main/java/com/openjiuwen/edp/agent/planning/StagePlanningRail.java#L1219-L1223)：

```java
if (plan.getPhase() == Phase.COMPLETED) {
    leadOut.publish(session, plan);
} else {
    leadOut.clear(session);
}
```

此外失败、取消、新一轮请求等多处会显式 `clear`（L1067 / L1446 / L1468 / L1608），保证旧建议不会残留。

执行流程：

```mermaid
flowchart TD
    A[publish] --> B{enabled?}
    B -- 否 --> Z[返回]
    B -- 是 --> C{plan.phase == COMPLETED?}
    C -- 否 --> CL[clear 并返回]
    C -- 是 --> D[context: 收集已完成任务/候选目录]
    D --> E[resolver.resolve 推导建议]
    E --> F[ServiceLeadOutPolicy.filter 过滤]
    F --> G{items 为空?}
    G -- 是 --> CL
    G -- 否 --> H[save 会话状态]
    H --> I{delivery}
    I -- RESPONSE_METADATA --> J[写入 response metadata]
    I -- FRONTEND --> K[present: 事件推送前端]
```

所有异常都被兜住：`CancellationException` 原样抛出以尊重取消语义；`IllegalArgumentException/IllegalStateException` 与未知 `RuntimeException` 都先 `clear` 再记 WARN，**推荐失败绝不覆盖已完成的主业务**。

## 4. context()：带出上下文如何构建

```java
StagePlan.Todo trigger = plan.getTodos().stream()
        .filter(todo -> todo.getStatus() == Status.SUCCEEDED)
        .reduce((first, second) -> second)   // 最后一个成功任务作为触发任务
        .orElseThrow();
```

- `trigger`：**最后一个成功 todo**，其绑定能力即 `capabilityId/capabilityName`；
- `completedTasks`：所有成功 todo 的 `(id, query, 能力, 状态, 结果, responseMetadata)`；
- `plannedCapabilityIds`：本轮规划实际绑定过的能力（用于过滤，避免推荐刚做过的服务）；
- `availableCapabilities`：`pack.cards()`，过滤阶段要求建议能力必须存在于候选目录；
- `requestMetadata`、`completionFacts`：供自定义 Resolver 使用的只读快照；
- `agentRole`：`delivery == RESPONSE_METADATA ? "L2" : "L1"`。

`trigger.getCompletionFacts()` 是「完成事实」，让 Resolver 可以基于结构化事实（而不是自由文本）判断是否推荐。

## 5. resolver 链与策略过滤

Resolver 由 `CompositeServiceLeadOutResolver` 组合，装配顺序（见 `ServiceLeadOutConfiguration#edpServiceLeadOutResolver`）为：

1. `DefaultServiceLeadOutResolver`：只读已完成任务的**响应元数据** `serviceLeadOut`，不从正文猜；
2. `SkillServiceLeadOutResolver`：`skill-enabled=true` 时启用，由模型 + Skill 生成（受迭代/超时/并发限制）；
3. `RuleServiceLeadOutResolver`：读 `rules-resource` 与配置内联 `rules`，按「已完成能力 ID → 建议项」映射。

`ServiceLeadOutPolicy.filter` 的规则：

| 规则 | 说明 |
|---|---|
| 排除已完成 | `completedTasks.capabilityId` 全部剔除，除非在 `repeatable-capability-ids` |
| 排除已规划 | `plannedCapabilityIds` 剔除，避免推荐本轮刚编排过的能力 |
| 候选校验 | 建议项必须存在于 `availableCapabilities`（L2 元数据模式可用 `external-capability-ids` 白名单放行） |
| 类型限制 | `Kind.TOOL` 不允许带出 |
| 风险限制 | 仅 `LOW` 风险可带出，`HIGH` 需在 `high-risk-capability-ids` |
| 去重与限量 | 按能力 ID 去重，`limit(2)`，最多 2 条 |
| 字段收敛 | `title` 用候选卡名称覆盖，`interaction` 只允许 TEXT/BUTTON，`risk` 用卡片值 |

因此「服务带出」不会把内部 adapter、脚本、Agent 标识泄漏给前端（`ServiceLeadOut.normalizeSource` 只保留 `SKILL/L2/BUSINESS`）。

## 6. present()：事件如何推给前端

只在 `Delivery.FRONTEND` 下执行，做四件事：

1. **文案定制**：`textProvider.hint()`（≤512 字符）与 `textProvider.content()`（≤2048 字符）；超限抛错后回退到原始 hint/title，保证主流程不受影响；
2. **字段裁剪**：item 只保留 `capabilityId/title/hint/interaction`；
3. **登记承接快照**：`followUp.register(session, taskId, display, content)` 生成一次性 token、`expiresAt = now + ttl`，并把 `data.serviceLeadOut = {token, expiresAt, sourceTask, displayedText, reply, offers}` 附在事件里；
4. **发出事件**：

```java
EventEmitters.emit(ctx, OutputEvent.of(FrontendEventType.SERVICE_LEAD_OUT,
        Map.of("content", content, "data", data)), "message");
```

`FrontendEventType.SERVICE_LEAD_OUT` 的 wireName 为 `service_lead_out`，`OutputEvent` 会把它写成 `edp.semanticType=service_lead_out`，事件通道名为 `message`。经 A2A Adapter 转成 `artifactUpdate.parts[].data.payload`，前端 `semantic()` 据此渲染「继续探索」气泡与按钮。

若 `content` 为空，则用各 item 的 `hint`（缺省用 `title`）按行拼接兜底。

`Delivery.RESPONSE_METADATA` 分支不推前端，而是把整个 `ServiceLeadOut` 写入 `ResponseMetadataAccessor` 的 `serviceLeadOut` 键，供上层（L1）在委派 L2 时读取，即「L2 业务元数据带出」模式。

### 6.1 实测报文样例

下面是 2026-12-03 本机实跑抓到的原始 SSE 帧（L1 `:18219`，会话 `leadout-sample-020`，任务 `cd62bbf1-…`），除换行缩进外未做改动：

```
event:jsonrpc
data:{"jsonrpc":"2.0","id":"lo2","result":{"artifactUpdate":{"taskId":"cd62bbf1-026d-4ac6-a68b-6de3659b1da7",
  "artifact":{"artifactId":"3cdf1896-2120-4…","parts":[{"data":{"type":"custom","index":0,"payload":{
    "event":"message",
    "content":"是否继续查询演示酒店？",
    "data":{
      "items":[{"interaction":"BUTTON","capabilityId":"cap.hotel",
                "hint":"是否继续查询演示酒店？","title":"酒店查询与模拟预订"}],
      "serviceLeadOut":{
        "token":"38ab2360-f8f0-4a9d-9aae-eb89f2b4d1cb",
        "displayedText":"是否继续查询演示酒店？",
        "sourceTask":"v1-todo-1",
        "reply":"",
        "expiresAt":1796265788766,
        "offers":[{"declineResponse":"","sourceTask":"v1-todo-1","hint":"是否继续查询演示酒店？",
                   "title":"酒店查询与模拟预订","capabilityId":"cap.hotel"}]}},
    "edp.semanticType":"service_lead_out"}}]},
  "contextId":"leadout-sample-020"}}}
```

#### 触发过程

| 请求 | 用户输入 | 结果 |
|---|---|---|
| 第 1 轮 | 帮我做一个杭州三日游行程 | `travel-skill` 追问出发日期与人数，状态 `SUBMITTED → WORKING → INPUT_REQUIRED` |
| 第 2 轮（带 `taskId`） | 出发日期：2026-12-10；出行人数：2 人 | 生成三日行程，`v1-todo-1` 绑定 `cap.trip` 并成功，状态 `WORKING → WORKING → COMPLETED`；计划进入 `COMPLETED` 时带出 `cap.hotel` |

对应的 L1 日志：

```
[EDP-LEAD-OUT] session=leadout-sample-020 action=filter delivery=FRONTEND resolvedItems=1 acceptedItems=1 resolved={…items=[{capabilityId=cap.hotel, declineChars=0}]} …
[EDP-LEAD-OUT] session=leadout-sample-020 action=frontend_published items=1 followUpPresent=true snapshot={…}
```

`action=route_context … items=[]` 那一行出现在本次请求开头，是新一轮请求开始时读取承接上下文的结果，此时还没有带出，所以为空。

#### 字段对照

| 字段 | 实测值 | 来源与说明 |
|---|---|---|
| `event` | `message` | 对外事件名，`present()` 第三个入参 |
| `edp.semanticType` | `service_lead_out` | 对外名与语义名不同，`OutputEvent.toOutputSchema` 自动补上 |
| `content` | 是否继续查询演示酒店？ | `textProvider.content()` 的结果；实测等于规则里的 `hint` |
| `items[].capabilityId` | `cap.hotel` | 规则里的 `capability-id` |
| `items[].title` | 酒店查询与模拟预订 | **不是规则里写的"查询演示酒店"**。`ServiceLeadOutPolicy` 用候选卡名称覆盖了 `title` |
| `items[].hint` | 是否继续查询演示酒店？ | 规则里的 `hint` |
| `items[].interaction` | `BUTTON` | 规则里的 `interaction` |
| `serviceLeadOut.token` | `38ab2360-…` | `followUp.register` 生成的一次性令牌 |
| `serviceLeadOut.expiresAt` | `1796265788766` | 登记时刻加 `ttl`（5 分钟）的毫秒时间戳 |
| `serviceLeadOut.sourceTask` | `v1-todo-1` | 触发带出的那个待办 |
| `serviceLeadOut.displayedText` | 是否继续查询演示酒店？ | 与 `content` 相同 |
| `serviceLeadOut.reply` | `""` | 用户还没有回应 |
| `serviceLeadOut.offers[]` | 1 项 | 每项比 `items[]` 多一个 `declineResponse`，实测为空串 |

#### 前端如何使用这些字段

对照 `frontend/index.html` 的 `semantic()`（L417-L436）：

| 前端行为 | 用到的字段 |
|---|---|
| 气泡文字 | `payload.content` |
| 接受按钮的文字 | `items[].title`，所以页面上显示的是"酒店查询与模拟预订" |
| 找到要展示的那一项 | `items[].capabilityId === 'cap.hotel'` |
| 到期自动关闭 | `serviceLeadOut.expiresAt`，缺失或已过期则不显示按钮 |
| "暂不查询"按钮 | 页面写死；因为 `declineResponse` 为空，前端没有可用的拒绝文案 |
| `token` | 页面不读取。令牌只用于后端的承接校验 |

#### 两点观察

- **同一份负载在响应里出现了 3 次**：第 1 次是上面的事件帧；后两次分别包在随后的一帧 `artifactUpdate` 和一帧 `TASK_STATE_WORKING` 的 `statusUpdate.message` 里。前端靠"已有卡片就先关闭再重建"（`closeOffer()`）避免重复显示。
- **事件比最终答案先到**。行程正文是在这之后才以 `tool_output` 和文本分片下发的，所以页面在 `COMPLETED` 时把卡片挪到消息末尾（`index.html` L501-L505）。

## 7. 生命周期与状态

| 状态键 | 持有者 | 内容 |
|---|---|---|
| `__edp_service_lead_out__` | Coordinator | 已发布的 `ServiceLeadOut` JSON；空时为 `{"items":[]}` |
| `__edp_service_lead_out_follow_up__` | FollowUpCoordinator | `{token, sourceTask, expiresAt, offers, displayedText}` |

- `save()` 在发布前落盘，便于同轮或后续请求读取；
- `clear()` 同时清 followUp、会话状态和 response metadata；
- `snapshot()` 读取时校验 64KB 上限与 `expiresAt`，过期即清；
- `consume()` 保证同一快照只能被承接一次（防重复点击）；
- 并发用 64 个分段锁按 `sessionId.hashCode()` 取模，避免会话内竞态。

## 8. 配置项

| 配置 | 默认 | 说明 |
|---|---|---|
| `edp.service-lead-out.delivery` | `FRONTEND` | `FRONTEND` 推事件；`RESPONSE_METADATA` 写元数据（需开启 runtime response-metadata） |
| `edp.service-lead-out.skill-enabled` | `false` | 启用 Skill 型 Resolver |
| `edp.service-lead-out.rules` / `rules-resource` | 空 | 规则来源，两者合并 |
| `edp.service-lead-out.high-risk-capability-ids` | 空 | 允许带出的高风险能力白名单 |
| `edp.service-lead-out.repeatable-capability-ids` | 空 | 允许重复推荐的能力 |
| `edp.service-lead-out.external-capability-ids` | 空 | L2 元数据模式下允许的外部能力 |
| `edp.service-lead-out.follow-up.enabled` | `true` | 是否登记承接快照 |
| `edp.service-lead-out.follow-up.ttl` | `5m` | 快照有效期（1s~1d） |
| `edp.service-lead-out.max-input-characters` | `64000` | Skill 模式上下文预算（1024~256000） |

Demo L1 配置：

```yaml
edp:
  service-lead-out:
    follow-up:
      enabled: true
      ttl: 5m
    rules:
      - completed-capability-id: cap.trip
        items:
          - capability-id: cap.hotel
            title: 查询演示酒店
            hint: 是否继续查询演示酒店？
            interaction: BUTTON
            risk: LOW
```

## 9. 实测报文与日志

`present()` 产出的 payload 完整实测样例见 6.1 节。要点：`event` 为 `message`，`edp.semanticType` 为 `service_lead_out`，`items[].title` 是候选卡名称"酒店查询与模拟预订"（规则里写的"查询演示酒店"会被覆盖）。

日志标记：

- `[EDP-LEAD-OUT] action=filter delivery=... resolvedItems=... acceptedItems=...`：Resolved 与过滤后数量；
- `[EDP-LEAD-OUT] action=metadata_published`：元数据模式；
- `[EDP-LEAD-OUT] action=frontend_published items=... followUpPresent=...`：前端模式；
- `[EDP-LEAD-OUT] action=reject kind=invalid_result|unexpected`：异常隔离。

## 10. 设计要点

1. **失败隔离**：带出是「附加值」，任何异常都不得影响主任务完成态；
2. **只读上下文**：`ServiceLeadOutContext` 在调用 Resolver 前一次性快照，避免异步期间读到变化的会话；
3. **不确定性收敛**：规则优先、模型可选、元数据兜底，三条来源统一走同一过滤策略；
4. **可承接**：token + TTL + 一次性消费，使前端按钮点击具备可校验的上下文，而不是靠自然语言猜测；
5. **最小暴露**：对外只保留展示字段与三个公开来源值，内部执行细节不外泄。

## 11. 扩展点

- **新增建议来源**：实现 `ServiceLeadOutResolver` 并注册进 `CompositeServiceLeadOutResolver`；
- **新增规则**：优先改配置 `edp.service-lead-out.rules`，无需改码；
- **定制文案**：提供 `ServiceLeadOutTextProvider` Bean，覆盖 `hint/content`（注意长度上限）；
- **改造承接方式**：替换 `ServiceLeadOutFollowUpCoordinator.Settings`（TTL）或在路由侧读取 `serviceLeadOut` 上下文（`LeadOutModelProjection` / `IntentHandoff`）。



## 12. 服务带出样例

```mermaid
sequenceDiagram
    participant P as StagePlanningRail
    participant C as ServiceLeadOutCoordinator
    participant R as RuleServiceLeadOutResolver
    participant A as A2A Adapter
    participant F as demo-ui

    P->>P: plan 进入 COMPLETED
    P->>C: publish(session, plan)
    C->>C: 汇总 SUCCEEDED todo → completedCapabilityIds=[cap.trip]
    C->>R: resolve(completed, candidates)
    R-->>C: items=[{cap.hotel, 查询演示酒店, hint=是否继续查询演示酒店？}]
    C->>C: followUp.register(token, ttl=5m) / 过滤策略
    C->>A: OutputEvent(SERVICE_LEAD_OUT, {content, data})
    A-->>F: artifactUpdate.parts[].data.payload（edp.semanticType=service_lead_out）
    F->>F: 渲染「继续探索」气泡 + 两个按钮
```

关键点：

- **触发条件**：`StagePlanningRail` 在整轮 plan 成功结束处调用 `leadOut.publish`（`StagePlanningRail.java` L1220）；未完成的 plan 不会触发。
- **规则来源**：`application-l1.yml` 的 `edp.service-lead-out.rules`：

  ```yaml
  rules:
    - completed-capability-id: cap.trip
      items:
        - capability-id: cap.hotel
          title: 查询演示酒店
          hint: 是否继续查询演示酒店？
          interaction: BUTTON
          risk: LOW
  ```

  `RuleServiceLeadOutResolver` 负责「已完成能力 → 建议项」的映射；另有 `DefaultServiceLeadOutResolver`（下游 L2 元数据）与 `SkillServiceLeadOutResolver`（只读 Skill）两条来源。
- **事件内容**：`ServiceLeadOutCoordinator.present()` 组装 `items` 与 `data.serviceLeadOut{token, expiresAt, sourceTask, offers}`，并以 `OutputEvent(SERVICE_LEAD_OUT, ...)` 发出，语义键为 `edp.semanticType=service_lead_out`。
- **过期语义**：`ttl: 5m`，前端按 `expiresAt` 定时关闭按钮，避免过期建议被误点。
- **前端渲染**（`frontend/index.html` L417-L435）：取 `items` 中 `cap.hotel` 的 `title` 作为「酒店查询与模拟预订」按钮，`payload.content` 作为气泡文案「是否继续查询演示酒店？」，「暂不查询」为前端固定按钮。
- **点击行为**：接受按钮发送「查询演示酒店，只查询，不报价，不预订。」，并把 `serviceLeadOut` 上下文（token/来源能力）带入会话；它只影响路由上下文，不构成业务授权，报价与下单仍需重新走 L2。
- **本次修复**：带出事件到达时间早于最终答案，前端原先按到达顺序插入，导致气泡被顶到行程上方、随自动滚动不可见。现改为在 `COMPLETED` 时把气泡移到消息末尾并对齐到对话区底部（`index.html` L495-L505 与 `revealOffer()`）。

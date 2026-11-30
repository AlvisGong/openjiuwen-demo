# MOA 整体流程架构

> 基座：`com.openjiuwen:moa-agent:0.1.3`（+ `agent-service-app:0.1.4`）
> 工程：`community/finance/scenario/customer-facing/agent`
> 覆盖：**快路径（FAST/AGENT）· 慢路径（SLOW）· 本地 Skill 执行（SKILL）**
> 配套：[快路径框架实现架构](./快路径框架实现架构.md)、[慢意图框架实现架构](./慢意图框架实现架构.md)、[Skill 执行场景实现架构](./Skill执行场景实现架构.md)

---

## 1. 一句话总览

三种路径共用同一条骨架——**候选匹配 → 基数判定 → 路由策略 → 计划物化 → 执行 → 结果回填**；
差异只有两处：路由阶段要不要额外 LLM（仲裁/规划），以及执行阶段把 todo 交给**远端 A2A** 还是**本地 Skill**。

```
用户请求
   │
   ▼
┌──────────── L1 / L2 MOA Agent（同一套编排内核） ─────────────┐
│ 候选匹配 ──► 基数判定 ──► 路由策略 ──► 计划物化 ──► 执行     │
│  Pack       MODEL       Policy       Todo      Engine       │
└───────────────┬──────────────────┬──────────────────┬───────┘
                │ FAST             │ SLOW             │ SKILL
                ▼                  ▼                  ▼
        1 候选 / 1 todo      多候选仲裁 + 多 todo   本地 NativeSkillAgent
        moa_fast_delegate    串行委派 + 中断恢复     operation 编排 + 沙箱
                │                  │                  │
                └──────────────► 结果回填 ◄───────────┘
                                     │
                                     ▼
                        todo_end / task_completed / SSE
```

---

## 2. 部署拓扑

| 端口 | 进程 | 职责 |
| --- | --- | --- |
| 18092 | L1 MOA Agent | 意图识别、路由、分发；`moa.skill-agent.enabled: false` |
| 18090 / 18091 / 18099 | L2 MOA Agent（理财购买） | 本地 Skill 引擎 + A2A 下游；本工程默认 18090 |
| 18205 | workflow-agent-finance-v1 | 快路径业务子智能体（余额查询等） |
| 18093–18097 | versatile-general/account/transfer/wealth/creditcard | 领域 Mock / 业务服务 |
| 8321 / 8322 | jiuwenbox 沙箱网关 / 容器内 MCP Mock | Skill 脚本执行环境 |

```
client ──► L1(18092) ──► L2(18090) ──► versatile-* (18093~18097)
              │                └────► workflow-agent (18205)
              └──► workflow-agent (18205，快路径可直连)
L2 ──► 沙箱(8321) ──► 容器内 MCP(8322)
```

启动顺序：**Mock / 沙箱 → L2 → L1**；模型密钥只走环境变量（`LLM_API_KEY/LLM_API_BASE/LLM_MODEL`）。

---

## 3. 统一主流程（7 个阶段）

| # | 阶段 | 关键组件 | 产物 | 日志锚点 |
| --- | --- | --- | --- | --- |
| 1 | 接入 | `A2AAgentExecutor` / custom-rest | task（新建或恢复） | `task_submitted` |
| 2 | 候选匹配 | `PackIntentRecognition` | `rawCount`、`candidateCount`、`matches[]` | `[MOA-MATCH]` |
| 3 | 基数判定 | `ModelTaskCardinalityAnalysis` | `SINGLE` / `MULTIPLE` | `[MOA-CARDINALITY]` |
| 4 | 路由策略 | `DefaultRequestRoutingPolicy` | `FAST/SLOW` + `reason` | `[MOA-ROUTE]` |
| 5 | 计划物化 | `StagePlanningRail` | `todolist`（`v1-todo-1...`） | `[MOA-EXEC] action=prepare` |
| 6 | 执行 | `ExecutionEngine` | A2A 中断 或 本地 Skill 运行 | `[MOA-EXEC]` / `[MOA-LOCAL-DELEGATE]` |
| 7 | 回填 | 结果处理器 + 事件 | `todo_end`、`task_completed` | `[MOA-EXEC] action=result` |

判定规则（伪代码）：

```text
if candidateCount == 1 and cardinality == SINGLE:
    decision = FAST, reason = SINGLE     # 不仲裁、不自由规划
else:
    decision = SLOW, reason = MULTIPLE   # 仲裁 → 必要时自由规划
```

候选的 `kind` **不参与**上述判定，只决定 FAST 内部的执行方式：

| `kind` | 执行方式 |
| --- | --- |
| `AGENT` / `WORKFLOW` | `moa_fast_delegate` → `_interrupt_kind=a2a_delegate` → 远端 A2A |
| `SKILL` | `ExecutionEngine.prepareLocal/startLocal` → `LocalSkillDelegate` → 本地 `NativeSkillAgent` |

---

## 4. 三条路径

### 4.1 快路径 FAST（AGENT）

单候选命中 → 一次基数判定 → 直接委派，**跳过仲裁与自由规划两次 LLM**。

```
[MOA-MATCH]       rawCount=2 candidateCount=1 matches=[{id=cap.agent.balance.query, kind=AGENT}] elapsedMs=8
[MOA-CARDINALITY] source=MODEL outcome=SINGLE elapsedMs=1267
[MOA-INTENT]      cardinality=SINGLE candidateCount=1 directFastEligible=true arbitrationRequired=false
[MOA-ROUTE]       decision=FAST reason=SINGLE
[MOA-EXEC]        revision=1 todoId=v1-todo-1 action=prepare
```

- 计划固定 1 条 todo，候选即 `execution_strategy`；
- 委派参数：`agentName` + `intent` + `query` + `todoId`，幂等键 `<conv>:v1-todo-1`；
- 远端 `INPUT_REQUIRED` 时 L1 只保存"远端任务指针"，用户补充信息后**零重路由**续传。

### 4.2 慢路径 SLOW

多候选或多意图时，先仲裁再规划：

```
候选匹配（candidateCount>1 或 cardinality=MULTIPLE）
  └─ 仲裁（LLM 裁判，选候选/组合）
       └─ 自由规划（生成多 todo、依赖与条件）
            └─ 串行执行：todo-1 → todo-2 → ...
                 └─ 任一 todo 失败按策略短路或继续
```

特征：

- 每个 todo 独立绑定候选与执行策略，可分别走 A2A 或本地 Skill；
- 中途可挂起（用户补充/交易确认），恢复时从断点 todo 继续，不重跑已完成步骤；
- 失败短路：不可恢复错误直接终止后续 todo，终态写回 `todo_end` 与 `task_completed`。

### 4.3 Skill 执行（SKILL）

路由仍是 FAST（单候选），但执行改为**进程内函数调用**：

```
StagePlanningRail → ExecutionEngine.prepareLocal/startLocal
  → LocalSkillDelegate → NativeSkillAgent（受限 ReAct，独立 task）
      ├─ read_file：只允许读授权目录下的 SKILL.md
      ├─ call_versatile / call_mcp：operation 作为参数枚举
      ├─ confirm_action / ask_user / cancel_skill / switch_intent
      └─ SkillActionRail
           ├─ SCRIPT：SandboxScriptRunner（8321 沙箱，python）
           └─ A2A：forward_interrupt（_interrupt_kind=a2a_delegate）→ 外层等待 → resume
```

实测锚点（`conv-skill-001`）：

```
[MOA-MATCH] candidateCount=1 kind=SKILL
[MOA-ROUTE] decision=FAST reason=SINGLE
[MOA-EXEC]  action=prepare candidate={...kind=SKILL...}
[MOA-LOCAL-DELEGATE] action=start agent=finance-moa-agent:skill-agent-...
react_model_call_started tool_count=8
tool_name=read_file outcome=success duration_ms=63.12
[SKILL-ACTION] operation=recommend stage=before_script action=begin
[SKILL-SANDBOX] stage=execute exitCode=0 stdoutLength=16
[SKILL-ACTION] operation=recommend stage=delegate_requested adapter=versatile-wealth
[MOA-LOCAL-DELEGATE] action=forward_interrupt kind=a2a_delegate
[MOA-LOCAL-DELEGATE] action=resume → stage=result_processor action=reject processorCode=REMOTE_FAILED
```

结果契约 `native_skill_v1`：`{ success, status, protocol, data:{ stage, reason, operation } }`。
技能失败会把 todo 标记 `FAILED`，但外层 `task_completed` 仍可能是 `COMPLETED`，业务侧需按 todo 结果判定。

---

## 5. 三条路径对比

| 维度 | FAST（AGENT） | SLOW | FAST（SKILL） |
| --- | --- | --- | --- |
| 触发 | 单候选 + `SINGLE` | 多候选 / 多意图 | 单候选 + `kind=SKILL` |
| 路由 LLM | 1 次（基数判定） | 仲裁 + 规划（≥2 次） | 1 次（基数判定） |
| 计划 | 1 条 todo | 多条 todo / 条件编排 | 1 条 todo，内部 operation 组合 |
| 执行位置 | 远端 A2A | 远端 A2A（可混合） | L2 进程内 + 沙箱 + 嵌套 A2A |
| 中断形态 | `a2a_delegate` 中断 | 逐 todo 中断 | `forward_interrupt(a2a_delegate)`、`ask_user`、`confirm_action` |
| 结果协议 | 远端任务结果 | 各 todo 结果汇总 | `native_skill_v1` |
| 路由耗时 | ~1.3s | 随仲裁/规划增长 | ~1.5s |

---

## 6. 分层组件地图

| 层 | 组件 | 说明 |
| --- | --- | --- |
| 接入层 | `A2AAgentExecutor`、custom-rest、A2A Gateway | 统一 task 生命周期与 SSE |
| 路由层 | `IntentRoutingRail`、`PackIntentRecognition`、`ModelTaskCardinalityAnalysis`、`DefaultRequestRoutingPolicy` | 匹配 → 判基数 → 决策 |
| 规划层 | `StagePlanningRail`、仲裁/规划器 | todo 物化、候选绑定、修订号 |
| 执行层 | `ExecutionEngine`、`LocalSkillDelegate`、`NativeSkillAgent`、`SkillActionRail`、`SkillBoundaryRail` | 远端委派或本地技能 |
| 传输层 | `A2ARemoteAgentClient`、`RemoteInvocationBatchCoordinator` | JSON-RPC / SSE，中断与恢复 |
| 资产层 | 候选包 `pack.yaml`、`remote-agents`、`assets/skills`、`contracts` | 全部配置化，改场景不改代码 |
| 观测层 | `[MOA-*]`、`[SKILL-*]` 日志 + `todolist_*` 事件 | 路由、执行、失败原因可逐层下钻 |

---

## 7. 中断与恢复（统一模型）

```text
外部中断（用户输入/交易确认）
  L1 task ──► 远端返回 INPUT_REQUIRED 或 UI 触发
    ├─ 记录 remoteAgentId / remoteTaskId / toolCallId
    ├─ task → INPUT_REQUIRED，SSE 发 interrupt / task_input_required
    └─ 用户答复 → 命中挂起调用（不再 MOA-MATCH/MOA-ROUTE）→ 续传 → COMPLETED

内部中断（Skill 的 A2A operation）
  技能 task ──► call_versatile 挂起
    ├─ LocalSkillDelegate forward_interrupt(kind=a2a_delegate)
    ├─ 外层 MOA await_result(interrupted=true)
    └─ 远端返回/失败 → resume 技能 → result-script → result_processor
```

两条铁律：**路由结论在挂起时固化**；**恢复只续跑原调用，不重新选候选**。

---

## 8. 配置骨架

```text
基座 application.yml（classpath 默认值）
  └─ 本工程 src/main/resources/application.yml（端口、模型、沙箱、预算）
       └─ spring.config.import 外部文件（候选包、remote-agents、Skill operations）
```

| 配置 | L1 | L2 |
| --- | --- | --- |
| `spring.config.import` | `remote-agents.yml` | `skill-local.yml` |
| `moa.orchestration.candidate-pack` | `pack.yaml`（意图→子智能体） | `candidate-pack-skill.yaml` |
| `moa.skill-agent.enabled` | `false` | `true` |
| `openjiuwen.service.external.sandbox` | 不配置 | `8321` / `jiuwenbox` / `SESSION` |

相对路径以进程工作目录为基准，必须从工程根目录启动；配置缺失时**启动失败**（避免静默跑空）。

---

## 9. 事件与结果

| 事件 | 含义 |
| --- | --- |
| `todolist_start` / `todolist_item` / `todolist_end` | 列表快照与增量（含候选、执行策略、状态） |
| `todo_start` / `todo_end` | 单 todo 生命周期；`todo_end` 携带结果体 |
| `controller_output` | 内层事件再包一层（客户端可能看到重复） |
| `tool_output` / `task_output` | 工具与任务输出占位 |
| `task_input_required` / `interrupt_start` | 需要用户输入 |
| `task_completed` | 外层任务终态 |

结果统一形态：`{ success, status, protocol?, data:{ stage, reason, ... } }`；Skill 路径固定 `protocol=native_skill_v1`。

---

## 10. 排障速查

| 现象 | 先看 | 方向 |
| --- | --- | --- |
| 没进预期路径 | `[MOA-MATCH]` / `[MOA-CARDINALITY]` / `[MOA-ROUTE]` | 候选未命中、基数不是 SINGLE、被其它候选抢占 |
| 快路径变慢 | `elapsedMs` | 基数判定模型超时或候选数变多 |
| SLOW 卡住 | 仲裁/规划日志 + todo 状态 | 仲裁超时、todo 依赖未满足 |
| SKILL 未执行 | `moa.skill-agent.enabled`、`[MOA-EXEC] candidate.kind` | 引擎未装配、agent-id 不匹配 |
| 脚本失败 | `[SKILL-SANDBOX]` 的 `gatewayCode/exitCode/stderrLength` | 沙箱不可达或脚本异常 |
| 远端失败 | `state=FAILED`、`Unknown remote agent`、`processorCode` | 注册源/地址/业务回执 |
| 技能失败但任务成功 | `todo_end.status` vs `task_completed.state` | 外层未升级为任务失败，需业务侧判定 |

日志 tag：`[MOA-MATCH]`、`[MOA-CARDINALITY]`、`[MOA-INTENT]`、`[MOA-ROUTE]`、`[MOA-EXEC]`、
`[MOA-LOCAL-DELEGATE]`、`[SKILL-ACTION]`、`[SKILL-SANDBOX]`。

---

## 11. 文档索引

| 文档 | 内容 |
| --- | --- |
| [快路径框架实现架构](./快路径框架实现架构.md) | FAST 判定、委派参数、中断续传 |
| [查余额快路径场景实现说明](./查余额快路径场景实现说明.md) | 端到端跑通过程与调用栈 |
| [慢意图框架实现架构](./慢意图框架实现架构.md) | 仲裁、多 todo、失败短路、RESUME 续跑 |
| [Skill 执行场景实现架构](./Skill执行场景实现架构.md) | 本地 Skill 组件、operation 模型、事件协议 |
| [MOA-Agent构建指南](./MOA-Agent构建指南.md) | 工程骨架、配置契约、构建启动 |

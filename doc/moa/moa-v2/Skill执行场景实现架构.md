# Skill 执行场景实现架构

> 工程：`community/finance/scenario/customer-facing/agent/l2-moa-agent-wealth-purchase`
> 基座：`com.openjiuwen:moa-agent:0.1.3` + `agent-service-app:0.1.4`
> 取证实例：L2 独立启动于 `18099`（配置默认 `18090`），模型 `deepseek-v4.1-flash`
> 取证请求：`conversation_id=conv-skill-001`，query=`我要买理财`，2026-11-30 14:23:42 ~ 14:23:50
> 结论：**Skill 场景不是"子智能体委派"，而是 L2 进程内的函数调用式执行**；路由阶段与快路径完全一致，差异只发生在执行阶段。

---

## 1. 一句话架构

`kind=SKILL` 的候选在意图阶段照常按**单候选**走 FAST 路由，但执行阶段不生成 A2A 委派中断，而是交给
`ExecutionEngine.prepareLocal/startLocal` → `LocalSkillDelegate`，在 L2 进程内启动一个受限的 `NativeSkillAgent`
ReAct 循环：模型只能读 `SKILL.md`（`read_file`），只能通过 6 个通用工具驱动 deployment 授权的 operation；
`SCRIPT` 类 operation 下沙箱执行 Python，`A2A` 类 operation 由 `SkillActionRail` 生成 `a2a_delegate` 中断
转发给外层编排，远端回执回来后经 result-script 归一化，再由 result-processor 判定成败。

```
                    ┌──────────────────────────── L2 进程（单 JVM）────────────────────────────┐
 用户 query ──► 意图匹配 ──► 路由(FAST) ──► StagePlanningRail ──► ExecutionEngine.prepareLocal
                    │                                                    │
                    │（kind=SKILL 不生成 moa_fast_delegate 委派中断）        ▼
                    │                                            LocalSkillDelegate.start
                    │                                                    │
                    │                                                    ▼
                    │                                    NativeSkillAgent（ReAct，独立 task/session）
                    │                                       │  read_file(SKILL.md)
                    │                                       │  call_versatile / call_mcp
                    │                                       ▼
                    │                                    SkillActionRail
                    │                              ┌─────────────┴─────────────┐
                    │                        SCRIPT 类                      A2A 类
                    │                              │                           │
                    │                     SandboxScriptRunner           _interrupt_kind=a2a_delegate
                    │                     （外部沙箱 8321）                      │
                    │                              │                    forward_interrupt → 外层编排
                    │                              └─────────────┬─────────────┘
                    │                                            ▼
                    │                                 result-script（沙箱）→ result_processor
                    │                                            │
                    └────────────────────────────────────────────┴──► todo/result 回填 → 外层 task
```

---

## 2. 判定条件：为什么走 Skill 而不是子智能体

### 2.1 候选声明

`assets/config/candidate-pack-skill.yaml` 中理财诉求只保留一个 SKILL 候选，adapter 必须等于
`moa.skill-agent.agent-id`（默认 `skill-agent`）：

```yaml
  - id: cap.skill.finance.purchase
    kind: SKILL
    utterances: [买理财, 我要买理财, 购买理财]
    risk: LOW
    versatile: { adapter: skill-agent, intent: 理财组合办理 }
```

### 2.2 实测判定链

```
[MOA-MATCH] rawCount=9 candidateCount=1
  matches=[{id=cap.skill.finance.purchase,adapter=skill-agent,intent=理财组合办理,kind=SKILL,risk=LOW}] elapsedMs=12
[MOA-CARDINALITY] source=MODEL outcome=SINGLE elapsedMs=1509
[MOA-ROUTE] policy=DefaultRequestRoutingPolicy decision=FAST reason=SINGLE candidateCount=1
[MOA-ROUTE] path=FAST reason=SINGLE intentCandidateCount=1 catalogRecallCount=0 planningCandidateCount=1
```

关键点：**`kind` 不参与快慢路径判定**。判定只看候选个数与请求复杂度；`kind` 决定的是"绑定之后怎么执行"。

### 2.3 执行阶段的硬约束

| 约束 | 代码中的表现 |
| --- | --- |
| SKILL 不能走委派中断 | `ExecutionEngine` 抛 `SKILL 必须使用本地函数调用，不能生成委派中断` |
| 未部署/未安装执行器 | `Skill Agent 未获部署授权或未安装本地执行器` / `未安装本地 Skill 执行器` |
| 本地 Agent ID 必填 | `本地 Skill Agent ID 不能为空` |
| 同时只允许一个 Skill 执行 | `SkillBoundaryRail`：`已有 Skill 执行未结束` |
| 执行标识不可复用 | `SkillBoundaryRail`：`执行标识不可重用`、`历史执行标识不能重用` |
| 交互回复不能当启动报文 | `SkillBoundaryRail`：`等待交互回复，不能用启动报文恢复` |

### 2.4 与 AGENT（A2A 委派）的差异

| 维度 | AGENT 候选 | SKILL 候选 |
| --- | --- | --- |
| 执行位置 | 远端 A2A 服务（示例：workflow-agent 18205） | L2 进程内本地函数调用 |
| 外层工具 | `moa_fast_delegate` / `moa_slow_delegate` | 无委派工具，直接 `prepareLocal` |
| 中断形态 | `_interrupt_kind=a2a_delegate`（编排层直发） | `forward_interrupt kind=a2a_delegate`（由 Skill 子调用上抛） |
| 多步编排 | 由 MOA 规划器拆 todo | 由 `NativeSkillAgent` ReAct + operation 组合完成 |
| 结果来源 | 远端 task 结果 | `native_skill_v1` 结果对象（含 `success/status/protocol`） |

---

## 3. 组件分层

| 层 | 关键类 | 职责 |
| --- | --- | --- |
| 编排入口 | `StagePlanningRail` | 计划冻结后按 candidate 的 `kind` 选择执行方式，记录 `[MOA-EXEC]` |
| 执行引擎 | `ExecutionEngine` | `prepareLocal` / `startLocal` / `resumeLocal`，拒绝为 SKILL 生成委派中断 |
| 本地委派 | `LocalSkillDelegate`（实现 `LocalAgentDelegate`） | `start/resume/complete`，负责父子调用关联与 `forward_interrupt` |
| 技能运行时 | `NativeSkillAgent` + `NativeSkillConfiguration` / `NativeSkillProperties` | 加载 `prompts/native-skill.md`，构建受限 ReAct、独立 session/task |
| 工具面 | `SkillTools` | 生成 6 个通用工具，operation 作为参数枚举暴露 |
| 边界策略 | `SkillBoundaryRail` | 单执行、执行标识、交互恢复、参数与工具类型匹配等校验 |
| 动作执行 | `SkillActionRail` | operation 解析、调用计数、before/result script、A2A 中断、确认与会话恢复 |
| 意图切换 | `SkillIntentSwitchRail` | `switch_intent` 回填与父 MOA 重新识别 |
| 沙箱脚本 | `SandboxScriptRunner` | `BaseCodeOperation.executeCode("python", ...)`，`SysOperationCard.mode(SANDBOX)` |
| 资产 | `SkillAssets` | `root` + `entry` 目录定位、`SKILL.md` 读取、contract 解析 |
| 事件 | `SkillEvents` → `FrontendEventType` | `TODOLIST_START/ITEM/END`、`TODO_START/END` 等前端事件 |
| 话术 | `SkillNarrationRail` / `SkillCompletion` | 过程话术与终态话术 |

---

## 4. Skill 资产结构

```text
assets/skills/
├── entry/                    # 入口技能（SKILL_ENTRY 指向）
│   └── SKILL.md
├── product_recommend_skill/  # 推荐
│   ├── SKILL.md
│   └── scripts/normalize_recommend.py
├── interact_finance_rec_skill/   # 交互筛选 / 重推荐
│   ├── SKILL.md
│   └── scripts/{call_mcp.py, normalize_binding.py}
├── product_select_skill/     # 选品校验
│   ├── SKILL.md
│   └── scripts/validate_selection.py
├── fund_planning_skill/      # 资金筹划（余额/转账/购买）
│   ├── SKILL.md
│   └── scripts/fund_planning.py
└── contracts/                # operation 输入/输出/摘要契约
```

`entry/SKILL.md` 只做**流程约定**，不承载报文：

- 先读 `product_recommend_skill/SKILL.md` 再发起首次推荐；
- 选品、余额、转账、购买分别读取对应子技能；
- 普通补充输入用 `ask_user(questions=[...])`，交易授权只能用 `confirm_action(operation, arguments)`；
- "购买成功"以真实业务回执为准，模型不得自行声称成功；
- 不输出思考、原始报文、鉴权信息与完整卡号。

系统提示（`prompts/native-skill.md`）进一步限定：

- 只能通过 `read_file` 读取**授权根目录下的 Markdown**（`模型仅可读取 Skill Markdown 资料`）；
- 业务调用只允许 `call_versatile(operation, arguments)` 或 `call_mcp(operation, arguments)`；
- 不接受模型提供的脚本、metadata、adapter、intent；
- 工具结果只回 `operation / version / result_ref / summary`，完整结果留在后台运行时。

---

## 5. 工具面（实测 `tool_count=8`）

`SkillTools.create` 不是"每个 operation 生成一个工具"，而是生成固定通用工具，operation 作为参数枚举：

| 工具 | 出现条件 | 说明（jar 内描述原文） |
| --- | --- | --- |
| `read_file` | 恒有 | 读取授权 Skill 目录中的说明文件，执行相关业务前先读取 SKILL.md |
| `call_versatile` | 存在非 internal 的 A2A operation | 执行部署授权的业务操作；arguments 必须符合系统提示中的对应输入契约 |
| `call_mcp` | 存在非 internal 的 SCRIPT operation | 同上（MCP/脚本通道） |
| `confirm_action` | 存在 `confirmation-required: true` 的 operation | 对指定操作和精确参数发起用户确认；用户回答由运行时恢复，不得自行声称已确认 |
| `skill_results` | 存在非 internal operation | 查询当前会话已保存的公开 operation 摘要或索引，不会触发新的业务调用 |
| `cancel_skill` | 恒有 | 请求取消当前组合任务，运行时会二次确认；不回滚已完成的业务 |

另有两个不在 `SkillTools` 内的工具，合计实测 8 个：

- `switch_intent`：由 `SkillIntentSwitchRail` 注册，意图切换（回填键 `__moa_skill_switch_answer__`，
  由父 MOA 重新识别）；描述限定"仅支持在 ask_user 应答中提出意图切换"；
- `ask_user`：core harness 提供的结构化提问（启动日志 `resource_id=ask_user, added_tags=[harness]`）。

`internal: true` 的 operation（如 `refine_bind`）**不会**出现在工具参数枚举里，只能由 `next-operation` 自动衔接，
运行时校验：`自动衔接只能执行内部操作`。

---

## 6. operation 模型

`SkillOperation` 是 19 个字段的 record，配置语义如下：

| 字段 | 作用 |
| --- | --- |
| `type` | `SCRIPT` / `A2A`，决定主执行通道 |
| `title` / `intent` | 展示名、下游意图 |
| `adapter` | A2A 目标（`versatile-wealth` 等） |
| `query-template` | A2A 查询模板，支持 `{var}` 占位 |
| `before-script` / `result-script` | 主调用前后的 Python 钩子（沙箱） |
| `input-schema` / `output-schema` / `summary-schema` | 由 `contract-file` 解析得到 |
| `metadata-bindings` | 从父请求 `custom_data/inputs` 提取元数据（clientIP、userAgent、会话 ID 等） |
| `confirmation-required` | 是否必须先 `confirm_action` |
| `terminal` | 是否终结步骤（如 `purchase`） |
| `max-calls` | 单次执行内最大调用次数（超限报 `操作调用次数超限`） |
| `script-environment` | 注入脚本环境变量（`{ref: MCP_MASTER_URL}` 等） |
| `input-bindings` | 从上一步结果取字段（`{operation: refine, path: /query_payload}`） |
| `fixed-arguments` | 固定业务参数（`action: purchase`） |
| `internal` | 仅内部衔接，不暴露给模型 |
| `next-operation` | 成功后自动衔接的内部 operation |
| `contract-file` | 参数/结果契约文件 |

### 6.1 执行阶段链（实测日志）

```
[SKILL-ACTION] operation=recommend stage=before_script action=begin
[SKILL-SANDBOX] stage=execute gatewayCode=0 exitCode=0 stdoutLength=16 stderrLength=0
[SKILL-ACTION] operation=recommend action=start type=A2A
[SKILL-ACTION] operation=recommend stage=delegate_requested adapter=versatile-wealth intent=理财选品购买
[SKILL-ACTION] operation=recommend stage=delegate_returned responseType=LinkedHashMap responseLength=-1
[SKILL-ACTION] operation=recommend stage=result_script action=begin
[SKILL-SANDBOX] stage=execute gatewayCode=0 exitCode=0 stdoutLength=61 stderrLength=0
[SKILL-ACTION] operation=recommend stage=result_processor action=reject errorType=IllegalArgumentException processorCode=REMOTE_FAILED elapsedMs=153
[SKILL-ACTION] action=finish status=failed success=false
```

`SCRIPT` 类 operation 没有 delegate 阶段，走 `before-script → 沙箱执行 → result-script → result_processor`。
沙箱执行固定注入 `PYTHONIOENCODING=utf-8` 与 `SKILL_INPUT`，阶段名为
`prepare_environment / execute / validate_output / parse_output`。

### 6.2 组合限制

- 一个组合最多包含**一个远端等待步骤**：`组合操作最多包含一个远端等待步骤`；
- 组合不得循环或过长：`组合操作存在循环或步骤过多`；
- 只能引用授权 operation：`组合操作引用未授权操作`。

---

## 7. 实测时间线（conv-skill-001）

| 时间 | 事件 | 关键日志（节选） |
| --- | --- | --- |
| 14:23:42.988 | 意图匹配命中 SKILL | `[MOA-MATCH] candidateCount=1 ... kind=SKILL elapsedMs=12` |
| 14:23:44.488 | 基数判定 | `[MOA-CARDINALITY] outcome=SINGLE elapsedMs=1509` |
| 14:23:44.495 | 路由决策 | `decision=FAST reason=SINGLE` |
| 14:23:44.669 | 计划冻结 + 本地执行 | `[MOA-EXEC] action=prepare candidate={...kind=SKILL...}` |
| 14:23:45.104 | 启动本地委派 | `[MOA-LOCAL-DELEGATE] agent=finance-moa-agent:skill-agent-e481de60... action=start` |
| 14:23:45.403 | 技能 ReAct 第 1 轮 | `react_model_call_started tool_count=8 message_count=2` |
| 14:23:46.572 | 读技能说明 | `tool_name=read_file outcome=success duration_ms=63.12` |
| 14:23:46.620 | 技能 ReAct 第 2 轮 | `message_count=4 tool_count=8` |
| 14:23:47.510 | 模型选择业务工具 | `[LLM] tool_call: call_versatile` |
| 14:23:47.517 | before-script 开始 | `stage=before_script action=begin` |
| 14:23:49.926 | 沙箱执行完成 | `exitCode=0 stdoutLength=16 stderrLength=0` |
| 14:23:49.950 | 发起 A2A 委派 | `action=start type=A2A` / `stage=delegate_requested adapter=versatile-wealth` |
| 14:23:49.952 | 工具挂起 | `tool_name=call_versatile outcome=interrupted duration_ms=2442.21` |
| 14:23:49.971 | 技能子任务转交互 | `Task ... requires interaction` / `Published task_interaction` |
| 14:23:49.973 | 中断上抛外层 | `[MOA-LOCAL-DELEGATE] action=forward_interrupt kind=a2a_delegate adapter=versatile-wealth` |
| 14:23:50.008 | 外层等待结果 | `[MOA-EXEC] action=await_result interrupted=true` |
| 14:23:50.126 | 远端调用准备失败 | `ERROR A2A remote call preparation failed agent=versatile-wealth` |
| 14:23:50.142 | 批次失败 | `Remote invocation ... state=FAILED latencyMs=23` |
| 14:23:50.334 | 恢复技能执行 | `[MOA-LOCAL-DELEGATE] action=resume` |
| 14:23:50.365 | 回执交给脚本 | `stage=delegate_returned responseType=LinkedHashMap` |
| 14:23:50.516 | result-script 完成 | `exitCode=0 stdoutLength=61 stderrLength=0` |
| 14:23:50.518 | 结果判定拒绝 | `stage=result_processor action=reject processorCode=REMOTE_FAILED` |
| 14:23:50.522 | 技能终结 | `action=finish status=failed success=false` |
| 14:23:50.559 | 本地委派结束 | `[MOA-LOCAL-DELEGATE] action=complete status=failed success=false` |
| 14:23:50.574 | 计划回填 | `[MOA-EXEC] action=result status=FAILED` |
| 14:23:50.584 | 外层委派工具结束 | `tool_name=moa_fast_delegate outcome=success duration_ms=423.57` |

### 7.1 本次失败的真实原因

```
A2A remote call preparation failed agent=versatile-wealth streaming=true taskId=new contextId=conv-skill-001
java.lang.IllegalStateException: Unknown remote agent: versatile-wealth
  at com.openjiuwen.service.app.orchestrator.RemoteInvocationBatchCoordinator.start(...)
```

- 报错发生在**准备阶段**（尚未发起网络请求），类型是"远端 agent 注册表解析失败"，不是连接不可达；
  因此本次失败**不能**归因于 `18096` 未启动。
- Skill 内部 A2A 委托走的是内置 `A2ARemoteAgentClient`，与外层 MOA 的 `openjiuwen.service.a2a.remote-agents`
  不是同一个注册源；具体注册键与加载时机**待确认**（本次未继续深挖）。
- 失败被 result-processor 归类为 `REMOTE_FAILED`，技能以 `status=failed` 结束；外层任务仍以
  `TASK_STATE_COMPLETED` 收尾（见 §8.2）。

---

## 8. 事件与中断协议

### 8.1 SSE 事件

| 事件 | 本次次数 | 作用 |
| --- | --- | --- |
| `task_submitted` / `task_working` | 1 / 1 | 外层任务生命周期 |
| `think_chunk` / `think_end` | 28 / 5 | 外层与技能思考流 |
| `todolist_start` / `todolist_item` / `todolist_end` | 4 / 4 / 4 | 列表快照 + 增量 |
| `todo_start` / `todo_end` | 4 / 2 | todo 状态流转 |
| `controller_output` | 24 | 对内层事件再包一层（客户端会看到重复） |
| `tool_output` / `task_output` | 1 / 3 | 工具与任务输出占位 |
| `task_completed` | 1 | 终态 |

本次**没有** `task_input_required`、`interrupt_start`、`final_answer_chunk`：A2A 中断被
`forward_interrupt` 吸收，没有升级成面向用户的交互。

### 8.2 任务的父子结构

```jsonc
// 外层 todo（候选绑定）
{"event":"todolist_item","data":{"id":"v1-todo-1","content":"我要买理财","status":"PENDING",
  "candidates":["cap.skill.finance.purchase"],"execution_strategy":"cap.skill.finance.purchase"}}

// 技能内 operation 作为子 todo 追加
{"event":"todolist_start","data":{"scope_id":"conv-skill-001:v1-todo-1","mode":"append"}}
{"event":"todolist_item","data":{"id":"conv-skill-001:v1-todo-1:call_00_h8v9i3nrxa8zq6bt01meutut",
  "content":"推荐理财产品","parent_id":"v1-todo-1","status":"RUNNING","risk":"LOW"}}

// 子任务失败
{"event":"todo_end","data":{"id":"conv-skill-001:v1-todo-1:call_...","status":"FAILED", ...}}

// 父 todo 失败，结果体携带 native_skill_v1 协议
{"event":"todo_end","data":{"id":"v1-todo-1","status":"FAILED","phase":"FAILED",
  "result":"{\"data\":{\"stage\":\"result_processor\",\"reason\":\"BUSINESS_EXECUTION_FAILED\",
  \"success\":false,\"operation\":\"recommend\"},\"success\":false,\"status\":\"failed\",
  \"protocol\":\"native_skill_v1\"}"}}

// 外层任务整体收尾
{"event":"task_completed","data":{"state":"TASK_STATE_COMPLETED","taskId":"23ff82aa-..."}}
```

**结果契约**：`{ success, status, protocol:"native_skill_v1", data:{ stage, reason, operation } }`。
注意本次"技能失败 ≠ 外层任务失败"：`todo` 标记 `FAILED`，`task_completed` 仍是 `COMPLETED`。

### 8.3 交互类工具

| 工具 | 语义 | 恢复方式 |
| --- | --- | --- |
| `ask_user` | 缺少输入时结构化提问 | 用户回答经运行时恢复，模型不自行判定 |
| `confirm_action` | 交易授权，原样重放 `operation` + `arguments` | 结果或参数变化需重新确认（`确认上下文已变化`） |
| `cancel_skill` | 取消组合任务（二次确认） | 已发生业务不回滚 |
| `switch_intent` | 回答中出现新目标时交给父 MOA 重新识别 | 回填 `__moa_skill_switch_answer__`，不自动执行新意图 |

关键错误码（`SkillActionRail` / `SkillBoundaryRail`）：

- `RESULT_POLICY_UPGRADE_REQUIRES_NEW_EXECUTION`（`旧结果策略需要新的执行会话`）
- `MODEL_ENDED_WITHOUT_VERIFIED_RESULT` / `MISSING_SKILL_OUTCOME`
- `STALE_CALLBACK`（`业务回调与原始请求不匹配`）
- `REMOTE_FAILED`（本次触发）

---

## 9. 配置清单

`src/main/resources/application.yml`（基座默认）：

```yaml
openjiuwen:
  service:
    external:
      sandbox:
        enabled: ${OPENJIUWEN_SANDBOX_ENABLED:true}
        timeout-ms: ${OPENJIUWEN_SANDBOX_TIMEOUT_MS:30000}
        servers:
          - server-id: ${OPENJIUWEN_SANDBOX_SERVER_ID:default}
            service-url: ${OPENJIUWEN_SANDBOX_SERVICE_URL:http://127.0.0.1:8321}
            sandbox-type: ${OPENJIUWEN_SANDBOX_TYPE:jiuwenbox}
            container-scope: SESSION
moa:
  skill-agent:
    workspace: ./target/workspaces/${spring.application.name}/skill
    max-iterations: 100
    script-timeout-seconds: 30
    sandbox-server-id: default
```

`assets/config/skill-local.yml`（业务覆盖层）：

```yaml
moa:
  orchestration:
    candidate-pack: ./assets/config/candidate-pack-skill.yaml
  skill-agent:
    enabled: true
    root: ./assets/skills
    entry: entry
    operations:
      recommend: { type: A2A, ... }
      refine:    { type: SCRIPT, next-operation: refine_bind, ... }
      purchase:  { type: A2A, confirmation-required: true, terminal: true, max-calls: 1, ... }
```

| 配置 | 作用 | 备注 |
| --- | --- | --- |
| `moa.skill-agent.enabled` | 开启本地 Skill 引擎 | 关闭后 SKILL 候选会因"未安装执行器"失败 |
| `root` / `entry` | 资产根目录与入口技能 | 相对路径以进程工作目录为基准 |
| `workspace` | 技能运行工作区 | 与 `moa.orchestration.workspace` 分开 |
| `max-iterations` | ReAct 最大轮数 | 本次 `1/100`、`2/100` 逐轮记录 |
| `script-timeout-seconds` | 单脚本超时 | 与沙箱 `timeout-ms` 共同生效 |
| `sandbox-server-id` | 绑定沙箱 server-id | 为空会启动报 `moa.skill-agent.sandbox-server-id 不能为空` |
| `operations.*` | operation 定义 | 单定义与 `definitions` 不可混用 |

---

## 10. 新增一个 Skill 的步骤

1. 在 `assets/skills/<skill>/` 下写 `SKILL.md`（流程约束、可用 operation、话术边界）；
2. 在 `contracts/` 下补 `contract-file`（输入/输出/摘要 schema）；
3. 在 `moa.skill-agent.operations` 声明 operation：`type`、`adapter/intent`、`query-template`、脚本、`max-calls`、
   `confirmation-required`、`terminal`；
4. 多步流程用 `next-operation` + `input-bindings` 串联，只把需要模型决策的步骤暴露为工具；
5. 在候选包中新增 `kind: SKILL`、`adapter: skill-agent` 的候选，并保证业务诉求唯一命中；
6. 验证顺序：`read_file` 能读到 SKILL.md → `call_*` 的 operation 枚举正确 → 沙箱 `exitCode=0` →
   失败时 `result_processor` 的 `processorCode` 可解释。

---

## 11. 观测清单与排障

| 现象 | 先看什么 | 结论方向 |
| --- | --- | --- |
| 没进 Skill 执行 | `[MOA-MATCH]` / `[MOA-ROUTE]` | 候选未命中、基数不是 SINGLE、被 AGENT 候选抢占 |
| 报"未安装本地执行器" | `moa.skill-agent.enabled`、启动日志 | 引擎未装配或 agent-id 不匹配 |
| `tool_count` 少于预期 | `SkillTools.create` 条件 | 没有对应类型的非 internal operation |
| 脚本失败 | `[SKILL-SANDBOX] gatewayCode/exitCode/stderrLength` | 沙箱不可达（8321）或脚本异常 |
| `call_*` 一直挂起 | `[SKILL-ACTION] delegate_requested` + `[MOA-LOCAL-DELEGATE] forward_interrupt` | 远端未返回或未 resume |
| `Unknown remote agent` | `A2ARemoteAgentClient` 准备日志 | 内部 A2A 注册源未配置（本次实测） |
| 技能失败但任务成功 | `todo_end.status` 与 `task_completed.state` | 外层未把技能失败升级为任务失败，需要业务侧判定 |
| 客户端事件重复 | `controller_output` 包裹 | 内层事件被再包一层，属预期 |

日志 tag 索引：`[MOA-MATCH]`、`[MOA-CARDINALITY]`、`[MOA-ROUTE]`、`[MOA-EXEC]`、`[MOA-LOCAL-DELEGATE]`、
`[SKILL-ACTION]`、`[SKILL-SANDBOX]`、`[SKILL-ENV]`、`[SKILL-EVENT]`。

---

## 12. 三条路径的关系

| 路径 | 触发 | 执行 | 典型证据 |
| --- | --- | --- | --- |
| FAST（AGENT） | 单候选 | `moa_fast_delegate` → 远端 A2A | 见 [快路径框架实现架构](./快路径框架实现架构.md) |
| SLOW | 多候选 / 多诉求 | 规划多 todo，串行委派，可中断续跑 | 见 [慢意图框架实现架构](./慢意图框架实现架构.md) |
| FAST（SKILL） | 单候选且 `kind=SKILL` | 本地 `NativeSkillAgent` + operation 编排 | 本文 |

一句话区分：**快慢路径决定"要几个 todo"，`kind` 决定"todo 在本地还是远端执行"。**

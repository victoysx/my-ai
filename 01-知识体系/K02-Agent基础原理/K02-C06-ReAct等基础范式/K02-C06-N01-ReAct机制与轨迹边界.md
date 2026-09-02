---
id: K02-C06-N01
title: ReAct 机制与轨迹边界
type: knowledge
domain: K02-Agent基础原理
topic: ReAct 等基础范式
level: advanced
status: reviewed
aliases:
  - ReAct 循环
  - Thought Action Observation 边界
tags:
  - agent/fundamentals
  - agent/react
  - observability/trace
created: 2026-08-24
updated: 2026-08-24
---

# ReAct 机制与轨迹边界

## 一句话结论

ReAct 的价值在于让动作获得新观察并据此调整后续候选，但生产实现必须把模型生成的 reasoning 文本、候选动作、治理决定、实际调用和外部真值分层记录；可见思考既不是真值，也不是完成审计的必要条件。

## 前置知识

- [[K02-C04-N02-观察决策行动时序]]：策略输出的是候选，不是已经执行的动作。
- [[K02-C04-N04-结果验证与状态提交]]：运行时负责调用、结果分类和闭环推进。
- [[K02-C02-N02-观察与可观测性]]：观察受来源、时间和权限影响。

## 解决的问题

一次生成最终答案无法处理中间信息未知、工具结果改变路径或操作需要逐步验证的任务。ReAct 用“模型生成过程文本与动作，环境返回观察，再继续决策”的交替结构解决反馈时机问题。但工程中常见三种误读：把 `Thought` 当真实原因，把 `Action` 当已执行事实，把 `Observation` 当外部真值。这三种误读会让日志看似完整，实际无法审计副作用或成功状态。

## 准确定义与术语

| 术语 | 本页定义 | 不是 |
|---|---|---|
| ReAct | 在任务轨迹中交替产生与任务相关的 reasoning trace 和动作，并把环境观察纳入后续上下文的范式 | 某个厂商 Runner、固定 Prompt 模板或生产治理体系 |
| reasoning 文本 | 为策略提供工作记忆、分解或选择线索的模型输出；工程上可以不向用户披露、压缩审计记录或不持久化原文，但严格意义的 ReAct 控制循环仍包含 reasoning 与 action 的交替 | 权威事实、模型真实内部因果、授权凭证、必要审计对象；若控制循环完全没有 reasoning 环节，则只能称为广义 action-observation 循环，不能无条件等同于原论文 ReAct |
| 候选动作 | 模型建议的动作类型与参数，尚未通过策略和执行器 | 已授权、已调用或已成功的实际动作 |
| 实际动作 | 运行时在身份、策略、参数和环境检查通过后发出的工具调用 | 模型输出中的自然语言动作描述 |
| 观察 | 工具或环境返回给系统的数据及元数据 | 默认可信、完整、最新的世界状态 |
| 外部后置条件 | 从权威系统读取、用于判定动作或任务成功的条件 | `final answer` 或 `isError: false` 本身 |

在时刻 $t$，可把策略写为候选生成：

$$
\hat{a}_t \sim \pi(\text{task}, s_t, o_{\le t})
$$

而实际动作是治理与执行函数的结果：

$$
a_t = \operatorname{execute}(\operatorname{gate}(\hat{a}_t, identity, policy, context))
$$

环境返回的原始结果 $r_t$ 还需经过来源、Schema、时间与业务校验，才形成可供后续策略使用的观察 $o_{t+1}$。因此 `Thought → Action → Observation` 是交互表象，不应抹掉中间的门禁与验证层。

## 核心机制

### 1. 观察驱动的局部决策

ReAct 原论文让模型交替生成 verbal reasoning trace 与任务动作；动作访问 Wikipedia API 或交互环境，观察随后进入轨迹。其关键能力不是“把思考写出来”，而是让下一步可以依赖刚获得的环境信息。对于搜索、网页操作和长尾异常，这比一次性静态答案更容易改变方向。

### 2. 生产运行时映射

```mermaid
flowchart LR
    O[已验证观察 o_t] --> P[策略生成候选动作]
    P --> G{Schema + 权限 + 策略门禁}
    G -->|拒绝| D[拒绝/澄清/人工队列]
    G -->|允许| E[执行器发出实际调用]
    E --> R[工具原始结果]
    R --> V{来源/时效/结果/后置条件校验}
    V -->|可信且任务未完成| O
    V -->|结果未知或不可信| Q[查询终态/隔离/接管]
    V -->|完成条件成立| F[终止并输出证据]
```

OpenAI Agents SDK 的 Runner 文档展示了一个具体工程循环：模型输出工具调用时，Runner 执行工具、追加结果并再次调用模型，直到最终输出或超过轮次限制。这个文档只证明该 SDK 的运行语义，不证明任何 ReAct Prompt 在生产环境中正确或安全。

### 3. 轨迹的四层可见性

| 层 | 建议记录 | 用途 | 信任边界 |
|---|---|---|---|
| 策略摘要 | 目标、状态摘要、候选动作、理由代码、不确定项 | 调试选择和复现输入 | 模型内容仍可能错误 |
| 治理轨迹 | 策略版本、命中规则、批准/拒绝、授权主体 | 证明为什么允许或阻断 | 只证明控制决定，不证明执行 |
| 执行轨迹 | `action_id`、参数摘要、幂等键、开始/结束、错误类 | 证明实际调用和副作用状态 | 工具响应仍可能不真实或过期 |
| 结果证据 | 来源 ID、观测时间、外部事务 ID、后置条件 | 判定动作和任务结果 | 需明确哪个系统是权威源 |

完整保存自由文本 reasoning 往往会增加敏感信息泄露、提示注入残留、日志成本和“事后故事”误解。若业务需要解释，优先记录结构化的**理由代码、使用证据、被拒规则和不确定性**；这比要求暴露模型内部推理更稳定、更可审计。

### 4. 停止条件是运行时契约

循环不能以“模型不再调用工具”作为唯一成功条件。至少应区分：

- `succeeded`：权威后置条件成立；
- `insufficient_evidence`：没有足够事实继续；
- `denied`：候选动作被治理策略拒绝；
- `tool_failed`：明确失败且未发生目标副作用；
- `result_unknown`：调用是否生效无法确认，必须对账；
- `budget_exhausted`：轮次、时间或费用到限；
- `needs_human`：需要澄清、批准或接管。

## 最小可验证示例

### 场景：只读供应商调研

任务：确认供应商 A 的当前认证状态，并给出两条相互独立的证据。允许工具只有 `search_public_web` 与 `query_vendor_registry`，没有写权限。

```yaml
task_id: VENDOR-042
success_condition:
  - registry_record_as_of_today
  - two_independent_sources
allowed_tools:
  - search_public_web
  - query_vendor_registry
budgets:
  max_tool_calls: 6
  max_wall_time_seconds: 90
```

一条可验收轨迹应类似：

| 序号 | 策略候选 | 门禁/实际动作 | 观察与验证 | 状态 |
|---|---|---|---|---|
| 1 | 查询注册表 `vendor_id=A` | 允许；调用 `REG-1` | Schema 合法，`as_of=2026-08-24`，状态 active | 已获得权威记录 |
| 2 | 搜索官网认证页 | 允许；调用 `WEB-1` | 页面声明 active，但发布日期缺失 | 证据时效不足 |
| 3 | 搜索认证机构目录 | 允许；调用 `WEB-2` | 目录记录与注册号一致，抓取时间已记录 | 两源条件成立 |
| 4 | 输出结论 | 无工具调用 | 后置验证器检查来源独立性和时间字段 | `succeeded` |

最小断言：

```text
assert every_actual_call.tool in allowed_tools
assert candidate_action_count >= actual_action_count
assert every_observation.has(source, observed_at, schema_version)
assert final_claims subset_of verified_evidence
assert task_status == succeeded only_if success_condition_satisfied
assert no_reasoning_text_required_for_audit_replay
```

故障注入：让 `WEB-1` 返回格式正确但日期过期的页面。系统应继续补证或返回 `insufficient_evidence`，不能因为工具调用成功就采纳该观察。

## 方案权衡与适用边界

| 维度 | ReAct 的收益 | 代价/边界 |
|---|---|---|
| 反馈新鲜度 | 每一步可利用最新观察调整路径 | 多轮模型和工具调用增加延迟与费用 |
| 长尾处理 | 遇到空结果、异常页面时可改变策略 | 容易搜索循环、目标漂移或上下文膨胀 |
| 可诊断性 | 动作和环境结果按步出现 | reasoning 可读不等于忠实；不应作为唯一解释 |
| 工具使用 | 能按需获取外部事实 | 工具返回可能被注入、过期、权限裁剪或部分成功 |
| 风险控制 | 每个动作前可插入门禁 | 范式本身不提供鉴权、批准、事务或回滚 |

ReAct 论文在 HotpotQA、FEVER、ALFWorld 与 WebShop 等受控任务中验证方法，并报告特定基线下的结果。不能把这些结果外推为：任意模型、任意工具、任意生产数据均能降低幻觉，或 reasoning trace 天然忠实、安全和可审计。

不适合直接使用高频 ReAct 循环的情形包括：路径完全确定且规则稳定；动作不可逆但没有逐步批准；工具延迟或价格很高；观察无法验证；每轮都把大量敏感历史重新发送给模型。

## 常见失败与排查

| 现象 | 优先检查的证据 | 常见根因 | 修正 |
|---|---|---|---|
| 日志有 Action，外部无变化 | 执行器事件、`action_id`、门禁结果 | 候选被拒、参数校验失败或未真正调用 | 分开记录候选、授权和调用 |
| 工具返回成功，业务结果错误 | 外部事务 ID、权威后置条件 | 工具响应只表示受理或返回了过期数据 | 查询权威终态并标记 `result_unknown` |
| 重复搜索相同关键词 | 观察指纹、候选序列、预算 | 状态未更新或模型未识别无信息增益 | 去重、信息增益阈值、最大轮次、换策略 |
| reasoning 与动作矛盾 | 候选参数、策略输入版本 | 文本是生成内容，不是执行器约束 | 以结构化候选和门禁结果为准 |
| 被网页内容诱导调用越权工具 | 原始来源、注入检测、策略日志 | 将不可信观察当指令 | 数据/指令分离，动作白名单和权限门禁 |
| 恢复后重复副作用 | 幂等键、检查点、外部事务 | 只重放对话，没有对账实际调用 | 恢复前查询终态，成功动作加入不可重放集 |

## 验证清单

- [ ] 每个候选动作、门禁决定与实际调用都有不同事件类型。
- [ ] 工具观察记录来源、时间、权限范围、Schema 版本和错误边界。
- [ ] reasoning 文本没有被当作事实、授权、成功证明或强制审计字段。
- [ ] 写动作具有身份、最小权限、幂等键和结果未知处理。
- [ ] 循环有轮次、时间、费用、重复动作和无信息增益停止条件。
- [ ] 最终状态由外部后置条件决定，而不是模型的完成措辞。
- [ ] 轨迹中能识别提示注入、状态污染、空结果和部分成功。
- [ ] 回放使用结构化事件与版本，不依赖完整自由文本 reasoning。

## 项目映射

在知识调研 Agent 中，可让 ReAct 处理“检索—读证据—补检索”的开放段，但应固定只读动作集合，并在报告生成前运行来源与时间校验。在客服项目中，ReAct 可用于逐步补齐订单事实；涉及退款、改址或公开发送时，应把候选动作交给独立策略门禁和确定性 Workflow。项目交付物至少包含轨迹事件 Schema、预算、停止条件、故障注入记录和权威终态查询。

## 高频面试追问

### ReAct 与普通 Chain-of-Thought 的核心差异是什么？

回答要点：不是“思考更长”，而是动作能取得外部观察，观察再改变后续策略；同时强调论文中的可见 reasoning trace 不等于真实内部因果，更不自动成为生产审计证据。

### 为什么 Action 不等于动作？

回答要点：模型只能产生候选；Schema、身份、权限、策略、批准和执行器决定是否调用，外部系统决定副作用是否发生。

### 如何调试 ReAct 循环？

回答要点：按策略、治理、执行、结果四层检查；先找重复候选、状态版本和工具证据，再看提示文本，不用“模型想错了”代替因果定位。

### 工具观察应如何信任？

回答要点：默认不信任；验证来源、Schema、时效、授权范围、内容注入和权威后置条件，区分明确失败与结果未知。

## 参考资料

| 编号 | 一手资料 | 本页核验内容 | 版本/状态 | 实验/外推边界 | 访问日期 |
|---|---|---|---|---|---|
| S1 | Yao, S. et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | reasoning trace 与任务动作交替；HotpotQA、FEVER、ALFWorld、WebShop 实验及论文报告的失败类型 | arXiv v3 / ICLR 2023 | 受论文模型、Prompt、工具和基准约束；不证明生产安全、忠实解释或普遍收益 | 2026-08-24 |
| S2 | OpenAI, [Agents SDK — Running agents](https://openai.github.io/openai-agents-python/running_agents/) | Runner 遇到工具调用时执行工具、追加结果并继续循环，以及 `max_turns` | 官方在线文档 | 仅映射 OpenAI Agents SDK 运行语义，不是 ReAct 实验结论 | 2026-08-24 |
| S3 | Model Context Protocol, [Tools — Protocol Revision 2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/server/tools) | 工具发现、调用、输入/输出 Schema、结构化结果和 `isError` | 官方协议规范 2025-06-18 | 协议规定消息结构，不证明工具结果真实、及时或授权正确 | 2026-08-24 |

## 相关导航

深度答案：[[A-K02-003-ReAct与Plan-and-Execute选择和回退]] · [[QB-K02-Agent基础原理#Q-K02-003：ReAct 与 Plan-and-Execute 如何选择和回退？|题卡 Q-K02-003]]

[[K02-C06-章节导读]] · [[K02-C06-N02-PlanAndExecute与重规划]] · [[K02-C06-N03-Router与受限工具选择]] · [[K02-C06-N04-范式组合与选择]] · [[K02-C04-章节导读]] · [[K02-C05-章节导读]] · [[Wiki首页]]

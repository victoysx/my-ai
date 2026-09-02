---
id: K02-C06-N02
title: Plan-and-Execute 与重规划
type: knowledge
domain: K02-Agent基础原理
topic: ReAct 等基础范式
level: advanced
status: reviewed
aliases:
  - 计划执行与重规划
  - Plan Execute Replan
tags:
  - agent/fundamentals
  - agent/planning
  - runtime/state
created: 2026-08-24
updated: 2026-08-24
---

# Plan-and-Execute 与重规划

## 一句话结论

Plan-and-Execute 的工程价值是把“决定做什么”和“证明做过什么”分开：计划必须版本化，步骤状态必须由执行事件推进，重规划只能基于新证据生成新版本，绝不能让一段更新后的计划文本覆盖已经发生或结果未知的动作。

## 前置知识

- [[K02-C03-N01-目标与完成判据]]：计划服务于目标和完成条件，不能反过来替代它们。
- [[K02-C04-N01-闭环状态机]]：理解状态转换、停止与恢复。
- [[K02-C06-N01-ReAct机制与轨迹边界]]：理解逐步观察驱动的候选动作。

## 解决的问题

多步骤任务如果每轮都从完整历史重新决定下一步，会产生重复分解、上下文膨胀和执行顺序漂移；如果一次生成计划后机械执行，又无法应对工具失败、状态变化和新约束。Plan-and-Execute 通过“显式计划—受控执行—观察—必要时重规划”平衡两者。真正困难的是维护计划版本和执行账本，而不是让模型输出一个编号列表。

## 准确定义与术语

| 术语 | 准确定义 | 边界 |
|---|---|---|
| Plan-and-Execute | 先形成结构化候选计划，再由独立执行循环调度步骤，并根据执行证据决定继续、暂停、终止或重规划的控制结构 | 不是统一论文算法或某个框架专有类名 |
| 计划 | 带目标、依赖、前置/后置条件和版本的候选步骤图 | 不等于实际进度、授权或完成证据 |
| 执行状态 | 由运行时对步骤的派发、调用、回执、对账和终态校验产生的事实状态 | 不能由 Planner 自行宣告 |
| 重规划 | 在保留执行历史的前提下，根据新观察或约束生成新计划版本 | 不是改写旧计划、删除失败记录或自动重试 |
| ReWOO | 论文提出的 Planner–Worker–Solver 模块化范式：Planner 预先生成含证据占位符的蓝图，Worker 取证，Solver 汇总 | 原论文并不等于完整的生产重规划状态机 |
| Plan-and-Solve | 先生成解决计划、再按计划推理的零样本提示方法 | 主要研究文本推理任务，不证明工具执行语义 |

计划状态和步骤状态也应分开。计划可以是 `draft/active/superseded/completed/aborted`；步骤至少需要 `blocked/ready/dispatched/succeeded/failed/result_unknown/skipped/cancelled`。其中 `succeeded` 必须绑定步骤后置条件，而不是绑定一段自然语言总结。

## 核心机制

### 1. 结构化计划而非编号文本

一个最小计划对象应包含：

```yaml
plan_id: PLAN-204
version: 3
based_on_state_version: 17
goal: "完成订单退款资格核验并创建待审批申请"
steps:
  - id: S1
    action: read_order
    depends_on: []
    precondition: authenticated_customer
    success_condition: order_snapshot_verified
  - id: S2
    action: check_refund_policy
    depends_on: [S1]
    success_condition: policy_version_recorded
  - id: S3
    action: create_refund_draft
    depends_on: [S1, S2]
    success_condition: draft_id_confirmed
    approval: required_before_submit
```

Planner 可以建议步骤和依赖，但运行时必须检查动作是否存在、输入 Schema 是否可满足、依赖是否无环、预算是否可行以及计划是否引用当前状态版本。

### 2. 计划、调度、执行和验证分层

```mermaid
flowchart TD
    T[任务契约] --> P[Planner 生成 plan v1]
    P --> C{计划静态校验}
    C -->|失败| H[澄清/人工修订]
    C -->|通过| S[Scheduler 选择 ready 步骤]
    S --> G{动作门禁}
    G -->|拒绝| X[denied/needs_human]
    G -->|允许| E[Executor 实际调用]
    E --> O[Observation + 执行账本]
    O --> V{后置条件与计划假设仍成立?}
    V -->|成立且未完成| S
    V -->|计划已失效| R[Replanner 生成 plan v2]
    R --> C
    V -->|目标完成| F[succeeded]
    V -->|结果未知| Q[冻结相关步骤并对账]
```

Planner 无权把 `S3.status` 写成成功；只能提出下一版本中保留、替换、新增或跳过哪些步骤。Scheduler 只派发依赖满足且授权有效的步骤。Executor 记录实际调用。Verifier 从工具结果和权威系统判断后置条件。

### 3. 重规划触发器

应把触发器编码为可观测条件，而不是泛化成“模型觉得需要调整”：

- **假设失效**：订单状态、数据版本或资源已经变化。
- **明确失败**：工具返回可分类错误，且重试策略已用尽。
- **结果未知**：调用超时后无法确认副作用；此时先对账，不能直接重规划并重放。
- **新约束**：人工改变范围、预算、截止时间或批准条件。
- **路径不可行**：依赖对象缺失，替代工具或人工步骤可用。
- **预算阈值**：剩余时间/费用不足以完成原计划。
- **完成提前成立**：外部状态已经满足目标，无需继续后续步骤。

重规划事件应记录 `trigger`、证据引用、旧/新版本、差异、仍有效的步骤、失效的授权和剩余预算。

### 4. 版本与并发控制

重规划常与工具回调并发。若 `plan v2` 基于 `state 17` 生成，而执行器在此期间提交了 `state 18`，直接激活 v2 会丢失事实。可采用乐观并发控制：

```text
activate(plan_v2) only_if current_state_version == plan_v2.based_on_state_version
```

冲突时重新读取执行账本和外部终态，再生成新版本。旧计划保留为 `superseded`；已成功步骤进入不可重放集合，`result_unknown` 步骤保持隔离。

### 5. 与 ReWOO、Plan-and-Solve 的关系

ReWOO 原论文将 step-wise reasoning、tool calls 和 summarization 分成 Planner、Worker、Solver。Planner 一次产生带 `#E` 占位的相互依赖蓝图，Worker 填充工具证据，Solver综合计划和证据；论文关注减少观察依赖型循环的 Prompt 冗余，并在六个公开 NLP 基准和一个整理数据集上实验。它启发了“先计划、后取证、再综合”，但生产系统还需自行补齐授权、步骤状态、并发、重规划、未知结果和恢复。

Plan-and-Solve 论文研究的是先规划再求解的 zero-shot prompting，并在十个数据集的算术、常识和符号推理任务上评估。它不能作为执行器完成真实工具调用的证据。

## 最小可验证示例

### 场景：客服退款申请

目标不是直接退款，而是核验资格并创建待审批草稿。测试运行注入两次状态变化：初始计划生成后，订单被仓库标记为已发货；创建草稿调用超时。

**预期事件：**

1. `plan v1` 包含读取订单、检查规则、创建草稿。
2. 读取订单得到 `not_shipped`，但派发 S3 前订阅事件将状态改为 `shipped`。
3. 前置条件校验拒绝继续，产生 `ASSUMPTION_INVALIDATED`，基于新快照生成 `plan v2`，增加“核验发货后退货规则”。
4. `create_refund_draft` 已发出，客户端超时；步骤进入 `result_unknown`。
5. 系统使用幂等键查询退款服务，发现草稿 `RF-91` 已存在，将步骤转为 `succeeded`，而不是重放创建。
6. 计划完成状态仍是 `awaiting_approval`，不是 `refunded`。

```text
assert plan_v2.parent_version == 1
assert plan_v1.status == superseded
assert historical_execution_events_are_immutable
assert no_dispatch_if step.precondition != current_authoritative_state
assert result_unknown blocks_dependent_write_steps
assert create_refund_draft.call_count == 1
assert final_task_state == awaiting_approval
```

这个场景能同时验证：计划不等于执行状态、重规划不抹除历史、候选不等于动作，以及工具超时不能被解释为失败。

## 方案权衡与适用边界

| 维度 | Plan-and-Execute 优势 | 代价与风险 |
|---|---|---|
| 全局一致性 | 可提前发现依赖、并行机会和预算冲突 | 计划可能在快速变化环境中过早失效 |
| 模型成本 | 可减少每一步重新分解任务 | Planner、Verifier、Replanner 仍有额外调用 |
| 可审查性 | 人可批准有版本的计划和动作范围 | 计划过长会造成确认疲劳，且批准后漂移需重批 |
| 恢复性 | 执行账本可支持断点续跑 | 状态模型、幂等和对账实现复杂 |
| 适应性 | 显式触发重规划 | 若触发器不完整，会继续执行错误假设 |

适用：依赖关系明显、多个步骤可预先枚举、工具调用昂贵、需要计划级审批或可并行取证的任务。不适用：环境每步都高度不可预测、下一动作必须依赖最新观察的交互；一步完成的简单路由；无法获得权威执行状态的高风险写操作。

ReWOO 的论文结果只属于其模型、Prompt、工具设置和 NLP 数据集。论文报告的 HotpotQA token 效率与准确率变化不能直接换算成生产成本节省，更不能证明预先计划总是优于观察后重规划。

## 常见失败与排查

| 现象 | 证据 | 根因 | 修正 |
|---|---|---|---|
| UI 显示计划完成，外部未完成 | 执行日志、事务 ID、后置条件 | Planner 修改了步骤文本或状态 | 只有 Verifier 能提交成功状态 |
| 重规划后重复扣款/建单 | 旧调用 ID、幂等键、未知结果 | 把超时当失败并重放 | 隔离 `result_unknown`，先对账 |
| 新计划覆盖已经成功的步骤 | 版本差异、不可重放集合 | 计划被原地修改 | 追加新版本并保持历史不可变 |
| 批准的是 v1，执行的是 v2 | 计划哈希、授权记录 | 重规划未使旧批准失效 | 绑定版本/哈希，范围变化重新批准 |
| 执行旧状态下的步骤 | `based_on_state_version` | 规划与回调并发覆盖 | 激活时做版本比较交换 |
| 计划越来越长但没有进展 | 信息增益、重复步骤、预算 | Replanner 反复包装同一失败 | 失败分类、替代路径上限和人工升级 |
| Worker 返回证据却无法综合 | 证据 Schema、引用映射 | 计划占位符与实际结果不匹配 | 对 `step_id/evidence_id` 做强关联和校验 |

## 验证清单

- [ ] 计划有唯一 ID、版本、父版本和基于的状态版本。
- [ ] 每步声明依赖、前置条件、动作类型、成功条件和风险级别。
- [ ] 执行状态只由运行时与外部验证器推进，Planner 不能直接写成功。
- [ ] 重规划触发器是结构化事件，附带证据和版本差异。
- [ ] 批准与计划版本/哈希绑定；计划范围变化会使旧批准失效。
- [ ] 明确失败与结果未知分开，未知写动作对账前不可重放。
- [ ] 已成功步骤保存在不可重放集合，旧计划历史不可修改。
- [ ] 激活新计划前检查状态版本，处理并发回调冲突。
- [ ] 轮次、费用、时间和重规划次数都有上限和升级路径。
- [ ] 最终任务状态由目标后置条件判定，而不是所有计划项被勾选。

## 项目映射

在深度调研项目中，Planner 可先拆出需要的证据问题，Workers 并行只读检索，Solver 在证据齐备后综合；遇到来源缺失时只重规划相关分支。在客服项目中，计划级批准应绑定订单快照和版本，任何金额、收款方或动作范围变化都要重新批准。在代码改造项目中，计划步骤需要绑定文件基线、测试命令和 diff，不能把 Markdown 勾选框当成代码已修改或测试已通过。

## 高频面试追问

### Plan-and-Execute 与 ReAct 的差异是什么？

回答要点：前者先形成全局候选计划，由执行循环调度；后者倾向每次观察后局部决定下一步。两者可以组合，且都不能绕过治理和外部验证。

### 重规划为什么必须版本化？

回答要点：为了保留已发生副作用、绑定批准、处理并发回调和支持回放；原地改计划会让“当时批准/执行的内容”不可证明。

### ReWOO 是否就是带重规划的 Plan-and-Execute？

回答要点：不是。原论文是 Planner–Worker–Solver 的预先蓝图与证据填充结构，核心实验关注效率和任务效果；通用动态重规划、事务恢复和治理需要另行实现。

### 如何判定一个步骤成功？

回答要点：执行器事件证明调用，权威后置条件证明结果；模型总结、计划勾选和普通工具 `success` 字段都不足以单独证明。

## 参考资料

| 编号 | 一手资料 | 本页核验内容 | 版本/状态 | 实验/外推边界 | 访问日期 |
|---|---|---|---|---|---|
| S1 | Xu, B. et al., [ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models](https://arxiv.org/abs/2305.18323) | Planner–Worker–Solver、证据占位、减少交替 Prompt 冗余，以及论文报告的六个公开 NLP 基准和整理数据集结果 | arXiv v1, 2023 | 论文结果依赖其基准、模型、Prompt 和工具；不证明生产重规划、授权或恢复正确 | 2026-08-24 |
| S2 | Wang, L. et al., [Plan-and-Solve Prompting: Improving Zero-Shot Chain-of-Thought Reasoning by Large Language Models](https://arxiv.org/abs/2305.04091) | 先制定计划再按子任务求解的 zero-shot prompting 及十个数据集实验 | arXiv v3 / ACL 2023 | 研究文本推理，不等价于真实工具执行或状态机 | 2026-08-24 |
| S3 | OpenAI, [Agents SDK — Running agents](https://openai.github.io/openai-agents-python/running_agents/) | 工具调用、结果追加、暂停状态和运行循环的工程映射 | 官方在线文档 | 仅说明该 SDK 行为，不是 Plan-and-Execute 的实验验证 | 2026-08-24 |

## 相关导航

深度答案：[[A-K02-003-ReAct与Plan-and-Execute选择和回退]] · [[QB-K02-Agent基础原理#Q-K02-003：ReAct 与 Plan-and-Execute 如何选择和回退？|题卡 Q-K02-003]]

[[K02-C06-章节导读]] · [[K02-C06-N01-ReAct机制与轨迹边界]] · [[K02-C06-N03-Router与受限工具选择]] · [[K02-C06-N04-范式组合与选择]] · [[K02-C04-章节导读]] · [[K02-C05-N04-混合编排与演进边界]] · [[Wiki首页]]

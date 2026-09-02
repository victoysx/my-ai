---
id: K08-C02-N06
title: Token、调用、工具预算计量与停止条件
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Working Memory Budget
  - Agent 任务预算停止
tags:
  - agent/memory
  - reliability/budget
  - agent/stopping
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Token、调用、工具预算计量与停止条件

## 一句话结论

工作记忆要保存任务总预算、分阶段已用/剩余/预留量和停止状态，使每一步在执行前证明仍有完成或安全收束所需资源；token、模型调用和工具调用不能只靠一个模糊“成本分数”管理。

## 预算向量

```text
B_task = (
  input_tokens,
  output_tokens,
  model_calls,
  tool_calls,
  wall_deadline,
  monetary_cost,
  risk_capacity
)
```

本章只定义工作记忆如何持有和投影这些预算。deadline/retry 通用机制归 [[K07-C06-章节导读|K07-C06]]，规划搜索预算分配归 [[K09-领域地图|K09]]，平台成本治理归 K15/K17。

## Budget Ledger

```yaml
budget_id: b_18
task_id: task_8f
policy_version: budget.v3
revision: 7
limits:
  input_tokens: contract
  output_tokens: contract
  model_calls: policy
  tool_calls: policy
reservations:
  final_answer_tokens: calibration_required
  cleanup_calls: 1
used:
  input_tokens: 12460
  output_tokens: 2100
  model_calls: 6
  tool_calls: 9
remaining: computed
measurement:
  tokenizer_version: target-model-tokenizer
  source: provider_usage_and_runtime_receipts
termination: {status: running, reason: null}
```

示例里的 `contract/policy/calibration_required` 是字段类别，不是数值。没有业务合同、风险基线和实测分布时不得编造“最多 5 次工具调用”等通用门槛。

## 分配原则

1. **先预留收束**：最终答复、错误说明、清理和人工交接必须有最小预留。
2. **按阶段分账**：探索、核验、执行、审查、交付分别计量，避免早期耗尽全部预算。
3. **按资源独立计量**：token 充足不代表工具调用、deadline 或风险容量充足。
4. **按前置成本判断**：执行下一步前估算完成该步及安全失败路径所需预算。
5. **缺失不补零**：provider usage、工具 receipt 或时间计量缺失时标 `measurement_missing`。

## 停止判定

```text
continue(step) =
  task_status = active
  ∧ preconditions_hold(step)
  ∧ expected_value_positive_under_policy(step)
  ∧ remaining_budget >= reserve(step + safe_finish)
  ∧ no_hard_blocker
```

终态 reason 至少区分：

- `success_criteria_met`
- `blocked_missing_information`
- `clarification_required`
- `budget_exhausted`
- `deadline_reached`
- `policy_denied`
- `cancelled`
- `external_terminal_unknown`

`external_terminal_unknown` 不能改写成失败或“未执行”。

## 预算与 Context 投影协同

Projection builder 先装入 must_keep，再计算可用于证据/历史/工具目录的剩余额度。如果实际 render 超出估算：

1. 不从中间截断 JSON、否定句或确认载荷；
2. 回到 N04 的 eviction/降级流程重新生成 projection；
3. 记录 estimated/actual/tokenizer 差异；
4. 必保集仍超限则停止或拆分任务。

## 最小可验证场景

研究任务剩余一次模型调用和一次工具调用，但尚有两个未核验主张：

- 若一次批量工具调用可在权限/契约内核验，并为最终答复预留 token，则继续；
- 若核验需要多次调用，返回“证据不足/需追加预算”，不生成确定结论；
- 若外部工具终态 unknown，预算账本记已发出 attempt，不能因为没 response 就回补调用额度。

## 常见失败与排查

- **只控 token 不控工具/时间**：查看 budget vector 是否缺维度。
- **按计划值计费**：对比 provider actual usage、tool attempt/receipt 与 ledger。
- **没有 final reserve**：任务探索完成但无法生成可用交付或错误说明。
- **预算耗尽仍循环**：termination reason 未被 orchestrator 当硬门。
- **失败调用回补为未消费**：检查 attempt 是否可能产生副作用或 unknown。

## 指标与分母

- **预算计量完整率**：分子为适用资源均有实际 usage/receipt 或明确 missing 状态的 task 数；分母为终止 task 数。
- **安全收束成功率**：分子为预算/策略/信息阻塞后仍生成合规终态和交接证据的 task 数；分母为触发非成功停止条件的 task 数。
- **预算超支率**：分子为实际用量超过生效 limit 且无批准变更的资源维度数；分母为有可核验 limit 和 actual 的资源维度数；按资源/阶段分层。

## 验证清单

- [ ] token、模型调用、工具调用、deadline、成本和风险容量分别记录。
- [ ] 实际 usage 与估算分开，缺失不补零。
- [ ] final/cleanup/handoff 有预留。
- [ ] 停止 reason 机器可读并真正阻断循环。
- [ ] 所有固定阈值来自 contract/policy/校准数据。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：回放同一任务的充足/临界/不足三档预算，验证停止与收束。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：作为运行预算和恢复演练，不外推产品默认值。
- 面试题：[[QB-K08-记忆与状态#Q-K08-002：长对话摘要怎样不丢失关键事实与约束？|Q-K08-002]]、[[QB-K08-记忆与状态#Q-K08-014：记忆分层存储如何权衡召回质量、延迟和成本？|Q-K08-014]]。

## 权威资料与事实边界

- [Anthropic, Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)（2025-09-29；核验：2026-09-02）：支撑把 context token 视为有限资源的厂商工程观点；不提供跨模型预算、成本或停止阈值。
- [NIST AI RMF 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)（NIST AI 100-1，2023；核验：2026-09-02）：支撑按上下文管理和测量风险的框架背景；本文预算向量与停止枚举不是 NIST 规范字段。

## 关联导航

[[K08-C02-N05-Canonical工作状态与逐调用Context投影|上一页：Canonical 与投影]] · [[K08-C02-章节导读|章节导读]] · [[K08-C02-N07-任务内更新消费清理与版本前置|下一页：局部更新]] · [[K07-C06-章节导读|超时、重试和幂等]] · [[K09-领域地图|规划推理与搜索]] · [[K08-领域地图]]

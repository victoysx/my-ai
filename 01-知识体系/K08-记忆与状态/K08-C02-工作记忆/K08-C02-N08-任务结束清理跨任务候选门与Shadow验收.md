---
id: K08-C02-N08
title: 任务结束清理、跨任务候选门与 Shadow 验收
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Working Memory Cleanup Gate
  - 工作记忆 Shadow 验收
tags:
  - agent/memory
  - memory/testing
  - reliability/cleanup
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 任务结束清理、跨任务候选门与 Shadow 验收

## 一句话结论

任务终止时应冻结最终 working-state revision、撤销其后续投影资格、生成清理证据，并把可能跨任务有用的信息仅作为长期记忆候选交给 C07；上线前用离线与 shadow 回放证明约束不丢、错误不升级、跨任务不残留。

## 结束管线

```text
terminal(reason)
  → freeze(final_revision)
  → finalize consumption/decision evidence
  → classify task-local items
      ├─ discard_task_local
      ├─ retain_source_by_owner
      └─ emit_long_term_candidate
  → revoke_projection_eligibility
  → clear task-local material
  → cleanup_receipt
```

`emit_long_term_candidate` 只包含来源、主体、未来用途、证据等级和建议类型。它不能调用持久化成功，也不能绕过 C07 的效用、同意、敏感性、去重和策略裁决。

## Cleanup Receipt

```yaml
cleanup_id: clean_18
task_id: task_8f
final_revision: 19
terminal_reason: success_criteria_met
projection_access_revoked_at: 2026-09-02T10:30:00+08:00
task_local_items:
  cleared: [scratch_1, hypothesis_7]
  retained_by_other_owner: [message_3, trace_9]
long_term_candidates: [cand_21]
policy_version: cleanup.v2
status: completed
```

此 receipt 证明 task-local 清理动作，不证明 message、trace、checkpoint、缓存、长期记忆及派生索引已完成合规删除。完整删除传播归 C09/C13。

## 跨任务候选门

候选至少回答：

- 未来任务为什么需要？
- 主体/租户/用途是什么？
- 来源是 user_stated/observed/model_inferred/derived/verified 中哪类？
- 是否包含敏感、高影响、秘密或第三方信息？
- 有效期/复核/删除入口是什么？
- 是情景、语义、程序性候选，还是应丢弃/保持外部权威引用？

模型反思、总结和用户画像推断不能因“可能有用”升级为用户事实。程序性候选不能绕过正式 Skill/SOP 发布。

## 离线验收数据集

至少包含：

1. 长任务中的否定词、例外、数值/时间边界和多次目标修订；
2. 用户消息、工具结果、模型推断、verified receipt 的同内容不同来源对照；
3. 工具 partial/unknown、旧资源版本、错主体/租户和页面注入；
4. 必保集超过预算、旧 revision 并发更新、clear 后缓存残留；
5. 任务结束后的 task-local scratch、外部权威状态、可写长期候选和必须拒绝候选；
6. 同一 session 连续多个 task 及显式/非显式继承。

## Shadow 模式

```text
production task events
  ├─ current path → current state/projection/action
  └─ candidate C02 path
       → observation gate → canonical state → projection
       → shadow decision/cleanup/candidates (no real action, no real memory write)
```

Shadow 路径不得改变真实 prompt、工具参数、用户画像、长期记忆或外部副作用。即使“不向用户展示”，shadow 数据仍需主体/租户/用途隔离和最小化。

## 指标与分母

- **必要约束保留率**：分子为决策时仍以正确 revision 出现在 projection/render 的适用硬约束数；分母为该决策冻结的适用硬约束数；零分母 `not_applicable`。
- **无来源事实消费率**：分子为无法回到证据却驱动 shadow/真实决策的事实数；分母为被消费事实数。
- **错误升级率**：分子为 `model_inferred/derived/observed` 未经相应确认/核验却按权威事实使用的决策数；分母为消费这些等级的决策数。
- **跨任务残留率**：分子为新 task projection 含无继承 receipt 的旧 task 项的 projection 数；分母为被审计的新 task 首投影数。
- **清理证据完整率**：分子为 final revision、终态、撤销时点、分类结果和策略版本均可解析的 cleanup receipt 数；分母为终止 task 数。

目标值、样本窗和发布阈值均为 `policy/calibration_required`。跨主体泄漏、硬约束静默丢失或高风险无来源事实使用属于红线，不能与平均成功率加权抵消。

## 发布证据包

```yaml
working_state_schema_version: wm.v1
observation_projection_cleanup_policy_versions: ...
dataset_and_slice_versions: ...
model_template_tokenizer_tool_versions: ...
offline_results: ...
shadow_window_population_and_exclusions: ...
redline_failures: ...
known_unknowns: ...
disable_or_rollback_switch: ...
owners_and_approvals: ...
thresholds: calibration_required
```

C14 负责跨写入/召回/使用/泄露的完整评测和长期回归；本页只给 C02 的局部验收接口。

## 研究与厂商外推边界

- Baddeley 的工作记忆是人类认知模型，不证明 Agent Runtime 同构。
- Lost in the Middle 只说明其所测任务/模型/位置条件下的表现，不给所有系统的预算或 pin 策略。
- MemGPT 的虚拟上下文研究覆盖其文档分析和多会话聊天实验，不证明生产收益、SLA、安全或租户隔离。
- LangGraph/Anthropic 资料是实现/工程案例，不是跨厂商协议。

## 常见失败与排查

- **任务结束即全量写长期记忆**：检查是否有 C07 policy/commit receipt；没有则只能是 candidate。
- **清理等于删除声明**：逐 Owner 核对消息、trace、checkpoint、索引和派生物 receipt。
- **shadow 改变真实输出**：检查数据流和副作用开关是否物理隔离。
- **平均成功率掩盖红线**：按主体切换、风险、来源、预算、模型/模板版本分层。
- **只测应该记住**：补充不该接受、不该投影、不该继承、不该长期写入的负例。

## 验证清单

- [ ] terminal 后冻结 final revision 并撤销 projection eligibility。
- [ ] task-local 清理与长期删除证明分开。
- [ ] 长期信息只生成 candidate，不在 C02 提交。
- [ ] offline/shadow 覆盖来源、版本、过载、并发和跨任务负例。
- [ ] shadow 无真实 prompt、工具、画像、记忆和副作用影响。
- [ ] 论文/厂商案例未外推生产收益，数字阈值均有来源或标定状态。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：构建结束清理、跨任务候选和 shadow 对照实验。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：作为多轮/恢复实验对象，结果只适用于冻结版本和场景。
- [[P4-01-状态记忆与数据|企业平台]]：验证 Owner 级清理证据与红线门禁。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-010：记忆系统如何分别评测写入、召回、使用与泄露？|Q-K08-010]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]。

## 权威资料与事实边界

- [NIST AI RMF 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)（NIST AI 100-1，2023；核验：2026-09-02）：支撑上下文化测试、评估、验证与风险管理；不规定本文数据集、红线或阈值。
- [Lost in the Middle](https://arxiv.org/abs/2307.03172)（arXiv:2307.03172，2023；核验：2026-09-02）：支撑其长上下文位置实验结论；不提供生产验收门槛。
- [MemGPT](https://arxiv.org/abs/2310.08560)（arXiv:2310.08560，2023；核验：2026-09-02）：支撑虚拟上下文管理和论文中的两个实验域；不外推生产 SLA、安全、多租户或普适收益。

## 关联导航

[[K08-C02-N07-任务内更新消费清理与版本前置|上一页：局部更新]] · [[K08-C02-章节导读|章节导读]] · [[K08-C07-章节导读|长期写入策略]] · [[K08-C13-章节导读|隔离、隐私和合规]] · [[K08-C14-章节导读|完整记忆评测]] · [[K08-领域地图]]

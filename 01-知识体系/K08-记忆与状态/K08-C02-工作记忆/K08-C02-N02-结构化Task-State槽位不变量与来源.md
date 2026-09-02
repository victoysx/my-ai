---
id: K08-C02-N02
title: 结构化 Task State 槽位、不变量与来源
type: knowledge
domain: K08-记忆与状态
topic: 工作记忆
level: advanced
status: reviewed
aliases:
  - Structured Task State
  - 工作记忆槽位模型
tags:
  - agent/memory
  - memory/task-state
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 结构化 Task State 槽位、不变量与来源

## 一句话结论

工作记忆应把目标、硬约束、已接受事实与证据、进度、未决项和冲突拆成可独立版本化的槽位；一段自由文本摘要不能同时充当状态 Schema、来源证明和权威事实。

## 槽位模型

| 槽位 | 最小字段 | 更新规则 | 不能混入 |
|---|---|---|---|
| `objective` | intent、success_criteria、owner | 用户/任务 owner 显式修改 | 模型自创目标 |
| `hard_constraints` | value、scope、source、status | 替代必须保留 supersedes | “最好”“可能”类建议 |
| `accepted_facts` | proposition、evidence_ref、level、applicability | 经接受门增删，冲突不静默覆盖 | 未核验工具文本、模型猜测 |
| `progress` | done/current/pending、receipt_ref | 只按动作证据推进 | 仅凭模型说“已完成” |
| `open_questions` | question、blocking、owner | 回答后以 resolution 关闭 | 已证实事实 |
| `conflicts` | competing claims、sources、impact | 显式 resolve/defer/escalate | 把后一条直接覆盖前一条 |
| `provenance_index` | source_ref、digest、version、transform | 追加派生边并可回源 | 无来源自然语言 |
| `budgets/termination` | remaining、reserved、status、reason | 由 Runtime/策略更新 | 模型自行扩容 |

## 最小 Schema 示例

```yaml
task_id: task_8f
revision: 12
objective:
  intent: compare_two_specs
  success_criteria: [all_claims_cited, differences_classified]
hard_constraints:
  - id: hc_1
    value: official_sources_only
    source_ref: msg_3
    status: active
accepted_facts:
  - id: fact_9
    proposition: spec_a_version_is_2025_11_25
    evidence_ref: fetch_44
    evidence_level: observed
    applicability: {scope: spec_a, as_of: 2026-09-02}
progress: {done: [collect_a], current: collect_b, pending: [diff, review]}
open_questions: [{id: q_2, text: migration_required, blocking: true}]
conflicts: []
```

结构化不是把每个字段变成字符串。约束、事实和进度必须有不同更新权限与验证器；未知值用显式状态，不用空串表示。

## 三类不变量

1. **语义不变量**：任务目标、用户否定/例外、高风险确认载荷、输出格式硬约束。
2. **证据不变量**：事实必须能回到原消息、工具 receipt 或权威资源版本；派生摘要保留 `derived_from`。
3. **控制不变量**：terminal 状态不可被普通 observation 改回 active；预算不能由消费方自行增加；旧 revision 不能覆盖新 revision。

不变量清单由业务合同和风险策略生成。固定“所有任务 pin 前 10 条”没有通用依据，应写 `contract/policy/calibration_required`。

## 事实与推断隔离

```text
raw claim
  ├─ user_stated → user assertion candidate
  ├─ tool result → observed candidate
  ├─ model output → model_inferred/derived candidate
  └─ verifier receipt → verified candidate
acceptance policy → accepted_facts | hypothesis | rejected | conflict
```

工具结果不等于已验证事实：它可能过期、部分成功、来自错误主体或只说明协议成功。模型摘要/推断也不是权威事实；即使内容正确，也要保留来源等级。

## 最小可验证示例

工具返回 `{"status":"ok","order_status":"PAID"}`。系统应分别检查：

1. 结果是否属于目标订单与租户；
2. 工具执行是否 complete，还是 partial/unknown；
3. `order_status` 是否来自订单权威接口及哪个资源版本；
4. 当前任务是否获准使用；
5. 接受后写入 `accepted_facts`，同时保留 tool call/receipt 引用。

若只检查 JSON `status=ok` 并把“已支付”写进摘要，就把协议结果、业务事实和当前授权混为一体。

## 更新约束

- `objective/hard_constraints` 的删除必须有 owner、reason 和 supersedes；模型不得静默改写。
- `accepted_facts` 遇到冲突先进入 `conflicts`；跨任务冲突算法归 [[K08-C09-章节导读|C09]]。
- `progress.done` 需要动作/交付 receipt；工具返回 unknown 时状态留在 `pending_unknown`。
- `open_questions.blocking=true` 时，决策层不能假装有答案。
- 所有派生字段保存 transform/version，便于从原始证据重建。

## 常见失败与排查

- **目标漂移**：对比相邻 revision 的 objective 修改者和来源。
- **约束被摘要吞掉**：检查 hard constraint 是否独立于摘要，并比较 projection 清单。
- **事实没有证据**：沿 provenance_index 解析 source；不可达则降为 hypothesis/quarantine。
- **进度由自然语言推进**：检查 done 是否有 receipt；没有就回退为 pending。
- **冲突静默覆盖**：检查同 proposition 是否存在无 supersedes 的多值记录。

## 指标与分母

- **槽位完整率**：分子为适用必填槽位均可解析且具 owner/source 的 task revision 数；分母为进入 active 的 task revision 数；按 Schema 版本分层。
- **无来源事实消费率**：分子为决策时消费但无法解析 evidence_ref 的 accepted fact 数；分母为该批决策消费的 accepted fact 数。
- **静默约束改写数**：不存在合法 owner/supersedes 的硬约束变化事件数；按 task 去重报告，门槛由风险策略定义。

## 验证清单

- [ ] 目标、约束、事实、进度、未决和冲突不共用一个自由文本字段。
- [ ] 摘要、模型推断和工具结果不会自动进入 accepted facts。
- [ ] 每个 done 项有机器可读证据。
- [ ] 冲突可见，不以 last-write-wins 静默消失。
- [ ] 未校准数量/水位标 `contract/policy/calibration_required`。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：用固定轨迹比较自由文本摘要与结构化槽位的约束保留和可追溯性。
- [[P4-01-状态记忆与数据|P4 企业平台]]：验证业务事实、运行状态和工作记忆的 Owner 分离。
- 面试题：[[QB-K08-记忆与状态#Q-K08-002：长对话摘要怎样不丢失关键事实与约束？|Q-K08-002]]、[[QB-K08-记忆与状态#Q-K08-007：长任务检查点怎样保存可恢复的一致性切面？|Q-K08-007]]。

## 权威资料与事实边界

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 Entity/Activity/Agent、生成、派生和归属关系；槽位表与状态 Schema 是本文工程合同。
- [OpenTelemetry Traces](https://opentelemetry.io/docs/concepts/signals/traces/)（官方文档；核验：2026-09-02）：支撑用 trace/span/event/attributes 关联操作证据的观测背景；Trace 成功不等于业务命题已验证。

## 关联导航

[[K08-C02-N01-工作记忆对象边界与Task生命周期|上一页：对象边界]] · [[K08-C02-章节导读|章节导读]] · [[K08-C02-N03-Observation候选归一化来源校验与可见性|下一页：Observation 准入]] · [[K08-C01-N05-证据等级来源升级与事实边界|证据等级]] · [[K08-领域地图]]

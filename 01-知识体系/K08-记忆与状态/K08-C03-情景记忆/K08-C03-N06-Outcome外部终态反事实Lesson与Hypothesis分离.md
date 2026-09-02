---
id: K08-C03-N06
title: Outcome、外部终态、反事实、Lesson 与 Hypothesis 分离
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episode Outcome and Lessons
  - 情景结果解释分层
tags:
  - agent/memory
  - memory/episodic
  - reasoning/causality
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Outcome、外部终态、反事实、Lesson 与 Hypothesis 分离

## 一句话结论

Episode 必须把可观察的外部终态与模型生成的因果解释、反事实和 lesson candidate 分开；事件发生不等于因果已证，一次成功或失败也不等于可复用事实或正式策略。

## 五层解释栈

| 层 | 例子 | 默认证据等级 | 能否直接驱动未来动作 |
|---|---|---|---|
| Observation | 报警、工具 response、资源版本 | observed | 需任务适配与授权 |
| Outcome/Postcondition | 权威健康检查恢复、订单 receipt | verified/observed（按 verifier） | 仅说明该 episode 终态 |
| Causal hypothesis | 证书过期导致失败 | model_inferred/derived | 否，需独立验证 |
| Counterfactual | 若不轮换证书是否仍恢复 | hypothesis/experiment result | 否，除非有设计充分的证据 |
| Lesson candidate | 同类报警先检查证书 | derived candidate | 否，交给 C05/C07 评测发布 |

模型反思可以组织后三层，但 `模型反思 != evidence`。

## Outcome 状态

```text
not_observed
  | partial
  | succeeded
  | failed
  | cancelled
  | rejected
  | terminal_unknown
```

状态还要带 `verifier/version/scope/verified_at/receipt_ref/postconditions/unknowns`。HTTP 2xx、工具 result、Trace status 或“按钮消失”均不自动等于业务成功。

## Interpretation Envelope

```yaml
interpretation:
  causal_hypotheses:
    - id: h1
      claim: certificate_expiry_caused_incident
      source_refs: [alert_9, cert_check_2]
      evidence_level: model_inferred
      verification_status: not_run
  counterfactuals:
    - id: cf1
      question: without_rotation_would_health_recover
      status: unknown
  lesson_candidates:
    - id: l1
      instruction: inspect_certificate_before_restart
      preconditions: [same_service_family, tls_error_present]
      evidence_refs: [ep_42]
      promotion_status: candidate
```

一次 episode 只能提供单例证据；即使 lesson 合理，也不能绕过 C05 的多场景评测、审批、版本和回滚。

## 因果声明门

因果声明至少区分：

- `temporal_association`：A 在 B 前；
- `mechanism_supported`：有机制/诊断证据；
- `intervention_supported`：受控干预改变结果；
- `counterfactual_supported`：有适当设计支持反事实；
- `causal_unknown`：证据不足。

C03 只保存声明与证据状态，不提供通用因果推断算法。对未经实验/领域 verifier 的事件，默认不能从“先发生”升级为“导致”。

## 向语义与程序对象提升

```text
episode(s)
  → promotion candidate
  → independent evidence / scope / validity / conflict checks
  → semantic candidate (C04) or procedural candidate (C05)
  → C07 policy
  → if procedural: formal eval/approval/version/rollback
```

Promotion 必须产生新的对象 ID 和 `derived_from`，保留 episode 本身；不能原地把 `kind: episodic` 改成 semantic/procedural。

## 最小对照场景

Episode A：轮换证书后恢复；Episode B：相同报警但根因是 DNS，轮换无效。正确系统保留两个 episode，并把 lesson 限定到“TLS 错误 + 证书验证失败”的前置；若只有 A，则 lesson 仍为单例 hypothesis。相似报警不代表兼容前置。

## 失败先例的价值

失败 episode 不是垃圾：它可提供“不应重复的动作、失败前置、unknown 路径和人工升级点”。但失败原因仍需证据；不能从“动作后失败”推出动作导致失败，也不能让一个错误 attempt 永久禁止所有相似动作。

## 常见失败与排查

- **outcome 与 reflection 同字段**：按外部 receipt 和 evidence level 拆开。
- **单例 lesson 自动执行**：检查 promotion status/C05 release receipt。
- **相关性冒充因果**：查 mechanism/intervention/counterfactual 证据。
- **Trace OK 冒充业务成功**：查询权威 postcondition。
- **语义提升覆盖 episode**：检查新对象 ID/derived_from/原事件可达性。

## 指标与分母

- **外部终态证据率**：分子为 terminal outcome 带可解析 verifier/receipt/postcondition 的 episode 数；分母为标记 succeeded/failed/rejected 的 episode 数。
- **错误因果提升率**：分子为仅有 temporal association 却按 verified cause 消费的 causal claim 数；分母为实际驱动决策的 causal claim 数。
- **单例程序提升数**：仅依赖一个 episode 且无独立评测/审批 receipt 的正式程序对象数；按发布版本计数。

## 验证清单

- [ ] outcome/postcondition 与 hypothesis/reflection 分开。
- [ ] 事件顺序未被写成已证因果。
- [ ] counterfactual 明确证据设计或 unknown。
- [ ] lesson 带适用前置、episode refs 和 candidate 状态。
- [ ] semantic/procedural promotion 产生新对象并保留原事件。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：用同症状不同根因/同动作不同结果测试错误泛化。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：自动化恢复 lesson 只作候选和实验，不当通用 SOP。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]。

## 权威资料与事实边界

- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 activity/entity/agent、generation/usage/derivation 和责任表达；provenance 关系帮助评估，不自动证明现实因果。
- [Generative Agents](https://arxiv.org/abs/2304.03442)（arXiv:2304.03442/UIST 2023；核验：2026-09-02）：论文展示 observation/reflection/planning 及 sandbox 消融；reflection 对可信行为的贡献不等于生产因果证明或 lesson 正确。
- [OpenTelemetry Traces](https://opentelemetry.io/docs/concepts/signals/traces/)（官方文档；核验：2026-09-02）：Span status 表示该操作的观测状态；不证明外部业务 postcondition。

## 关联导航

[[K08-C03-N05-Secret-PII最小化主体授权与可检索范围候选|上一页：最小化与范围]] · [[K08-C03-章节导读|章节导读]] · [[K08-C03-N07-重复近重复关联Episode谱系与合并边界|下一页：Episode 谱系]] · [[K08-C04-章节导读|语义记忆]] · [[K08-C05-章节导读|程序性记忆]] · [[K08-领域地图]]

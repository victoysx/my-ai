---
id: K08-C03-N03
title: Episode Envelope：行动、结果、证据与治理字段
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episode Envelope
  - 情景记忆信封
tags:
  - agent/memory
  - memory/episodic
  - memory/schema
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Episode Envelope：行动、结果、证据与治理字段

## 一句话结论

可治理的 episode 必须把 actor、context、action、outcome、postcondition、evidence、provenance、validity、consent、retention 和 version 放在同一信封中；自然语言故事只是展示层，不能代替机器可判定字段。

## Episode Envelope

```yaml
episode_id: ep_42
kind: episodic
identity:
  subject: {tenant_id: t1, principal_id: u7}
  scene: {type: incident_response, resource: svc_a, environment: prod}
  boundary: {policy_version: incident.v3, trigger_ref: alert_9}
time:
  started_at: 2026-09-02T08:05:03+08:00
  ended_at: 2026-09-02T08:16:40+08:00
  observed_at: 2026-09-02T08:17:01+08:00
actors:
  - {actor_id: agent_2, role: diagnosis, delegation_ref: grant_4}
context:
  preconditions: [{claim: deployed_version=v4, evidence_ref: deploy_7}]
actions:
  - {action_id: a1, type: rotate_certificate, attempt_ref: call_8}
outcome:
  terminal: verified_recovered
  receipt_ref: healthcheck_12
  postconditions: [{claim: health=ok, evidence_ref: healthcheck_12}]
evidence:
  source_refs: [alert_9, trace_11, call_8, healthcheck_12]
  levels: [observed, verified]
interpretation:
  hypotheses: [{text: certificate_expiry_caused_failure, level: model_inferred}]
  lesson_candidates: []
governance:
  purpose: future_incident_precedent
  consent_or_basis_ref: policy_17
  retention: {policy_id: incident-retention, review_at: policy}
  deletion_key: del_ep_42
version: {revision: 1, derived_from: [trace_11], supersedes: null}
```

这是 C01 MemoryEnvelope 的情景类型扩展，不是 W3C、OpenTelemetry 或 CloudEvents 规定的标准 Schema。

## 字段职责

| 字段 | 回答的问题 | 缺失风险 |
|---|---|---|
| `identity/time` | 是哪个 episode、何时/何范围 | 串事件、旧先例冒充当前 |
| `actors/context` | 谁做什么、动作前提是什么 | 服务账号吞主体、迁移误用 |
| `actions` | 实际发出了哪些动作/attempt | 模型计划冒充执行 |
| `outcome/postconditions` | 外部终态及其证据是什么 | response/Trace 结束冒充业务成功 |
| `evidence/provenance` | 来自哪里、如何派生 | 反思/摘要冒充事实 |
| `interpretation` | 哪些只是 hypothesis/lesson/counterfactual | 单例泛化 |
| `governance` | 谁可为何用途保存/读取/删除 | 跨主体/用途泄漏 |
| `version` | 哪个修订、来源和替代关系 | 近重复漂移、静默覆盖 |

## 行动与结果分开

```text
planned_action ≠ attempted_action ≠ committed_effect ≠ observed_outcome ≠ verified_postcondition
```

Episode 要记录 attempt/receipt/unknown，不可把“Agent 决定重启”“调用返回 200”“Trace span OK”直接改写成“服务已恢复”。工具结果语义见 [[K07-C05-章节导读|K07-C05]]；本页只保留其证据引用。

## Validity 的局部含义

Episode 作为历史事件通常不会因当前世界变化而“从未发生”；变化的是：

- source 是否仍可访问/被撤回；
- episode 是否仍允许检索；
- 对当前任务是否兼容/有用；
- 派生的语义命题或 lesson 是否仍有效。

因此 `validity` 不应简单写一个 TTL。过期、撤回、冲突、tombstone 和删除传播归 C09，具体保留/法域归 C13。

## 最小可验证例子

同一动作有两个结果：API response 成功，但权威资源状态仍旧。Envelope 应记录 `attempted_action=response_ok`、`outcome.terminal=business_not_changed|unknown`，保留资源版本证据，并把“API 成功导致状态更新”留作被反驳的 hypothesis。

## Schema 演进接口

- Envelope 与 episode 内容分别版本化；
- 未识别字段保留但不参与自动决策；
- 旧记录缺 subject/evidence/governance 时进入 quarantine/只读迁移；
- 摘要、索引和 lesson 记录 `episode_id + revision`；
- Schema 可解析不等于 episode 真实、授权、可检索或适配当前任务。

## 常见失败与排查

- **故事文本无机器字段**：无法独立验证 actor/context/outcome，回源重建。
- **action 和 outcome 同字段**：按 attempt/receipt/postcondition 拆开。
- **hypothesis 写进 outcome**：检查 evidence level 和 verifier。
- **retention 写“永久”**：查业务/政策依据，无依据标 `calibration_required`。
- **版本变了索引不变**：检查索引/摘要的 episode revision 水位。

## 指标与分母

- **信封完整率**：分子为所有适用必填字段可解析且内部一致的 candidate 数；分母为到达 C07 策略门的 episode candidate 数；按 Schema/场景版本分层。
- **行动—结果混淆率**：分子为无 postcondition/receipt 却把 attempt 标为 outcome success 的 episode 数；分母为包含外部动作的 episode 数。
- **派生水位一致率**：分子为索引/摘要/lesson 引用当前允许 episode revision 的派生物数；分母为被审计派生物数。

## 验证清单

- [ ] actor、context、action、outcome、postcondition 独立可判定。
- [ ] evidence/source/transform 可回到原记录和版本。
- [ ] hypothesis/lesson 不混入 outcome。
- [ ] consent/retention/deletion key 是字段而非备注。
- [ ] Envelope 版本与摘要/索引版本可关联。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：同一轨迹生成完整/缺字段/错 outcome 三份 Envelope 回放。
- [[P4-01-状态记忆与数据|P4]]：把 episode envelope 与业务权威状态、Trace 分开存储。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-011：记忆压缩后怎样保留来源、时间和可撤销性？|Q-K08-011]]。

## 权威资料与事实边界

- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 Entity/Activity/Agent、generation/usage/derivation 和责任关系；完整 Episode Envelope 是领域扩展。
- [CloudEvents](https://cloudevents.io/)（v1.0.2；核验：2026-09-02）：支撑通用事件上下文 envelope 的工程背景；不定义 Agent episode、真实性、治理或 exactly-once。
- [OpenTelemetry Logs API](https://opentelemetry.io/docs/specs/otel/logs/api/)（OTel 1.60.0 页面；核验：2026-09-02）：支撑 LogRecord 可携 Timestamp、ObservedTimestamp、Context、Body、Attributes、EventName；这些字段不会自动构成 episode 或业务终态。

## 关联导航

[[K08-C03-N02-Episode身份主体场景边界时间与时态|上一页：身份与边界]] · [[K08-C03-章节导读|章节导读]] · [[K08-C03-N04-轨迹分段因果顺序来源指针与候选生成|下一页：轨迹分段]] · [[K08-C01-N04-记忆信封字段语义与最小数据契约|总信封]] · [[K08-领域地图]]

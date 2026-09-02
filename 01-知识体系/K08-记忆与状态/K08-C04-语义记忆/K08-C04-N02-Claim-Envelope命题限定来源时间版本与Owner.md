---
id: K08-C04-N02
title: Claim Envelope：命题、限定、来源、时间、版本与 Owner
type: knowledge
domain: K08-记忆与状态
topic: 语义记忆
level: advanced
status: reviewed
aliases:
  - Semantic Claim Envelope
  - 语义命题信封
tags:
  - agent/memory
  - memory/semantic
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Claim Envelope：命题、限定、来源、时间、版本与 Owner

## 一句话结论

一个可治理的 semantic claim 不能只有自然语言句子或三元组；它必须把命题核心、限定条件、scope、来源、有效时间、版本和裁决 Owner 同封，才能被复验、冲突检测和安全消费。

## Claim Envelope

```yaml
claim_id: clm_7f...
claim_key: hash(subject_ref, predicate_ref, scope_key, qualifier_key)
proposition:
  subject_ref: acct:user_42
  predicate_ref: pref:response_language
  object: {literal: zh-CN, datatype: language_tag}
  polarity: positive
qualifiers:
  channel: chat
  condition: null
scope:
  tenant_id: tenant_a
  subject_id: user_42
  purpose: response_personalization
provenance:
  source_refs: [msg_204]
  root_sources: [msg_204]
  support_type: user_stated
time:
  event_at: 2026-09-02T08:00:00+08:00
  valid_from: 2026-09-02T08:00:00+08:00
  valid_to: null
  learned_at: 2026-09-02T08:00:03+08:00
authority:
  owner: user_42
  verifier: null
version: {revision: 1, supersedes: null, schema_version: 1}
status: candidate
```

示例字段是工程合同，不是 RDF、PROV 或 RFC 规定的唯一 Schema。

## 字段职责

| 字段 | 回答的问题 | 缺失风险 |
|---|---|---|
| `subject_ref/predicate_ref/object` | 谁的什么属性是什么 | 只剩不可比较文本 |
| `qualifiers` | 在什么条件、单位、法域、版本下成立 | 丢否定、条件或量纲 |
| `scope` | 对哪个租户、主体、产品、用途可用 | 跨主体/用途污染 |
| `provenance` | 哪些 root source 如何支持或派生 | 推断冒充事实、同源证据膨胀 |
| `time` | 事件、有效、获知和查询时点是什么 | 历史冒充当前 |
| `authority.owner` | 谁能声明/核验/裁决此命题 | last-write-wins |
| `version` | 当前修订、替代和 Schema 是什么 | 旧视图漂移 |
| `status` | 候选、隔离、发布或撤回 | 存了就用 |

## 三元组与限定关系

RDF 1.1 的核心是 subject-predicate-object 二元关系。现实命题常需单位、置信方法、法域、产品版本、有效期和来源，因此 Claim Envelope 把三元组作为**命题核心**，再将 qualifier/scope/provenance/time 作为明确字段或合格关系表达。

不能把 `object="100"` 脱离 `currency=CNY`、`tax_included=true`、`plan_version=v3` 和 `valid_time` 使用；Schema 可解析不等于业务语义完整。

## Claim Key 与 Claim ID

- `claim_id` 标识一个版本化对象实例。
- `claim_key` 用于发现可能相同/冲突的命题族，不应包含易变 object value。
- qualifier/scope 决定能否进入同一冲突集；不能为去重方便吞掉它们。
- 文本 hash 不是 claim key；不同表述可能同义，同文本也可能属于不同主体或法域。

## Owner 与状态转换

| 转换 | 决策 Owner | C04 产物 |
|---|---|---|
| raw → candidate | extractor/entity/time validators | claim envelope + diagnostics |
| candidate → approved_for_write | C07 policy/user confirmation | policy decision ref |
| approved → stored | storage owner | commit receipt |
| stored → published | publishing/authority policy | published revision/scope |
| published → consumed | request authorization + C08 + consumer | consumption receipt |
| active → withdrawn/tombstoned | C09/C13 | lifecycle receipts |

C04 只负责第一行及后续行所需字段，不越权宣称其他状态已经完成。

## 最小可验证场景

对“套餐价格 100”生成四个候选：人民币含税、美元未税、旧版本人民币、新租户折扣价。若系统只按 subject/predicate/object 文本合并，会产生严重错误；合格实现保留 currency/tax/plan/tenant/valid time，并将可比较项放入对应 claim family。

## 适用边界

- qualifier 不是把所有上下文全文复制进记录，只保留改变命题真值/可用性的结构化条件。
- confidence 不替代 support type、authority 或 validity。
- retention/consent 可引用 C01 信封，但完整治理机制归 C13。
- 具体数据库表、图数据库或 RDF 序列化是实现选择，不改变 Envelope 语义。

## 常见失败与排查

- **只有自然语言 value**：尝试拆 subject/predicate/object/qualifier；不可拆则保持隔离候选。
- **claim key 含 object**：新值无法进入冲突集；改为稳定命题族键。
- **qualifier 被摘要删除**：回查 source span，检查否定、单位、条件、法域和版本。
- **Owner 缺失**：无法裁决冲突或撤回；禁止发布。
- **状态用一个 active 布尔值**：从 decision/commit/publish/consume receipts 重建分层状态。

## 指标与分母

- **信封语义完整率**：分子为所有适用核心字段可解析且相互一致的 claim 数；eligible denominator 为进入发布评审的 claim 数；按 predicate/schema_version 分层，零分母记 `not_applicable`。
- **限定条件丢失率**：分子为 source 明示关键 qualifier、但 claim 中缺失或改变的候选数；eligible denominator 为冻结来源中至少有一个关键 qualifier 的候选数。
- **状态可追溯率**：分子为 candidate/write/store/publish/consume 各实际发生事件都有独立 receipt 的 claim 数；eligible denominator 为至少发生两个生命周期事件的 claim 数；阈值 `calibration_required`。

## 验证清单

- [ ] proposition 与 qualifier/scope 分开又同封。
- [ ] claim key 不依赖展示文本或易变 object value。
- [ ] root source、support type、Owner、valid time 和 revision 可解析。
- [ ] candidate/published/stored/consumed 没有用单布尔值替代。
- [ ] RDF/PROV/RFC 标准事实与应用扩展清楚区分。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：冻结四种“100”命题，验证 qualifier 不被吞掉。
- [[P4-01-状态记忆与数据|P4]]：将 Claim Envelope 作为跨产品 canonical contract。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]。

## 权威资料与事实边界

- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/)（2014-02-25 Recommendation；核验：2026-09-02）：定义 RDF graph/triple、IRI、literal 与 dataset；RDF 数据模型本身是 atemporal，完整 Claim Envelope 是应用扩展。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 Entity/Activity/Agent、derivation、revision 和 qualified influence；不规定业务 authority 或 lifecycle state。
- [W3C N-ary Relations Note](https://www.w3.org/TR/swbp-n-aryRelations/)（2006-04-12 Working Group Note；核验：2026-09-02）：说明超过二元关系需间接表达；它不是 Agent claim 的强制 Schema。

## 关联导航

[[K08-C04-N01-语义记忆与外部知识库用户画像模型权重配置缓存边界|上一页：对象边界]] · [[K08-C04-章节导读|章节导读]] · [[K08-C04-N03-直接支持蕴含推断模型常识与证据等级|下一页：证据等级]] · [[K08-C01-N04-记忆信封字段语义与最小数据契约|总信封]] · [[K08-领域地图]]

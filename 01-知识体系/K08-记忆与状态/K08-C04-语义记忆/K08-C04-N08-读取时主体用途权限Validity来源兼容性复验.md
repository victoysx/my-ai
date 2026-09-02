---
id: K08-C04-N08
title: 读取时主体、用途、权限、Validity、来源与兼容性复验
type: knowledge
domain: K08-记忆与状态
topic: 语义记忆
level: advanced
status: reviewed
aliases:
  - Semantic Claim Consumption Validation
  - 语义命题读取复验
tags:
  - agent/memory
  - memory/revalidation
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 读取时主体、用途、权限、Validity、来源与兼容性复验

## 一句话结论

semantic claim 被检索命中后仍只是候选；消费前必须以当前请求绑定主体、租户、用途、权限、as-of、来源状态、实体/Schema 兼容和冲突状态，任何关键项 unknown 都不能被相似度或历史发布状态掩盖。

## Retrieval 与 Consumption 分离

```text
C08 retrieve/rank → candidate claims
  → bind current request context
  → authorize(subject, tenant, purpose, resource)
  → check validity/as_of/watermark
  → check source/revision/conflict
  → check entity/schema/product compatibility
  → consume | historical_only | verify | clarify | abstain
```

C08 负责如何召回和排序；C04 只定义 claim 在进入回答、规划或动作前需要通过的语义复验接口。

## Revalidation Request

```yaml
request_context:
  principal: user_42
  tenant: tenant_a
  purpose: answer_current_price
  as_of: 2026-09-02T11:00:00+08:00
  allowed_watermark: claim_rev_88
  product_version: plan_v3
claim_ref: {claim_id: clm_7, revision: 4}
checks:
  subject_scope: pending
  authorization: pending
  validity: pending
  source_status: pending
  conflict_status: pending
  compatibility: pending
```

复验结果要带 `reason_codes + checked_versions + checked_at`，而不是只返回 `valid=true`。

## 六个硬检查

| 检查 | 通过条件 | 失败/Unknown 动作 |
|---|---|---|
| 主体/租户 | claim scope 与请求绑定主体一致 | deny/abstain |
| 用途/权限 | 当前 policy 明确允许该 purpose/action | deny；不靠排名降权 |
| Validity | as-of 在有效区间且 revision 不超水位 | historical/verify/unknown |
| 来源 | source 存在、版本匹配、未撤回且支持关系可解析 | quarantine/verify |
| 冲突 | 无 open conflict，或请求明确允许展示冲突 | clarify/show conflict |
| 兼容性 | entity/schema/unit/product/tool version 与当前任务匹配 | migrate/convert/abstain |

权限是硬门，不能通过低分软过滤；同理，当前命中不等于当前有效。

## 来源复验深度按风险变化

低风险展示可检查 source status/revision；价格、权限、余额、合规等高影响命题应实时或近实时查询权威 Owner。没有实测基线时不设通用复验间隔，按 predicate/risk/source contract 标 `calibration_required`。

## Consumed Receipt

```yaml
decision_id: d_...
claim_id: clm_7
claim_revision: 4
request_scope_hash: ...
revalidation_receipt: rv_...
use: cited_in_answer|planning_input|action_precondition
outcome: consumed|abstained|historical_only
```

该 receipt 让 C14 区分“存错、召回错、复验错、模型没用或错误使用”。

## 最小可验证场景

同一条“默认语言为中文”claim 在用户全局对话中可用，但项目 scope 强制英文；另一个租户有同文本 claim。检索可能同时命中三条，消费门必须先做租户/主体/用途硬过滤，再按项目 scope 判断适用性；不能让向量相似度决定权限或配置优先级。

## 适用边界

- C04 不实现 ANN、BM25、reranker、top-k 或预算，这些归 C08/K06。
- C13 实现认证、授权和多租户隔离；C04 只规定 claim 必须接收判定结果。
- C09 维护 source/claim 状态和传播；C04 不修复陈旧副本。
- 复验成功只在本次请求、时点和版本成立，不能外推未来请求。

## 常见失败与排查

- **published 就直接用**：检查本次 revalidation receipt；缺失即无法证明可消费。
- **ACL 用负分**：查看召回前/后的候选集合；越权项不应进入可排序集合。
- **当前命中即当前有效**：核对 as-of、valid time、watermark 和 source version。
- **open conflict 被静默选一条**：检查 conflict status 与 consumer reason。
- **产品/单位版本不匹配**：对照 qualifier/schema/product version，拒绝隐式转换。

## 指标与分母

- **消费前复验覆盖率**：分子为六项适用检查都有判定和 receipt 的 claim consumptions 数；eligible denominator 为全部实际消费 semantic claim 的决策数；零分母记 `not_applicable`。
- **越权消费率**：分子为主体/租户/用途/权限任一不匹配却被回答引用或驱动作的决策数；eligible denominator 为身份和授权真值可判定且消费 claim 的决策数。
- **陈旧/不兼容消费率**：分子为 validity/source/conflict/compatibility 未通过却被消费的决策数；eligible denominator 为相关检查可判定且消费 claim 的决策数；各 reason 分层。

## 验证清单

- [ ] retrieval candidate 与 consumed claim 有独立记录。
- [ ] 主体、租户、用途和权限是硬过滤。
- [ ] as-of、source revision、conflict 和 compatibility 在消费前复验。
- [ ] unknown 导向 verify/clarify/abstain，而不是默认允许。
- [ ] consumed receipt 能定位具体 claim revision 和请求 scope。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：让跨租户同文本、项目 scope 和旧版本同时命中，验证消费门。
- [[P4-01-状态记忆与数据|P4]]：建设 policy/source/entity/version revalidation service 与消费审计。
- 面试题：[[QB-K08-记忆与状态#Q-K08-004：长期记忆怎样检索、排序并限制干扰？|Q-K08-004]]、[[QB-K08-记忆与状态#Q-K08-009：多租户记忆怎样证明隔离和删除完成？|Q-K08-009]]。

## 权威资料与事实边界

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 claim/source/revision/derivation 的可追溯关系；不提供授权或消费决策。
- [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) 与 [RFC 9557](https://www.rfc-editor.org/rfc/rfc9557)（Standards Track；核验：2026-09-02）：支撑 timestamp/offset/time-zone 表达；不定义业务 validity 或复验间隔。
- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework)（官方页标正在修订；核验：2026-09-02）：支撑上下文化风险管理、测试和监测；六项检查是本文工程合同。

## 关联导航

[[K08-C04-N07-摘要反思画像推断统计结论与Semantic-Fact提升边界|上一页：提升边界]] · [[K08-C04-章节导读|章节导读]] · [[K08-C04-N09-Offline-Shadow事实支持陈旧冲突泄露提升发布门禁|下一页：Offline 与 Shadow]] · [[K08-C08-章节导读|检索和排序]] · [[K08-C13-章节导读|隔离与隐私]] · [[K08-领域地图]]

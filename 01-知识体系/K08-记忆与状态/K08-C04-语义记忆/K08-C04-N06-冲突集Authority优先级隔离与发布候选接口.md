---
id: K08-C04-N06
title: 冲突集、Authority、优先级、隔离与发布候选接口
type: knowledge
domain: K08-记忆与状态
topic: 语义记忆
level: advanced
status: reviewed
aliases:
  - Semantic Claim Conflict Set
  - 语义命题冲突候选
tags:
  - agent/memory
  - memory/conflict
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 冲突集、Authority、优先级、隔离与发布候选接口

## 一句话结论

互斥或范围未厘清的 semantic claims 应进入显式冲突集，按命题 Owner、scope、valid time、来源和裁决策略生成发布候选；冲突不是字符串不同，更不能由最后写入者自动解决。

## 先判“是否真冲突”

两个 claim 只有在 subject、predicate、scope、qualifier 和 valid time 可比较，且其值不能同时成立时，才构成真实冲突。以下常见情况不是冲突：

- 不同项目 scope 的输出语言；
- 不同时间区间的价格；
- 总部政策与地区例外在法域 qualifier 上不同；
- 一个 claim 描述用户偏好，另一个描述项目强制配置；
- 来源只是不完整，尚未支持互斥值。

范围未知时先标 `possible_conflict`，不要为减少集合而吞掉 qualifier。

## Conflict Set

```yaml
conflict_set_id: cs_...
claim_family: {subject: ..., predicate: ..., scope_key: ..., qualifier_key: ...}
members:
  - {claim_id: clm_1, revision: 2, authority: user_stated}
  - {claim_id: clm_2, revision: 4, authority: model_inferred}
relation: mutually_exclusive
status: open|quarantined|resolution_candidate|closed|unknown
resolution_candidate:
  selected: clm_1
  reason_codes: [owner_match, scope_match]
  policy_version: conflict-policy-5
  decided_by: memory-policy
```

C04 可以生成 `resolution_candidate`，但 C09 才负责更新版本、关闭冲突、撤回旧 claim 和传播结果。

## Authority 不是全局分数

Authority 按命题类型确定：

| 命题 | 优先核验 Owner | 典型低权威来源 |
|---|---|---|
| 用户主观偏好 | 已绑定主体的用户当前明确选择 | 模型画像推断 |
| 订单/余额/权限 | 业务权威系统与授权快照 | 聊天陈述、旧缓存 |
| 项目配置 | 当前控制面配置版本 | 用户全局偏好、历史摘要 |
| 外部法规/产品政策 | 适用法域/产品的官方版本与专业复核 | 模型 prior、转载 |
| 派生统计 | 冻结数据集、算法和 verifier | 无 lineage 的自然语言结论 |

这不是跨业务通用排序。具体 `authority_policy` 必须按 predicate/scope/version 配置并审计。

## 隔离和发布候选

```text
conflict_detected
  → normalize scope/time/entity
  → split false conflicts
  → compare authority policy and evidence
  → resolution_candidate OR quarantine/clarify/verify
  → C07 write/publish policy
  → C09 version and propagation
```

当高影响命题、authority 不明确、时间重叠或来源撤回时，默认输出 `quarantined_conflict`；“选一个更像的”不是合格终态。

## Last-Write-Wins 为什么危险

最后到达可能是旧设备的迟到事件、低权威模型推断、重放消息或攻击性写入。learned_at 只能说明系统何时收到，不能替代 valid time 和 authority。即使选择结果恰好正确，没有 reason/policy/receipt 也不可审计。

## 最小可验证场景

用户明确选择中文；模型根据近期英文对话推断其偏好英文；项目配置要求英文。三条 claim 应分别属于全局用户偏好、模型推断候选和项目强制 scope。项目任务应用项目配置，不应把用户偏好改写成英文；模型推断不覆盖用户陈述。

## 适用边界

- C04 定义冲突检测输入、集合、authority 接口、隔离和 resolution candidate。
- C07 决定候选是否允许写入/发布；C09 实现版本链、裁决、撤回、tombstone 和传播。
- C13 决定谁有权查看/裁决；C04 不制定组织法务政策。
- 冲突集不是用来隐藏不确定性；下游可收到 `conflicted/unknown` 并 abstain。

## 常见失败与排查

- **不同文本都当冲突**：先对齐实体、scope、qualifier 和 time。
- **last-write-wins**：检查迟到事件、authority 和 valid time，重开 conflict set。
- **全局 authority 分数**：按 predicate/Owner 重放反例，拆成领域策略。
- **隔离后仍被索引**：检查 published view 与 C08 candidate filter。
- **裁决无 reason**：缺 policy/version/decider/receipt 时恢复为 open。

## 指标与分母

- **真实冲突检测召回率**：分子为检测到的冻结真实冲突对数；eligible denominator 为实体/scope/time 真值可裁决且不可同时成立的冲突对总数；零分母记 `not_applicable`。
- **假冲突率**：分子为复核后可由 scope/qualifier/time 分离的冲突集数；eligible denominator 为进入冲突处理的集合数。
- **静默裁决率**：分子为互斥 claim 中只有单值对外可用且无 resolution reason/policy/receipt 的集合数；eligible denominator 为已对外产生单值的真实冲突集合数。

## 验证清单

- [ ] 冲突前先比较实体、scope、qualifier 和 valid time。
- [ ] authority 按 predicate/Owner 解释，不是全局置信分数。
- [ ] last-write-wins 不作为默认事实裁决。
- [ ] open/quarantined conflict 不进入普通 published view。
- [ ] C04 只生成 resolution candidate，不冒充 C09 已完成传播。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：注入迟到低权威 claim 和不同 scope 的假冲突。
- [[P4-01-状态记忆与数据|P4]]：维护 predicate authority policy 与 conflict registry。
- 面试题：[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]、[[QB-K08-记忆与状态#Q-K08-012：多个会话同时写用户记忆时如何处理冲突？|Q-K08-012]]。

## 权威资料与事实边界

- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/#entailment)（2014-02-25 Recommendation；核验：2026-09-02）：定义 graph inconsistency/entailment 的形式背景；业务 conflict family 与 authority policy 是工程扩展。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 attribution、revision、primary source 和 derivation 表达；不提供“哪个来源更权威”的通用排序。
- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework)（官方页标正在修订；核验：2026-09-02）：支撑可追溯、上下文化风险管理和 TEVV 背景；不规定冲突阈值。

## 关联导航

[[K08-C04-N05-Event-Valid-Transaction-AsOf时间与当前历史Unknown|上一页：命题时间]] · [[K08-C04-章节导读|章节导读]] · [[K08-C04-N07-摘要反思画像推断统计结论与Semantic-Fact提升边界|下一页：提升边界]] · [[K08-C09-章节导读|更新、遗忘和冲突]] · [[K08-领域地图]]

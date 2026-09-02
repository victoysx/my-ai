---
id: K08-C03-N07
title: 重复、近重复、关联 Episode 的谱系与合并边界
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episode Lineage and Dedup Boundary
  - 情景记忆谱系
tags:
  - agent/memory
  - memory/episodic
  - data/lineage
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 重复、近重复、关联 Episode 的谱系与合并边界

## 一句话结论

重复、近重复和关联 episode 应通过谱系边连接并保留各自原事件、主体、时间和结果；只有确定为同一源事件的重复表示才可折叠视图，不能为节省空间把相似先例合并成虚构的“平均事件”。

## 四类关系

| 关系 | 定义 | 处理 | 不代表 |
|---|---|---|---|
| `same_source_duplicate` | 同一 root event/receipt 的重复摄取或重复表示 | 可选 canonical view，保留 ingest records | 多份独立证据 |
| `near_duplicate` | 主体/场景/动作/结果高度相近但 root events 不同 | 保留各 episode，建立 similarity edge | 同一事件或同一因果 |
| `related_to` | 存在业务、时间、资源或因果候选联系 | 带 relation reason/source | 可合并 |
| `derived_summary_of` | 摘要/案例/lesson 由 episode 生成 | 保留 transform/version | 原始事件可删除 |

## Episode Lineage Graph

```text
raw events e1,e2 ─→ episode ep1
raw events e3    ─→ episode ep2
ep1 ─near_duplicate(score, model_version)→ ep2
ep1,ep2 ─derived_from→ lesson_candidate l1
ep1 ─derived_summary_of← summary s1
```

相似度是模型/特征/阈值版本下的工程信号，不是身份。分数阈值没有目标基线时写 `calibration_required`。

## 身份与去重键

优先使用强标识：业务 event ID、receipt ID、trace+span ID、source digest、主体/资源/场景/时间边界。仅当这些共同指向同一 root event，才可标 `same_source_duplicate`。

文本 embedding、标题、症状或动作相同只能提出 `near_duplicate`；同一错误消息可能来自不同租户、版本、根因和 outcome。

## 合并边界

允许合并的是**视图或索引入口**，不是原 episode 事实：

```yaml
episode_view:
  canonical_view_id: epv_9
  members: [ep1, ep1_duplicate_ingest]
  relation: same_source_duplicate
  evidence_roots: [business_event_41]
  merge_policy_version: dedup.v3
```

近重复集合可生成 cluster，但 cluster 只用于浏览/候选召回；每个成员的 actor/context/action/outcome/evidence/retention 独立存在。

## 为什么必须保留原事件

- 不同 episode 可能后来出现不同终态或根因；
- 同一模式的失败/成功分布是后续 lesson 评测的证据；
- 撤回/删除/法域/主体范围可能不同；
- 摘要或 cluster 可能丢失否定、例外和版本信息；
- 语义/程序提升需要计算 root evidence 独立性。

摘要不等于原始证据；删除 cluster/summary 也不等于成员/派生物删除完成。

## 最小可验证例子

三条“证书错误”episode：A 与 A' 是同一 receipt 重复摄取；B 是另一服务同症状但 DNS 根因。系统可把 A/A' 归一个 canonical view，独立证据数仍为一；B 只连 near_duplicate，不能合并 outcome 或用于“两个证书案例”的证据计数。

## 与 C09/C10 的边界

C03 定义局部关系、root source 独立性和保留原事件原则；C09 才负责跨版本冲突、过期、撤回、tombstone 与删除传播；C10 负责摘要/压缩保真和回源。C03 不实现全域 union、冲突裁决或级联删除。

## 常见失败与排查

- **按文本 hash 合并**：检查主体、资源、root source 和 boundary。
- **近重复 cluster 冒充一个事件**：查看成员 outcome/context 是否被覆盖。
- **重复摄取算多源**：沿 derived_from 去重到 root event。
- **删除 summary 后声称完成删除**：枚举成员、索引和派生物 Owner 状态。
- **相似阈值写固定常数**：查目标数据、模型版本和校准证据。

## 指标与分母

- **错误合并率**：分子为不同 root event/主体/终态被标 same_source_duplicate 的 episode 对数；分母为完成身份裁决的合并对数。
- **独立证据高估率**：分子为同一 root event 的重复/摘要被计为独立支持的提升裁决数；分母为使用多 episode 支持的提升裁决数。
- **谱系可达率**：分子为 cluster/summary/lesson 能遍历到全部登记 root source 的派生物数；分母为被审计派生物数。

## 验证清单

- [ ] duplicate、near_duplicate、related、derived 四类关系分开。
- [ ] 相似度不作为 episode identity。
- [ ] 只折叠视图，不覆盖成员 actor/context/outcome。
- [ ] 独立证据按 root source 去重。
- [ ] 原 episode 与派生物版本/删除入口可遍历。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：注入重复 receipt、同症状异根因和同事件不同摘要。
- [[P4-01-状态记忆与数据|P4]]：构建 episode lineage graph 与 root evidence 计数。
- 面试题：[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]、[[QB-K08-记忆与状态#Q-K08-012：多个会话同时写用户记忆时如何处理冲突？|Q-K08-012]]。

## 权威资料与事实边界

- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 derivation、alternate、specialization、collections 和 provenance bundles 的建模背景；本文四类 episode 关系与合并策略是领域扩展。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑可交换的 provenance 图；图关系不验证身份、真实性或相似度阈值。

## 关联导航

[[K08-C03-N06-Outcome外部终态反事实Lesson与Hypothesis分离|上一页：结果与解释]] · [[K08-C03-章节导读|章节导读]] · [[K08-C03-N08-Episode使用价值失败先例过期撤回与章节交接|下一页：价值与交接]] · [[K08-C09-章节导读|冲突与遗忘]] · [[K08-C10-章节导读|摘要与压缩]] · [[K08-领域地图]]

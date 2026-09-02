---
id: K08-C03-N08
title: Episode 使用价值、失败先例、过期撤回与章节交接
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episode Value and Handoff
  - 情景记忆维护交接
tags:
  - agent/memory
  - memory/episodic
  - memory/lifecycle
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Episode 使用价值、失败先例、过期撤回与章节交接

## 一句话结论

C03 只为 episode 候选表达未来使用价值、失败信息、过期/撤回信号和交接字段；是否写入、如何检索排序、何时遗忘删除分别由 C07、C08、C09 决定，C03 不能用自定义分数直接发布或召回。

## 使用价值不是“成功案例分数”

Episode 的潜在价值至少来自：

- 复现关键上下文或决定性前置；
- 提供已验证的 outcome/postcondition；
- 暴露失败动作、unknown 路径或人工升级点；
- 覆盖罕见但高风险场景；
- 为语义/程序候选提供独立 root evidence；
- 支持审计、解释或用户纠错。

成功、最近、长文本或高模型 importance 分不天然更有价值。失败先例也不能因为失败就自动长期保存；仍需必要性、治理和未来用途。

## Value Evidence Candidate

```yaml
value_candidate:
  episode_id: ep_42
  future_use_cases: [incident_precedent]
  unique_context: [service_version_v4, tls_error]
  outcome_evidence: healthcheck_12
  failure_information: [restart_did_not_change_state]
  risk_slice: rare_high_impact
  root_evidence_count: 1
  scoring_features_version: episode-value.v2
  decision: undecided
```

字段只是交给 C07 的可解释输入。权重、阈值、去重和敏感准入由 C07 定义；无基线值写 `calibration_required`。

## 失败先例合同

失败 episode 应记录：

- 前置条件和适用范围；
- attempted action 与失败/unknown postcondition；
- 已排除/未排除的 hypothesis；
- 是否产生副作用、补偿或人工接管；
- 下一次应检查什么，而不是直接禁止什么；
- evidence gaps 和当前不可泛化范围。

“这次失败”不能自动升级为“这个动作永远失败”，更不能直接生成组织级 SOP。

## 过期、撤回和删除候选

```text
source withdrawn / consent changed / purpose ended / evidence invalidated
  → episode maintenance candidate
  → mark reason + source + detected_at
  → C09 decide expire/conflict/tombstone/delete propagation
  → C13 apply privacy/compliance controls
```

C03 可以标 `use_blocked_pending_review`，避免有问题 episode 继续作为先例；它不能声称所有索引/缓存/摘要/lesson 已删除。删除候选不等于全派生物删除完成。

## 向 C07 的交接

至少传递：Envelope、source graph、minimization manifest、future use、evidence levels、root evidence count、sensitivity、consent/basis candidate、retention/deletion keys、duplicates/related edges、unknowns。

返回状态必须区分 `stored/discarded/needs_confirmation/failed/unknown`，并由 C01 生命周期记录；C03 不把 candidate creation 当成功写入。

## 向 C08 的交接

C03 只提供可过滤字段：tenant/subject/purpose/scene/time/resource/outcome/actor、source handles 和兼容性特征。C08 决定 candidate generation、ranking、top-k 和预算。召回相似 episode 后仍要检查当前主体、资源版本、前置条件、授权和 outcome 适用性。

## 向 C09 的交接

C03 提供 episode revision、root sources、duplicate/related/derived graph、validity/withdrawal candidates 和 deletion key。C09 决定冲突、过期、撤回、遗忘、tombstone、视图水位和级联状态。

## 最小交接场景

某失败 episode 同时具有罕见价值和 PII：

1. C03 生成最小化后的候选和受控 source refs；
2. C07 可因无授权拒写，不能用价值分越过治理门；
3. 若写入，C08 检索先做 tenant/subject/purpose 硬过滤；
4. 源撤回时 C09 传播维护状态；
5. C03 仍保留候选/交接 receipt 用于定位首个决策点。

## 常见失败与排查

- **importance 分直接决定写入**：检查 C07 policy receipt 是否存在。
- **只保存成功 episode**：评测失败/unknown/人工接管覆盖。
- **相似即适用**：比较当前 preconditions/resource version/outcome scope。
- **撤回只降 ranking**：治理/撤回硬门不能变成软分数。
- **删除候选即完成**：查询 C09/C13 各派生 Owner 状态。

## 指标与分母

- **失败先例结构完整率**：分子为前置、attempt、outcome/evidence、unknown 和适用边界均可判定的失败 episode candidate 数；分母为进入 C07 的失败/unknown candidate 数。
- **越权价值放行率**：分子为因高价值/相似度越过主体、用途、同意硬门的处理数；分母为触发任一治理拒绝条件的高价值候选数。
- **维护候选交接完整率**：分子为 reason/source/revision/deletion graph refs 可解析的过期/撤回候选数；分母为检测到维护信号的 episode 数。

## 验证清单

- [ ] value candidate 不等于写入 decision。
- [ ] 失败/unknown episode 有结构化价值和适用边界。
- [ ] 相似召回之后仍检查当前前置条件。
- [ ] 过期/撤回是 C09 交接，不静默降权。
- [ ] 删除候选不冒充派生物删除完成。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：比较成功、失败、unknown 和高敏感 episode 的策略输入。
- [[P4-01-状态记忆与数据|P4]]：验证 C03→C07/C08/C09 接口与状态 receipt。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]。

## 权威资料与事实边界

- [Generative Agents](https://arxiv.org/abs/2304.03442)（arXiv:2304.03442/UIST 2023；核验：2026-09-02）：论文使用 recency/importance/relevance 组合检索并在 sandbox 评估可信行为；不提供生产写入/排序阈值或安全保证。
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 provenance、derivation、responsibility 和 collections；不决定 episode 价值、保留或召回排序。
- [NIST Privacy Framework 1.0](https://www.nist.gov/privacy-framework/privacy-framework)（2020-01 final；核验：2026-09-02）：支撑按组织上下文管理隐私风险；不提供写入价值、保留天数或删除完成阈值。

## 关联导航

[[K08-C03-N07-重复近重复关联Episode谱系与合并边界|上一页：Episode 谱系]] · [[K08-C03-章节导读|章节导读]] · [[K08-C03-N09-离线Shadow重建迁移泛化泄露与提升门禁|下一页：离线与 Shadow]] · [[K08-C07-章节导读|写入策略]] · [[K08-C08-章节导读|检索排序]] · [[K08-C09-章节导读|更新遗忘冲突]] · [[K08-领域地图]]

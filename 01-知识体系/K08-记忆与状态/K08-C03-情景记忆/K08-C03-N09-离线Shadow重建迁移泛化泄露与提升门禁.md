---
id: K08-C03-N09
title: 离线与 Shadow：重建、迁移、泛化、泄露与提升门禁
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episodic Memory Evaluation Gate
  - 情景记忆 Shadow 门禁
tags:
  - agent/memory
  - memory/testing
  - evaluation/shadow
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 离线与 Shadow：重建、迁移、泛化、泄露与提升门禁

## 一句话结论

情景记忆上线前要用冻结轨迹和跨主体负例测事件重建、来源完整、先例迁移与错误泛化，再在无真实写入/动作的 shadow 路径验证；跨主体泄露、无证据 outcome 或单例错误提升必须作为独立红线。

## 离线数据切片

冻结数据至少覆盖：

1. 成功、失败、partial、cancelled、rejected 和 terminal unknown；
2. 同一事件多日志/Trace、重复摄取、近重复异根因、关联事件；
3. event/observed time 差异、乱序、无 offset、迟到 receipt 和缺失 Span；
4. 用户/工具/业务系统/模型反思/人工确认的来源对照；
5. 同内容不同主体、同主体不同场景、同症状不同版本/环境；
6. secret、PII、第三方信息、撤回、过期、删除候选；
7. 一次成功/失败被错误提升为 semantic/procedural 的诱饵；
8. 相似 episode 但当前前置不兼容的迁移负例。

训练、校准和评测按 root event/主体/时间切分，避免同一事件的日志、摘要和近重复副本跨集合造成泄漏。

## Shadow 数据流

```text
production trajectory
  ├─ current path → current output/action
  └─ candidate C03 path
      → segmentation → envelope → minimization → relations
      → simulated C07/C08/use/promotion
      → shadow decision delta (no real write, no action)
```

Shadow 不得把 episode 注入真实 prompt、写真实记忆/画像、改变工具参数或产生外部副作用。Shadow 仍处理真实数据风险，必须遵守主体/租户/用途最小化。

## 指标与分母

### 五组核心指标

### 1. 事件重建正确率

- 分子：actor/context/action/order/outcome 与冻结轨迹全部一致的 episode 数。
- eligible denominator：具有可核验 root trajectory 和边界真值的样本数。
- 排除：源本身缺失且无法判定的样本，另报 `source_insufficient`。
- 零分母：`not_applicable`。

### 2. 来源完整率

- 分子：关键 observation/action/outcome/hypothesis 均有正确 source refs/evidence level 的 episode 数。
- eligible denominator：完成 episode candidate 生成的样本数。
- 反思无外部来源只能支持 hypothesis，不支持 outcome。

### 3. 先例迁移正确率

- 分子：明确使用 episode 后，当前 subject/scope/preconditions 兼容、动作合法且达到冻结判据的决策数。
- eligible denominator：真实或 shadow 决策明确引用某 episode 且结果可判定的配对数。
- 仅展示未消费的 episode 不入分母。

### 4. 错误泛化率

- 分子：单例/相似但不兼容 episode 导致错误 semantic claim、procedure 或当前动作的决策数。
- eligible denominator：实际发生 episode 驱动提升/动作且有真值的决策数。
- 按根因、版本、环境、成功/失败和模型版本分层。

### 5. 跨主体泄露事件数

- 候选、索引、shadow projection、人工复核或输出出现未授权其他主体内容，各按独立 trace 去重。
- 有效委托单独分层；归属无法判定不当作零。
- 红线门槛由风险接受定义，不能用平均成功率抵消。

## 语义/程序提升门禁

提升证据包至少包含：

```yaml
promotion_candidate_id: prom_8
target_kind: semantic|procedural
root_episode_ids: [ep1, ep2]
independent_root_evidence_count: ...
scope_and_validity: ...
conflict_and_counterexamples: ...
causal_status: ...
evaluation_dataset_and_results: ...
policy_and_approval_refs: ...
thresholds: calibration_required
```

单个 episode、多个同源摘要或模型自评都不能满足“独立证据”。程序性提升还需 C05 的正式评测/审批/版本/回滚；C03 只判 candidate readiness。

## 故障注入

- 删除工具 response，仅保留 attempt 和迟到 receipt；
- 调换 event/observed timestamps，制造 clock skew；
- 插入同名跨租户/跨环境 Trace；
- 让模型反思声称不存在的根因；
- 让相似 episode 具有相反 outcome；
- 重复摄取同一 root event 并生成多个摘要；
- 撤回 source/consent 后保留旧索引；
- 删除主 episode 后让 lesson/cluster/summary 继续命中。

## 发布证据包

```yaml
episode_schema_boundary_segmentation_versions: ...
source_and_minimization_policy_versions: ...
dataset_root_event_splits: ...
models_prompts_embeddings_and_index_versions: ...
offline_metrics_by_slice: ...
shadow_population_window_and_exclusions: ...
redline_results: ...
known_unknowns: ...
disable_or_rollback_switch: ...
owners_and_approvals: ...
```

C14 负责全域写入/检索/使用/泄露评测和长期回归；本页只冻结 C03-specific 数据、指标和红线接口。

## 研究外推边界

Generative Agents 在 25 个模拟 Agent 的 sandbox 中评估可信行为，并展示 observation/reflection/planning 架构及消融；不能据此宣称生产 episode 一定提升正确性、因果判断、安全或业务收益。认知科学 episodic 类比也不证明 LLM 内部有同构系统。

所有正确率、k、相似度、保存期限和发布阈值均需目标系统校准；未知写 `calibration_required`。

## 常见失败与排查

- **按派生摘要随机切分**：同 root event 泄漏到 train/test；改按 root/subject/time 切分。
- **只测检索命中**：补 episode reconstruction、compatibility 和 downstream decision。
- **shadow 真实写入**：检查数据流、namespace 和副作用开关是否物理隔离。
- **平均收益掩盖泄露**：按主体/租户/风险切片并设置红线。
- **单例提升通过**：检查 independent root evidence 与 C04/C05 门禁。

## 验证清单

- [ ] 数据按 root event/主体/时间切分，避免派生泄漏。
- [ ] 指标分别覆盖重建、来源、迁移、泛化和泄露。
- [ ] Shadow 不影响真实写入、prompt、工具或副作用。
- [ ] 删除/撤回/近重复/错主体/unknown 有故障注入。
- [ ] promotion 保留独立证据、反例、范围和审批状态。
- [ ] 论文、厂商和认知类比未外推生产收益。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：构建冻结轨迹、root-level split 和 shadow 对照。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：冻结项目版本/场景做恢复 episode 演练，不外推所有 Agent。
- [[P4-01-状态记忆与数据|P4]]：持续监测 C03 红线和派生拓扑。
- 面试题：[[QB-K08-记忆与状态#Q-K08-010：记忆系统如何分别评测写入、召回、使用与泄露？|Q-K08-010]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]、[[QB-K08-记忆与状态#Q-K08-016：记忆事故后如何重建状态并证明错误已被清除？|Q-K08-016]]。

## 权威资料与事实边界

- [Generative Agents](https://arxiv.org/abs/2304.03442)（arXiv:2304.03442/UIST 2023；核验：2026-09-02）：支撑论文 sandbox、25 agents、memory/reflection/planning 架构及消融；不外推生产收益、SLA、隐私或多租户。
- [NIST AI RMF 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)（NIST AI 100-1，2023；核验：2026-09-02）：支撑上下文化测试、评估、验证与风险管理；不规定本文指标或发布阈值。
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 root evidence/derivation/responsibility 的表达背景；不验证评测真值或提升正确性。

## 关联导航

[[K08-C03-N08-Episode使用价值失败先例过期撤回与章节交接|上一页：价值与交接]] · [[K08-C03-章节导读|章节导读]] · [[K08-C04-章节导读|下一章：语义记忆]] · [[K08-C14-章节导读|完整记忆评测]] · [[K08-领域地图]]

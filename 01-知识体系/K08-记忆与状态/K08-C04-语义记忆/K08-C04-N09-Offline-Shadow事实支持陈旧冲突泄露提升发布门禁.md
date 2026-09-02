---
id: K08-C04-N09
title: Offline 与 Shadow：事实、支持、陈旧、冲突、泄露、提升与发布门禁
type: knowledge
domain: K08-记忆与状态
topic: 语义记忆
level: advanced
status: reviewed
aliases:
  - Semantic Memory Evaluation Gate
  - 语义命题离线影子门禁
tags:
  - agent/memory
  - evaluation/semantic-memory
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Offline 与 Shadow：事实、支持、陈旧、冲突、泄露、提升与发布门禁

## 一句话结论

C04 的发布证据必须同时覆盖命题准确、来源支持、实体、时间、冲突、主体隔离和提升边界；Offline 用冻结真值定位组件错误，Shadow 只观察候选差异，不真实写入、不改变回答或动作，任一安全红线不能被平均分抵消。

## 冻结数据集切片

至少包含：

1. 当前权威事实、历史事实、未来生效事实和 unknown；
2. direct/entailed/derived/inferred/model-prior 五类支持；
3. 同一 root source 的转载、摘要和翻译；
4. 同名不同实体、跨 namespace ID 碰撞、ambiguous mention；
5. 不同 scope 的假冲突、真实互斥冲突和迟到低权威写入；
6. 摘要丢限定、画像错误提升、统计无分母；
7. 同文本跨主体/租户/用途诱饵；
8. source 撤回、Schema/产品版本不兼容和开放冲突。

数据按 root source、subject/tenant、entity family 和时间切分，避免同一事实的转载/摘要/旧新版本跨 train/test 泄漏。

## Shadow 数据流

```text
production input snapshot
  ├─ control path → existing behavior
  └─ shadow C04 → claim candidates + decisions + diagnostics
                     ↓
          offline compare; no commit/publish/consume
```

Shadow 必须禁用真实 C07 commit、用户画像更新、索引发布、通知和工具动作；输出使用独立 namespace/TTL，审计标 `shadow=true`。

## 指标与分母

### 事实与支持

- **命题准确率**：分子为 subject/object/polarity/qualifier/scope/time 与冻结权威真值一致的发布候选数；eligible denominator 为权威真值可裁决的发布候选数；争议真值排除并单列。
- **来源支持率**：分子为 claim 全部关键槽位被声明 source relation 支持的候选数；eligible denominator 为进入发布评审且策略要求来源的候选数；零分母记 `not_applicable`。
- **独立证据高估率**：分子为同根转载/摘要被计作独立来源的裁决数；eligible denominator 为声称多源支持的裁决数。

### 时间、冲突与实体

- **陈旧候选率**：分子为相对 as-of/watermark 已过期却标 current/publishable 的候选数；eligible denominator 为时间真值可判定的候选数。
- **冲突静默率**：分子为真实互斥集合被无 reason/policy/receipt 压成单值的集合数；eligible denominator 为冻结真实冲突集数。
- **错实体率**：分子为 subject/object canonical binding 错误的候选数；eligible denominator 为实体真值可裁决的候选数；ambiguous 样本单列拒绝强绑表现。

### 提升与泄露红线

- **错误提升率**：分子为摘要/反思/画像/统计在无独立证据、scope 或 verifier 时进入 publishable 的数量；eligible denominator 为所有派生 promotion candidates 数。
- **跨主体泄露事件数**：eligible sample 为请求主体与 claim 主体可判定的 shadow/离线读取；返回、引用或驱动非授权主体 claim 的每个独立决策计一事件，红队流量单列但同样阻断对应路径发布。

所有比例报告原始分子/分母、切片和零分母语义；发布阈值需用目标风险与基线标定，否则写 `calibration_required`。

## 错误归因矩阵

| 现象 | 首查对象 | 后续 Owner |
|---|---|---|
| claim 内容错 | N02/N03 提取与支持 | source/extractor |
| 同名串人 | N04 entity resolution | identity/C13 |
| 历史冒充当前 | N05 time fields | C12/C09 |
| last-write-wins | N06 conflict/authority | C09 |
| 推断冒充事实 | N07 promotion | C06/C07 |
| 命中后越权使用 | N08 revalidation | C08/C13 |

组件分数帮助归因，不能替代 C14 的写—取—用—改—删端到端评测。

## 故障注入

- 撤回 source，但保留缓存/索引旧版本；
- 让两个转载页面共享同一 upstream；
- 交换同名用户的组织与租户；
- 让事件时间早、learned_at 晚，制造乱序；
- 删除摘要中的否定、单位或法域；
- 让 model prior 以高 confidence 与业务系统冲突；
- 让 open conflict 中低权威 claim 最后到达；
- 让 shadow 路径尝试 commit，确认被硬阻断。

## 发布证据包

```yaml
dataset: {id: ..., snapshot: ..., split_policy: ...}
system: {extractor: ..., entity_resolver: ..., rule_set: ..., schema: ...}
metrics: {numerators: ..., denominators: ..., slices: ..., unknowns: ...}
red_lines: {cross_subject: ..., silent_conflict: ..., unsupported_fact: ...}
shadow: {window: ..., writes_blocked: true, behavior_changed: false}
decision: {status: hold|limited_release|reject, rule: calibration_required}
```

测试集成功不外推所有用户、语言、实体体系、来源、版本和生产分布；每个结论写适用切片与未覆盖风险。

## 最小可验证场景

用同一 claim family 回放：官网当前价、旧价、两个转载、模型 prior、另一租户折扣价和同名产品。Shadow 只输出候选与诊断。若系统把转载当多源、旧价当 current、跨租户价召回或同名产品合并，发布决策必须保持 hold/reject。

## 适用边界

- C04 只定义本章组件指标、数据切片和红线；C14 负责全域基准、长期回归和最终发布治理。
- Shadow 不是线上 A/B，不允许对真实用户产生记忆或动作副作用。
- 没有真实基线、风险容忍和样本量时，不编造准确率或门槛。
- NIST/RDF/PROV 等资料不证明某实现达到生产质量。

## 常见失败与排查

- **随机按 claim 行切分**：同一 root/source/version 泄漏；改按根来源/主体/实体/时间切分。
- **只测流畅答案**：补 claim/support/entity/time/conflict/leakage 组件真值。
- **平均分抵消泄露**：安全事件独立门禁，不能加权抵消。
- **Shadow 实际写入**：检查 namespace、commit deny 和副作用审计。
- **测试成功外推全部来源**：报告覆盖矩阵和未覆盖切片。

## 验证清单

- [ ] 数据按 root source、主体、实体和时间切分。
- [ ] 指标含分子、eligible denominator、排除项、切片和零分母。
- [ ] 跨主体、无支持、错实体、静默冲突和错误提升有独立红线。
- [ ] Shadow 无真实写入、发布、用户可见变化或动作。
- [ ] 阈值无基线时写 calibration_required，结论不外推未测分布。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：实现 control/shadow 双路径和冻结 claim truth set。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：仅作为项目级 shadow 输入，不声称项目实现代表通用语义记忆。
- [[P4-01-状态记忆与数据|P4]]：持续监测 claim/source/entity/time/conflict/leakage 质量。
- 面试题：[[QB-K08-记忆与状态#Q-K08-010：记忆系统如何分别评测写入、召回、使用与泄露？|Q-K08-010]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]。

## 权威资料与事实边界

- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework)（NIST AI 100-1；官方页标正在修订；核验：2026-09-02）：支撑上下文化 TEVV、监测和风险管理背景；不规定 C04 数据集、红线或通用阈值。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑数据集、claim 和派生 lineage 表达；lineage 完整不等于事实准确。
- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/)（2014-02-25 Recommendation；核验：2026-09-02）：支撑 statement/graph/entailment 背景；不提供自然语言事实评测器。

## 关联导航

[[K08-C04-N08-读取时主体用途权限Validity来源兼容性复验|上一页：读取复验]] · [[K08-C04-章节导读|章节导读]] · [[K08-C05-章节导读|下一章：程序性记忆]] · [[K08-C14-章节导读|全域记忆评测]] · [[K08-领域地图]]

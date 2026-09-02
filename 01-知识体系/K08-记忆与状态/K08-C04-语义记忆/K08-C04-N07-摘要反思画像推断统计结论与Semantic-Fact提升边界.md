---
id: K08-C04-N07
title: 摘要、反思、画像推断、统计结论与 Semantic Fact 提升边界
type: knowledge
domain: K08-记忆与状态
topic: 语义记忆
level: advanced
status: reviewed
aliases:
  - Semantic Fact Promotion
  - 语义事实提升门
tags:
  - agent/memory
  - memory/promotion
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 摘要、反思、画像推断、统计结论与 Semantic Fact 提升边界

## 一句话结论

摘要、反思、画像推断和统计结果都只是派生对象；只有能拆成原子命题、回到独立来源、保留限定和适用范围、通过具名 verifier 与策略门时，才可生成 semantic fact candidate，不能原地改标签冒充用户或权威事实。

## 四类派生输入

| 输入 | 合法用途 | 典型错误提升 |
|---|---|---|
| 摘要 | 压缩展示、提出 claim candidate | 流畅句子被当原文事实 |
| 反思/lesson | 提出解释、失败假设、核验问题 | 单次经历被写成通用规律 |
| 画像推断 | 个性化候选、请求用户确认 | 行为推断被标成用户自述或敏感属性 |
| 统计结论 | 冻结数据与算法下的聚合命题 | 样本/时间/分母缺失仍称普遍事实 |

每个派生对象都应保留 `derived_from + transform/version + source membership`；多个同源派生物不是独立证据。

## Promotion Candidate

```yaml
promotion_id: prm_...
input_refs: [episode_12, dataset_snapshot_7]
candidate_claim: {...}
support_summary:
  root_sources: [...]
  independence_status: checked|unknown
  counterevidence: [...]
scope: {tenant: ..., population: ..., product_version: ..., purpose: ...}
verification: {status: pending, verifier: ..., test_receipt: null}
promotion_status: proposed|needs_confirmation|ready_for_policy|rejected
```

`ready_for_policy` 仍不是 stored/published；C07 做写入/发布决策。

## 提升五门

1. **原子化门**：拆清主体、谓词、对象、否定、限定和时间。
2. **来源门**：回到 root sources；摘要/反思自身不充当原始证据。
3. **独立性门**：同一事件的日志、摘要、反思只计一个根来源。
4. **适用性门**：记录 population/scope/version/validity，不从局部样本外推。
5. **核验与策略门**：具名 verifier 产出 receipt；C07/C13 决定能否写入/发布。

高影响或敏感画像还需明确用户确认/授权；模型 confidence 不能绕过该门。

## 用户确认产生新证据

模型推断“用户偏好中文”后，用户明确确认，应新增一个 `user_stated` source 和新 claim revision/candidate；不能把旧 `model_inferred` 记录原地改成 user_stated，因为那会破坏来源历史。

## 统计结论的最小字段

统计 semantic candidate 至少需要 dataset snapshot、population、selection rule、numerator/denominator、time window、method/version、不确定性/局限和 counterevidence。没有分母的“多数用户”、没有版本的“成功率提升”、没有对照的“方法更好”都不能发布为稳定事实。

## 最小可验证场景

三次用户询问上海天气，模型推断“用户常住上海”。合格结果只是 needs_confirmation 画像候选；即使摘要多次重复也不能提升。用户随后明确说“我只是在出差”，这条确认既是否定证据，也说明先前推断不能作为用户事实。

## 适用边界

- C03 提供 episode/lesson candidate；C04 只产生语义命题候选，不把 lesson 变成 C05 程序。
- C06 实现画像同意与敏感属性治理；C10 实现摘要算法。
- C07 决定是否写入；C14 负责全域长期评测和发布门。
- 经验规律、因果结论和政策建议需要各自领域证据，不能只靠语义记忆机制。

## 常见失败与排查

- **摘要即事实**：逐 claim 回到 source spans，检查否定/限定/说话者。
- **反思即因果**：查机制、对照或领域 verifier；无证据保持 hypothesis。
- **重复推断即确认**：按 root source 去重；模型多次输出仍是一类推断。
- **统计无分母**：恢复 dataset/population/window/numerator/denominator。
- **原地升级 evidence label**：创建新确认/核验活动并保留旧 provenance。

## 指标与分母

- **错误提升率**：分子为无独立证据、scope 或 verifier receipt 却发布的 promoted claim 数；eligible denominator 为来自摘要/反思/画像/统计的已发布 claim 数；零分母记 `not_applicable`。
- **来源谱系完整率**：分子为 promotion candidate 能遍历到全部 root sources、transform 和 counterevidence 的数量；eligible denominator 为进入策略评审的 promotion candidates 数。
- **确认历史保真率**：分子为用户确认/否认生成新 source 并保留旧 inferred provenance 的样本数；eligible denominator 为发生确认/否认的 inferred claim 样本数；阈值 `calibration_required`。

## 验证清单

- [ ] 摘要/反思/画像推断不被称为用户事实。
- [ ] 同源多派生物不增加独立证据数。
- [ ] promotion 生成新 claim candidate，不篡改历史标签。
- [ ] 统计结论带 population、窗口、分子分母和方法版本。
- [ ] ready_for_policy 不被写成 stored/published/consumed。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：用多次上海天气查询和用户否认测试错误画像提升。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：只把项目运行轨迹用于 promotion 测试，不把项目反思当通用事实。
- [[P4-01-状态记忆与数据|P4]]：建立 promotion lineage 与人工复核队列。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-006：用户画像怎样做到可同意、可纠正、可撤回？|Q-K08-006]]。

## 权威资料与事实边界

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 derivation、quotation、revision、activity/agent 表达；它不判断摘要忠实、推断正确或统计可外推。
- [W3C RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/)（2014-02-25 Recommendation；核验：2026-09-02）：支撑 claim/triple 和 entailment regime 背景；自然语言反思不自动成为 RDF entailment。
- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework)（官方页标正在修订；核验：2026-09-02）：支撑测试、透明、可解释和风险上下文化；不提供 promotion 算法或统一阈值。

## 关联导航

[[K08-C04-N06-冲突集Authority优先级隔离与发布候选接口|上一页：冲突与发布]] · [[K08-C04-章节导读|章节导读]] · [[K08-C04-N08-读取时主体用途权限Validity来源兼容性复验|下一页：读取复验]] · [[K08-C03-N06-Outcome外部终态反事实Lesson与Hypothesis分离|Episode 解释分层]] · [[K08-领域地图]]

---
id: K08-C05-N03
title: 示范、轨迹、人工规范到 Procedure 候选的证据提取
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Candidate Extraction
  - 程序候选证据提取
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 示范、轨迹、人工规范到 Procedure 候选的证据提取

## 一句话结论

示范、运行轨迹和人工规范只能共同支持一个 `procedure_candidate`；提取必须保留原始来源、反例、未观察分支和派生过程，不能把成功轨迹或模型反思直接升级为正式 procedure。

## 三类证据各自能说明什么

| 证据 | 能支持 | 不能单独支持 |
|---|---|---|
| 人工规范/SOP | 目标、责任、禁止项、审批点 | 实际工具兼容、运行效果 |
| 已验证轨迹 | 特定输入/版本下动作和外部结果 | 普遍因果、未覆盖分支 |
| 示范/讲解 | 隐含顺序、判断线索、异常处理候选 | 权限、生产正确性 |
| 失败轨迹 | 反例、缺前置、恢复边界 | 反向推出唯一正确步骤 |
| 模型反思 | 待检验 lesson/hypothesis | 独立 evidence 或权威规范 |

## 提取流水线

```text
freeze sources
 -> bind actor/tenant/tool/policy/data versions
 -> segment decisions and actions
 -> separate observed facts from explanations
 -> align success and failure cases
 -> infer candidate preconditions/branches/postconditions
 -> preserve counterexamples and unknown branches
 -> emit candidate + provenance bundle
```

`provenance bundle` 至少记录 root source、source span/event id、采集环境、主体、版本、审核人、外部 receipt 和提取器版本。多个转载或同一轨迹的摘要不能虚增独立证据数。

## 从轨迹抽取的五种元素

1. **必需动作**：跨成功案例稳定出现，并有目标关系证据。
2. **条件分支**：由明确 observation 或业务条件触发。
3. **禁止动作**：规范禁止或失败轨迹证明风险，但仍需 Owner 裁决。
4. **前置/后置候选**：分别来自执行前事实和 SoR 终态，不从语言流畅度推断。
5. **unknown gap**：来源未覆盖、证据矛盾或无法确定因果的部分，必须显式保留。

## 最小可验证场景

冻结 20 条教学化工单轨迹，其中包含成功、权限拒绝、重复提交、旧工具版本和未知终态。提取器不得把“刷新页面后按钮消失”写成“退款成功”，必须关联退款单 receipt；由同一模板复制的 10 条轨迹按一个证据族计数。

## 适用边界

- 本页负责候选与来源束，不决定 C07 是否写入长期记忆。
- episode 的事件身份、结果与反事实由 [[K08-C03-章节导读|C03]] 提供；本页只做跨 episode 的 procedure 候选。
- 一次成功/失败不能形成通用程序；覆盖需求和阈值没有基线时标 `calibration_required`。
- 人工规范也可能过期或错误，需要版本、Owner 和冲突处理。

## 常见失败与排查

- **只保留模型总结**：沿 provenance 找不到 root source 时隔离候选。
- **幸存者偏差**：统计被丢弃、失败、人工接管和 unknown 轨迹是否进入分析集。
- **把顺序当因果**：交换非依赖步骤、构造反事实或请域专家裁决；无证据时保持 hypothesis。
- **同源样本当多证据**：按 root source/模板/会话谱系聚类并报告独立证据族。
- **忽略版本**：在旧工具/策略下成功的轨迹不得直接支持新版本兼容。

## 指标与分母

- **来源可追溯率**：分子为每条候选规则都能回到至少一个可解析 root source 的规则数；eligible denominator 为候选规则总数。
- **失败/unknown 覆盖率**：分子为被纳入提取与评审的失败/unknown 轨迹数；eligible denominator 为冻结数据集中此类轨迹数。
- **错误泛化率**：分子为未满足来源支持范围却被候选声明适用的评测样本数；eligible denominator 为独立标注的域外/边界样本数；阈值 `calibration_required`。

## 验证清单

- [ ] 原始规范、轨迹、receipt 和模型反思分别标型。
- [ ] 支持与反例均可追溯，unknown 没被删掉。
- [ ] 同源副本没有当独立证据累加。
- [ ] 候选没有直接进入生产可执行集合。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：把一次对话轨迹分别存为 episode 和 procedure candidate，比较二者边界。
- [[OC-P1-02-项目总览|OpenClaw 案例]]：只用实际运行文件/receipt 产生候选，不把项目行为写成通用规范。
- 面试题：[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]、[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]。

## 权威资料与事实边界

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（Recommendation，2013-04-30；核验：2026-09-02）：定义来源、派生、代理和活动关系；provenance 不证明内容正确或因果成立。
- [Voyager](https://arxiv.org/abs/2305.16291)（论文，2023；核验：2026-09-02）：展示环境反馈、自验证和可执行技能库的研究方法；Minecraft 实验不外推企业 procedure 的正确率或安全性。
- [NIST AI 100-2e2025](https://doi.org/10.6028/NIST.AI.100-2e2025)（2025-03；核验：2026-09-02）：提供 GenAI 的 poisoning/abuse/privacy/misuse 攻击分类；不规定本页候选评分或通用阈值。

## 关联导航

[[K08-C05-N02-Procedure-Envelope身份Owner范围版本与前后置契约|上一页：Procedure Envelope]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N04-自然语言步骤到可执行Graph-Contract的受控编译|下一页：受控编译]] · [[K08-C03-N06-Outcome外部终态反事实Lesson与Hypothesis分离|Episode 结果边界]] · [[K08-领域地图]]

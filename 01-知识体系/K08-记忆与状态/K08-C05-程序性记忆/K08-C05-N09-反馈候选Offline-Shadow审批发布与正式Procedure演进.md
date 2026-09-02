---
id: K08-C05-N09
title: 反馈候选、Offline、Shadow、审批、发布与正式 Procedure 演进
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Controlled Evolution
  - 程序受控演进
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 反馈候选、Offline、Shadow、审批、发布与正式 Procedure 演进

## 一句话结论

运行反馈、模型反思和用户纠正只能产生带来源的新候选；正式 procedure 的改变必须经过独立离线评测、无副作用 shadow、风险审批、不可变发布和可回滚观察，不能让运行 Agent 直接改自己的生产规则。

## 受控演进状态机

```text
feedback_event
 -> change_candidate
 -> provenance_and_scope_review
 -> offline_evaluation
 -> shadow_evaluation
 -> human_or_policy_approval
 -> immutable_release
 -> canary/observed_use
 -> promote | quarantine | rollback_candidate
```

每个转换都有具名 Owner、输入证据、decision reason、artifact hash 和 receipt。反馈源不得同时作为唯一评审 oracle。

## 反馈类型与处理

| 反馈 | 产物 | 禁止动作 |
|---|---|---|
| 用户明确纠正 | scoped change candidate | 自动推广到所有用户/租户 |
| 失败/unknown run | failure hypothesis + evidence gaps | 把未知写成错误步骤 |
| 模型反思 | unverified lesson | 直接改 active procedure |
| 运维事故 | quarantine/rollback proposal | 删除不利 trace |
| 成功 run | supporting sample | 单例升级通用规则 |
| 安全报告 | isolation + investigation | 为保持成功率继续放量 |

## Offline 与 Shadow 分工

- **offline**：在冻结数据和版本上比较 baseline/candidate，覆盖正例、反例、域外、旧版本、安全与恢复样本。
- **shadow**：读取真实输入的受控投影，计算候选决策但不产生真实副作用；输出与 active 决策、人工 oracle 和策略门比较。
- shadow 不等于生产试运行；只要存在写、通知、上传、凭证使用或个人数据扩散，就不应称“无副作用 shadow”。

## 发布证据

发布包至少含：candidate diff、source/provenance、scope、threat model、offline/shadow dataset IDs、分层指标与分母、未决差异、审批 receipt、dependency matrix、fallback/rollback plan、monitoring owner。未通过红线不得用平均收益抵消。

## 最小可验证场景

模型观察到三次人工跳过“二次核对收件人”，提出删除该步骤。offline 注入同名联系人和跨租户样本，shadow 显示候选会误发；候选被拒绝，active procedure 不变，反例和拒绝原因进入证据包。

## 适用边界

- 本页给程序性记忆的专属演进链；通用写入政策归 C07，更新/撤回传播归 C09，全域评测归 C14。
- 用户授权某次动作，不等于授权系统学习并跨任务复用其过程。
- 形式审批不证明候选正确；仍需独立证据和发布后监测。
- OpenClaw 可用作项目演进案例，但项目成功不得写成通用生产收益。

## 常见失败与排查

- **反思直接写 active**：审计 candidate→release 事件链；缺任一 gate 即隔离新版本。
- **shadow 仍调用写工具**：网络/工具层注入 sink，验证无真实副作用和秘密使用。
- **评测集来自同一轨迹**：按主体、时间、模板和 source lineage 切分，防止近重复泄漏。
- **审批者看不到差异**：要求语义 diff、风险变化、未决 unknown 和反例可读。
- **发布后无回退 Owner**：故障注入红线并演练 quarantine/rollback decision。

## 指标与分母

- **门禁完整率**：分子为 provenance/offline/shadow/approval/release receipt 全部齐全的发布数；eligible denominator 为 procedure 发布数。
- **直接自修改事件数**：eligible sample 为 active artifact 内容变化；无 candidate/approval receipt 的变化均计事件，任何生产命中为红线。
- **shadow 分歧可裁决率**：分子为获得独立 oracle 和 reason 的 active/candidate 分歧数；eligible denominator 为 shadow 发现的分歧数；阈值 `calibration_required`。

## 验证清单

- [ ] 反馈、候选、测试、批准、发布、消费是不同状态和 receipt。
- [ ] shadow 路径不能产生外部副作用。
- [ ] 数据按主体/时间/来源谱系切分。
- [ ] 红线可触发隔离和回退，不由平均分抵消。

## 项目与面试映射

- [[OC-P1-02-项目总览|OpenClaw 案例]]：运行文件只产生变更候选，人保留正式 Skill/contract/hard rule 的最终决定。
- [[P4-01-状态记忆与数据|P4]]：建设 procedure registry、证据包和 shadow 决策账本。
- 面试题：[[QB-K08-记忆与状态#Q-K08-010：记忆系统如何分别评测写入、召回、使用与泄露？|Q-K08-010]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]。

## 权威资料与事实边界

- [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)（SP 800-218，2022-02；核验：2026-09-02）：支持安全开发、变更与发布实践的共同框架；不规定 Agent procedure 的阶段名或阈值。
- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework)（核验：2026-09-02；官方页面提示正在更新）：强调 MAP/MEASURE/MANAGE 与持续风险管理；不提供自动发布保证。
- [Voyager](https://arxiv.org/abs/2305.16291)（论文，2023；核验：2026-09-02）：展示从环境反馈迭代技能的研究系统；不能外推无需人类门禁的生产自修改。

## 关联导航

[[K08-C05-N08-执行Receipt状态幂等Partial-Unknown补偿与SoR终态|上一页：执行证据]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N10-正确安全泛化漂移投毒泄露回退停止门禁|下一页：评测门禁]] · [[K08-C07-章节导读|写入策略]] · [[K08-领域地图]]

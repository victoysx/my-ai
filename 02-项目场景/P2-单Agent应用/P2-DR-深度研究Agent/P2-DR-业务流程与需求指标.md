---
id: P2-DR-REQUIREMENTS
title: 深度研究Agent业务流程与需求指标
type: project
maturity: P2
project_code: P2-DR
domains: [K03-产品与需求工程, K09-规划推理与搜索算法, K13-数据评测与实验]
status: reviewed
aliases: [深度研究需求, P2-DR 需求指标]
tags: [project/p2, requirements, deep-research]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent业务流程与需求指标

## 角色、触发与交付物

委托人给出问题、受众和期限；研究负责人确认范围/计划；领域专家复核高风险结论；读者检查引用。新问题、范围变更、截止时间、证据冲突或取消触发流程。交付物包含可编辑计划、报告、来源表、未知项和停止原因。

## `DR-DEMO-01` 完成谓词

Brief 固定受众、决策边界、时间/语言、必答问题、排除项、预算、来源要求和交付格式。计划首次展示 3 个研究分支，用户确认后方可检索；任何新增“采购建议/供应商排名”都生成 scope diff 并等待确认。

完成要求：每个关键 claim 有可定位来源；A/B 冲突并列且说明适用条件；重复 C 不增加独立证据计数；无法证明的内容列 unknown；最终只给实验建议而非越界采购结论。

## 流程、状态与数据

`REQUESTED → SCOPE_INCOMPLETE? → PLAN_PROPOSED → PLAN_APPROVED → RESEARCHING → REVIEW_READY → DELIVERED`。`ResearchBrief` 包含 `question、decision_to_support、audience、as_of、include/exclude、preferred_sources、forbidden_sources、deadline、risk_tier、acceptance`。

```yaml
question: 两种架构未来两年的适用边界是什么
acceptance: [结论逐条有来源, 区分事实与推断, 呈现冲突与缺口]
forbidden: [无来源数字, 把预测写成事实, 越过截止时间]
```

接口 `POST /briefs:validate` 返回缺失字段和最多三个高信息价值澄清问题；计划未确认前只做可逆预检索。

## 故障恢复、建议目标与取舍

范围过宽回到澄清；用户中途改主题生成 plan diff 并只取消受影响分支；无法找到一手证据则降低结论强度或交接。建议目标：必要澄清召回 ≥95%、交付物结构完整率 100%、关键未知项显式率 100%、计划确认前高成本搜索数 0。多问可降低返工却增加交互成本，最多三问后给范围假设供确认。

## 安全与成本权衡

brief 必须明确允许来源、敏感输入和禁止结论；未授权连接器或来源默认拒绝。先澄清会增加一轮交互，但能避免宽泛检索的费用与隐私暴露；只在计划确认后启动并行高成本分支。

## 验收与证据

让独立评审者根据 brief 复述研究边界和完成判据，重放歧义、范围变更、取消与冲突样本；检查每项需求都有测试、验收者和禁止结果。保存澄清前后 brief、plan diff、交付清单和基线任务耗时/质量，不用主观“报告不错”验收。

指标先看 scope adherence、关键 claim 支持、冲突保留、citation correctness 和 stop correctness，再看覆盖/时延/成本；来源数量不是北极星。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K03-C02-N01-角色目标触发与交付物]] · [[K03-C04-N01-目标到任务图与完成判据]] · [[K03-C06-N01-业务成功指标与风险护栏]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K16-交互体验与可信呈现#Q-K16-005：主动澄清应在什么时候发生，问到什么程度？|Q-K16-005]]

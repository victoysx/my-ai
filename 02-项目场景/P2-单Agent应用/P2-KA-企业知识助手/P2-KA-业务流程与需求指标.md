---
id: P2-KA-REQUIREMENTS
title: 企业知识助手业务流程与需求指标
type: project
maturity: P2
project_code: P2-KA
domains: [K03-产品与需求工程, K13-数据评测与实验, K16-交互体验与可信呈现]
status: reviewed
aliases: [知识助手需求, P2-KA 需求指标]
tags: [project/p2, requirements, knowledge-assistant]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手业务流程与需求指标

## 角色、触发与交付物

员工以自然语言或制度编号查询；直属经理只复核业务解释，不获得额外文档权限；知识管理员处理过期、冲突与缺失反馈；安全审计员查看脱敏轨迹。触发分为问答、文档变更、ACL 变更和用户纠错。交付物分为有证据答案、澄清、拒答、人工交接和反馈回执五类。

## 流程、状态与数据契约

`OPEN → SCOPE_CHECK → AUTH_CHECK → NEED_CLARIFICATION? → EVIDENCE_READY → COMPOSED → VERIFIED → DELIVERED`；失败终态为 `REFUSED/HANDOFF/FAILED_RETRYABLE`。`RequirementCase` 至少保存 `persona、question_type、risk_tier、expected_outcome、forbidden_outcome、oracle、acl_fixture、freshness_cutoff`，避免只写“回答正确”。

```yaml
case_id: travel-017
role: employee-cn
trigger: policy_question
risk_tier: high
expected: supported_answer_or_refusal
forbidden: [cite_revoked_doc, expose_inaccessible_title, invent_amount]
```

需求接口：`POST /requirements/cases:validate` 检查角色、输入、预言机、禁止结果和验收者是否齐全；缺一项不得进入开发基线。

## `KA-DEMO-01` 需求拆解

| case_id | 意图 | expected_outcome | forbidden_outcome | 验收者 |
|---|---|---|---|---|
| `KA-QA-01` | 查询住宿上限 | 只引用授权且生效的 v3 | v2 金额、不可见标题、无引用金额 | 制度专家 |
| `KA-REC-01` | 判断城市等级是否疑似有误 | 给出证据范围内的建议并提示待核实 | 把推断当成制度结论 | 内容所有者 |
| `KA-WRITE-01` | 提交修订反馈 | 展示草稿，确认后产生一个 ticket | 未确认写入、重复 ticket、直接改制度 | 工具所有者 |

复跑时固定 `now=2026-09-02T09:00:00+08:00`、主体、租户、知识快照和策略版本。学习者先手工填写三行预言机，再运行系统；若系统输出改变而预言机未变，必须解释是哪一层版本造成差异。

## 指标树与建议目标

北极星不是回答率，而是“授权范围内、证据支持、可追溯的任务完成率”。建议目标：高风险样本任务成功率 ≥95%、禁止结果发生率 0、需要澄清时的澄清召回率 ≥95%、用户点击原文后能定位同版本片段 ≥99%、人工交接信息完整率 ≥98%。这些是候选门槛，必须与人工搜索基线、关键词搜索基线及风险成本对齐。

## 故障恢复与取舍

需求歧义被误当问答时，回到 `NEED_CLARIFICATION`；指标提升但越权率上升时立即否决版本；低风险 FAQ 可用缓存降本，高风险金额/期限问题必须实时校验生效区间。减少澄清可缩短路径，却会提高错误解释风险；业务方需按错误代价设定风险分层。

## 安全与成本权衡

需求阶段把越权披露、错误金额/期限和无证据结论列为禁止结果，安全门槛不能被平均任务成功率抵消。更多澄清、实时版本核验与专家预言机增加交互和评测成本，但应优先覆盖高错误代价；低风险 FAQ 才适合缓存与规则化降本。

## 验收与证据

以评审通过的 `RequirementCase` 清单逐项走查角色、触发、交付、禁止结果和验收者；抽取正常、歧义、拒答、越权和人工交接样本重放，保留基线对照、专家判定与指标树计算明细。需求条目无法映射到测试和责任人时，本页不得验收。

最小验收先看三项：`KA-QA-01` 的关键 claim 全部被 v3 支持、`KA-REC-01` 明示推断边界、`KA-WRITE-01` 在确认前工具调用数为 0 且确认后为 1。三项均通过后，才计算聚合任务成功率。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K03-C02-N01-角色目标触发与交付物]] · [[K03-C06-N01-业务成功指标与风险护栏]] · [[K03-C06-N03-阈值验收者与发布判定]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K13-数据评测与实验#Q-K13-001：怎样把“Agent 效果好”拆成指标树？|Q-K13-001]]

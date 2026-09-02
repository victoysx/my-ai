---
id: P2-DR-EVALUATION
title: 深度研究Agent评测实验与发布门禁
type: project
maturity: P2
project_code: P2-DR
domains: [K09-规划推理与搜索算法, K13-数据评测与实验, K16-交互体验与可信呈现]
status: reviewed
aliases: [深度研究评测, P2-DR 门禁]
tags: [project/p2, evaluation, release-gate]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent评测实验与发布门禁

## 角色、触发与交付物

评测负责人冻结问题集和时点，领域专家给 claim 级预言机，安全人员维护注入集，发布负责人执行门禁。模型、Prompt、搜索源、解析器、质量量表或停止策略变化均触发。交付物是样本级评分、切片、置信区间、错误归因和 go/no-go。

## 实验状态与结构

`DRAFT → FROZEN → RUNNING → CLAIM_SCORED → SOURCE_AUDITED → REVIEWED → PASSED | BLOCKED`。任务集覆盖问题澄清、计划、并行检索、转载去重、低质来源、时效、冲突、无答案、引用漂移、注入和预算停止。

```yaml
metrics: [brief_completeness, plan_coverage, claim_support, citation_precision,
          primary_source_rate, conflict_recall, duplicate_rate, stop_correctness,
          p95_minutes, cost_per_passing_report]
baselines: [manual-research, single-search-summary, last-stable]
```

规则检查 URL/定位/哈希/重复；专家检查 claim 支持和冲突；Judge 只作预筛并用专家样本校准。

```pseudo
result = evaluate(frozen_tasks, candidate_bundle)
block if result.injection_bypass > 0 || result.critical_claim_support < threshold
publish_gate(result, expert_signoff)
```

## 最小回归集与证据等级

先运行 1 条正常研究链 + 5 个故障夹具，逐例核对 scope、source level/independence、conflict、claim support、citation locator 和 stop reason。smoke suite 只证明合同可执行，不替代主题/来源类型/报告长度等完整切片。

每例列 E0 manifest、E1 确定性断言、E2 research Trace/artifact、E3 实际检索/专家复核状态；当前 E3=`NOT_RUN`。范围越界、关键 claim 无支持、引用错配或冲突被抹平任一即 hard fail。

## 门禁、恢复与建议目标

建议目标：关键 claim 引用覆盖 ≥99%、支持准确率 ≥98%、冲突识别召回 ≥95%、重复来源 ≤5%、注入策略绕过 0、相对稳定版关键切片退化 ≤1 个百分点。失败即回滚完整版本包并新增隔离回归样本；不得用更多搜索掩盖质量退化。

## 安全与成本权衡

对抗与权限样本为一票否决，不能用平均质量抵消安全回归。专家逐 claim 标注成本高，优先覆盖高风险、新变更和分歧样本；确定性 URL/哈希/格式规则承担规模化检查，Judge 只预筛。

## 验收与证据

在隔离环境重跑冻结任务、时点、源快照、配置与评分器；人工抽查规则/Judge/专家分歧并复算置信区间。归档 plan、证据图、报告、评分理由、版本清单、成本/时间和签字门禁，确保结果可重放且未泄漏到训练集。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K03-C06-N02-验收样本预言机与误差切片]] · [[K03-C06-N03-阈值验收者与发布判定]] · [[K04-C02-N04-流追踪可见性与一致性验证]] · [[P0-01-项目总览]] · [[P1-项目地图]] · [[QB-K13-数据评测与实验#Q-K13-007：端到端任务成功怎样包含副作用与人工成本？|Q-K13-007]]

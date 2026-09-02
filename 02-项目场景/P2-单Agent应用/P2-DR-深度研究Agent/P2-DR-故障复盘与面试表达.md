---
id: P2-DR-REVIEW
title: 深度研究Agent故障复盘与面试表达
type: project
maturity: P2
project_code: P2-DR
domains: [K03-产品与需求工程, K13-数据评测与实验, K15-工程化与生产运维]
status: reviewed
aliases: [深度研究复盘, P2-DR 面试表达]
tags: [project/p2, incident-review, interview]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent故障复盘与面试表达

## 角色、触发与交付物

事故指挥官止损，研究负责人定界错误 claim，安全人员调查注入/数据边界，工程负责人修复，领域专家确认更正。错误高风险结论、伪独立来源、引用错位、冲突漏报、预算失控或泄露触发复盘。交付物为时间线、影响报告/claim 集、故障链、修复、回归和残余风险。

## 复盘状态与数据

`DETECTED → PAUSED → CLAIMS_SCOPED → SOURCES_TRACED → ROOT_CAUSED → CORRECTED → REGRESSION_PASSED → CLOSED`。

```ts
type ResearchIncident = {id:string; first_bad_versions:Record<string,string>;
  affected_runs:string[]; affected_claims:string[]; source_groups:string[];
  timeline:string[]; hypotheses:{text:string;evidence_refs:string[];status:string}[];
  actions:{owner:string;due:string;verification:string}[]};
```

```pseudo
pause_sharing(affected_reports)
scope = traverse(source_group -> evidence -> claim -> report)
correct(scope); invalidate_caches(); run_regression(); notify_reviewers()
```

演练：多个“独立”媒体其实转载同一错误稿件，质量聚合把数量当一致性。先撤回受影响 claim 与报告版本，再修 `independence_group` 的引文图归并，重跑冲突与单源门禁。此处为演练，不代表真实事故。

## 一条可追问的研究证据链

推荐表达：“我先冻结 ResearchBrief 与计划 diff，再把来源归一为带 provenance 的 evidence，显式保留 A/B 冲突，逐 claim 验 citation；用范围漂移、来源失效、重复证据、引用错配和无新证据五个故障证明系统能停。当前证据是 E0–E2 设计/合成合同，不冒充真实研究结论。”

追问沿 `brief → plan revision → branch/query → source/evidence → claim/citation → artifact` 回答；若只能展示最终长文而不能定位冲突、停止和引用依据，不算项目完成。

## 恢复、建议目标与面试表达

建议目标：高危报告 5 分钟内暂停分享、30 分钟内形成受影响 claim 初表、修复后伪独立来源回归 0、行动项 100% 有验证。面试按“研究目标→个人责任→证据链如何失真→原门禁缺口→止损→根治→回归→残余风险”表达，明确哪些数值只是目标，禁止虚构研究效率与业务采用。

## 安全与成本权衡

复盘取证只暴露必要来源片段和脱敏用户上下文；疑似注入或泄露先封禁快照再恢复。全量重跑所有报告代价高，先用谱系精确定界受影响 claim，再对高风险报告全量复核、低风险报告分层抽样。

## 验收与证据

用转载簇 fixture 复现旧版本误判并证明新版本合并正确，核对 source→evidence→claim→report 谱系可还原受影响集合；验证更正通知、缓存失效和回归门禁。由未参与者根据复盘材料复述根因，无法说明独立性假设和残余风险则不关闭。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K02-C09-N01-故障分类与因果归因]] · [[K03-C10-N03-上线复盘与因果边界]] · [[K04-C02-N04-流追踪可见性与一致性验证]] · [[P0-01-项目总览]] · [[P1-04-项目总览]] · [[QB-K15-工程化与生产运维#Q-K15-012：生产事故复盘如何从模型错误落到系统改进？|Q-K15-012]]

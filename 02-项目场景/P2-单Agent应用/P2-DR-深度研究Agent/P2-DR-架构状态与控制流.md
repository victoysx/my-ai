---
id: P2-DR-ARCHITECTURE
title: 深度研究Agent架构状态与控制流
type: project
maturity: P2
project_code: P2-DR
domains: [K04-Agent系统架构, K08-记忆与状态, K09-规划推理与搜索算法]
status: reviewed
aliases: [深度研究架构, P2-DR 控制流]
tags: [project/p2, architecture, parallel-research]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent架构状态与控制流

## 角色、触发与交付物

单一协调器维护 brief、计划、预算和终态；并行 worker 仅执行只读搜索/提取；验证器独立检查证据；状态库保存事件。触发来自计划批准、任务就绪、分支完成、缺口、冲突、预算或取消。交付物是合并后的证据图和确定终态。

## 可回放研究轨迹

`BRIEFED → PLAN_PROPOSED → CONFIRMED → RETRIEVING → EVIDENCE_READY → SYNTHESIZING → CITATION_CHECKED → DELIVERED`；scope change 回到 `PLAN_PROPOSED`，source/branch 可 `CANCELLED`，预算/无新证据进入显式停止。

关联键为 research/plan revision/branch/query/source/evidence/claim/citation/artifact。迟到 branch 只有在 plan revision 一致且仍在 scope 时合并；分支取消后结果只归档，不污染当前综合。

## 状态、所有权与接口

`PLANNED → DISPATCHING → BRANCH_RUNNING → JOINING → GAP_CHECK → REPLAN? → VERIFYING → COMMITTED`。每个分支为 `PENDING/RUNNING/SUCCEEDED/RETRYABLE/FAILED/CANCELLED`；协调器用 plan revision 与 CAS 防止迟到分支覆盖新计划。

```ts
type TaskNode = {id:string; plan_rev:number; depends_on:string[]; query:string;
  state:string; lease_until?:string; output_refs:string[]; retry_count:number; done_when:string};
```

```pseudo
ready = nodes.where(deps_satisfied && state==PENDING)
dispatch(ready, concurrency=min(4,budget.slots))
join_by(task_id, plan_rev); ignore_late_old_revision()
checkpoint(); gap = verifier.missing_claims(); replan(gap) if allowed
```

## 故障恢复、建议目标与取舍

worker 超时从检查点重试一次；毒来源隔离；部分成功允许汇合但必须标缺口；协调器重启后由事件重建，已完成只读搜索可复用。建议目标：重复任务提交率 0、旧 plan 写入率 0、取消响应 P95 ≤2 秒、检查点恢复一致率 100%、并发上限默认 4。更高并发缩短时间但增加重复和配额争抢，关键来源应串行核验。

## 安全与成本权衡

worker 只持有短期只读能力，不能提交报告或扩展工具权限；跨分支状态按 run 隔离。提高并发可降低墙钟时间，却放大搜索费、重复和限流，应以关键路径和分支边际收益动态分配槽位。

## 验收与证据

对 DAG 运行拓扑、并行汇合、取消、旧版本迟到、worker 崩溃和协调器恢复测试；比较事件重放前后计划、预算和证据引用集合。保存状态事件、plan diff、租约、重试键、汇合结果和终态断言。

回放从归档 evidence 重算 claim/citation，不重新访问外部来源；重新检索属于新 run/snapshot，不覆盖旧结论。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C03-N03-并行分支汇合取消与竞态]] · [[K04-C05-N03-尝试重跑分叉与执行谱系]] · [[K04-C09-N03-恢复重放迁移与兼容]] · [[P0-01-项目总览]] · [[P1-05-项目总览]] · [[QB-K09-规划推理与搜索算法#Q-K09-005：计划执行到一半，何时局部修补、何时全量重规划？|Q-K09-005]]

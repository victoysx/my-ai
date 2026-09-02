---
id: P4-01-FINOPS
title: 企业 Agent 平台容量成本与 FinOps
type: project
maturity: P4
project_code: P4-01
domains: [K15-工程化与生产运维, K04-Agent系统架构, K03-产品与需求工程]
status: reviewed
aliases:
  - Agent 平台 FinOps
tags:
  - project/p4
  - platform/finops
date: 2026-08-26
created: 2026-08-26
updated: 2026-09-02
---

# 企业 Agent 平台容量成本与 FinOps

## 容量模型

容量不能只看 API QPS。一次任务可能扇出模型、检索、工具、Agent 节点与人工队列，应按到达率、并发、服务时间和扇出建模：`并发需求 ≈ 峰值任务到达率 × p95任务时长 × 平均有效并行度`。分别约束模型 RPM/TPM、工具连接池、队列、Worker、向量查询、状态 IOPS、人工审批和日志吞吐，并为重试放大和突发保留裕量。

准入从 tenant/application/task 三层执行：速率、并发、Token、工具次数、Agent 扇出、墙钟时间和费用预算。达到软阈值告警或降级，达到硬阈值拒绝新分支并安全收束；不能因 Agent 递归创建子任务绕过父任务预算。

## 成本事件与分配

```json
{
  "cost_event_id": "cost_01J...",
  "tenant_id": "t-a",
  "application_id": "assistant",
  "task_id": "task_01J",
  "run_id": "run_01J",
  "capability_id": "model.generate",
  "provider_sku": "model-x",
  "usage": {"input_tokens": 4200, "output_tokens": 900, "cached_tokens": 1800},
  "price_version": "price@2026-08-01",
  "direct_cost": 0.043,
  "currency": "USD",
  "allocation_policy": "shared-platform@3",
  "occurred_at": "2026-08-26T10:00:00Z"
}
```

直接成本包括模型、Embedding、重排、工具/API、计算、存储和网络；共享成本通过明确策略按任务、usage 或中心承担分配；人工复核与失败重跑单独计量。价格、汇率和分配策略版本化，历史账单不可用当前价格静默重算。

## 噪声租户实验

先分别跑 tenant-a/tenant-b 单租户基线，再保持 tenant-a 稳定负载、把 tenant-b 按 `1 → 5 → 10` 阶梯放大并注入退款回读慢化。验证 tenant-b 的队列、预算和熔断只影响自身，tenant-a 的 P95、配额与成本标签不被污染。

成本分别归属模型、工具、存储、观测、共享控制面与人工；共享项无法合理分配时列中心承担，不强摊。对 verified、refused、handoff、unknown 分开核算，没有真实价格时标 `calibration_required`。

## 单位经济性与归因

报告每成功任务、每可验证答案、每已完成业务动作的成本，同时保留失败、拒绝、人工与安全事件。缓存节省、批处理和低价模型仅在质量/时延/隔离门禁不回退时计为优化。平台价值用接入周期、复用率、质量、风险和运维负担共同评价，不把总调用量增长当价值。

## 预测、预算与异常

按租户和应用使用历史、发布计划、季节峰值和价格变化预测；预算 owner 承担超支决策。异常检测关注任务扇出、输出 Token、重试率、缓存失效、新版本单位成本和未分配成本。预算耗尽时按批准顺序减少探索性评测、并行 Agent、非关键重排或转人工，不能关闭安全检查。

## 验收与证据

以固定任务集对账供应商 usage、网关事件、成本账本和租户报表，验证重试、缓存、回退、共享成本和价格切换。注入递归扇出与预算耗尽，保存准入决定、任务终态、账单差异和降级说明。建议初始目标为可归属或显式中心承担成本占比 ≥95%，但须经真实对账后才能宣称达成。

实验结束清空配额覆写、队列、缓存和成本 seed，核对两租户 effect/ledger。任何跨租户资源借用未被记录或噪声导致安全门降级，本轮结论作废。

## 关联页面

[[P4-01-项目总览]] · [[P4-项目地图]] · [[K04-C12-N01-容量模型扩展轴与准入控制]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[K03-C07-N02-全生命周期成本模型]] · [[QB-K15-工程化与生产运维#Q-K15-006：Token、工具与人工成本怎样归因到成功业务结果？|题卡 Q-K15-006]]

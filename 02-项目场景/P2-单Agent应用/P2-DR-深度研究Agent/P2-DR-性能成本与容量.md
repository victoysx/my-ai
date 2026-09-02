---
id: P2-DR-PERFORMANCE
title: 深度研究Agent性能成本与容量
type: project
maturity: P2
project_code: P2-DR
domains: [K04-Agent系统架构, K09-规划推理与搜索算法, K15-工程化与生产运维]
status: reviewed
aliases: [深度研究性能, P2-DR 容量成本]
tags: [project/p2, performance, cost, capacity]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent性能成本与容量

## 角色、触发与交付物

容量负责人规划搜索/抓取/模型配额；协调器按新任务、分支汇合、边际收益和预算执行准入；产品按通过门禁的报告核算。交付物是阶段耗时、并发、来源/Token 成本、饱和点和停止/降级记录。

## 状态、预算与接口

`ADMITTED → FANOUT_BUDGETED → RUNNING → MARGINAL_GAIN_CHECK → CONTINUE | SATURATED | BUDGET_STOP | QUEUED`。

```ts
type ResearchBudget = {max_minutes:number; max_searches:number; max_fetches:number;
  max_sources:number; max_tokens:number; max_cost:number; concurrency:number;
  used:{minutes:number; searches:number; sources:number; tokens:number; cost:number}};
```

```pseudo
gain = new_supported_key_claims / max(1, newly_processed_sources)
if two_rounds(gain < .05): stop(SATURATION)
if predicted_cost > remaining: prioritize_open_critical_gaps_or_stop()
```

容量计算先统一到“研究任务 QPS”，不能直接把模型 RPM 与搜索 QPS 取最小值：

```pseudo
peak_task_qps = (incoming_task_rpm / 60) * burst_factor
concurrency_qps = run_concurrency_slots * target_utilization / service_time_s
model_qps = model_rpm / 60 / avg_model_calls_per_task
search_capacity_qps = search_qps / avg_search_calls_per_task
fetch_capacity_qps = fetch_qps / avg_fetch_calls_per_task
sustainable_task_qps = min(concurrency_qps, model_qps, search_capacity_qps, fetch_capacity_qps)
required_run_concurrency = ceil(peak_task_qps * service_time_s / target_utilization)
admit_only_if(peak_task_qps <= sustainable_task_qps && run_concurrency_slots >= required_run_concurrency)
```

`service_time_s`、并发槽位和平均调用次数必须按完整研究任务统计；`target_utilization < 1` 留出排队余量，`burst_factor ≥ 1` 表示相对稳态流量的突发放大。瓶颈最小值与 Little 定律并发估算只是起点：长尾来源、分支扇出、重试相关性和供应商限流会改变实际饱和点，必须用短/中/长任务混合压测校准。

## 边际证据容量实验

用固定 Brief 分别跑 1/2/3 个并行分支与每分支 1→3→5 次搜索，记录新独立 evidence/次、重复率、claim coverage、时延和成本。连续两轮无新独立证据即停止；不得用重复来源提高 coverage。

成本按检索、下载/解析、模型、citation verify 和人工复核分账；没有真实价格时保留调用/token/CPU 并标 `calibration_required`。拥塞先取消低价值分支，保留来源/引用验证。

## 故障恢复、建议目标与取舍

搜索限流降低并发并退避；抓取积压优先关键计划节点；模型配额不足先保留 claim 表再延后写作。建议初始目标：20 分钟、24 次搜索、40 个入选来源、并发 4；1 秒内展示状态；预算偏差 ≤10%；成功报告成本 100% 可归因。并发提高速度但增加重复/限流，来源去重应在早期完成；缓存必须按抓取时点和权限隔离。

## 安全与成本权衡

降级只能减少并发、候选来源或延后写作，不能绕过来源策略、权限和引用验证。缓存按主体、权限、抓取时点与策略版本隔离会降低命中率，但防止私有来源跨任务泄露；容量规划以通过门禁的报告成本为准。

## 验收与证据

用短/中/长研究集进行阶梯负载、突发、限流和慢源测试；记录阶段 P50/P95/P99、队列、搜索/抓取/Token、边际收益和通过门禁报告成本。验证预算硬停止、取消与缓存失效，报告原始配置、样本量、瓶颈和饱和点。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[K04-C12-N01-容量模型扩展轴与准入控制]] · [[K04-C03-N02-循环终止预算与静默判定]] · [[P0-01-项目总览]] · [[P1-项目地图]] · [[A-K09-006-ToT分支评分回溯与预算|深度答案]] · [[QB-K09-规划推理与搜索算法#Q-K09-008：怎样让规划器理解 token、时间与工具成本？|Q-K09-008]]

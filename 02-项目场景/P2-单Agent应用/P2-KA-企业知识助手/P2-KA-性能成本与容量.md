---
id: P2-KA-PERFORMANCE
title: 企业知识助手性能成本与容量
type: project
maturity: P2
project_code: P2-KA
domains: [K04-Agent系统架构, K13-数据评测与实验, K15-工程化与生产运维]
status: reviewed
aliases: [知识助手性能, P2-KA 容量成本]
tags: [project/p2, performance, cost, capacity]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手性能成本与容量

## 角色、触发与交付物

容量负责人根据并发、文档变更和模型配额做计划；控制器在请求到达、预算逼近或依赖拥塞时执行准入/降级；财务与产品按成功任务而非调用量核算。交付物是阶段延迟、吞吐、成本归因、容量曲线和降级记录。

## 状态、结构与计算接口

`ADMITTED → RETRIEVAL_BUDGETED → GENERATION_BUDGETED → RUNNING → WITHIN_BUDGET | DEGRADED | REJECTED`。预算键包含租户、风险级、模型/索引版本。

```ts
type Budget = {deadline_ms:number; max_tokens:number; max_retrieval_rounds:number;
  max_cost_budget:number; priority:"high-risk"|"normal"; consumed:{ms:number;tokens:number;cost:number}};
```

```pseudo
peak_qps = (incoming_rpm / 60) * burst_factor
concurrency_qps = concurrency_slots * target_utilization / service_time_s
model_qps = model_rpm / 60 / avg_model_calls_per_request
search_capacity_qps = search_qps / avg_search_calls_per_request
verifier_capacity_qps = verifier_qps / avg_verifier_calls_per_request
sustainable_qps = min(concurrency_qps, model_qps, search_capacity_qps, verifier_capacity_qps)
required_concurrency = ceil(peak_qps * service_time_s / target_utilization)
admit_only_if(peak_qps <= sustainable_qps && concurrency_slots >= required_concurrency)
if queue_wait + predicted_service > deadline: degrade_or_reject()
cost_per_success = total_model_search_compute_cost / supported_answers
```

所有吞吐量统一为 QPS：RPM 先除以 60，再除以每请求平均调用次数；`service_time_s` 与并发槽位按同一任务粒度统计。`target_utilization` 为小于 1 的目标利用率，`burst_factor ≥ 1` 把稳态到达率放大为峰值。该瓶颈公式和 Little 定律并发估算只是容量规划起点，尚未包含延迟分布、批处理、重试相关性与下游排队，必须以阶梯和突发压测校准。

## 目标门槛与恢复

建议目标：简单问答 P50 ≤2 秒、P95 ≤4 秒；错误预算耗尽即暂停放量；检索 ≤900ms、生成 ≤2.2s、验证 ≤500ms；每任务最多 2 轮检索；成功任务的 `max_cost_budget` 由冻结压测基线与业务预算填写。限流先减少候选数/非关键验证，再降级为授权搜索结果；绝不跳过 ACL。缓存污染或版本漂移时按权限摘要与快照批量失效。

## 可复现的两阶段容量实验

阶段 A 只跑 `KA-DEMO-01` 单请求，记录身份/检索/生成/验证/确认/工具六段延迟和调用数，用于发现串行瓶颈；阶段 B 复用同一输入分布做 `1 → 5 → 10` 并发阶梯与一次突发，记录饱和点、队列和降级终态。每轮固定 warm-up、样本数、模型配额和缓存状态。

报告同时给冷缓存与热缓存结果，并按“受支持问答”“安全拒答”“成功写入”分别计算成本；不能用便宜的拒答稀释成功任务成本。没有真实价格或稳定配额时保留原始 token/调用数并标记 `calibration_required`。

## 安全与成本权衡

语义缓存可降本但跨用户复用风险高，只缓存授权无关的查询解析或公共文档结果；答案缓存读取时重授权。增加重排候选提高长尾召回却增加 P95，需按风险级动态 `top_k`。批量 embedding 适合离线索引，不应拖延撤销墓碑。

## 验收与证据

用代表性查询分布执行阶梯负载、突发、配额耗尽与依赖慢化测试，按阶段记录 P50/P95/P99、队列、吞吐、token 和成功任务成本；分别验证缓存命中/失效及降级时 ACL 不被跳过。容量结论须给原始压测配置、样本量、瓶颈和饱和点。

实验结束清空夹具缓存与配额覆写，保存负载脚本参数、阶段直方图、错误分桶和版本清单。任一降级样本绕过 ACL、引用验证或确认门，容量结论即作废。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C12-N01-容量模型扩展轴与准入控制]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[K04-C06-N01-请求响应截止时间与背压]] · [[P0-项目地图]] · [[P1-项目地图]] · [[QB-K15-工程化与生产运维#Q-K15-005：如何建立 Agent 的端到端延迟、吞吐和容量模型？|Q-K15-005]]

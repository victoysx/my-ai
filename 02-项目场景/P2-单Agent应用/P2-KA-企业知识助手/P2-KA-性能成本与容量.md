---
id: P2-KA-PERFORMANCE
title: 企业知识助手性能成本与容量
type: project
maturity: P2
project_code: P2-KA
domains: K04-Agent系统架构, K13-数据评测与实验, K15-工程化与生产运维
status: reviewed
aliases: [知识助手性能, P2-KA 容量成本]
tags: [project/p2, performance, cost, capacity]
created: 2026-08-26
updated: 2026-08-26
---

# 企业知识助手性能成本与容量

## 角色、触发与交付物

容量负责人根据并发、文档变更和模型配额做计划；控制器在请求到达、预算逼近或依赖拥塞时执行准入/降级；财务与产品按成功任务而非调用量核算。交付物是阶段延迟、吞吐、成本归因、容量曲线和降级记录。

## 状态、结构与计算接口

`ADMITTED → RETRIEVAL_BUDGETED → GENERATION_BUDGETED → RUNNING → WITHIN_BUDGET | DEGRADED | REJECTED`。预算键包含租户、风险级、模型/索引版本。

```ts
type Budget = {deadline_ms:number; max_tokens:number; max_retrieval_rounds:number;
  max_cost:number; priority:"high-risk"|"normal"; consumed:{ms:number;tokens:number;cost:number}};
```

```pseudo
capacity = min(model_rpm/avg_calls, search_qps, verifier_qps)
if queue_wait + predicted_service > deadline: degrade_or_reject()
cost_per_success = total_model_search_compute_cost / supported_answers
```

## 目标门槛与恢复

建议目标：简单问答 P50 ≤2 秒、P95 ≤4 秒；错误预算耗尽即暂停放量；检索 ≤900ms、生成 ≤2.2s、验证 ≤500ms；每任务最多 2 轮检索；成功任务候选预算 ≤0.08 元。限流先减少候选数/非关键验证，再降级为授权搜索结果；绝不跳过 ACL。缓存污染或版本漂移时按权限摘要与快照批量失效。

## 安全与成本权衡

语义缓存可降本但跨用户复用风险高，只缓存授权无关的查询解析或公共文档结果；答案缓存读取时重授权。增加重排候选提高长尾召回却增加 P95，需按风险级动态 `top_k`。批量 embedding 适合离线索引，不应拖延撤销墓碑。

## 验收与证据

用代表性查询分布执行阶梯负载、突发、配额耗尽与依赖慢化测试，按阶段记录 P50/P95/P99、队列、吞吐、token 和成功任务成本；分别验证缓存命中/失效及降级时 ACL 不被跳过。容量结论须给原始压测配置、样本量、瓶颈和饱和点。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C12-N01-容量模型扩展轴与准入控制]] · [[K04-C07-N03-限流配额并发与成本预算]] · [[K04-C06-N01-请求响应截止时间与背压]] · [[P0-项目地图]] · [[P1-项目地图]] · [[QB-K15-工程化与生产运维#Q-K15-005：如何建立 Agent 的端到端延迟、吞吐和容量模型？|Q-K15-005]]

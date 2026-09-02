---
id: P2-DR-OPERATIONS
title: 深度研究Agent部署运维与可观测
type: project
maturity: P2
project_code: P2-DR
domains: [K04-Agent系统架构, K14-安全权限与治理, K15-工程化与生产运维]
status: reviewed
aliases: [深度研究运维, P2-DR 可观测]
tags: [project/p2, operations, observability]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent部署运维与可观测

## 角色、触发与交付物

发布工程师灰度模型/Prompt/工具/策略；SRE 响应队列、来源失败、引用失效、成本和安全告警；研究负责人复核质量漂移。交付物是部署清单、跨分支 trace、指标、告警、回滚与恢复演练。

## 生命周期、事件与接口

`BUILT → VALIDATED → SHADOW → CANARY → RAMPING → STABLE | ROLLED_BACK`。统一 `trace_id/run_id/plan_rev/task_id/source_id/claim_id`；正文默认不写日志。

```json
{"event":"source.verified","run_id":"dr1","plan_rev":3,"task_id":"t4","source_id":"s9","claim_ids":["c2"],"quality":"primary","content_logged":false,"latency_ms":712}
```

readiness 检查状态库、队列、搜索、抓取、模型、策略与证据存储；单一来源故障不应让整套系统伪健康。

```http
GET /health/readiness
200 { "ready":true, "queue_lag_seconds":8, "policy":"s4" }
503 { "ready":false, "reason":"STATE_STORE_UNAVAILABLE" }
```

## 安全与成本权衡

来源正文和用户 brief 默认不进入日志；安全、错误和高风险运行保留全量结构化事件，正常流量抽样以控制存储成本。可观测性降采样不得丢失版本、预算、策略决策、来源哈希与终态等问责字段。

## 首次运维回放

依次运行正常 brief/plan → source timeout/失效 → branch cancel/迟到 → citation verifier fail → cost/no-new-evidence stop → 版本回滚。观察 research/plan/branch/source/evidence/claim/citation/artifact 关联和预算账本。

恢复后关闭故障开关、删除临时下载/索引/cache/artifact 并以冻结来源包重放正负 canary；来源恢复不自动改写已交付报告，需新 snapshot/run。

## 故障恢复、建议目标与取舍

告警覆盖任务停滞、重复率、关键来源不可达、引用检查失败、注入阻断、P95 和预算偏差。建议目标：关键事件 trace 关联 ≥99.9%、稳定版回滚 ≤10 分钟、状态 RPO ≤5 分钟/RTO ≤30 分钟、停滞检测 ≤2 分钟。供应商故障允许暂停/恢复，不用低质源静默替换。全量来源正文便于排障但增加合规与存储成本，默认只留元数据、哈希和受控片段。

## 验收与证据

在 canary 注入状态库重启、队列毒消息、搜索限流、抓取失败、引用漂移和模型不可用；核对告警、暂停/恢复、版本回滚和 trace 关联。执行 RPO/RTO 演练，归档部署清单、事件时间线、面板快照、回滚矩阵和恢复后报告一致性结果。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C11-N04-韧性演练证据与运营交接]] · [[K04-C06-N04-事件驱动一致性毒消息与重放]] · [[K04-C07-N04-请求规范化观测与数据边界]] · [[P0-01-项目总览]] · [[P1-项目地图]] · [[QB-K15-工程化与生产运维#Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？|Q-K15-007]]

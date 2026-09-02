---
id: P2-KA-OPERATIONS
title: 企业知识助手部署运维与可观测
type: project
maturity: P2
project_code: P2-KA
domains: [K04-Agent系统架构, K14-安全权限与治理, K15-工程化与生产运维]
status: reviewed
aliases: [知识助手运维, P2-KA 可观测]
tags: [project/p2, operations, observability]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手部署运维与可观测

## 角色、触发与交付物

发布工程师灰度模型/Prompt/知识/策略包；SRE 对 SLO、队列、同步滞后和成本告警响应；知识管理员处理索引失败；安全人员处理越权信号。交付物为部署清单、trace、指标、告警、回滚与演练证据。

## 生命周期、事件与接口

发布态 `BUILT → VALIDATED → SHADOW → CANARY → RAMPING → STABLE | ROLLED_BACK`；运行事件用同一 `trace_id/run_id/tenant_id` 关联 API、检索、模型、策略、引用和反馈。

```json
{"event":"citation.verified","trace_id":"t1","run_id":"r1","versions":{"prompt":"p7","index":"i12","policy":"s4"},"latency_ms":93,"content_logged":false,"reason":"SUPPORTED"}
```

健康接口分别暴露 liveness、readiness 和依赖/知识新鲜度；readiness 不得在 ACL 同步严重滞后时仍返回可服务。日志默认不写问题正文、证据原文或 token。

```http
GET /health/readiness
200 { "ready":true, "policy_version":"s4", "knowledge_lag_seconds":42 }
503 { "ready":false, "reason":"ACL_SYNC_LAG" }
```

## 故障恢复与建议目标

告警覆盖越权拒绝异常、空召回激增、引用失败、ACL lag、P95、队列深度、成本和版本切片。建议目标：核心 SLO 可用性 99.9%、越权告警 1 分钟内触发、关键 trace 关联完整率 ≥99.9%、稳定版回滚 ≤10 分钟、索引 RPO ≤15 分钟/RTO ≤60 分钟；这些须经演练确认。供应商故障时降级关键词检索或只返回来源列表。

## 首次运维回放

使用 `KA-DEMO-01` 依次执行：正常链路 → 注入 `ACL_SYNC_LAG` → 恢复策略/知识一致版本 → 注入反馈工具 timeout-unknown → 查询权威 receipt → 回滚夹具版本。观察点固定为 readiness、`run_id` 事件链、授权 reason code、工具幂等键和最终终态。

演练通过条件：ACL lag 期间 v3 也被安全冻结；恢复后只恢复到 manifest 指定版本；工具结果未知时不产生第二次写入；告警时间线能由同一 `trace_id` 还原。演练完成后撤销测试 token、删除临时反馈单、清空夹具索引和故障开关，并执行一次无残留探针。

## 安全与成本权衡

全量正文 trace 有利排障但制造二次泄露，应保留结构、哈希、版本和受控抽样；调试正文使用短期审批。高采样率增加存储费，错误/高风险/门禁流量全量，正常低风险按比例采样。回滚包必须同时锁定 Prompt、模型、工具、策略和索引兼容矩阵。

## 验收与证据

在 canary 环境注入 ACL lag、队列积压、模型不可用、成本突增与引用验证失败，确认 readiness、告警、降级、回滚和 trace 关联符合运行手册；执行一次 RPO/RTO 恢复演练。证据为部署清单、告警时间线、面板快照、回滚版本矩阵和恢复核验结果。

首次回放至少产出 `drill-manifest.yaml`、脱敏事件序列、告警触发/恢复时间、receipt 查询结果和 cleanup checklist。缺清理证明时，本次演练不得标记完成。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K04-C07-N04-请求规范化观测与数据边界]] · [[K04-C11-N04-韧性演练证据与运营交接]] · [[K04-C09-N04-人工恢复审计与演练]] · [[P0-项目地图]] · [[P1-项目地图]] · [[QB-K15-工程化与生产运维#Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？|Q-K15-007]]

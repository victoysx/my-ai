---
id: P4-01-OBSERVABILITY
title: 企业 Agent 平台可观测性与 SLO
type: project
maturity: P4
project_code: P4-01
domains: [K15-工程化与生产运维, K04-Agent系统架构, K13-数据评测与实验]
status: reviewed
aliases:
  - Agent 平台 SLO
tags:
  - project/p4
  - platform/observability
date: 2026-08-26
created: 2026-08-26
updated: 2026-09-02
---

# 企业 Agent 平台可观测性与 SLO

## 观测模型

一条根 Trace 对应一次 Task/Run，子 Span 覆盖编排节点、模型、检索、工具、策略、队列、人工审批和状态存储。必需关联键包括 tenant、application、environment、task/run/attempt、Agent/能力/策略版本和结果类；动态原文、用户 ID、Prompt、密钥和高基数业务对象不作为 Metric 标签。

事件用于有时间点的状态变化与回执，Span 用于有持续时间的操作，Metric 用于聚合趋势，Log 用于受控诊断。质量信号与运行信号关联但不混淆：模型请求成功不代表任务成功，任务完成也不代表业务副作用正确。

## Trace Schema 示例

```json
{
  "trace_id": "4bf92f...",
  "span_id": "00f067...",
  "name": "agent.tool.invoke",
  "attributes": {
    "tenant.id": "t-a",
    "agent.application.id": "assistant",
    "agent.run.id": "run_01J",
    "agent.attempt.id": 2,
    "capability.id": "tool.crm.create_ticket",
    "capability.version": "2.1.0",
    "policy.version": "12",
    "result.class": "success",
    "degraded": false
  },
  "events": [{"name": "business.receipt", "attributes": {"receipt.digest": "sha256:..."}}]
}
```

## 双消费者证据回放

tenant-a 从 query 到 citation，tenant-b 从 conversation 到 approval/refund/response，统一传播 tenant/application/task/run/attempt/trace，但业务字段分开。观测平台只保存必要标识、版本、reason、耗时和 evidence ref，不复制知识正文、客户信息或凭据。

注入 telemetry gap、错 tenant tag 和审计延迟：缺口显式标记，不把无数据当 0；错 tag 在写入指标前隔离；业务 effect 与 telemetry/outbox 分开结算。两租户 SLO 与错误预算分别计算。

## SLI 与建议 SLO

平台级 SLI 包括控制面/API 可用性、任务在截止时间内终态率、队列年龄、依赖错误、取消收束、检查点恢复、Trace 完整率、成本归属率和安全探针；租户级另有任务质量、人工接管和业务护栏。建议控制面月可用性 99.9%、关键任务 Trace 完整率 99.9%、越权探针失败为 0；具体任务时延与质量由租户声明。均为建议目标，不是实测。

错误预算按 SLO 和租户等级独立计算。快速/慢速 burn-rate 告警优先于静态瞬时阈值；安全硬门禁不允许用错误预算交换。错误预算耗尽时冻结高风险发布、降低递归/并行上限或停止新租户接入，而不是静默扩容掩盖质量问题。

## 数据最小化与采样

默认采集结构化元数据和摘要，正文仅在明确目的、受控权限和保留期内保存。错误、长尾延迟、安全拒绝和新版本优先尾部采样，成功流量按租户公平采样；采样决定和配置版本写入 Trace，确保“未见错误”不被误读为“没有错误”。审计日志与调试日志分权存储。

## 验收与证据

选择一个跨模型、检索、工具和人工审批的任务，验证任一业务回执可反查完整调用链；注入队列积压、供应商超时、采样、版本回滚和日志脱敏。保存 Trace 完整性报告、SLI 重算、告警触发/恢复、采样分布和敏感字段扫描。任何关键副作用无 Trace 或正文泄漏普通日志都失败。

首次回放要求从 trace 下钻到 policy、capability、effect 和 audit ref，并能反向从业务对象定位 run；任一关联键串租为硬失败。

## 关联页面

[[P4-01-项目总览]] · [[P4-项目地图]] · [[K04-C02-N04-流追踪可见性与一致性验证]] · [[K04-C05-N01-身份层级关联与追踪键]] · [[K03-C05-N02-非功能需求与服务目标]] · [[QB-K15-工程化与生产运维#Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？|题卡 Q-K15-007]]

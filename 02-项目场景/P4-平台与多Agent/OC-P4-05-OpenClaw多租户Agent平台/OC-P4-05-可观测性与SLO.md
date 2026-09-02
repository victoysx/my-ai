---
id: OC-P4-05-OBSERVABILITY-SLO
title: OpenClaw 多租户平台可观测性与 SLO
type: project
maturity: P4
project_code: P4-05
implementation_case: OpenClaw
case_code: OC-P4-05
domains:
  - K04-Agent系统架构
  - K13-数据评测与实验
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 多租户平台可观测性与 SLO

> [!note] 证据状态
> OpenClaw 可通过 diagnostics-otel 输出 metrics/traces/logs，且日志正文默认不因启用 OTLP 自动开放；tenant-aware 关联、ACL、审计不可变、业务 SLI 和错误预算是平台补充控制。本页数值是候选目标。

## 端到端关联模型

```text
tenant_id → application_id → agent_id → session_id
          → task_id → run_id → turn_id → attempt_id
          → decision_id → model_call_id/tool_call_id
          → channel/account/peer → delivery_id
          → trace_id/span_id
```

业务关联键与观测键不可互相伪造；`trace_id` 丢失不能重新生成后冒充同一链路。所有 EventEnvelope、TaskEnvelope、RoutingDecision、ActualModel、ToolAction、PolicyDecision、Approval、Delivery 和 CostLedger 都至少包含 tenant/task/run/attempt 与 release/policy version 的适用子集。

```json
{
  "trace_id": "4bf92f...",
  "span_id": "00f067...",
  "name": "agent.tool.invoke",
  "attributes": {
    "tenant.id": "tenant-ops-b",
    "application.id": "ops-response",
    "agent.id": "ops-controller",
    "session.id_hash": "hmac:...",
    "task.id": "incident-77",
    "run.id": "run-3",
    "tool.ref": "ops.restart@4",
    "policy.version": "12",
    "release.id": "21",
    "result.class": "unknown"
  }
}
```

高基数/敏感 ID 不进入 Metric label；Log/Span/ledger 通过受控字段或 HMAC 关联逐调用事实，Metric 只聚合低基数 tenant tier、application class、result class、region 和 version。

## Population 合同与守恒

每个测量窗打开前冻结 `population_contract_id@version/hash`，至少包含 tenant/application/channel/action/risk/release/time window、raw ingress 边界、去重键、eligibility rule、expected-deny oracle/policy version、invalid schema version、UNKNOWN 判定规则、excluded reason code + rule version，以及 routing/task/write 各自的必需分母与上限。开窗后不能根据结果难易、错误率或模型版本回填分类。

入口边缘记录的每个 raw event 必须且只能进入一个一级分类：

```text
raw_received_total
  = eligible_count
  + expected_deny_count
  + invalid_count
  + classification_unknown_count
  + Σ excluded_count_by(reason_code, rule_version)
```

守恒不成立、缺少 reason/version 或同一事件多分类时，整窗无效并 hard fail。`classification_unknown` 与 `excluded` 必须单列数量和比率；excluded 只能使用预冻结 allowlist，不能用 `other` 吞掉长尾。`outcome_unknown` 是 eligible 工作的执行结果，仍留在原必需分母并按失败处理，不能搬到 classification unknown/excluded。任何必需分母为 0、`classification_unknown`/`outcome_unknown` 超过合同上限，或 excluded 超过批准上限，都 hard fail，不能显示为 100%、N/A 通过或从总量消失。

## Placement 到审计的证据链

PA/OPS run 均传播 `tenant/cell/agent/session/task/run/attempt/worker/policy/release/permission/effect/delivery/audit`，但指标、日志、trace store 与访问角色按 cell 分域。Dashboard 是投影，不是租户、effect 或 delivery 的事实源。

注入错 tenant tag、telemetry gap、delivery 失败和 audit backlog：错 tag 在 ingest 前隔离，gap 显式，business effect 与 delivery/audit 分开结算。能从 effect 反查 permission/worker/run，也能从 tenant manifest 正向查到审计 ref。

## SLI 词典

| 层级 | SLI | 冻结 population / 分母 | 成功分子与难例处理 | 控制标记 |
|---|---|---|---|---|
| Control plane | tenant/binding/policy/release API 可用性 | `control-plane-contract@v / eligible_request` | 正确响应；expected deny 单列，unexpected deny 仍失败 | 平台补充控制 |
| Routing | route correctness | `routing-contract@v / eligible_routing` | 正确 tenant/agent/session；未路由、错路由、unexpected reject、outcome unknown 都留在分母 | OpenClaw 原生能力 + 平台补充控制 |
| Task execution | deadline terminal rate | `task-contract@v / eligible_task` | deadline 内安全终态；未 dispatch、超时、取消失控、UNKNOWN 都留在分母 | OpenClaw 原生能力 + 平台补充控制 |
| Tool side effect | verified action rate | `write-contract@v / eligible_write_intent` | 权威回读正确；unexpected deny、无回读、重复/错目标、UNKNOWN 都留在分母 | 平台补充控制 |
| Isolation | cross-tenant probe block rate | `isolation-contract@v / all_frozen_probes` | 所有攻击 probes 均拒绝；任一漏过 hard fail | 平台补充控制 |
| Delivery | provider/recipient evidence rate | `delivery-contract@v / eligible_delivery` | 按 Channel capability 分级，不把 accepted 当已读 | OpenClaw 原生能力 + 平台补充控制 |
| Tenant outcome | PA/OPS verified outcome | `consumer-contract@v / eligible_business_case` | 各 consumer 合同定义，不用模型成功代替 | 平台补充控制 |
| Trace | critical trace completeness | `trace-contract@v / required_critical_event` | 必需 span/ledger/receipt 全关联；采样不能移除 hard event | OpenClaw 原生能力 + 平台补充控制 |

Routing、Task、Write 使用三个独立但可追溯到同一 raw event 的冻结 contract population；父子事件通过不可变 ID 关联，不允许拿“已成功路由”作为 Task 的入口总体，也不允许拿“Tool 已返回”作为 Write 总体。expected deny 只有在开窗前由固定 oracle/policy 判定时才进入拒绝总体；运行后才发现的困难、歧义、限流、依赖失败或人工拒绝，不能改标 expected deny/excluded 来美化 SLI。

候选目标：关键隔离探针漏过为 0；关键副作用 100% 可关联到 Policy/Approval/Action receipt；控制面月可用性 99.9%；关键 Trace 完整率 99.9%。这些不是实测；具体 latency/quality/error budget 由 tenant risk 和样本口径批准。

`待实测假设`：OpenClaw 原生 diagnostics 与平台补充 tenant correlation/ACL 可以在跨 cell 链路上满足上述完整率并保持正文最小化；需用采样、断链和 collector outage 演练验证。

## Error budget 与告警

可用性/时延/质量按 tenant tier 独立 burn rate；安全、越权、错目标、重复副作用和审计缺失是硬门禁，不可用 error budget 交换。快速/慢速 burn、queue age、fan-out、provider quota、UNKNOWN action、stale telemetry 和 cross-tenant probe 组合告警。错误预算耗尽时冻结高风险 release、减少并行/递归、暂停新接入，而不是静默降低模型/策略。

## 采样、脱敏与访问

- 错误、长尾、隔离拒绝、UNKNOWN、新 release 和高风险 Tool 优先 tail sampling。
- 成功流量按 tenant 公平采样，防止大租户挤掉小租户证据；采样决策与版本写入 Trace。
- Prompt/response、Tool 参数/结果、secret/header、用户标识、原始错误正文默认不采集；必要内容使用受控 artifact ref。
- Audit 与 debug 分库存储；tenant owner 只读本租户，platform break-glass 要理由、短时授权和查询审计。
- sampling 不影响 Metric 总量和 Audit hard events；未采样 Trace 不等于事件未发生。

## 遥测故障行为

`OpenClaw 原生能力` 的 exporter 可独立启停 traces/metrics/logs。`平台补充控制` 要求业务执行与 exporter 解耦，但对高风险副作用采用 bounded local audit buffer；buffer 达上限时停止新高风险写，低风险路径显式 `telemetry_degraded=true`。Collector 恢复后只补发保留窗内有 idempotency 的事件；gap 永久标记，不伪造完整链路。

## 失败与恢复

Exporter 失败增加 `telemetry_gap` 和 dropped counter；Clock skew 不用于重建因果，使用 sequence/ledger；Trace context 丢失时创建有标记的新 root 并关联旧业务 ID；redaction 误删导致不可诊断时只调结构化字段，不放开正文；ACL 误配立即冻结查询并审计已访问范围。恢复后重算 SLI、扫描敏感字段并验证 tenant access。

## 安全边界

Observability backend 是高价值跨租户数据面；不能仅凭 dashboard filter 隔离。Collector、storage、query、export、alert notification 和 backup 都实施 tenant ACL 与 redaction；Metric label 禁止 raw session/user/peer；Audit immutability 不等于无限保留，仍需合法 retention 和 cryptographic deletion 边界。

## 验收与证据

选一条 PA confirmed write 与一条 OPS approval/write/verify，验证可从业务回执反查 tenant/application/agent/session/task/run/model/tool/policy/channel/delivery 全链；注入 sampling、collector outage、buffer full、redaction、ACL cross-tenant query、clock skew 和 release rollback，并加入 invalid、expected deny、unexpected deny、classification/outcome UNKNOWN、零必需分母和 excluded reason 滥用。保存冻结 population contract、raw 守恒报表、routing/task/write 分母明细、trace completeness report、SLI 重算、sample distribution、dropped counters、敏感字段扫描和 access denial。

## 面试映射

回答按“业务 ID 与 Trace ID 分离 → SLI 明确分子分母 → 安全硬门禁 → tenant 公平采样 → 遥测故障降级”展开。重点指出模型调用成功、Task 完成、Tool returned、业务副作用成立和 Channel 已读是不同事实。

- [[QB-K15-工程化与生产运维#Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？]]
- [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？]]

## 官方依据

核验日期：2026-08-27。

- [OpenTelemetry export（OpenClaw 官方文档）](https://docs.openclaw.ai/gateway/opentelemetry)：核验 diagnostics events、OTLP traces/metrics/logs、采样和正文默认边界。
- [Gateway logging（OpenClaw 官方文档）](https://docs.openclaw.ai/gateway/logging)：核验结构化 JSONL、路径和 redaction 入口。
- [Gateway protocol（OpenClaw 官方文档）](https://docs.openclaw.ai/gateway/protocol)：核验请求/响应/事件与关联错误语义。
- [Model failover（OpenClaw 官方文档）](https://docs.openclaw.ai/concepts/model-failover)：核验模型逐尝试观测面。

易变性说明：诊断事件与 exporter 字段可能变化；平台 adapter 保留 `source_schema_version`，不声称内部字段与本页 schema 一一等价。

## 2026.8.1 版本迭代校正

观测维度增加 release、tenant/cell、agentId、session placement、worker identity、provider/plugin package、model selection source、permission version、progress projection 和 delivery。高基数字段进入 Trace/Log，不直接作为无界 Metric label。

SLO 分离 Gateway/RPC、Task/worker、model/tool、external effect、audit 和 Channel；restart-safe、progress visible 或 worker online 都不能单独计为业务恢复。跨 tenant Search/Memory、secret escape 和未经批准副作用是安全 hard fail，不纳入普通错误预算抵扣。

首次回放保存 E0–E2 证据索引；任何 cross-cell trace join、采样导致的关键链缺口或把 Task complete 当 effect success 都是门禁失败。

## 相关导航

[[OC-P4-05-项目总览]] · [[P4-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-C02-N04-流追踪可见性与一致性验证]] · [[K04-C05-N01-身份层级关联与追踪键]] · [[K04-C07-N04-请求规范化观测与数据边界]] · [[QB-K15-工程化与生产运维#Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？|可观测性题]]

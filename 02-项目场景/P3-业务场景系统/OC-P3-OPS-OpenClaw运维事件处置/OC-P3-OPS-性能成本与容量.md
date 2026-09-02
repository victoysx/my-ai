---
id: OC-P3-OPS-CAPACITY
title: OpenClaw 运维事件处置性能成本与容量
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K11-多Agent系统
  - K12-性能成本与扩展
  - K13-数据评测与实验
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置性能成本与容量

## 最坏上界模型

设突发窗口 `W` 秒内原始告警 `A`，去重/关联后 incident `I ≤ A`；每个事故最多 `S` 个 specialist，每个 specialist 最多 `Q` 次遥测查询、`M` 次模型调用，查询重试上限 `R`，Controller 模型调用 `C`、工具调用 `controller_tool_calls`。冻结每次模型调用总 token 上限 `T_call=max_tokens_per_call`、每次遥测查询扫描上限 `B_query=max_scan_bytes_per_query`。按硬上界而非平均值预算：

```text
max_tool_calls = I × (S × Q × (1 + R) + controller_tool_calls)
max_model_calls = I × (C + S × M)
max_children_active = min(I × S, global_child_slots, provider_model_slots, telemetry_concurrency_slots)
provider_model_calls_in_window ≤ provider_model_qps × W
telemetry_queries_in_window ≤ telemetry_qps × W
```

`max_children_active` 的四个输入量纲都是并发 slots；QPS 不能直接放进 `min`，必须先乘冻结窗口 `W` 得到窗口内调用数约束。示例仅作容量演算：若策略冻结 `I=40, S=3, Q=4, R=1, controller_tool_calls=3`，最坏工具调用为 `40 × (3×4×2+3)=1080`；这不是压测结果。递归深度固定为 1，child 不得再 spawn，避免 `S^depth` 扇出。重试共享 incident 总 deadline 与 retry budget，不能每层独立重试放大。

## 每事故与突发成本硬上界

发布组合冻结 `price_catalog_version, currency, effective_at`，以及模型输入/输出 token 单价 `P_model_in/P_model_out`、各工具请求单价 `P_tool_request[type]`、遥测扫描字节单价 `P_scan_byte[source]`。若供应商只给统一 token 单价，则把输入/输出都取该目录中的最坏单价；任何未登记价格的 model/tool 不得参与自动处置。为便于执行门禁，令 `P_model_max`、`P_tool_max`、`P_scan_max` 分别是本发布组合中允许项的冻结最坏单价：

```text
max_tokens_per_incident = (C + S × M) × T_call
max_scan_bytes_per_incident = S × Q × (1 + R) × B_query
max_cost_per_incident =
  max_tokens_per_incident × P_model_max
  + (S × Q × (1 + R) + controller_tool_calls) × P_tool_max
  + max_scan_bytes_per_incident × P_scan_max
max_burst_cost = I × max_cost_per_incident
```

`max_cost_per_incident` 是冻结货币单位/incident，`max_burst_cost` 是同一货币单位/窗口 `W`；税费、网络和人工成本若适用，必须在价格目录另设最坏项后再放行，不能假设为零。Controller 在每个 model/tool call 前用已用量加该调用最坏预估做 admission；token、扫描字节、单事故成本或突发成本任一将越界，就取消可选 child、禁止新模型/遥测调用并转 `evidence-only + NEEDS_HUMAN`，不得临时换到未冻结价格或更宽权限的 provider/tool。

## 可复现容量切片

阶段 A 用 `OPS-INC-01` 单事故分解 alert/IMS、两 child、合并、审批等待（单独报告）、执行回读、outbox 时延与调用数；阶段 B 以固定告警重复率和 `1 → 5 → 10` 并发做 burst，注入一个 slow child 与 audit sink backlog。

固定可控时钟、child 并发/截止时间、worker 配额、retry cap 和 stub 延迟。拥塞时先裁剪低价值并行证据、保留 IMS/审批/回读；不得用共享 Controller 写权限或跳过审计换吞吐。unknown 与人工接管分别计成本。

## 阶段预算和背压

| 阶段 | 预算对象 | 超限行为 |
|---|---|---|
| admission/dedupe | CPU、IMS CAS、队列深度 | 先聚合低严重度重复事件 |
| evidence | 查询并发、`max_scan_bytes_per_query`、telemetry QPS/窗口 | 每源 semaphore、缩窗、超预算转 evidence-only |
| diagnosis | `max_tokens_per_call`、模型 slots/QPS、deadline | 减少可选 specialist，超预算停止新调用并输出未决假设 |
| approval | 值班/审批人容量 | 冻结新写提案，按严重度排队 |
| execution/verify | 每服务并发、变更锁、稳定窗 | 单服务串行，未知结果先对账 |
| delivery | Channel rate limit | 合并进度，最终状态优先 |

高严重度事故预留独立并发与人工容量；同一服务最多一个写 action active。队列 aging 防止低优先事故永久饥饿，但不能挤占紧急停止/回滚通道。

## 成本归因

按 `incident_id/run_id/specialist_id` 记录输入/输出 token、模型、遥测扫描量、工具请求、冻结价格目录版本、已用/剩余硬预算、缓存命中、人工分钟、审批等待和执行资源。核心单位为“每个已关闭且证据完整事故的总成本”，同时报告未关闭、转人工和误建议成本；仅除以成功事故会隐藏失败浪费。缓存键包含 incident、主体、证据版本和策略版本，禁止跨事故复用敏感正文。

## 降级梯

1. 提高告警去重强度但保留原始 locator；2. 只保 P0/P1 服务与核心证据；3. 取消可选 change review 或长日志分析；4. 停止模型扩展，生成确定性证据包；5. 冻结所有写动作；6. 全面切换人工指挥。每级都在 IMS 记录触发原因、有效期和恢复条件。

## 失败与恢复

Provider 429、遥测超时和队列积压分别熔断，避免共享重试风暴；child timeout 由 Controller 取消；模型 outage 或任一硬预算越界切 evidence-only，不静默换低质量/未定价模型给高风险建议；人工队列超载时不自动放宽批准。恢复采用逐级降载解除并观察错误预算，不一次性放开 backlog；新的价格目录只能作为新发布组合重新评审，不能中途重置事故预算。

## 安全边界

容量压力不能降低身份、环境、审批、幂等或 postcondition 校验。批量接口必须保持逐 target 授权和逐 action 回执；禁止用 shared sandbox、跨事故 cache 或更宽 Tool policy 换吞吐。成本日志不记录正文、secret 或原始 approval token。

## 验收与证据

压测包含 steady、burst、单服务热点、遥测 429、模型 429、审批拥塞和取消风暴；验证最坏工具/模型/child slots、QPS×窗口、token/call、scan bytes/query、单事故/突发成本上界、同服务写锁、队列优先级、人工容量与 evidence-only 转换。保存负载 manifest、冻结价格目录、逐阶段直方图、调用长表、预算拒绝原因、成本归因和无重复副作用断言。

## 面试映射

回答容量题先写“告警 → 事故 → specialist → 查询/模型 → 人工审批”的乘法上界，再说明去重、深度=1、全局 semaphore、总 retry budget 和降级；不能只说加机器或提高模型并发。

- [[QB-K15-工程化与生产运维#Q-K15-003：限流、并发和背压如何贯穿模型、工具与人工队列？]]
- [[QB-K11-多Agent系统#Q-K11-009：如何阻止级联失败、消息风暴和递归扇出？]]

## 官方依据

核验日期：2026-08-27。

- [Sub-agents](https://docs.openclaw.ai/tools/subagents)：可配置 `maxSpawnDepth`、`maxChildrenPerAgent`、`maxConcurrent` 与运行超时，child 各自产生上下文和 token 成本。
- [Configuration — agents](https://docs.openclaw.ai/gateway/config-agents)：Agent 级并发、模型和上下文预算需纳入容量模型。
- [Exec tool](https://docs.openclaw.ai/tools/exec)：工具 timeout、后台运行与批准等待影响阶段 deadline。
- [Prometheus metrics](https://docs.openclaw.ai/gateway/prometheus)：运行指标用于观测 Gateway/Agent 局部容量，不替代业务事故分母。

## 2026.8.1 版本迭代校正

并发默认提高后，事故风暴可能同时放大模型请求、subagent、遥测查询、审批通知和 executor 压力。容量模型按 severity/tenant/incident 分配 admission、child budget 和写动作配额，高风险事故不因进度卡数量获得更多执行权。

成本分母使用已达到业务后置条件且审计闭合的 incident task；失败、取消、unknown 和人工接管单独报告。remote worker、progress 存储、媒体证据和 provider fallback 进入总成本，不以 token 费用替代完整 FinOps。

结束后删除合成事故/change/outbox、关闭故障开关并查询 target effect 数；任一重复变更或跨事故证据混入使本轮容量结论作废。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|入口与交付容量]] · [[OC-P1-04-项目总览|Task 队列与并发]] · [[OC-P1-05-项目总览|诊断观测和 Provider 降级]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|容量压力下身份门禁]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|重试和幂等预算]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|背压后的恢复合同]]。

OC-P2-PA 实现参照：[[OC-P2-PA-性能成本与容量|渠道流量、模型/工具预算、背压与降级容量模型]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K11-领域地图]] · [[K12-领域地图]] · [[K13-领域地图]] · [[K15-领域地图]] · [[QB-K11-多Agent系统#Q-K11-009：如何阻止级联失败、消息风暴和递归扇出？|扇出控制题]]

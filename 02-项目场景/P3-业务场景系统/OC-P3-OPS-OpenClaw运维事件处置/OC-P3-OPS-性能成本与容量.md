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
updated: 2026-08-27
---

# OpenClaw 运维事件处置性能成本与容量

## 最坏上界模型

设突发窗口内原始告警 `A`，去重/关联后 incident `I ≤ A`；每个事故最多 `S` 个 specialist，每个 specialist 最多 `Q` 次遥测查询、`M` 次模型调用，查询重试上限 `R`，Controller 调用 `C`。建议按硬上界而非平均值预算：

```text
max_tool_calls = I × (S × Q × (1 + R) + controller_tool_calls)
max_model_calls = I × (C + S × M)
max_children = min(I × S, global_child_lane, provider_limit, telemetry_limit)
```

示例仅作容量演算：若策略冻结 `I=40, S=3, Q=4, R=1, controller_tool_calls=3`，最坏工具调用为 `40 × (3×4×2+3)=1080`；这不是压测结果。递归深度固定为 1，child 不得再 spawn，避免 `S^depth` 扇出。重试共享 incident 总 deadline 与 retry budget，不能每层独立重试放大。

## 阶段预算和背压

| 阶段 | 预算对象 | 超限行为 |
|---|---|---|
| admission/dedupe | CPU、IMS CAS、队列深度 | 先聚合低严重度重复事件 |
| evidence | 查询并发、扫描字节、provider QPS | 每源 semaphore、缩窗、取消低区分度查询 |
| diagnosis | token、模型并发、deadline | 减少可选 specialist，输出未决假设 |
| approval | 值班/审批人容量 | 冻结新写提案，按严重度排队 |
| execution/verify | 每服务并发、变更锁、稳定窗 | 单服务串行，未知结果先对账 |
| delivery | Channel rate limit | 合并进度，最终状态优先 |

高严重度事故预留独立并发与人工容量；同一服务最多一个写 action active。队列 aging 防止低优先事故永久饥饿，但不能挤占紧急停止/回滚通道。

## 成本归因

按 `incident_id/run_id/specialist_id` 记录输入/输出 token、模型、遥测扫描量、工具请求、缓存命中、人工分钟、审批等待和执行资源。核心单位为“每个已关闭且证据完整事故的总成本”，同时报告未关闭、转人工和误建议成本；仅除以成功事故会隐藏失败浪费。缓存键包含 incident、主体、证据版本和策略版本，禁止跨事故复用敏感正文。

## 降级梯

1. 提高告警去重强度但保留原始 locator；2. 只保 P0/P1 服务与核心证据；3. 取消可选 change review 或长日志分析；4. 停止模型扩展，生成确定性证据包；5. 冻结所有写动作；6. 全面切换人工指挥。每级都在 IMS 记录触发原因、有效期和恢复条件。

## 失败与恢复

Provider 429、遥测超时和队列积压分别熔断，避免共享重试风暴；child timeout 由 Controller 取消；模型 outage 切 evidence-only，不静默换低质量模型给高风险建议；人工队列超载时不自动放宽批准。恢复采用逐级降载解除并观察错误预算，不一次性放开 backlog。

## 安全边界

容量压力不能降低身份、环境、审批、幂等或 postcondition 校验。批量接口必须保持逐 target 授权和逐 action 回执；禁止用 shared sandbox、跨事故 cache 或更宽 Tool policy 换吞吐。成本日志不记录正文、secret 或原始 approval token。

## 验收与证据

压测包含 steady、burst、单服务热点、遥测 429、模型 429、审批拥塞和取消风暴；验证最坏工具/模型/child 上界、同服务写锁、队列优先级、人工容量与降级转换。保存负载 manifest、逐阶段直方图、调用长表、成本归因和无重复副作用断言。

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

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|入口与交付容量]] · [[OC-P1-04-项目总览|Task 队列与并发]] · [[OC-P1-05-项目总览|诊断观测和 Provider 降级]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|容量压力下身份门禁]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|重试和幂等预算]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|背压后的恢复合同]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K11-领域地图]] · [[K12-领域地图]] · [[K13-领域地图]] · [[K15-领域地图]] · [[QB-K11-多Agent系统#Q-K11-009：如何阻止级联失败、消息风暴和递归扇出？|扇出控制题]]

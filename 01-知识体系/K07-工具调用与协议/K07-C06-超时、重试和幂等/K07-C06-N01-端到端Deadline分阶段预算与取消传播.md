---
id: K07-C06-N01
title: 端到端 Deadline、分阶段预算与取消传播
type: knowledge
domain: K07-工具调用与协议
topic: 超时、重试和幂等
level: advanced
status: reviewed
aliases:
  - End-to-end Deadline and Cancellation
  - 调用时间预算
tags:
  - agent/tools/reliability
  - distributed-systems/deadline
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 端到端 Deadline、分阶段预算与取消传播

## 一句话结论

可靠调用先定义逻辑任务的端到端 deadline，再把剩余预算分给排队、连接、单次尝试、退避和结果核验；取消信号必须向下游传播并由业务处理器协作停止，但取消只能终止后续工作，不能回滚已经发生的副作用。

## 前置知识

- [[K07-C01-N03-调用生命周期与状态机|调用生命周期]]
- [[K07-C05-N01-结果终态空结果部分成功与未知|结果终态与 unknown]]
- [[K07-C05-N04-错误到Agent决策的确定性映射|错误决策映射]]

## timeout 与 deadline 的差异

- **timeout** 是某个阶段允许持续的最大时长，通常是 duration。
- **deadline** 是调用方不再愿意等待的绝对边界或逻辑任务截止点。
- **remaining budget** 是当前时刻到 deadline 的剩余可用时间，必须扣除已耗时。

```text
remaining = deadline - monotonic_now
attempt_budget <= remaining - reserve_for_result_handling
```

跨服务传播绝对墙钟时间可能受时钟偏差影响。gRPC 的当前指南说明，传播时可把 deadline 转成扣除已耗时的 timeout；具体语言是否自动传播需按实现验证。

## 分阶段预算

```text
EndToEnd = queue + acquire + connect + request_send + server_work
         + response_read + result_validate + reconciliation_reserve
         + sum(backoff)
```

不要把每一层都配置成“30 秒”，否则一次任务经过网关、SDK、Tool Runtime 和供应商时可能远超用户预算。每阶段至少记录：

| 阶段 | 典型门槛 | 超时后的关键问题 |
|---|---|---|
| queue/acquire | 等待线程、连接、配额 | 请求是否尚未发送 |
| connect/TLS | 建连与握手 | 是否有字节到达服务端 |
| send | 请求体发送 | 服务端是否可能已接收完整请求 |
| server work | 业务处理 | 是否越过副作用提交点 |
| read | 响应读取 | 服务端可能已成功而响应丢失 |
| validate | 输出合同/证据校验 | 原始业务结果是否需要隔离 |
| reconcile reserve | 状态查询/回执 | 是否还有时间收敛 unknown |

deadline 到期只说明调用方不再等待；不能据此推断服务端业务失败。

## 取消传播

```mermaid
sequenceDiagram
    participant A as Agent Runtime
    participant G as Tool Gateway
    participant S as Tool Server
    participant D as Dependency
    A->>G: call(deadline, cancel-token)
    G->>S: remaining budget
    S->>D: remaining budget
    A-->>G: cancel
    G-->>S: cancel
    S-->>D: cancel
    Note over S,D: handler checks signal and stops future work
```

库层发送 cancel 不保证应用 handler 自动中断。长循环、批量处理和调用下游的 handler 必须在安全点检查取消，并释放资源、停止派生调用。已经提交的数据库写入、外部消息或付款不会因 RPC 取消自动撤销。

## 最小可验证场景

Agent 总预算来自用户交互窗口，网关排队后只剩部分时间。正确实现用剩余预算调用订单服务，并预留结果校验/unknown 查询时间；错误实现重新给订单服务一个完整 timeout，用户端已取消后服务仍继续调用支付依赖。

故障注入包含：排队耗尽、连接慢、请求发送后断链、服务端提交后响应迟到、取消未传播、handler 忽略取消、结果校验占满最后预算。每个样本断言 attempt 阶段和最终 outcome，不只断言客户端异常类型。

## 工程契约

- **逻辑 deadline 唯一：** 一次任务携带原始 deadline 和剩余预算，不在下游重置。
- **单调计时：** 本机耗时和预算扣减使用 monotonic clock；墙钟只用于事件时间与跨系统展示。
- **阶段可观测：** queue/connect/send/server/read/validate/reconcile 分别记录耗时和超时点。
- **传播与缩短：** 下游预算不得超过上游 remaining；预留清理和结果处理窗口。
- **协作取消：** handler 定期检查取消，并停止下游调用；取消后新副作用默认禁止。
- **已发生不回滚：** 到期/取消后若提交可能已发生，结果转 unknown 并进入状态查询。

## 边界与权衡

- deadline 选择必须基于实际延迟分布、用户目标和依赖 SLA 校准；不存在跨系统通用毫秒阈值。
- 更短预算减少资源占用却增加误超时和 unknown；更长预算增加尾延迟、并发占用与故障堆积。
- 本页只处理时间边界与取消；哪些错误值得再次尝试见 [[K07-C06-N02-重试资格错误分类与提交阶段]]。
- 取消之后补偿已发生副作用属于 C07，不由 RPC 取消自动完成。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| 用户已取消，后端仍持续调用 | cancel propagation/handler | 只取消客户端 future | handler 检查信号并取消下游 |
| 每层 30 秒导致总耗时数分钟 | deadline lineage | 各层重置 timeout | 传播 remaining budget |
| 超时后被记为业务失败 | submit stage/receipt | 混淆等待终止与副作用终态 | 转 unknown 并查询 |
| 请求尚在队列却占满全部预算 | phase spans | 无分阶段预算 | queue 设门槛并尽早失败 |
| 结果已到但验证超时 | validate duration | 未预留后处理窗口 | 端到端预算包含验证/对账 |

## 指标与分母

- **deadline 传播完整率（比例）：** 分子为每个下游调用都携带不大于上游 remaining 的预算之逻辑调用数；eligible denominator 为至少产生一次下游 RPC 的调用数。
- **取消后新增副作用率（严重比例）：** 分子为取消信号被 handler 观察后仍启动新外部副作用的调用数；eligible denominator 为可恢复取消时间与提交事件的调用数。
- **分阶段超时归因率（比例）：** 分子为超时事件能定位首个耗尽阶段并恢复阶段耗时的数量；eligible denominator 为全部 deadline exceeded/timeout 事件数。
- **预算超支率（比例）：** 分子为最终返回或停止时间晚于逻辑 deadline 加已声明清理窗口的调用数；eligible denominator 为携带有效 deadline 的受理调用数。

## 验证清单

- [ ] 端到端 deadline 覆盖排队、尝试、退避、校验与对账预留。
- [ ] 下游只获得 remaining budget，不重置完整 timeout。
- [ ] 本地预算使用单调时钟，跨机传播策略已验证。
- [ ] 取消能到达 handler 与所有派生调用。
- [ ] handler 在安全点停止，取消后不启动新副作用。
- [ ] 取消/超时不被误写成外部业务失败。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | 六阶段延迟与取消 fixture | [[P0-02-项目总览|工具实验]] |
| P1 | deadline/cancel-aware Tool Runtime | [[P1-05-契约与接口|Runtime 契约]] |
| P2 | 多跳传播和用户取消轨迹 | phase span 与 remaining budget |
| P3 | 企业依赖预算与 SLA 校准 | 延迟分桶、超时归因和容量报告 |
| P4 | 多租户 deadline 政策 | 按租户/工具的预算超支 gate |

## 面试追问

### timeout 和 deadline 为什么要分开？

timeout 是局部阶段时长，deadline 是逻辑调用的端到端截止。下游应拿剩余预算，否则多层 timeout 会把总耗时放大。

### cancel 发出去是否表示副作用没有发生？

不表示。handler 需要协作停止，取消前已提交的变化不会自动回滚；提交状态不明时必须按 unknown 查询。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？|Q-K07-005]]。

## 权威资料与事实边界

- [gRPC Deadlines](https://grpc.io/docs/guides/deadlines/)（英文，核验：2026-09-02）：说明 deadline/timeout、显式设置、剩余时间传播与应用停止工作的责任；其他协议实现需单独验证。
- [gRPC Cancellation](https://grpc.io/docs/guides/cancellation/)（英文，核验：2026-09-02）：说明取消应传播，应用 handler 必须协作检查；已发生副作用不会由 gRPC 自动回滚。
- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（英文，核验：2026-09-02）：建议客户端为工具调用实现 timeout；不规定本文分阶段预算模型。

## 关联导航

[[K07-C06-章节导读|上级：超时、重试和幂等]] · [[K07-C06-N02-重试资格错误分类与提交阶段|下一页：重试资格]] · [[K07-C05-N01-结果终态空结果部分成功与未知|前置：结果终态]] · [[K07-领域地图]]

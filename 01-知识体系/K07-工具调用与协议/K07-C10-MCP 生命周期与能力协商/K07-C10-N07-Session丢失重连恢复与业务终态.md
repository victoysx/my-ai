---
id: K07-C10-N07
title: Session 丢失、重连、恢复与业务终态
type: knowledge
domain: K07-工具调用与协议
topic: MCP 生命周期与能力协商
level: advanced
status: reviewed
aliases:
  - MCP Reconnect Recovery
  - MCP Session Loss
tags:
  - agent/mcp/session
  - reconnect/recovery
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Session 丢失、重连、恢复与业务终态

## 一句话结论

网络重连、SSE 流恢复和 MCP session 重建是三件事：SSE 可用 Last-Event-ID 尝试同流重放，携带 session id 收到 HTTP 404 时必须无旧 session id 重新 initialize；任何恢复路径都不能据连接状态推断副作用成功、失败或取消。

## 前置知识

- [[K07-C10-N01-连接初始化Ready与关闭状态机|生命周期状态机]]
- [[K07-C09-N03-stdio与Streamable-HTTP传输及会话|传输与会话]]
- [[K07-C06-N05-未知结果状态查询对账与责任边界|未知结果对账]]

## 三种恢复对象

| 对象 | 目的 | 可保留 | 不保证 |
|---|---|---|---|
| transport reconnect | 恢复字节/HTTP 可达性 | 可能复用服务地址 | MCP session、能力、订阅 |
| SSE resume | 用 `Last-Event-ID` 请求同一流的后续消息 | Server 选择保留的流消息 | Server 必须支持、业务 exactly-once |
| MCP new session | 重新 initialize、版本/能力/目录 | 新 generation 的新合同 | 旧在途请求自动继续 |

断线不等于取消。Server MAY 提供 SSE resumption；没有 event id/保留数据或 session 已失效时不能假定可恢复。重放只针对正确原始流，禁止把一个 stream 的消息重放到另一个 stream。

## Session 失效处理

Streamable HTTP 使用 `MCP-Session-Id` 时：

1. 后续请求都携带该 id。
2. Server 可终止 session；对旧 id 返回 404。
3. Client 收到该 404 必须发送不带 session id 的新 InitializeRequest，建立新 session。
4. 新 session 重新固化版本、capabilities、目录与 subscriptions；旧 cursor、请求 id 和 UI 状态不继承。

Client 可用 DELETE 主动结束 session；Server 也可 405 表示不支持 Client 终止。无 session id 的 stateless-ish 实现仍需对每条连接/交互建立本地 generation，不能把网络 socket 当永久语义身份。

## 在途业务状态分类

```text
request not sent                → safe local failure
sent, no server acceptance proof → unknown transport/protocol state
server accepted, no business receipt → unknown execution state
receipt/query proves outcome      → success/failure/partial by business evidence
```

SSE 恢复可能找回 Response，但找不到不代表操作没执行；新 session 后也不能用新 request id 立即重放写操作。先用业务查询、幂等键、Task（仅支持时）或对账接口确认，再决定重试/补偿/人工。

## 最小可验证场景

创建工单 Tool 发出后 SSE 断开：分别测试可恢复并重放 Response、无法恢复但查询到已创建、session 404 后新 initialize、外部状态无法查询。四种结果应分别成为 success、success-by-query、new-session-with-old-outcome-resolved、unknown/manual；不能统一成“重连后重试成功”。

## 工程契约

- 独立记录 `transport_generation/sse_stream_id/mcp_session_generation/logical_call/idempotency_key/receipt`。
- SSE resume 只使用该 stream 的 opaque event id，并验证 Server/session/授权上下文。
- 404 session loss 触发无旧 session id 的 initialize single-flight，失效旧能力、目录、cursor 和 subscription。
- 旧 generation 的迟到消息不写入新 session；可作为对账证据关联原 logical call。
- 重连策略有退避、总预算和停止条件，但数值由基线校准。
- 业务写调用在 unknown 下先查询/对账，不因协议连接恢复自动重放。

## 边界与权衡

- C09 定义 transport/session 架构；本页只处理动态丢失与恢复。
- retry、idempotency、unknown 对账归 [[K07-C06-章节导读|C06]]，事务补偿归 C07。
- 事件保留窗口、session TTL 和恢复预算不是 MCP 通用阈值。

## 常见失败与诊断

| 失败 | 根因 | 处置 |
|---|---|---|
| SSE 断开即标取消 | 连接/请求语义混淆 | 显式取消或等待/查询 |
| 404 后继续旧 session | 未按规范重初始化 | initialize without old id |
| 新 session 复用 cursor/subscription | generation 泄漏 | 全量失效重建 |
| 重连后立即重放写操作 | unknown 当失败 | 查 receipt/idempotency |

## 指标与分母

- **Session 重建正确率**：分子为 404 后无旧 session id 初始化且新能力/目录/订阅全部重建的 session 数；分母为收到有效旧 session 404 的恢复 case 数。
- **未知结果误重放率**：分子为无外部未提交证据仍自动重放副作用调用的 case 数；分母为断线后结果 unknown 的副作用调用数。
- **跨流错误重放率**：分子为 SSE 消息被重放到非原始 stream 的 case 数；分母为执行恢复的 stream case 数；任何命中阻断发布。

## 验证清单

- [ ] transport reconnect、SSE resume、new session 分开。
- [ ] 404 触发无旧 session id 的 initialize。
- [ ] 新 generation 不继承能力、cursor、subscription 和 UI 状态。
- [ ] 断线/恢复不冒充取消或业务终态。
- [ ] unknown 副作用先查询/对账。

## P0-P4 项目映射

- **P0：** read-only 请求覆盖断线/404/重初始化。
- **P1：** [[P1-05-测试与评测|Runtime 测试]]保存 generation 与业务 receipt。
- **P2：** 可恢复/不可恢复 SSE 和迟到消息故障代理。
- **P3：** 企业 API 提供幂等查询/对账接口。
- **P4：** 多实例 Session 路由与外部状态证据联合验收。

## 面试追问

### MCP 重连成功是否意味着原 Tool 调用失败了？

不意味着。断线只证明传输观测中断；原请求可能未到达、执行中、已成功或部分成功。应恢复 Response 或查询外部 receipt/幂等状态，无法判定就保留 unknown。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Transports 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)（英文，核验：2026-09-02）：定义断线不等于取消、SSE 可选恢复、跨流禁止重放、session 404 与重新初始化。
- [MCP Lifecycle 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)（英文，核验：2026-09-02）：新 session 重新协商版本/能力；业务终态对账是工程外推。

## 关联导航

[[K07-C10-N06-反向Client能力生命周期与用户决策|上一页：反向能力生命周期]] · [[K07-C10-N08-兼容降级Unknown字段与SDK差异|下一页：兼容与 SDK]] · [[K07-C10-章节导读|章节导读]] · [[K07-领域地图]]

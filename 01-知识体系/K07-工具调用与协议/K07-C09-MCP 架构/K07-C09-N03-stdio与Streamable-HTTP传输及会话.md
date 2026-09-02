---
id: K07-C09-N03
title: stdio 与 Streamable HTTP 传输及会话
type: knowledge
domain: K07-工具调用与协议
topic: MCP 架构
level: advanced
status: reviewed
aliases:
  - MCP stdio Streamable HTTP
  - MCP 传输与会话
tags:
  - agent/mcp/transport
  - http/session
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# stdio 与 Streamable HTTP 传输及会话

## 一句话结论

stdio 是由 Client 启动本地子进程并以换行分隔 JSON-RPC 的传输，Streamable HTTP 是单 MCP endpoint 上的 POST/GET 与可选 SSE；连接、SSE 流、MCP session 和授权会话是不同对象，必须分别建模。

## 前置知识

- [[K07-C09-N02-JSON-RPC消息关联与双向请求|JSON-RPC 消息]]
- [[K07-C08-N04-工具沙箱进程文件网络与资源隔离|工具沙箱]]
- [[K07-C08-N01-主体租户工作负载身份与会话绑定|身份与会话]]

## 两种标准传输

| 维度 | stdio | Streamable HTTP |
|---|---|---|
| 运行形态 | Client 启动 Server 子进程 | 独立服务，可处理多个 Client 连接 |
| 消息通道 | stdin/stdout，UTF-8，换行分隔 | Client 以 POST 发送；GET 可打开 Server→Client SSE |
| 流式 | 进程管道上的连续消息 | POST 响应可为 JSON 或 SSE；GET/SSE 是可选行为 |
| 日志 | Server 可写 stderr；stdout 只能是 MCP 消息 | 应走独立结构化日志，不混入协议响应 |
| 主要风险 | 环境变量、cwd、宿主文件/进程权限 | Origin/DNS rebinding、认证、session 劫持、错误路由 |

## Streamable HTTP 对象分层

```text
HTTP request/response     一次网络交换
SSE stream               一条可关闭/恢复的消息流
MCP session              从初始化开始的一组逻辑交互（Server 可选择发 session id）
authorization context    主体、token audience/scope；不能由 session id 替代
```

Server 可在初始化响应用 `MCP-Session-Id` 建立有状态 session；一旦给出，Client 后续 HTTP 请求必须携带。Server 返回 404 表示该 session 不再存在，Client 应重新初始化。session id 应高熵并安全处理，但它不是身份凭据，更不能跳过授权校验。

## 断线、恢复与取消

- SSE 断开不表示请求取消；显式取消使用 MCP cancellation 语义。
- Server 可为 SSE event 设置在 session 内全局唯一的 event id；Client 可用 `Last-Event-ID` 经 GET 请求恢复，Server 可以重放同一来源流的后续消息。
- 恢复是可选能力，不能假设所有 Server 都保留事件；业务写入结果仍需查询/对账。
- 多条 SSE 流并存时，同一 JSON-RPC 消息只能发在一条流上，不能广播复制。

## 最小可验证场景

同一个 read-only 工具分别用 stdio 和 Streamable HTTP 运行：

1. 发送相同 JSON-RPC case，比较协议结果而非日志文本。
2. stdio 向 stderr 写日志并验证 stdout 零污染。
3. HTTP 覆盖 JSON 响应、SSE 响应、GET 返回 SSE 或 405 两种合法分支。
4. 断开 SSE 后带 `Last-Event-ID` 恢复；不支持恢复时确认不会把缺失消息标为成功。
5. 对有 session id 的请求测试缺失、错误、过期和跨授权上下文复用。

## 工程契约

- stdio launcher 固定可执行文件、参数、cwd、环境变量白名单、OS 主体和资源限制。
- stdout 解析器遇到非 MCP 行立即形成 transport fault；stderr 仅作日志，不能以“有 stderr”直接判失败。
- HTTP Server 校验 `Origin`；本地服务优先仅绑定 localhost；远程连接采用正确认证。
- 记录 `transport_request_id/sse_event_id/mcp_session_id/auth_context/jsonrpc_id` 的独立字段。
- Client 支持 Server 合法返回 JSON 或 SSE；GET 405 视为“无独立监听流”，不是必然协议失败。
- 阈值（session TTL、缓存量、连接数、重放窗口）由容量和威胁基线校准，未实测记 `calibration_required`。

## 边界与权衡

- 本页只定义传输与 session 架构；初始化顺序和版本选择归 [[K07-C10-章节导读|C10]]。
- SSE 可恢复不等于业务 exactly-once；幂等与 unknown 对账归 [[K07-C06-章节导读|C06]]。
- 自定义 transport 可以存在，但必须保持 MCP JSON-RPC 和生命周期要求；跨实现互操作成本由实现者承担。

## 常见失败与诊断

| 现象 | 首查 | 根因 |
|---|---|---|
| stdio 随机解析失败 | stdout 原始字节 | 日志污染 stdout/嵌入换行 |
| 断线即取消写操作 | cancel 与 disconnect trace | 把网络断开当显式取消 |
| 404 后持续重试旧 session | session state | 未重新初始化 |
| GET 405 被判 Server 挂了 | POST 能力 | 把可选 SSE listener 当必选 |
| 跨用户复用 session | auth/session 绑定 | 把 session id 当授权 |

## 指标与分母

- **传输协议污染率**：分子为成功读取但不符合 MCP 帧/HTTP 消息约束的消息数；分母为 transport 解帧后交给协议层的消息数；按 stdio/HTTP 分层。
- **Session 错绑率**：分子为 session id 与创建时授权上下文不一致仍被接受的请求数；分母为携带 session id 的 HTTP 请求数；任何命中单列安全事件。
- **可恢复流缺口率**：分子为声明支持恢复且具备有效游标却无法按同一流恢复的 case 数；分母为前置条件完整的断线恢复 case 数。

## 验证清单

- [ ] stdio stdout 零日志污染，stderr 不被误判为失败。
- [ ] HTTP POST JSON/SSE 与 GET SSE/405 合法分支均覆盖。
- [ ] 断线、取消、恢复语义分开。
- [ ] session id 与授权上下文绑定但不替代鉴权。
- [ ] 没有把 SSE、session 或自定义 transport 写成必选。

## P0-P4 项目映射

- **P0：** stdio echo Server 验证帧和日志通道。
- **P1：** [[P1-05-测试与评测|测试集]]覆盖 HTTP/SSE/session 状态。
- **P2：** 故障代理注入断线、重复 event、404 和乱序。
- **P3：** 企业网关验证 Origin、认证、租户路由和容量。
- **P4：** 多区域 Server 以共享/无共享 session 策略分别验收。

## 面试追问

### Streamable HTTP 的“streamable”是否表示所有响应都必须用 SSE？

不是。对 Request 的 POST，Server 可返回 `application/json` 单对象或 `text/event-stream`；GET 监听流也可由 Server 用 405 表示不提供。Client 必须按规范处理这些合法分支。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Transports 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)（英文，核验：2026-09-02）：支撑 stdio、Streamable HTTP、SSE、恢复、session 和版本 header 的规范事实；部署阈值与存储策略不由规范给出。
- [WHATWG Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)（英文，核验：2026-09-02）：支撑 SSE event id、Last-Event-ID 和 retry 的传输语义；MCP 对跨流重放有更窄约束。

## 关联导航

[[K07-C09-N02-JSON-RPC消息关联与双向请求|上一页：JSON-RPC 消息]] · [[K07-C09-N04-Tools-Resources-Prompts能力与所有权|下一页：Server 原语]] · [[K07-C09-章节导读|章节导读]] · [[K07-C10-章节导读|生命周期与协商]] · [[K07-领域地图]]

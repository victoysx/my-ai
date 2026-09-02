---
id: K07-C09-N02
title: JSON-RPC 消息关联与双向请求
type: knowledge
domain: K07-工具调用与协议
topic: MCP 架构
level: advanced
status: reviewed
aliases:
  - MCP JSON-RPC 消息模型
  - MCP 请求响应通知
tags:
  - agent/mcp/json-rpc
  - protocol/correlation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# JSON-RPC 消息关联与双向请求

## 一句话结论

MCP 用 JSON-RPC 2.0 承载双向请求、响应与通知：`id` 只关联一次请求和它的响应，通知没有 `id` 且不得被响应；业务调用、传输流、任务与 trace 还需各自的关联键，不能让一个 `id` 冒充全链路证据。

## 前置知识

- [[K07-C09-N01-Host-Client-Server职责与信任边界|组件责任]]
- [[K07-C01-N04-Call-Attempt-Receipt关联|Call、Attempt、Receipt 关联]]
- [[K07-C05-N03-协议工具业务错误分层与责任归属|错误分层]]

## 三种消息

| 类型 | 必需形态 | 接收方行为 | 主要风险 |
|---|---|---|---|
| Request | `jsonrpc:"2.0"`、`method`、`id`，`params` 可选 | 返回同 `id` 的 `result` 或 `error` | id 冲突、悬挂、方向混淆 |
| Response | `jsonrpc:"2.0"`、相同 `id`，`result/error` 二选一 | 匹配在途请求并完成它 | 迟到响应污染新请求 |
| Notification | Request 形态但无 `id` | 不返回响应 | 不可确认、错误不会由响应显式反馈 |

MCP 是双向协议：Client 可请求 Server 的 Tools/Resources/Prompts；在已声明相应能力时，Server 也可请求 Client 执行 sampling 或 elicitation。日志、进度、取消和列表变化常用通知表达，但具体方法及允许方向以 2025-11-25 Schema 为准。

## 关联键分层

```text
trace_id                 跨组件观测
└─ logical_call_id        Agent 业务意图
   ├─ jsonrpc_request_id  单连接上的一次 RPC
   ├─ progress_token      该请求的进度流（若使用）
   ├─ task_id             持久任务（若双方支持实验性 Tasks）
   └─ receipt_id          外部业务事实
```

`jsonrpc_request_id` 的作用域至少绑定连接/会话和方向。重连后复用数字 `1` 并不表示同一调用；SSE `event id` 是恢复游标，也不是 JSON-RPC request id。

## 最小消息示例

```json
{"jsonrpc":"2.0","id":"c-42","method":"tools/call","params":{"name":"read_ticket","arguments":{"id":"INC-7"}}}
{"jsonrpc":"2.0","id":"c-42","result":{"content":[{"type":"text","text":"..."}]}}
{"jsonrpc":"2.0","method":"notifications/progress","params":{"progressToken":"p-42","progress":1,"total":3}}
```

最后一条没有 `id`，不得等待协议响应；若业务必须确认接收，应定义一个 Request/Response 方法，而不是依赖通知。

## 工程契约

- 在途表 key 为 `(connection_id, direction, jsonrpc_id)`；重复 key 在完成/过期前拒绝。
- Response 必须满足同连接、同方向反向、同 id 且 `result/error` 二选一；未知响应进入隔离诊断，不投递给任意调用。
- 通知不创建等待响应的 Promise；通知处理失败通过日志/监控暴露，不伪造响应。
- 解析错误、协议错误、Tool Execution Error 和业务失败分别建模，避免所有失败都变成 `-32603`。
- trace 记录 method、版本、来源、时间和经清理的错误，不记录 secret 或完整敏感 payload。

## 边界与权衡

- JSON-RPC 2.0 定义批处理，但 MCP Streamable HTTP 2025-11-25 的 POST body 明确为单个消息；不要据 JSON-RPC 通用能力擅自发送批数组。
- `id` 保证关联，不保证 exactly-once、顺序执行或业务提交；重试/幂等归 [[K07-C06-章节导读|C06]]。
- Tasks 在 2025-11-25 是实验性、需声明能力；普通请求不能假定具备 durable task 语义。

## 常见失败与诊断

| 现象 | 根因 | 诊断/处置 |
|---|---|---|
| 无穷等待通知响应 | 把 Notification 当 Request | 检查是否缺 `id`，移除 waiter |
| 响应串单 | id 未按连接/方向隔离 | 检查在途表复合键 |
| 迟到响应写入新调用 | 重连后裸 id 复用 | 绑定 connection epoch |
| 模型收到协议堆栈 | 错误层未分离 | 投影安全、机器可读的工具错误 |

## 指标与分母

- **请求关联正确率**：分子为在正确连接/方向上匹配唯一在途请求且形态合法的 Response 数；分母为收到并成功解码的 Response 数；未知/重复响应留在分母。
- **通知误等待率**：分子为无 `id` 消息仍创建响应等待器的通知数；分母为接收的通知数；零分母记 `not_applicable`。

## 验证清单

- [ ] Request、Response、Notification 三类形态分别有正反例。
- [ ] 双向同值 id 不会冲突。
- [ ] 重连、迟到、重复和未知 Response 被隔离。
- [ ] 通知不会触发协议响应或等待器。
- [ ] RPC id、SSE event id、task id、receipt id 没有混用。

## P0-P4 项目映射

- **P0：** 为三类消息写 parser/correlation 单测。
- **P1：** [[P1-05-测试与评测|Runtime 测试]]注入重复、迟到、未知 id。
- **P2：** 双向 sampling/elicitation 与工具调用并发测试。
- **P3：** 网关统一 trace 但保留连接级 id 作用域。
- **P4：** 多语言 SDK 互操作验证错误和通知一致性。

## 面试追问

### 为什么不能只用 JSON-RPC `id` 做全链路 trace？

它只关联单连接、单方向的一次 RPC；重连、重试、跨 Server 编排、持久任务和外部收据都有不同生命周期，必须用分层关联键连接而不能互相替代。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)（英文，核验：2026-09-02）：定义 Request/Response/Notification、id 关联与错误对象；批处理能力不能覆盖 MCP transport 的更窄约束。
- [MCP Transports 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)（英文，核验：2026-09-02）：规定 UTF-8、stdio 帧与 Streamable HTTP 单消息 POST。
- [MCP Tasks 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks)（英文，核验：2026-09-02）：Tasks 为实验性且能力受限，不外推为所有 RPC 的默认机制。

## 关联导航

[[K07-C09-N01-Host-Client-Server职责与信任边界|上一页：组件边界]] · [[K07-C09-N03-stdio与Streamable-HTTP传输及会话|下一页：传输与会话]] · [[K07-C09-章节导读|章节导读]] · [[K07-领域地图]] · [[Wiki首页]]

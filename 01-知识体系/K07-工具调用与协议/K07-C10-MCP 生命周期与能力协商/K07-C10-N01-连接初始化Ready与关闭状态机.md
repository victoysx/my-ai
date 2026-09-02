---
id: K07-C10-N01
title: 连接、初始化、Ready 与关闭状态机
type: knowledge
domain: K07-工具调用与协议
topic: MCP 生命周期与能力协商
level: advanced
status: reviewed
aliases:
  - MCP Lifecycle State Machine
  - MCP 初始化与关闭
tags:
  - agent/mcp/lifecycle
  - protocol/state-machine
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 连接、初始化、Ready 与关闭状态机

## 一句话结论

MCP 2025-11-25 的规范阶段是 Initialization → Operation → Shutdown；工程实现应把 transport 已连接、initialize 在途、等待 `initialized`、ready、closing 和 closed 显式分开，任何业务消息只在对应阶段合法时放行。

## 前置知识

- [[K07-C09-N01-Host-Client-Server职责与信任边界|Host/Client/Server 边界]]
- [[K07-C09-N02-JSON-RPC消息关联与双向请求|JSON-RPC 消息]]
- [[K07-C09-N03-stdio与Streamable-HTTP传输及会话|传输与会话]]

## 状态机

```text
disconnected
  └─ transport_open → connected_uninitialized
       └─ client sends initialize → initializing
            ├─ error/unsupported → closing → closed
            └─ valid InitializeResult → initialized_pending
                 └─ client sends notifications/initialized → ready
                      ├─ transport/session failure → lost
                      └─ local/peer shutdown → closing → closed
```

`connected_uninitialized`、`initialized_pending` 等是工程状态名，不是规范新增 wire 状态。它们把三个规范阶段细化为可观测闸门，避免“TCP/子进程已连上”被误判成 MCP ready。

## 初始化交换

1. Client 发 `initialize` Request，携带建议的 protocol version、Client capabilities 和 clientInfo。
2. Server 返回同一 request id 的 InitializeResult，包含选择的 protocolVersion、Server capabilities、serverInfo 和可选 instructions。
3. Client 验证版本与能力；接受后发 `notifications/initialized`。
4. 双方进入 Operation，只使用该 session 已建立的版本和条件能力。

初始化必须是双方首次交互。`initialize` 是 Client 发起；`initialized` 是无 `id` 的 Notification，不等待响应。Server 收到它前不应把会话标成 ready。

## Shutdown

2025-11-25 没有专门的 MCP shutdown message：

- stdio 通常由 Client 先关闭输入流，等待 Server 退出，必要时再按平台终止进程；Server 也可关闭输出并退出。
- HTTP 以关闭相关连接表示 shutdown；若 Streamable HTTP 使用 session，显式 DELETE session 的细节见传输规范。

关闭开始后停止接收新业务请求；在途请求按取消、截止期和外部状态证据收束，不能因连接关闭自动标为回滚。

## 最小可验证场景

对一个 mock Server 注入：transport 连接后立即发 tools/list、InitializeResult 迟到、initialized 丢失、ready 时对端关闭。断言工具请求不会越过状态闸门；同一连接只建立一次接受的 session generation；所有失败都有最后状态与原因；对在途副作用查询外部结果而不是凭连接状态猜测。

## 工程契约

- 单连接状态迁移采用原子 compare-and-set，并记录 `from/to/event/protocol_version/session_generation`。
- 同一 generation 只允许一个 initialize 在途；重复、迟到结果不能覆盖已终止状态。
- `ready` 需要有效 InitializeResult 且 Client 已发送 initialized；transport open 不等于 ready。
- closing 后拒绝新业务请求，等待/取消在途请求由有界策略控制。
- session generation 改变即失效旧 capability、目录、subscription、in-flight correlation 和恢复游标。
- 关闭/断线只描述协议连接，不写成业务成功、失败或补偿完成。

## 边界与权衡

- Host/Client/Server 静态责任和 transport 形态归 [[K07-C09-章节导读|C09]]；本页只负责生命周期时序。
- Deadline、重试和 unknown 业务结果归 [[K07-C06-章节导读|C06]]。
- 合理 shutdown 等待时间由运行环境基线校准，未实测记 `calibration_required`。

## 常见失败与诊断

| 失败 | 首查 | 收束 |
|---|---|---|
| transport open 即调用工具 | state transition trace | 增加 ready gate |
| initialized 丢失但 Server 开始推业务请求 | Server 状态 | initialized 前只允许规范例外 |
| 重连后旧响应覆盖新状态 | generation + request id | 绑定连接代次 |
| 关闭即标“操作失败” | external receipt | 协议状态与业务终态分离 |

## 指标与分母

- **合法迁移率**：分子为符合预注册状态图且前置事件完整的生命周期迁移数；分母为观测到的全部迁移尝试数；按实现、transport 和版本分层。
- **Ready 误判率**：分子为缺少有效 InitializeResult 或 initialized 已发送证据仍开放业务请求的 session 数；分母为开放业务请求的 session 数；任何命中阻断发布。

## 验证清单

- [ ] transport、MCP initialization、ready、closing 分开建模。
- [ ] initialize 是首次交互且由 Client 发起。
- [ ] initialized 是 Notification，Server 收到前不进入 ready。
- [ ] shutdown 没有虚构协议消息。
- [ ] 连接终态不冒充业务终态。

## P0-P4 项目映射

- **P0：** [[P0-02-项目总览|工具实验]]实现单连接状态机与非法迁移单测。
- **P1：** [[P1-05-契约与接口|运行时契约]]固化 generation、ready gate 和关闭策略。
- **P2：** stdio/HTTP 断线与迟到消息故障注入。
- **P3：** 企业网关按租户/Server 暴露 session 状态和失败原因。
- **P4：** 多版本、多实现生命周期证据统一查询。

## 面试追问

### MCP transport 建连成功后为什么不能立即调用 Tool？

因为 transport 只提供消息通道；双方尚未完成协议版本、能力和实现信息交换，也未收到 `initialized` ready 信号。跳过握手会让方法、字段和可选能力失去共同语义。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Lifecycle 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)（英文，核验：2026-09-02）：定义 Initialization、Operation、Shutdown、initialize/initialized 与关闭行为；细分状态名是本页工程外推。
- [MCP Transports 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)（英文，核验：2026-09-02）：支撑 stdio/HTTP 连接和 session 终止；不定义业务回滚。

## 关联导航

[[K07-C10-章节导读|章节导读]] · [[K07-C10-N02-协议版本选择与HTTP版本头|下一页：版本选择]] · [[K07-C09-章节导读|MCP 架构]] · [[K07-领域地图]] · [[Wiki首页]]

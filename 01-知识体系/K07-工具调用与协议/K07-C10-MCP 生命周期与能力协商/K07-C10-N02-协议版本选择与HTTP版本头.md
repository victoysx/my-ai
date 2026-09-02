---
id: K07-C10-N02
title: 协议版本选择与 HTTP 版本头
type: knowledge
domain: K07-工具调用与协议
topic: MCP 生命周期与能力协商
level: advanced
status: reviewed
aliases:
  - MCP Version Negotiation
  - MCP-Protocol-Version
tags:
  - agent/mcp/versioning
  - protocol/compatibility
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 协议版本选择与 HTTP 版本头

## 一句话结论

在 2025-11-25 生命周期中，Client 先提出一个支持版本，Server 支持则原样返回，否则返回自身支持的另一个版本；Client 不支持 Server 选择时应断开，HTTP 后续请求必须携带会话协商版本的 `MCP-Protocol-Version`。

## 前置知识

- [[K07-C10-N01-连接初始化Ready与关闭状态机|生命周期状态机]]
- [[K07-C09-N03-stdio与Streamable-HTTP传输及会话|传输与会话]]

## 版本选择算法

```text
client sends preferred_supported_version
  ├─ server supports it → server returns same version
  └─ server does not support it → server returns another supported version
       ├─ client supports returned version → accept and continue
       └─ client does not support returned version → disconnect
```

规范用单个 `protocolVersion` 交换，不是双方发送完整版本集合再做数学交集。工程实现可在本地维护支持集合以验证 Server 返回值，但不能把自定义列表塞进 core 字段并称为标准协商。

## HTTP `MCP-Protocol-Version`

- 初始化后的所有 HTTP 请求必须带 `MCP-Protocol-Version: <negotiated-version>`。
- 该值通常应为初始化选定版本，不应跟随本地 SDK 升级在会话中漂移。
- 无该 header 且 Server 没有其他办法识别版本时，2025-11-25 transport 规定为向后兼容而假定 `2025-03-26`。
- 非法或不支持 header 应得到 HTTP 400，而不是静默用“最新版本”解析。

stdio 没有这个 HTTP header；版本仍由 initialize/InitializeResult 锁定。不要为统一接口伪造 header 并把它当 stdio 协议事实。

## 版本、实现版本和能力版本

| 字段 | 含义 | 禁止推断 |
|---|---|---|
| `protocolVersion` | 本 session 的 MCP wire revision | Server 软件版本、业务 API 版本 |
| `clientInfo.version` / `serverInfo.version` | 实现自身发布版本 | 一定支持哪些 capabilities |
| Tool/Resource/Prompt revision | 业务能力目录版本/快照 | MCP wire revision |
| SDK package version | 库发布版本 | 当前连接实际协商版本 |

观测与缓存必须分别保存，不用 `serverInfo.version` 替代协议版本，也不以 SDK 最新支持能力反推在途 session。

## 最小可验证场景

Client 支持 `2025-11-25` 和旧 revision，Server 仅支持旧 revision：Server 返回旧版本后，Client 若有该 schema 即按旧版本重新约束能力；若不支持则关闭。HTTP 测试继续覆盖缺 header 的规范兼容分支、错误 header 400 和重连后的新版本选择，不把旧 session cache 带入新代次。

## 工程契约

- 初始化请求版本来自明确 allowlist；InitializeResult 必须命中 Client 支持集合。
- session 建立后版本 immutable，并进入所有 parser、dispatcher、trace 和 cache key。
- HTTP middleware 从 session context 注入 header，不从进程“当前默认版本”读取。
- 版本不兼容以明确握手失败结束，禁止猜字段/方法继续。
- 多 revision 实现保留按 revision 的 schema、合法方法和 case corpus。
- 升级 SDK 前执行每个支持 revision 的互操作回归。

## 边界与权衡

- 2026 后续协议和 SDK 的“era”属于演进事实；本页规范基线严格是 `2025-11-25` initialize 模式。
- 版本兼容只证明 wire 语义有共同 revision，不证明业务 Tool Schema/副作用兼容。
- HTTP 旧版本 fallback 是规范兼容规则，不等于允许无限向下兼容；风险策略可拒绝旧 revision。

## 常见失败与诊断

| 失败 | 根因 | 处置 |
|---|---|---|
| Server 返回任意版本仍继续 | Client 未验证 | allowlist + disconnect |
| HTTP header 用 SDK 当前最新值 | session 版本未固化 | 从 session snapshot 注入 |
| 把实现版本当协议版本 | 字段混用 | 分字段观测和缓存 |
| 同一 session 中途升级解析器 | hot reload 漂移 | 版本 immutable，新建 session |

## 指标与分母

- **版本选择正确率**：分子为 Server 返回版本受 Client 支持且后续消息均按该 revision 解析的 session 数；分母为收到可解析 InitializeResult 的 session 数。
- **HTTP 版本头一致率**：分子为初始化后 HTTP 请求 header 与 session 协商版本一致的请求数；分母为初始化后发送的 HTTP 请求数；缺失和漂移均留分母。

## 验证清单

- [ ] 没有把版本协商写成双方集合交换。
- [ ] Client 验证 Server 返回版本，不支持即断开。
- [ ] HTTP 后续请求 header 固定为 session 版本。
- [ ] stdio 不虚构 HTTP header。
- [ ] 协议、实现、目录和 SDK 版本分别保存。

## P0-P4 项目映射

- **P0：** 两个 revision 的握手 case 与拒绝路径。
- **P1：** [[P1-05-测试与评测|Runtime 测试]]覆盖 header 缺失/错误/漂移。
- **P2：** 多 SDK 版本连接同一 Server 的回归矩阵。
- **P3：** 企业网关按允许 revision 做准入和弃用告警。
- **P4：** 多区域升级以 revision 证据控制灰度。

## 面试追问

### MCP 版本协商是不是 Client/Server 版本集合求交？

wire 上不是。Client 在 initialize 中提出一个支持版本；Server 支持则回同值，否则回自身支持的另一个版本；Client 再决定是否支持，不能支持就断开。本地集合只是实现验证数据。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Lifecycle 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)（英文，核验：2026-09-02）：定义 initialize 版本选择和不支持时断开建议。
- [MCP Transports 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)（英文，核验：2026-09-02）：定义 HTTP 版本 header、缺失 fallback 与非法版本 400；不适用于 stdio header。

## 关联导航

[[K07-C10-N01-连接初始化Ready与关闭状态机|上一页：生命周期]] · [[K07-C10-N03-双向Capabilities与条件能力矩阵|下一页：能力协商]] · [[K07-C10-章节导读|章节导读]] · [[K07-领域地图]]

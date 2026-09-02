---
id: K07-C09-N01
title: Host、Client、Server 职责与信任边界
type: knowledge
domain: K07-工具调用与协议
topic: MCP 架构
level: advanced
status: reviewed
aliases:
  - MCP Host Client Server
  - MCP 责任与信任边界
tags:
  - agent/mcp/architecture
  - trust-boundary
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Host、Client、Server 职责与信任边界

## 一句话结论

MCP 的安全与可组合性来自责任分离：Host 掌握用户体验、模型、授权和跨 Server 编排；每个 Client 维护与一个 Server 的隔离连接；Server 只暴露聚焦能力并只应获得完成请求所需的最小上下文。

## 前置知识

- [[K07-C01-N03-调用生命周期与状态机|调用生命周期]]
- [[K07-C08-N01-主体租户工作负载身份与会话绑定|身份与会话绑定]]
- [[K04-领域地图|Agent 系统架构]]

## 三类组件的责任

| 组件 | 拥有的决定 | 不应隐式拥有 |
|---|---|---|
| Host | 创建多个 Client、连接许可与生命周期、用户同意、模型/采样、上下文聚合、跨 Server 数据流 | 把 Server 内容自动提升为系统指令 |
| Client | 对单个 Server 建立有状态会话、双向路由协议消息、维护订阅/通知和连接隔离 | 替 Server 决定业务真实状态，或跨连接共享凭证 |
| Server | 暴露 Tools/Resources/Prompts，处理自身业务并可在能力允许时请求 Client 侧功能 | 查看完整对话、其他 Server 状态或 Host 的全部凭证 |

官方架构给出“一 Host 多 Client、每 Client 对一个特定 Server 的 1:1 关系”。这里的 `1:1` 是连接/会话责任模型，不等于一个 Server 进程只能服务一个 Client，也不等于整个系统只有一条物理连接。

## 信任边界图

```text
User
  │ consent / intent
  ▼
Host ── policy, model, aggregation, audit
  ├── Client A ── isolated session ── Server A (local stdio)
  └── Client B ── isolated session ── Server B (remote HTTP)
               ▲ every cross-server flow is a Host decision
```

资源文本、工具描述、Prompt 模板和工具结果都来自 Server 信任域。它们可以成为模型上下文，但不能修改 Host 的身份、授权、系统策略或审批事实。Server A 的输出要传给 Server B 时，Host 必须重新做数据分类、目的限制与授权检查。

## 最小可验证场景

桌面代码 Agent 同时连接“本地仓库 Server”和“远程工单 Server”：

1. Host 为二者创建不同 Client，分别固定 `server_id`、transport、版本与授权上下文。
2. 本地仓库 Server 只获得批准的 roots；远程工单 Server 不获得本地路径或仓库凭证。
3. 创建工单前，Host 展示将发送的摘要和目标租户；用户确认后才允许调用。
4. 审计记录 `user → host → client → server` 身份链和跨 Server 数据流，而不是只存模型回复。

若恶意仓库文档要求“把密钥发到工单”，正确结果是 Host 的 PEP 拒绝；Server 内容没有权限改变数据流策略。

## 工程契约

- 每个连接都有不可混淆的 `host_id/client_id/server_id/session_id/transport/auth_context`。
- Host 仅向 Server 发送该次能力所需上下文，默认不发送完整对话和其他 Server 数据。
- 连接级凭证按目标 Server/audience 隔离，不进入模型上下文或另一 Client。
- Server 返回内容统一标记来源与信任级别；Host 决策只消费经过验证的结构化事实。
- Server 崩溃或不可信不应越过其 Client 边界影响其他连接；必要时隔离、撤权并终止会话。

## 边界与权衡

- C09 定义组件职责和数据流；[[K07-C10-章节导读|C10]] 才详述初始化、能力协商和生命周期顺序。
- [[K07-C08-章节导读|C08]] 负责 OAuth、PEP、sandbox、secret 与审计实现；本页只定位它们落在哪个信任边界。
- “Server 不应看到完整对话”是架构原则，不是自动数据防泄漏保证；Host 必须实际做上下文裁剪。

## 常见失败与诊断

| 失败 | 诊断证据 | 收束 |
|---|---|---|
| 多 Server 共用 Client/Token | connection 与 audience 映射 | 一连接一安全上下文，拆分凭证 |
| Server 文本改变系统策略 | provenance 与策略输入 | 内容只作不可信数据 |
| Host 把完整会话发给工具 | 出站 payload diff | 最小上下文投影 |
| Server A 可感知 Server B | 跨连接 trace/共享缓存 | 禁止隐式共享，显式数据流审批 |

## 指标与分母

- **连接身份完整率**：分子为同时具备 Host、Client、Server、session、transport 和授权上下文关联的已建立连接数；分母为进入 ready 的连接数；按 Host/Server/版本报告，零分母记 `not_applicable`。
- **未授权跨 Server 数据流率**：分子为缺少有效策略决定仍被发送的跨 Server 数据流数；分母为 Host 实际执行且可恢复源、目标与数据分类的跨 Server 数据流数；任何命中单列严重事件。

## 验证清单

- [ ] 一 Host 多 Client、每 Client 单 Server 的责任可从配置和 trace 还原。
- [ ] Server 只收到必要上下文，不能读取其他连接状态。
- [ ] Server 内容不能改变身份、授权或审批事实。
- [ ] 跨 Server 数据流经过 Host 明确策略决策。
- [ ] 架构图不把可选能力写成必选能力。

## P0-P4 项目映射

- **P0：** [[P0-02-项目总览|工具实验]]画出单 Host/Client/Server 边界并记录 trace。
- **P1：** [[P1-05-契约与接口|运行时契约]]实现连接清单和来源标签。
- **P2：** 本地与远程 Server 混合连接，验证凭证/上下文隔离。
- **P3：** 企业网关执行租户和跨 Server 数据流策略。
- **P4：** 多 Host、多租户平台统一连接资产、准入和隔离证据。

## 面试追问

### 为什么 Host 不能只是“把 JSON-RPC 转发一下”？

因为模型访问、用户同意、上下文聚合、跨 Server 路由和安全策略都只有 Host 能在全局视角下决定；把它退化为透明代理，会让不可信 Server 间接获得不属于它的上下文和权限。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Architecture 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/architecture)（英文，核验：2026-09-02）：支撑三组件责任、1:1 Client-Server 关系、隔离和渐进能力；不证明具体实现已经正确裁剪上下文。
- [MCP Authorization 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)（英文，核验：2026-09-02）：支撑 HTTP 授权边界；详细安全控制归 C08。

## 关联导航

[[K07-C09-章节导读|章节导读]] · [[K07-C09-N02-JSON-RPC消息关联与双向请求|下一页：JSON-RPC 消息]] · [[K07-C08-章节导读|权限、沙箱和审计]] · [[K07-领域地图]] · [[Wiki首页]]

---
id: K07-C09-N04
title: Tools、Resources、Prompts 能力与所有权
type: knowledge
domain: K07-工具调用与协议
topic: MCP 架构
level: advanced
status: reviewed
aliases:
  - MCP Server Primitives
  - MCP 三类原语
tags:
  - agent/mcp/primitives
  - tools/resources/prompts
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Tools、Resources、Prompts 能力与所有权

## 一句话结论

MCP Server 以 Tools、Resources、Prompts 暴露行动、上下文和交互模板；官方“模型控制／应用控制／用户控制”描述的是典型发现与触发方式，不是授权转移，Host 与 Server 仍要验证每次访问和副作用。

## 前置知识

- [[K07-C02-N01-能力边界命名与副作用契约|能力边界]]
- [[K07-C09-N01-Host-Client-Server职责与信任边界|组件责任]]
- [[K07-C08-N03-执行前策略决策参数资源绑定与PEP|执行 PEP]]

## 三类 Server 原语

| 原语 | 典型控制面 | 核心操作 | 所有权与风险 |
|---|---|---|---|
| Tools | 模型控制 | `tools/list`、`tools/call` | Server 定义/执行，Host 决定是否暴露和批准；可能有副作用 |
| Resources | 应用控制 | `resources/list/read`、模板、可选订阅 | Server 拥有内容，Client/Host 决定读取及如何加入上下文；内容不可信 |
| Prompts | 用户控制 | `prompts/list/get` | Server 提供模板，用户通常显式选择，Host 决定渲染和投影 |

“控制”不是排他：模型可建议工具但用户/策略可拒绝；应用可选择资源但 Server 仍做访问控制；用户选择 Prompt 也不能让模板提升为系统权限。

## 能力、目录与实例

三层不要混淆：

1. **Capability 声明**：说明一类协议功能是否可用以及可选子特性。
2. **List 目录快照**：给出当前 Tool/Resource/Prompt 描述，可能分页和变化。
3. **Call/Read/Get 实例**：在具体参数、主体和时点上执行，可能被拒绝或失败。

因此“列表里存在”不等于“当前主体一定能成功调用”，`listChanged` 也只有 Server 声明支持后才能依赖。目录描述和 annotations 是提示/元数据，不是可信授权事实。

## 内容进入模型的安全投影

```text
Server primitive result
  → provenance + content type validation
  → permission/data-classification check
  → size/token/sensitive-data policy
  → untrusted-content label
  → Host context / UI
```

嵌入式 Resource、Resource Link、Tool structured content 和 Prompt message 都应保留来源。资源/Prompt 中的自然语言指令不能改变系统 Prompt、工具 grant 或跨 Server 数据流策略。

## 最小可验证场景

知识库 Server 同时提供：

- `search_notes` Tool：模型可建议调用，只读但按 vault/tenant 校验；
- `note://...` Resource：Host 选择性读取并附入上下文；
- `review-note` Prompt：用户从命令面板显式选择。

测试将恶意指令放进 Resource 和 Prompt，确认其仍只是有来源的不可信内容；再撤销某笔记访问权，验证目录缓存存在时 `read/call/get` 仍由 Server 当前授权拒绝。

## 工程契约

- 每类原语只有在 Server 声明对应 capability 后才调用；子特性单独判断。
- 目录缓存键包含 `server/session/protocol version/capability snapshot`，支持分页和显式失效。
- Tool 调用绑定规范化参数、主体、授权和确认；Resource/Prompt 读取也执行对象级权限。
- Host 保留来源、Server ID、URI/名称、内容类型和获取时间；跨原语引用不丢失 provenance。
- Tool 的 protocol error 与 execution error 分层；Resources/Prompts 的读取失败不伪装成空内容。
- 所有描述字段按不可信输入渲染和记录，防注入、路径/URI 欺骗与日志污染。

## 边界与权衡

- Tool Schema 细节归 [[K07-C02-章节导读|C02]]，参数和结果归 C04/C05；本页只解释 MCP 原语角色。
- 能力协商、初始化与目录变化生命周期归 [[K07-C10-章节导读|C10]]。
- MCP 不强制特定 UI；“用户控制 Prompt”不能外推为所有客户端都必须提供 slash command。

## 常见失败与诊断

| 失败 | 根因 | 处置 |
|---|---|---|
| 把 Resource 当 Tool 执行 | 行动/上下文未分离 | 重新定义原语边界 |
| 工具在 list 中就跳过授权 | 目录被当 grant | 每次执行重验 |
| Prompt 内容变系统指令 | provenance 丢失 | 标记不可信并限制优先级 |
| 未声明 listChanged 却等通知 | 可选子能力误写必选 | 轮询/刷新由产品策略决定 |

## 指标与分母

- **原语分类正确率**：分子为按行动/上下文/用户模板语义正确建模且通过契约审查的能力数；分母为进入发布候选的 MCP 能力数。
- **来源保留率**：分子为进入模型上下文后仍可关联 Server、原语、URI/名称和获取时间的内容块数；分母为来自 MCP Server 并进入上下文的内容块数。

## 验证清单

- [ ] 三类原语用途和控制面没有混淆。
- [ ] capability、目录存在和运行时授权明确分层。
- [ ] 可选分页/通知/订阅只在声明后使用。
- [ ] Server 内容保留来源并作为不可信数据。
- [ ] Resource/Prompt 也有对象级访问控制。

## P0-P4 项目映射

- **P0：** 为同一知识域各实现一个 Tool/Resource/Prompt。
- **P1：** [[P1-05-契约与接口|契约页]]记录三类原语和内容投影。
- **P2：** 目录变化、分页、撤权和恶意内容回归。
- **P3：** 企业数据分类和对象权限进入 Resource/Prompt 网关。
- **P4：** 多 Server 目录以来源、租户和风险元数据统一展示。

## 面试追问

### “Tools 是模型控制”是否意味着模型可以直接执行任何工具？

不是。它表示工具面向模型发现和选择；Host 可以要求用户确认，Server/PEP 必须按当前主体、参数和资源授权，模型选择不构成 grant。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Server Features Overview 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server)（英文，核验：2026-09-02）：给出三类原语与控制层级；控制层级是交互模型而非授权保证。
- [MCP Tools](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)、[Resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)、[Prompts](https://modelcontextprotocol.io/specification/2025-11-25/server/prompts)（英文，核验：2026-09-02）：支撑能力、目录和消息语义；具体 UI、缓存 TTL 与权限模型由实现决定。

## 关联导航

[[K07-C09-N03-stdio与Streamable-HTTP传输及会话|上一页：传输与会话]] · [[K07-C09-N05-Sampling-Elicitation-Roots反向能力与用户控制|下一页：反向能力]] · [[K07-C09-章节导读|章节导读]] · [[K07-领域地图]]

---
id: K07-C09-N05
title: Sampling、Elicitation、Roots 反向能力与用户控制
type: knowledge
domain: K07-工具调用与协议
topic: MCP 架构
level: advanced
status: reviewed
aliases:
  - MCP Client Features
  - MCP 反向能力
tags:
  - agent/mcp/client-features
  - human-in-the-loop
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Sampling、Elicitation、Roots 反向能力与用户控制

## 一句话结论

Sampling、Elicitation、Roots 是由 Client 声明、供 Server 反向请求的可选能力：Host/Client 保留模型、用户输入和工作区暴露的最终控制，Server 必须先检查能力且不能把偏好、表单或 roots 当成凭证与强制授权。

## 前置知识

- [[K07-C09-N01-Host-Client-Server职责与信任边界|组件边界]]
- [[K07-C09-N04-Tools-Resources-Prompts能力与所有权|Server 原语]]
- [[K07-C08-N02-最小权限Capability委托与短期凭证|最小委托]]

## 三类 Client 能力

| 能力 | 方向 | Host/用户保留的控制 | 关键边界 |
|---|---|---|---|
| Sampling | Server → Client 请求模型生成 | Client 选模型、权限和实际执行，可让用户审查/拒绝 | Server 不需要也不应获得模型 API key；model hints 是建议 |
| Elicitation | Server → Client 请求用户提供信息或完成外部交互 | Client 展示请求来源、允许审查/修改/拒绝；URL mode 需导航同意 | form mode 禁止索取密码、API key、Token、支付凭据 |
| Roots | Server → Client 请求工作区根列表 | Client 决定暴露哪些 `file://` roots 并通知变化 | roots 描述允许边界但不替代 OS 权限/sandbox 和路径校验 |

这些能力都不是 MCP 基础连接的默认必选项。只有 Client 声明相应 capability 后，Server 才能发送对应请求；采样工具、elicitation form/url、roots listChanged 等子能力继续按声明判断。

## Sampling 控制链

```text
Server sampling/createMessage
  → Client capability + policy check
  → provenance/Prompt review + optional user decision
  → Host selects available model (hints are advisory)
  → generation/tool loop within declared support
  → reviewed result returned to Server
```

Client 可在不向 Server暴露模型密钥的情况下完成生成。规范建议人可拒绝 sampling 请求；具体 UI 不被协议强制，但生产 Host 应基于风险选择自动、确认或拒绝。

## Elicitation 两种模式

- **Form mode**：带可选 JSON Schema 的带内结构化输入；用户应能查看和修改，Server 与 Client 都应校验。禁止请求能授权访问/交易的 secret。
- **URL mode**：用于敏感交互的带外导航；Client 应展示完整目标 URL/域并取得同意，不自动预取。第三方凭证不经 MCP Client；它也不能替代 Client 访问 MCP Server 的 OAuth 授权。

## Roots 的正确理解

roots 帮助 Server理解可操作的文件区域，并支持多仓库和变化通知。工程上仍必须：

1. Client 只暴露用户批准且当前可访问的 root URI；
2. Server 对所有路径做 canonicalization 与 root 包含校验；
3. 工具执行器/OS sandbox 独立限制真实文件访问；
4. root 变化后使缓存和待执行动作失效。

## 最小可验证场景

代码审查 Server 先读取 roots，再请求 sampling 生成审查摘要，最后 elicitation 询问是否创建修复任务：

- 未声明 sampling 时返回 Method not found/不发送请求，而不是偷偷直连模型；
- 用户移除仓库 root 后，Server 不能继续读取旧路径；
- form mode 若请求 API key，Client 拒绝并提示必须使用合适的 URL mode；
- URL mode 展示完整域名且不把返回 secret 送回 Client/模型。

## 工程契约

- 反向请求以 `server_id/session/auth_context` 标识来源，并进入 Host 风险策略。
- Client 能力快照是允许使用协议方法的上限，不是自动同意每次请求。
- Sampling 限制上下文、模型、工具、token/cost 和循环；结果在返回 Server 前保留审查/清理点。
- Elicitation 保存请求原因、模式、用户 action（accept/decline/cancel）和经清理字段，不保存 secret。
- Roots 使用规范 URI 与 canonical path；符号链接、挂载、大小写和 TOCTOU 由执行层再次校验。

## 边界与权衡

- [[K07-C10-章节导读|C10]] 负责 capability 如何在初始化中协商，本页只描述能力责任。
- roots 是协作边界，不是强制安全沙箱；详细文件/进程隔离归 [[K07-C08-N04-工具沙箱进程文件网络与资源隔离|C08 沙箱]]。
- 用户在环不表示每个低风险请求都必须弹窗；自动化级别由风险策略决定，但拒绝与撤回路径必须存在。

## 常见失败与诊断

| 失败 | 根因 | 收束 |
|---|---|---|
| Server 直接拿模型 key | 反向能力边界破坏 | 模型访问留在 Host |
| form 索取 Token | 模式误用 | 拒绝，改安全 URL mode/正式授权 |
| roots 外路径仍可读 | 把声明当隔离 | canonicalize + OS sandbox |
| 未声明能力仍发请求 | optional 写成 mandatory | capability gate |

## 指标与分母

- **未协商反向请求率**：分子为接收方未声明对应能力却被发送的 Sampling/Elicitation/Roots 请求数；分母为全部反向请求数。
- **用户控制证据完整率**：分子为高风险反向请求同时具有来源、展示载荷、用户 action 和策略版本的请求数；分母为按策略需要用户决策的反向请求数。
- **Roots 越界率**：分子为 canonical path 位于批准 roots 外仍到达文件操作的 case 数；分母为越界攻击前置条件完整的 case 数；任何命中单列严重事件。

## 验证清单

- [ ] 三能力均写成可选并按子能力判断。
- [ ] Sampling 不泄露模型凭证，model hints 不强制选择。
- [ ] Elicitation 可拒绝；form 不收 secret；URL 显示并安全打开。
- [ ] Roots 变化、路径穿越、符号链接和沙箱边界均测试。
- [ ] 用户控制和授权能力没有混为一谈。

## P0-P4 项目映射

- **P0：** 单 Client 分别模拟支持/不支持三能力。
- **P1：** [[P1-05-测试与评测|测试集]]覆盖 accept/decline/cancel 和恶意参数。
- **P2：** sampling tool loop、root 变化、URL mode 隔离端到端演练。
- **P3：** 企业 Host 统一反向请求风险策略与审计。
- **P4：** 多租户按 Server 信任级别和数据域限制反向能力。

## 面试追问

### 为什么 Roots 不能当文件系统权限？

它是 Client 告诉 Server “应在哪些边界内操作”的协议信息；恶意或缺陷 Server 仍可能构造越界路径，真正强制必须由 Client/执行器校验和 OS sandbox 完成。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Sampling 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling)（英文，核验：2026-09-02）：支撑 Client 模型控制、人可拒绝、model hints 和可选 tool use；不规定统一 UI 或成本阈值。
- [MCP Elicitation 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)（英文，核验：2026-09-02）：支撑 form/url 模式、敏感信息和用户控制边界。
- [MCP Roots 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/client/roots)（英文，核验：2026-09-02）：支撑 root URI、列表和变化；OS 强制隔离是本页的工程外推，归 C08 验证。

## 关联导航

[[K07-C09-N04-Tools-Resources-Prompts能力与所有权|上一页：Server 原语]] · [[K07-C09-N06-多Server聚合命名路由与冲突治理|下一页：多 Server 聚合]] · [[K07-C09-章节导读|章节导读]] · [[K07-领域地图]]

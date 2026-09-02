---
id: K07-C10-N03
title: 双向 Capabilities 与条件能力矩阵
type: knowledge
domain: K07-工具调用与协议
topic: MCP 生命周期与能力协商
level: advanced
status: reviewed
aliases:
  - MCP Capability Negotiation
  - MCP 条件能力矩阵
tags:
  - agent/mcp/capabilities
  - protocol/negotiation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 双向 Capabilities 与条件能力矩阵

## 一句话结论

MCP capabilities 是按消息方向和子特性声明的 session 合同：Client 声明自己能接收的 roots/sampling/elicitation 等能力，Server 声明自己提供的 prompts/resources/tools 等能力；只有适用声明存在时才使用对应方法，声明仍不是业务授权。

## 前置知识

- [[K07-C10-N01-连接初始化Ready与关闭状态机|初始化状态机]]
- [[K07-C09-N04-Tools-Resources-Prompts能力与所有权|Server 原语]]
- [[K07-C09-N05-Sampling-Elicitation-Roots反向能力与用户控制|Client 反向能力]]

## 能力方向矩阵

| 声明方 | 主能力 | 允许的典型行为 | 子能力例 |
|---|---|---|---|
| Client | `roots` | Server 请求 roots/list | `listChanged` 表示 Client 可通知 root 列表变化 |
| Client | `sampling` | Server 请求 sampling/createMessage | `tools`；`context` 在该 revision 已 soft-deprecated |
| Client | `elicitation` | Server 请求用户输入/URL 交互 | `form`、`url` |
| Client | `tasks` | Server 对特定 Client request 使用 Task augmentation | 具体 request path，实验性 |
| Server | `tools` | Client list/call Tools | `listChanged` |
| Server | `resources` | Client list/read Resources | `listChanged`、`subscribe` |
| Server | `prompts` | Client list/get Prompts | `listChanged` |
| Server | `logging` / `completions` | 对应规范方法 | 依规范字段 |
| Server | `tasks` | Client 对特定 Server request 使用 Task augmentation | list/cancel/request path，实验性 |

能力对象缺失表示不能假定该能力存在。主能力存在也不自动启用所有子能力，例如 `resources:{}` 不代表可订阅，`sampling:{}` 不代表 sampling tool use。

## “协商”不是简单交集

双方能力名称大多不同，因为它们描述各自能提供/接收的方向。正确判定是：

```text
method allowed = lifecycle ready
              AND negotiated protocol revision defines method
              AND declaring peer advertised required main/sub-capability
              AND local implementation supports handler
              AND runtime policy authorizes this instance
```

前四项是协议/实现适配，第五项是安全与业务授权。capability 只能证明“协议上可尝试”，不证明某主体能读某 Resource 或执行某 Tool。

## Tasks 与 experimental

Tasks 在 2025-11-25 规范中明确为 experimental，并且需要：双方相应 tasks capability、具体 request path 支持，以及 Tool 级 `execution.taskSupport`（当涉及 Tool）共同成立。SDK 可能保留 wire types 却不提供运行时 Tasks；因此类型可导入不等于能力可声明或可调用。

`experimental` capability 用于非标准实验特性。实验能力应独立命名/版本、默认关闭、不得改变 core 方法语义；无双方显式理解时忽略或拒绝，而非猜测。

## 最小可验证场景

Server 声明 `resources:{listChanged:true, subscribe:false}` 和 `tools:{}`；Client 声明 `sampling:{}`，未声明 `sampling.tools`。合法路径包括资源列表变化通知和基础 sampling；非法路径包括 resources/subscribe、tool list_changed 通知依赖、tool-enabled sampling 和任何 Tasks。测试必须分别拒绝这些条件缺失，而不是因“双方都有 capabilities 字段”全部放行。

## 工程契约

- InitializeRequest/Result 原样保存并编译为不可变 `capability_snapshot`。
- dispatcher 为每个 method 声明方向、主 capability、子 capability、revision 和实验状态。
- 发送前与接收时都做 capability gate；违规形成机器可读协议/兼容错误。
- capability snapshot 绑定 session generation，重连/重新初始化后不得复用。
- SDK handler 存在性与 wire capability 分别检查，避免“声明了但实现没注册”。
- 安全 PEP 在能力 gate 之后/执行前独立运行，结果不可被 capability 覆盖。

## 边界与权衡

- C09 解释各能力的静态责任；本页解释它们何时进入本 session 合同。
- 详细 OAuth、对象权限和 sandbox 归 [[K07-C08-章节导读|C08]]。
- 保守拒绝未知/未声明特性降低兼容惊喜；实验扩展需要显式适配层。

## 常见失败与诊断

| 失败 | 根因 | 处置 |
|---|---|---|
| `resources:{}` 就发 subscribe | 主/子能力混淆 | 检查 `subscribe:true` |
| Client 有 sampling 就发 tools | 未检查 `sampling.tools` | 子能力 gate |
| wire type 存在就启用 Tasks | SDK 类型/运行时混淆 | capability + handler + experimental gate |
| capability 被当权限 | 适配和授权混层 | 独立 PEP |

## 指标与分母

- **条件能力违规率**：分子为缺主/子 capability 仍发送或受理的方法消息数；分母为需要条件能力的消息数；按 capability/revision/方向报告。
- **声明实现一致率**：分子为声明能力且对应 handler、正例和负例均通过的 session/能力对数；分母为声明的能力对数。

## 验证清单

- [ ] Client/Server 能力按方向解释，不做同名集合求交。
- [ ] 主能力与 listChanged/subscribe/tools 等子能力分开。
- [ ] capability、handler 和业务授权三层均检查。
- [ ] Tasks/experimental 明确标实验且默认关闭。
- [ ] snapshot 绑定 session generation。

## P0-P4 项目映射

- **P0：** capability table 驱动 dispatcher 单测。
- **P1：** [[P1-05-契约与接口|运行时契约]]保存原始/编译能力快照。
- **P2：** 全部主/子能力组合与缺失负例回归。
- **P3：** 企业网关按 Server 准入策略裁剪能力。
- **P4：** 多 SDK/多 revision 自动生成能力互操作矩阵。

## 面试追问

### 能力协商完成后，Tool 是否就可以直接执行？

不能。Server 的 tools capability 只说明该 session 支持 Tools 协议；具体调用仍要通过目录、Schema、主体/租户/资源授权、确认与执行证据。能力是协议适配上限，不是 grant。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Lifecycle 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)（英文，核验：2026-09-02）：定义 Client/Server capability 类别和 Operation 期间只使用已协商能力。
- [MCP Sampling](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling)、[Elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)、[Resources](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)（英文，核验：2026-09-02）：支撑子能力条件。
- [MCP Tasks 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks)（英文，核验：2026-09-02）：Tasks 明确实验性；SDK 是否实现需独立核验。

## 关联导航

[[K07-C10-N02-协议版本选择与HTTP版本头|上一页：版本选择]] · [[K07-C10-N04-初始化消息合法性与并发竞态|下一页：初始化竞态]] · [[K07-C10-章节导读|章节导读]] · [[K07-领域地图]]

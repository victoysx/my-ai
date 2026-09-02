---
id: K07-C10-N06
title: 反向 Client 能力生命周期与用户决策
type: knowledge
domain: K07-工具调用与协议
topic: MCP 生命周期与能力协商
level: advanced
status: reviewed
aliases:
  - MCP Reverse Capability Lifecycle
  - Sampling Elicitation Roots 生命周期
tags:
  - agent/mcp/client-features
  - lifecycle/human-control
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 反向 Client 能力生命周期与用户决策

## 一句话结论

Sampling、Elicitation、Roots 由 Client 在初始化中声明，Server 只能在 ready session 内按主/子能力发起；每次请求仍经历 Host 策略与用户决定，session 终止即取消/隔离在途请求并使 roots/用户交互状态失效。

## 前置知识

- [[K07-C10-N03-双向Capabilities与条件能力矩阵|条件能力矩阵]]
- [[K07-C09-N05-Sampling-Elicitation-Roots反向能力与用户控制|反向能力静态边界]]
- [[K07-C10-N04-初始化消息合法性与并发竞态|消息阶段]]

## 生命周期模型

```text
initialize: Client advertises supported main/sub-capabilities
ready: Server may issue capability-gated requests
  → Client validates source/session/revision/capability
  → Host policy and optional user review
  → accept / decline / cancel / protocol error
lost/closing: stop new requests; isolate pending UI/model/file state
new session: advertise again; no implicit inheritance
```

能力声明的生命周期等于 session generation，不是永久安装许可。Server 版本升级、Client 配置变化、用户撤回 roots 或模型权限后，应通过新 session/相应变更机制反映，不能篡改已固化快照后继续假装同一协商。

## Sampling 生命周期

- 只有 Client 声明 `sampling` 后 Server 才请求 `sampling/createMessage`。
- 带 tools 的 sampling 还需 `sampling.tools`；`sampling.context` 在 2025-11-25 已 soft-deprecated，不能默认使用 `thisServer/allServers`。
- 每次请求由 Host 校验来源、上下文、模型/成本/工具策略并可让用户审查；model hints 不锁定模型。
- session 断开、用户取消或 deadline 到达时，模型调用结果若迟到不得返回给已失效 Server session。

## Elicitation 生命周期

- Client 分别声明 `form`/`url`；Server 不发送未支持模式。
- 每个请求呈现 Server 来源、原因和字段/完整 URL；用户可 accept、decline 或 cancel。
- form 不能收集凭证等敏感信息；URL mode 的完成通知/状态只在该 revision 规定的流程中使用。
- UI state 绑定 `(server, session, request id)`；切换 Server/租户或断线后不复用待提交表单。

## Roots 生命周期

- Server 在 ready 后请求 `roots/list`；Client 返回当前批准 roots。
- 若 Client 声明 roots `listChanged`，批准集合变化时可发 `notifications/roots/list_changed`，Server 应重新 list。
- roots 变化使相关路径缓存和待执行动作失效；真实文件访问仍由 canonicalization 和 sandbox 强制。

## 最小可验证场景

Client 支持基础 sampling、elicitation form 和 roots listChanged。Server 在 initialized 前发 sampling，应被阶段 gate 拒绝；ready 后发 tool-enabled sampling，因缺 `sampling.tools` 拒绝；用户正在填写 form 时连接断开，UI 标 session 失效且不向重连后的 Server 自动提交；用户移除 root 后触发 list_changed 并阻断旧路径动作。

## 工程契约

- 反向 handler 注册表由 revision + capability snapshot 生成，不按 SDK 方法存在性猜测。
- 请求上下文固定 `server/session/request id/user/tenant`，用户 action 与该载荷哈希绑定。
- 同一 Server 的并发 UI 请求有来源展示、排队/拒绝和取消策略，防界面混淆。
- session lost 后关闭对应 UI/模型/文件上下文；迟到 result 只作诊断。
- roots 变化、模型权限撤回和用户取消传播到待执行计划，提交前重验。
- 用户等待、并发请求和 sampling 预算阈值按产品风险基线校准。

## 边界与权衡

- C09 解释反向能力“谁控制什么”；本页负责声明到失效的动态时序。
- 凭证、URL 安全、sandbox 和审批机制详见 [[K07-C08-章节导读|C08]]，本页不重复实现。
- 协议不强制统一 UI；工程上仍需避免 Server 来源混淆和过期交互提交。

## 常见失败与诊断

| 失败 | 根因 | 处置 |
|---|---|---|
| 未声明 sampling.tools 仍含 Tools | 子能力漏检 | request gate |
| 重连后提交旧 elicitation | UI 未绑定 generation | 失效旧 UI |
| roots 变更但旧计划继续 | 变化未传播 | invalidate + revalidate |
| 用户拒绝被当协议故障重试 | 决策语义混层 | 终止/重新取得明确意图 |

## 指标与分母

- **反向能力阶段违规率**：分子为非 ready 或未声明能力仍发送/受理的反向请求数；分母为全部反向请求数。
- **过期交互提交率**：分子为 session/主体/载荷已变化仍提交 sampling/elicitation/roots 派生动作的 case 数；分母为注入失效竞态的 case 数；任何命中阻断发布。

## 验证清单

- [ ] 三类能力和子能力在初始化中显式声明。
- [ ] ready 前不接受反向业务请求。
- [ ] 每次请求仍经过 Host/用户控制，不把能力当常驻许可。
- [ ] session lost 使 UI、模型结果、roots 缓存失效。
- [ ] 迟到结果不流入新 session。

## P0-P4 项目映射

- **P0：** 支持/不支持能力的 handler gate 单测。
- **P1：** [[P1-05-测试与评测|Runtime 测试]]覆盖 decline/cancel/disconnect。
- **P2：** 多 Server 并发 elicitation 和 sampling 来源混淆测试。
- **P3：** 企业 Host 按租户、Server 风险和数据域控制反向能力。
- **P4：** 跨设备 session 迁移明确禁止隐式继承用户交互。

## 面试追问

### Client 初始化时声明 sampling 后，Server 是否可以永久请求模型？

不能。声明只在该 session generation 内开放协议可能性，每次请求仍受 Host 模型/权限/成本策略和用户控制；session 终止、权限撤回或 Client 重新配置后不能沿用旧声明。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-008：MCP 初始化、发现与能力协商如何做兼容？|Q-K07-008]]。

## 权威资料与事实边界

- [MCP Lifecycle 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)（英文，核验：2026-09-02）：能力快照和 Operation 阶段约束。
- [MCP Sampling](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling)、[Elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)、[Roots](https://modelcontextprotocol.io/specification/2025-11-25/client/roots)（英文，核验：2026-09-02）：能力/子能力与用户交互；UI 失效策略是工程外推。

## 关联导航

[[K07-C10-N05-原语发现分页缓存与变更刷新|上一页：发现与刷新]] · [[K07-C10-N07-Session丢失重连恢复与业务终态|下一页：重连与恢复]] · [[K07-C10-章节导读|章节导读]] · [[K07-领域地图]]

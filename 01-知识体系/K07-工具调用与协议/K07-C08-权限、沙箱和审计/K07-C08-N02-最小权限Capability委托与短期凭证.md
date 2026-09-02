---
id: K07-C08-N02
title: 最小权限、Capability 委托与短期凭证
type: knowledge
domain: K07-工具调用与协议
topic: 权限、沙箱和审计
level: advanced
status: reviewed
aliases:
  - Least Privilege Capability Delegation
  - Agent 短期凭证
tags:
  - agent/security/least-privilege
  - oauth/delegation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 最小权限、Capability 委托与短期凭证

## 一句话结论

Agent 不应继承用户或宿主的全部权限；执行器应为冻结任务步骤签发面向单一资源、动作和约束的短期可撤销 capability/Token，并在委托链中只做权限衰减，不能让模型通过申请更多 scope 自行提权。

## 前置知识

- [[K07-C08-N01-主体租户工作负载身份与会话绑定|身份与会话绑定]]
- [[K07-C02-N01-能力边界命名与副作用契约|工具能力边界]]
- [[K07-C04-N04-业务不变量授权与确认载荷绑定|授权参数绑定]]

## 有效权限交集

```text
EffectivePermission = UserGrant
                    ∩ TenantPolicy
                    ∩ AgentRole
                    ∩ FrozenStepNeed
                    ∩ ToolCapability
                    ∩ ResourceACL
                    ∩ RuntimeEnvironment
```

任何一层缺失都不是“取其他层并集”。模型推荐某工具、用户同意目标、Token scope 存在和操作系统允许访问，是不同控制事实。

## Capability Grant

本文的 capability 是可验证的窄授权工件，不等同 MCP 协议初始化里的 `capabilities` 字段：

```yaml
grant_id: opaque
subject_actor_tenant: bound
audience: canonical_resource
actions: [ticket.read]
resource_constraints: {project_id: P123}
parameter_constraints: {fields: [title, status]}
not_before: timestamp
expires_at: timestamp
delegation_depth: 0
policy_version: v42
confirmation_ref: optional
```

工件可以是受控引用、签名 Token 或服务端会话授权；安全性来自验证、作用域和生命周期，而不是字段名叫 capability。

## 委托衰减

```text
child.actions ⊆ parent.actions
child.resources ⊆ parent.resources
child.expiry ≤ parent.expiry
child.audience = intended downstream
```

- Token exchange 能表达 delegation/impersonation，但授权服务器仍必须决定是否允许、签发何种范围。
- 下游 Token 单独面向下游 audience；禁止把 MCP Client 给 Server 的 Token 原样透传。
- 代表用户的委托同时保留 actor 与 subject；机器到机器任务保留 workload identity。
- 需要新增权限时走 step-up/重新同意，不在失败后偷偷换高权限凭证。

## 短期与按需签发

1. 先完成计划步骤冻结和最小资源集合计算。
2. 请求只覆盖当前步骤的 scope/resource/conditions。
3. 执行器在临近使用时取得短期凭证，避免长时间驻留。
4. 凭证只注入需要的进程/连接，不进入模型上下文。
5. 步骤完成、撤回、会话终止或风险变化时销毁/撤销。

“短期”没有通用分钟数；由最长安全步骤、撤销延迟、依赖可用性与泄露损失校准，未验证阈值标 `calibration_required`。

## Scope 与资源约束

OAuth scope 常表示“能做什么”，RFC 8707 resource 表示“Token 在哪里使用”；业务对象、字段、金额和时间条件仍需服务端策略。`files.write` 不能自动解释为“只写用户确认的某一个目录”。

## 最小可验证场景

代码 Agent 运行测试只获得指定 worktree 的读写、包缓存读取和测试服务网络；发布步骤需要另一个 audience、独立批准和短期部署身份。测试 Token 即使泄露，也不能访问生产或其他仓库。

## 工程契约

- 每个授权决定输出 granted 与 denied 的动作/资源/条件差异。
- Token 验证 issuer、audience、scope、时间、actor/subject 与策略版本。
- 委托只能衰减，提升 scope/资源/有效期必须重新授权。
- 长期密钥不注入通用 Agent 进程；短期凭证按步骤获取并可撤销。
- 工具目录可见性不等于授权，执行点仍需 PEP 强制检查。

## 边界与权衡

- 本页定义执行级最小授权；组织岗位、职责分离和治理制度归 K14。
- C07 决定业务副作用/补偿，C08 grant 只决定某主体能否尝试动作。
- 过细 scope 增加授权交互和策略维护；过粗 scope 扩大泄露半径。应以可恢复任务步骤和真实资源边界拆分。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| 只读任务拿管理员 Token | issued scopes/resources | 按用户全权签发 | 按步骤求交集 |
| 下游接受 MCP Token | audience/token path | Token passthrough | 独立下游凭据 |
| 子任务权限比父任务大 | delegation chain | 未做衰减校验 | subset 验证 |
| Token 长期留在进程 | credential lifetime | 预先批量注入 | JIT 获取/销毁 |

## 指标与分母

- **过度授权差异率**：分子为实际 grant 超出冻结步骤所需动作/资源/条件集合的授权数；分母为步骤需求可计算且产生 grant 的授权数；按策略与工具版本报告。
- **凭证风险驻留时长**：样本为从凭证可用到到期/撤销/销毁的时间；报告 P50/P95/P99 和未终止项，按凭证类型与环境分层。

## 验证清单

- [ ] effective permission 取交集而非并集。
- [ ] scope、resource audience 与业务对象约束分开验证。
- [ ] 委托链只能衰减并保留 actor/subject。
- [ ] 凭证按需短期签发且不进入模型上下文。
- [ ] 未校准有效期没有伪造通用阈值。

## P0-P4 项目映射

- **P0：** 对比只读/写入/发布三种 capability grant。
- **P1：** [[P1-05-契约与接口|Runtime]]定义 GrantRequest/GrantDecision。
- **P2：** 测试 scope 扩大、audience 错误和委托深度绕过。
- **P3：** 企业 STS/JIT 身份按步骤签发下游凭据。
- **P4：** 平台持续分析 permission delta 与凭证驻留。

## 面试追问

### 用户已经授权，为什么 Agent 还不能直接拿用户 Token？

用户 Token 可能覆盖多个资源和动作，且无法区分 Agent/步骤；直接继承会扩大泄露与 confused deputy 风险。应把用户授权衰减成面向当前资源和步骤的短期委托，并保留 actor 链。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-007：工具权限、沙箱和审计如何形成执行闭环？|Q-K07-007]]。

## 权威资料与事实边界

- [MCP Authorization 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)（英文，核验：2026-09-02）：规定 resource 参数、audience 校验、增量 scope、短期 Token 建议和禁止 Token passthrough；不定义业务对象权限。
- [RFC 9700 OAuth 2.0 Security BCP](https://datatracker.ietf.org/doc/html/rfc9700)（英文，核验：2026-09-02）：提供 OAuth 2.0 当前安全最佳实践与 audience restriction 等边界。
- [RFC 8693 OAuth 2.0 Token Exchange](https://datatracker.ietf.org/doc/html/rfc8693)（英文，核验：2026-09-02）：定义 Token exchange、delegation/impersonation 与 scope 约束；是否允许委托由部署策略决定。
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)（英文，核验：2026-09-02）：AC-6 支持最小权限原则；本文 capability 字段是工程实现而非 NIST 协议。

## 关联导航

[[K07-C08-N01-主体租户工作负载身份与会话绑定|上一页：身份链]] · [[K07-C08-N03-执行前策略决策参数资源绑定与PEP|下一页：策略执行]] · [[K07-C08-章节导读]] · [[K14-领域地图|组织级治理]] · [[Wiki首页]]

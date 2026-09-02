---
id: K07-C08-N06
title: 审批、撤权、TOCTOU 与提交前重验
type: knowledge
domain: K07-工具调用与协议
topic: 权限、沙箱和审计
level: advanced
status: reviewed
aliases:
  - Authorization Revocation and TOCTOU
  - 执行前撤权重验
tags:
  - agent/security/toctou
  - authorization/revocation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 审批、撤权、TOCTOU 与提交前重验

## 一句话结论

授权与审批只对其输入快照和有效窗口成立；在副作用提交前必须重验主体/会话、Token、策略、参数摘要、资源版本和审批状态，撤权或任一关键输入变化都应使旧决策失效，不能以“几分钟前允许过”为由继续执行。

## 前置知识

- [[K07-C08-N03-执行前策略决策参数资源绑定与PEP|策略决策与 PEP]]
- [[K07-C04-N05-资源版本前置条件与有限修复循环|资源版本与 TOCTOU]]
- [[K07-C07-N07-人工审批风险门禁与责任交接|业务风险门禁]]

## 三个时间点

```text
t0: plan/preview
t1: authorize/approve snapshot
t2: commit external effect
```

TOCTOU 窗口发生在 t1 到 t2：用户撤权、会话换人、Token 失效、策略更新、目标资源变化、价格/金额/受众改变或工具版本升级，都可能让旧 allow 不再适用。

## 授权与审批分层

| 工件 | 证明什么 | 不证明什么 |
|---|---|---|
| Token/Grant | 当前主体可请求某资源/scope | 具体 payload 业务上已批准 |
| PolicyDecision | 输入快照在某策略下允许 | 资源/身份到提交时未变化 |
| Approval | 决策者接受冻结动作与风险 | 执行身份仍有权限或动作已完成 |
| Receipt | 外部动作达到某终态 | 授权过程一定合规 |

四类证据必须关联，不能互相替代。

## 失效条件

```text
Invalidate if any changed:
  subject/actor/tenant/session
  token issuer/audience/scope/status
  tool/operation/schema version
  canonical_args_digest
  resource identity/version/state
  policy/risk/approval status
  execution environment
```

高风险长流程应在关键 pivot/commit 前再次检查，而不是只在会话开始时授权一次。

## 撤权传播

- 用户撤回同意、管理员撤销 grant、风险事件或会话终止生成 revocation event。
- Token introspection/本地 denylist/短有效期/会话 epoch 等机制按部署组合；不能假定 bearer Token 发出后立即全网失效。
- 执行队列、缓存决策、后台任务和派生凭证都订阅/检查撤权状态。
- 已提交副作用交给 C07 对账/补偿，撤权只阻止未来动作，不会自动回滚世界状态。

RFC 7009 定义 OAuth Token revocation endpoint，但资源服务器缓存、离线 JWT 与派生凭证的实际生效时间仍需系统测量。

## 提交前原子重验

理想路径是资源系统在同一原子/条件写边界验证版本和授权约束：

```text
compare decision bindings
verify grant/approval not revoked or expired
check resource version + business preconditions
commit only if all match
emit receipt + audit event
```

无法原子验证时，缩短窗口、使用 reservation/lease、把不可逆动作后置，并明确 residual race；不能通过多做一次普通 GET 宣称 TOCTOU 已消除。

## 最小可验证场景

批量邮件已批准，但发送队列中用户撤销授权，且联系人列表版本发生变化。Worker 在每批发送前检查 grant epoch、approval digest 与 list version；未发送批次被阻断，已发送批次进入 C07 事实/补救流程。

## 工程契约

- 决策、approval 与 grant 均有稳定 ID、绑定摘要、版本和有效状态。
- 队列/后台 Worker 不能只信入队时 allow；每个真实 commit 前重验。
- 撤权事件传播到会话、决策缓存、派生 Token 和未提交任务。
- 拒绝原因区分 expired、revoked、context_changed、resource_conflict 与 policy_changed。
- 已发生动作保留 receipt 并转 C07，禁止通过删除审计记录假装未发生。

## 边界与权衡

- 本页负责执行权限/审批失效；C07 负责撤权前已发生副作用的事务恢复。
- K14 决定谁能撤权、审批制度和组织响应；本页实现调用级强制机制。
- 更频繁重验增加延迟和策略依赖负载；可按 effect 风险分层，但不可逆/批量动作必须有明确提交前检查。
- 短 Token 降低暴露窗口但不提供即时撤销；具体时限需要基线和风险校准。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| 撤权后后台仍执行 | queue/decision cache | 只在入队检查 | commit 前重验 |
| 批准 A 却执行 B | args/resource digest | approval 未绑定 | 失效并重批 |
| JWT 撤销不立即生效 | validation/cache path | 假设离线 Token 即时撤销 | epoch/introspection/短期 |
| 撤权触发错误回滚 | receipts/C07 state | 混淆未来权限与过去事实 | 转 C07 对账 |

## 指标与分母

- **撤权后新增副作用率**：分子为撤权生效事件后仍由同 grant/session 启动的新副作用数；分母为撤权时尚有未提交任务且可恢复时间线的 grant 数；按传播路径报告。
- **提交前重验覆盖率**：分子为 commit 事件能关联最新 grant、decision、approval 和 resource version 检查的高风险动作数；分母为越过高风险提交点的动作数；缺证据留在分母。

## 验证清单

- [ ] 授权、审批、执行和回执四类证据没有混用。
- [ ] 所有关键漂移都能使旧 allow/approval 失效。
- [ ] 队列和后台任务在 commit 前重验撤权状态。
- [ ] 已发生副作用交给 C07，不被撤权事件抹除。
- [ ] 撤权时延/Token TTL 无伪造通用阈值。

## P0-P4 项目映射

- **P0：** 在批准与执行间改变资源版本/撤回 grant。
- **P1：** [[P1-05-契约与接口|Runtime]]定义 revocation epoch 与 binding check。
- **P2：** 测试队列、缓存、离线 Token 和派生凭证撤回。
- **P3：** 企业 IdP/策略引擎/Worker 联动撤权事件。
- **P4：** 平台按传播路径测量撤权后副作用与重验覆盖。

## 面试追问

### Token 已撤销，为什么外部动作仍可能发生？

资源服务器可能缓存结果、离线验证 JWT、后台任务已取得派生凭证，或动作已经越过提交点。需要提交前重验和撤权传播；已提交事实则由 C07 对账/补偿，而不是假设自动回滚。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-007：工具权限、沙箱和审计如何形成执行闭环？|Q-K07-007]]。

## 权威资料与事实边界

- [RFC 7009 OAuth 2.0 Token Revocation](https://datatracker.ietf.org/doc/html/rfc7009)（英文，核验：2026-09-02）：定义 Token 撤销请求；不保证所有资源服务器缓存或派生凭证即时失效。
- [MCP Authorization 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)（英文，核验：2026-09-02）：定义增量授权、scope challenge、Token validation 与 audience 边界；业务 approval/TOCTOU 由应用负责。
- [NIST SP 800-207 Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)（英文，核验：2026-09-02）：支持动态、逐请求策略评估与持续上下文原则；本文 commit binding 是工程实现。

## 关联导航

[[K07-C08-N05-秘密生命周期上下文隔离与日志脱敏|上一页：秘密与脱敏]] · [[K07-C08-N07-审计事件完整性不可抵赖边界与隐私保护|下一页：审计证据]] · [[K07-C07-N07-人工审批风险门禁与责任交接|C07 业务审批]] · [[K07-C08-章节导读]] · [[Wiki首页]]

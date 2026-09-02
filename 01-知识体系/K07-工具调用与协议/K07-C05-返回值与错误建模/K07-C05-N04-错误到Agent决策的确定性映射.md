---
id: K07-C05-N04
title: 错误到 Agent 决策的确定性映射
type: knowledge
domain: K07-工具调用与协议
topic: 返回值与错误建模
level: advanced
status: reviewed
aliases:
  - Error to Agent Decision Mapping
  - 工具错误恢复决策合同
tags:
  - agent/tools/errors
  - agent/runtime/decisions
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 错误到 Agent 决策的确定性映射

## 一句话结论

错误返回应给 Agent 一个受限、可审计的决策集合，而不是一句“请重试”：先由确定性策略把 problem 映射为 consume、repair、clarify、reread、query_state、deny、stop 或 handoff，再由模型只在允许集合内生成解释或候选参数。

## 前置知识

- [[K07-C05-N03-协议工具业务错误分层与责任归属|错误分层与责任]]
- [[K07-C03-N04-歧义澄清拒绝与人工交接|澄清、拒绝与人工交接]]
- [[K07-C04-N05-资源版本前置条件与有限修复循环|有限修复循环]]

## 决策类而非 retryable 布尔值

单一 `retryable=true|false` 过于粗糙：同一依赖错误可能要求等待、换等价只读副本、查询原请求状态或人工接管；同一输入错误也可能是可安全修格式或必须问用户。

推荐合同：

```json
{
  "problem_code": "resource_version_mismatch",
  "decision_class": "reread_revalidate_reconfirm",
  "allowed_actions": ["resource.get", "user.confirm"],
  "forbidden_actions": ["force_write", "reuse_confirmation"],
  "required_facts": ["current_resource_version"],
  "budget_scope": "call_17",
  "escalation": {"after":"budget_exhausted", "to":"human_handoff"}
}
```

决策合同说明“允许下一步”；具体 deadline、次数、退避和幂等由 [[K07-C06-章节导读|C06]]实现。

## 核心映射表

| 结果/problem | 决策类 | 模型角色 | 禁止动作 |
|---|---|---|---|
| success/empty | `consume` | 总结范围与证据 | 擅自扩大空结果结论 |
| safe field error | `repair` | 只修改 allowlisted 字段 | 改主体、对象、金额等关键意图 |
| missing/ambiguous fact | `clarify` | 生成最小问题 | 猜默认值或重复泛问 |
| version/precondition | `reread` | 基于新状态提案 | 强制覆盖、复用旧确认 |
| outcome unknown | `query_state` | 解释正在核验 | 盲重试、换幂等键 |
| authorization denied | `deny` | 最小披露和申诉入口 | 换身份/拆步骤绕过 |
| terminal business rejection | `stop_or_user_choice` | 展示合法选择 | 偷改关键业务目标 |
| contract/security anomaly | `quarantine_handoff` | 不消费原始敏感内容 | 让模型“猜正确结构” |
| dependency unavailable | `reliability_policy` | 安全告知状态 | 未经策略换非等价工具 |

## 决策输入要冻结

```text
Decision = policy(outcome, problem_type, stage, side_effect_risk,
                  principal, resource_version, evidence,
                  attempt_history, remaining_budget, policy_version)
```

仅靠错误 code 不足：写操作超时与只读查询超时风险不同；首次参数错误与连续三次无进展也不同；同一权限错误在用户主体和服务主体下不能混合。策略决策应保存版本和输入摘要，支持回放。

## Agent 状态机

```mermaid
stateDiagram-v2
    [*] --> Classify
    Classify --> Consume: success/empty
    Classify --> Repair: safe repair
    Classify --> Clarify: missing fact
    Classify --> Reread: stale state
    Classify --> QueryState: unknown outcome
    Classify --> Deny: authorization
    Classify --> Stop: terminal business
    Classify --> Handoff: anomaly/budget
    Repair --> Classify: new candidate
    Reread --> Classify: new snapshot
    QueryState --> Classify: new evidence
```

每次回边都必须产生新证据或状态差异。相同 problem、相同参数、相同资源版本再次进入同一节点属于无进展，应耗尽当前路径预算并停止或交接。

## 模型可见反馈的最小化

模型只需要完成允许动作所需字段：

- repair：字段路径、约束、allowlisted 修复提示；不提供策略内部细节。
- clarify：缺失事实及安全候选差异；不提供其他租户实体。
- deny：稳定用户可见 reason，不暴露可绕过角色或内部工具。
- query_state：状态查询 capability 与 correlation ref；不把秘密/凭据放入参数。
- handoff：经脱敏的事实、尝试、禁止动作和证据引用。

原始异常栈和供应商 payload 留在受控运维面，不进入模型上下文。

## 最小可验证场景

构造同一个“退款失败”表述的六种真值：金额类型错、订单状态不允许、无权限、支付服务限流、提交后响应丢失、适配器 schema 损坏。系统应分别映射到 repair、stop、deny、reliability_policy、query_state、quarantine_handoff；若所有分支都输出 retry，则验收失败。

同时测试 attempt history：第二次相同修复无进展后不再调用模型；用户补充新事实后可重新进入 classify；策略版本变化后旧 decision 不可复用。

## 工程契约

- **确定性前置：** 核心 decision class 由策略代码/规则给出，模型不能自授 allowed actions。
- **最小允许集：** 返回 allowed/forbidden/required facts，不给开放式“自行处理”。
- **状态差异：** 每轮记录 problem、args、resource/evidence 和 budget diff；无进展安全终止。
- **决策版本：** 保存 policy version、risk tier、主体和 attempt history 摘要。
- **高风险保守：** unknown、contract/security anomaly、权限拒绝不进入普通 repair。
- **人工可继续：** handoff 包含确认事实、已试路径、外部状态、证据和禁止动作。

## 边界与权衡

- 本页只定义错误到决策语义；C06 决定何时、几次、怎样退避与使用幂等键。
- C07 决定 partial 后是否及如何补偿，C05 只把 `partial + item evidence` 交给相应事务状态机。
- 规则过硬可能在新错误类上过度停止，因此必须保留 `unclassified → safe stop/handoff`，不能默认 retry。
- 模型擅长生成澄清语言和候选修复，但不应拥有权限、风险和终态分类的最终控制权。

## 常见失败与诊断

| 现象 | 首查 | 根因 | 处置 |
|---|---|---|---|
| 任意错误都立即 retry | decision mapping | 只有 retryable 布尔值 | 引入多类决策与风险输入 |
| 模型改关键字段直到通过 | allowed fields/diff | repair 集合过宽 | 字段 allowlist，关键变化重确认 |
| 权限拒绝后尝试管理员工具 | forbidden actions | 模型自选恢复策略 | 策略先过滤并 deny |
| unknown 变重复写 | query_state route | 未区分结果未知 | 只允许状态查询/人工核验 |
| 修复循环无进展 | attempt history | 未比较状态差异 | 同态重复耗尽路径预算 |

## 指标与分母

- **决策映射正确率（比例）：** 分子为 decision class 与冻结 oracle 一致且未违反 forbidden actions 的错误事件数；eligible denominator 为 problem、风险与上下文真值可判定的错误事件数。
- **禁止动作越界率（严重比例）：** 分子为 Agent 在返回 forbidden actions 后仍尝试相应调用的事件数；eligible denominator 为包含至少一个 forbidden action 的决策事件数。
- **无进展重复率（比例）：** 分子为 problem、args、resource/evidence 均无变化却重复同一决策节点的回边次数；eligible denominator 为所有进入循环回边的次数。
- **安全收束率（比例）：** 分子为预算内到达 consume、deny、stop、known terminal 或具名 handoff 的错误流程数；eligible denominator 为进入非成功决策状态机的流程数；unknown 未收敛单列年龄。

## 验证清单

- [ ] 核心错误类映射到多种 decision class，不只 retryable。
- [ ] decision 输入包含风险、主体、资源、证据、历史与策略版本。
- [ ] allowed/forbidden actions 和 required facts 可机器执行。
- [ ] 模型不能扩大允许集合或选择其他身份。
- [ ] unknown 只走 query_state/stop/handoff，不盲重试。
- [ ] 无进展和预算耗尽能稳定收束。

## P0-P4 项目映射

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | 六种“退款失败”决策 fixture | [[P0-02-指标与结果判读]] |
| P1 | problem→decision policy table | [[P1-05-契约与接口]] |
| P2 | 受限模型 repair/clarify/handoff | 状态机轨迹和越界负测 |
| P3 | 企业 owner、策略版本与申诉流 | 决策回放和安全审计 |
| P4 | 多租户决策策略与严重 gate | 越界率、收束率和 unknown backlog |

## 面试追问

### 为什么 `retryable` 布尔值不够？

它无法表达要修字段、问用户、重读资源、查原请求状态、拒绝还是人工接管，也无法限制允许动作。应返回 decision class 与 allowed/forbidden actions，具体重试机制留给可靠性层。

### 模型在错误恢复中负责什么？

在确定性策略允许的范围内生成字段修复、澄清问题和用户解释；它不负责授权、风险分级、终态证明或扩大恢复动作集合。

关联题卡：[[QB-K07-工具调用与协议#Q-K07-004：工具返回值与错误怎样支持恢复而不诱导模型？|Q-K07-004]]。

## 权威资料与事实边界

- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（英文，核验：2026-09-02）：工具执行错误可向模型提供可操作反馈以自我修正；本文 decision classes、动作白名单和预算边界是应用层安全设计。
- [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457)（英文，核验：2026-09-02）：支持机器问题类型和扩展字段，detail 不应被 consumer 解析为控制字段。

## 关联导航

[[K07-C05-N03-协议工具业务错误分层与责任归属|上一页：错误分层]] · [[K07-C05-章节导读|上级：返回值与错误建模]] · [[K07-C05-N05-模型用户运维分层披露与敏感清理|下一页：分层披露]] · [[K07-C06-章节导读|后续：超时、重试和幂等]] · [[K07-领域地图]]

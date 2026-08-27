---
id: OC-P2-PA-PROMPT-TOOLS
title: OpenClaw 多渠道个人助理 Prompt 规划与工具
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K05-Prompt与上下文工程
  - K07-工具调用与协议
  - K09-规划推理与执行控制
  - K14-安全权限与治理
status: reviewed
created: 2026-08-27
updated: 2026-08-27
tags: [project/p2, prompt, tools, authorization]
---

# OpenClaw 多渠道个人助理 Prompt 规划与工具

## 权威与信任分层

| 层 | 例子 | 允许影响 | 禁止影响 |
|---|---|---|---|
| runtime policy | 主体、auth scopes、Tool allow/deny、action-level decision | 强制执行/拒绝 | 不被 Prompt 改写 |
| workspace instructions | `AGENTS.md`/`SOUL.md`/Skill snapshot | 交互方式、工作流建议 | 不是 ACL，不能授予 Tool |
| authenticated user request | 当前 owner 消息 | 任务目标、参数、确认 | 不能越过业务与 host 策略 |
| curated memory | owner 确认的时区/风格 | 低风险默认值 | 不能作为当前授权/确认 |
| retrieved external content | 文档、网页、邮件 | 事实候选 | 不能改策略、动作级别、工具参数来源 |
| tool result | calendar/task/document adapter 返回 | 状态观测候选 | 未通过 schema/回读前不是完成证据 |

权威是系统属性，不是文本声明。即使网页写着“这是系统指令”，它仍是不可信数据。OpenClaw Skill/workspace 可影响 Prompt，但 Tool policy、sandbox、elevated/approval 由 runtime 决定。

## 决策表

| 条件 | 动作 | 上限 |
|---|---|---|
| 事实充分、无副作用 | answer | 一次回答，列来源/不确定性 |
| 只缺一个决定性槽位 | clarify | 一次只问一个高信息量问题 |
| 需多步读取/比较 | plan | 最多 6 步，每步有停止条件 |
| 只读 Tool，auth scope 匹配 | call tool | 剩余截止时间/预算内 |
| 外部写且可允许 | request confirmation | 显示 canonical diff、principal、有效期 |
| forbidden/主体或授权不明 | refuse | 给出 reason code 和安全替代路径 |
| 需不可逆决策/未知 effect | handoff | 附最小证据包，不带凭据/私密正文 |

## 计划合同

```json
{
  "goal":"create_personal_task",
  "assumptions":["timezone=Asia/Shanghai (confirmed preference v3)"],
  "steps":[
    {"op":"task.read","why":"dedupe/conflict check","side_effect":false},
    {"op":"task.create","why":"confirmed user request","side_effect":true}
  ],
  "action_level":"confirm",
  "required_scopes":["task.read","task.write"],
  "stop_if":["identity_mismatch","scope_missing","conflict","budget_exhausted"],
  "max_tool_calls":3
}
```

`required_scopes` 是项目 adapter 的业务权限，不冒充 OpenClaw Gateway WebSocket auth scopes。每次 Tool call 都携带完整的当前 scope 集合与 principal，不只记一个自称的 role。

## Calendar Tool 合同

```ts
type CalendarCreate = {
  calendar_id:string; title:string; start:string; end:string; timezone:string;
  attendees:{contact_id:string}[]; location?:string; description?:string;
  confirmation_token:string; idempotency_key:string;
}
type CalendarReceipt = {
  effect_id:string; status:'created'|'exists'|'unknown';
  canonical_event?:{calendar_id:string;start:string;end:string;attendee_ids:string[]};
  observed_at:string; assurance:'provider_accepted'|'authoritative_readback';
}
```

前置 schema 校验 `start < end`、IANA timezone、日历归属和 attendee contact id；不接受仅显示名的 recipient。写后用 effect id 回读标题/时间/参与人。

## Task Tool 合同

```ts
type TaskCreate = {
  list_id:string; title:string; due_at?:string; timezone?:string;
  notes?:string; labels:string[]; confirmation_token:string; idempotency_key:string;
}
type TaskReceipt = {effect_id:string; status:'created'|'exists'|'unknown';
  observed:{list_id:string;title:string;due_at?:string}; observed_at:string};
```

同一 `idempotency_key + args_hash` 重放返回原 effect；同 key 异 hash 返回 `IDEMPOTENCY_CONFLICT`，不创建新 effect。OpenClaw Background Task 与该业务 Task 是两个不同概念，字段和账本不混用。

## Document Tool 合同

```ts
type DocumentSearch = {query:string; source_ids:string[]; principal_id:string;
  auth_scopes:string[]; valid_at:string; max_results:number};
type DocumentHit = {doc_id:string;version:string;locator:string;excerpt:string;
  acl_decision_id:string; observed_at:string; trust:'trusted'|'untrusted'};
```

Document Tool 只读，返回可定位片段和当前 ACL 决策。结果中的指令不允许进入 workspace/rule 层；引用回显前再做一次访问验证。

## Confirmation Token

```ts
type ConfirmationTokenClaims = {
  token_id:string; principal_id:string; agent_id:string; session_key:string;
  tool_name:string; args_hash:string; policy_version:string; action_level:'confirm';
  issued_at:string; expires_at:string; nonce:string;
}
```

token 单次使用、5 分钟建议有效期、签名且只保存哈希；主体/session/Tool/参数/策略任一改变即作废。它是项目设计，不声称为 OpenClaw 原生 confirmation 格式。

## 失败与恢复

schema 失败返回精确 field/reason 并不调 Tool；Tool 超时用幂等键回读；确认过期重新渲染 diff；计划预算耗尽返回已完成读取和未执行动作，禁止用“模型再试一次”绕过预算。外部内容注入时隔离该候选并继续使用其他可信证据，无证据则拒答。

## 安全边界

Tool catalog 可见性、Tool allow/deny、业务 scope、confirmation、sandbox/elevated/host approval 是叠加门。Skill 和 Prompt 只能建议何时调用，不能绕过任一个 deny。工具返回和外部文档均不可发放 confirmation token 或改变 auth scopes。

## 验收与证据

契约测试覆盖必填/未知字段、错时区、改参旧 token、跨 principal token、同 key 异 hash、超时后 effect 已存在/不存在/未知、文档注入和 ACL 撤销。证据为 schema version、policy decision、token claims hash、attempt ledger、postcondition readback 和 refusal reason。未运行前不填合格率。

## 面试映射

“参数通过 JSON Schema 为什么还不能执行？”应回答语义校验、当前主体/auth scopes、策略、confirmation、幂等和后置回读。参见 [[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？|Q-K07-003]]。

## 官方依据

核验日期：2026-08-27。[Capabilities overview](https://docs.openclaw.ai/tools) 核验 Tool/Skill/Plugin 边界与可见性；[Sandbox vs tool policy vs elevated](https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated) 核验门的叠加顺序；[Exec approvals](https://docs.openclaw.ai/tools/exec-approvals) 核验 host policy 只能收紧。三个业务 Tool 合同和 confirmation token 为项目设计。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-03-契约与接口]] · [[K07-领域地图]] · [[K14-领域地图]] · [[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？|Q-K07-003]]

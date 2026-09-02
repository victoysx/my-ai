---
id: OC-P2-PA-ARCHITECTURE
title: OpenClaw 多渠道个人助理架构状态与控制流
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K08-记忆与状态
  - K09-规划推理与执行控制
status: reviewed
created: 2026-08-27
updated: 2026-09-02
tags: [project/p2, architecture, state-machine, control-flow]
---

# OpenClaw 多渠道个人助理架构状态与控制流

## 系统分层

```text
Channel ingress
  → admission (pairing/allowlist/account)
  → canonical facts (channel, account, peer, source_event)
  → Binding → Agent + Session key
  → queue/steer controller → context + memory snapshot
  → model plan → policy/action-level/confirmation
  → Tool adapter → authoritative postcondition
  → channel delivery + assurance receipt
```

官方事实：OpenClaw 的 Channel routing 是确定性宿主配置，模型不选渠道；Agent binding 在准入后选 Agent；session scope 选 session key。设计假设：Policy Service、Confirmation Broker、Business Adapter 和 Action Ledger 是项目自建边界。

## AssistantRun 与关联键

```ts
type AssistantRun = {
  run_id:string; agent_id:string; session_key:string;
  channel:string; account_id:string; peer_id:string;
  source_event_id:string; action_level:'suggest'|'draft'|'confirm'|'forbidden';
  state:'RECEIVED'|'IDENTITY_RESOLVED'|'CONTEXT_READY'|'PLANNED'|
        'AWAITING_CONFIRMATION'|'EXECUTING'|'VERIFIED'|'DELIVERED'|
        'REJECTED'|'CANCELLED'|'UNKNOWN'|'RECONCILING'|'HANDOFF';
  policy_version:string; context_snapshot:string;
  confirmation_id?:string; canonical_action_id?:string; payload_hash?:string;
  effect_key?:string; idempotency_key?:string; effect_ref?:string;
  trace_id:string; deadline:string; stop_reason?:string;
}
```

- `source_event_id` 对入站去重；`run_id` 对一次业务意图；`tool_call_id` 对一次工具尝试；`idempotency_key` 对外部 effect；`delivery_id` 对回复投递。
- 恢复时复用 run/effect key，新建 attempt/process generation，不因重启创建第二个业务 effect。

## 状态所有权

| 状态 | owner | 可观测投影 | 不可代替的事实 |
|---|---|---|---|
| identity/admission | Channel + Gateway admission | route event | 显示名/记忆不能覆盖 peer fact |
| conversation/session | per-agent OpenClaw session store | session list/transcript | 不代表渠道 socket 健康 |
| run/queue/cancel | Assistant Controller ledger | task/run view | Task 是后台活动记录，不是调度器 |
| automation | Gateway Automation SQLite | automations list/runs | Heartbeat scratch 不是精确日程表 |
| tool call/approval | policy + host approval + adapter | trace/approval event | 模型不是授权 owner |
| confirmation/effect reservation | Confirmation Broker + Action Ledger | token transition/effect reservation | Prompt 或 Tool 参数不能改 claims |
| external effect | calendar/task/document provider | effect ref/readback | Tool 的“OK”不代表后置条件成立 |
| delivery | Channel provider + capability declaration | receipt ledger | provider accepted 不必然是 recipient delivered |

## 身份与 session key 解析

1. Channel 规范化 `account_id/peer.kind/peer.id/sender`，先完成 pairing/allowlist/mention gate。
2. Binding 按官方优先级选 Agent；只有一个 Agent 时的 fallback 不得在明确 multi-agent fleet 中冒用。
3. 首版 Telegram/Slack direct 用 `per-account-channel-peer`，生成的 session key 与 owner tuple 一起存入 run。WhatsApp 与 group/channel 不进首版业务路由；`per-group` 仅作后续候选语义与首版拒绝 fixture 的 oracle。
4. `identityLinks` 只在事先确认后映射 canonical peer；不因同名、邮箱文本或模型推断合并。

## `PA-DEMO-01` 关联轨迹

主线固定 `ingress_id → run_id → session_key → confirmation_id → effect_key → automation/job_id → delivery_id` 七级关联键。Telegram owner 与 Slack peer 即使显示名相同，也产生不同 session key；只有经过审核的 identity link 才能建立显式关联，且不能复用旧 confirmation。

回放时，纯计划与策略步骤可以重算；已消费 token、已创建 task、已触发 reminder 只能读取 ledger/provider，不重新执行。delivery ledger 独立于 business effect ledger，因此 `effect=VERIFIED, delivery=FAILED_RETRYABLE` 是合法组合，而不是整体回滚。

## 队列、并发与取消

- 同 session 一次只有一个拥有副作用 lease 的 active run。新消息按意图分为 `steer/followup/collect/interrupt`：只读补充可 steer，改变参数的消息使当前 confirmation 失效。
- 不同 session 可并行，但 provider/account 和业务 object 设独立并发门。两个 peer 永不共享 active run。
- write executor 还必须竞争 token CAS 与 effect unique reservation；session 串行不是防双提交的唯一控制。两个 executor 同时提交时只有一个 `UNUSED → RESERVED` winner，其他请求在 adapter 前拒绝。
- 取消先设 `cancel_requested_at`，停止新 Tool call；已提交的外部 effect 进入回读/补偿，不伪造为已取消。Task Flow 的 sticky cancel 概念不等于普通 Automation Task 状态；两者证据分开。

## 重启与恢复算法

```pseudo
recover(run):
  assert owner_tuple == recompute_from_admission(run.source_event_id)
  reload current policy; invalidate stale confirmation
  if state before EXECUTING: replan or cancel
  if token is RESERVED: recover only its existing effect reservation
  if token is CONSUMED: never mint/reuse it; reconcile SUBMITTING effect
  if effect_ref exists: read authoritative postcondition
  else if effect_key and idempotency_key exist: query adapter ledger before retry
  if effect proven: mark VERIFIED and resume delivery
  else if absence proven and budget/deadline valid: continue same reservation with next attempt
  else: mark UNKNOWN and hand off
```

## 失败与恢复

wrong Binding 在写 session 前阻断；串行队列 lease 过期时用 fencing token 防旧 worker 提交；Gateway 重启重建队列投影，但以 durable token transition/effect reservation/run ledger 为项目恢复事实。不能原子覆盖外部 provider，因此消费后崩溃只能靠同一 idempotency key + 权威回读闭合；delivery 失败不回滚已证明的业务 effect，而是独立重投递并显示状态。

## 安全边界

Agent workspace 和 session store 的分开是数据隔离的一部分，不代表完整 ACL。对直聊使用 per-account runtime key 作为额外保护，但仍要在每个 adapter 上核对当前 principal/auth scopes。Tool deny 早于 elevated；elevated 仅改变 `exec` 位置，不授予业务动作。

## 验收与证据

用 Telegram pairing owner 与 Slack allowlisted stable team/user ID 做正向 admission 长表，用未知 sender、WhatsApp 和 group/channel peer 做模型前拒绝负向表；再交叉同/异 session 并发、双 executor、`RESERVED/CONSUMED` 崩溃窗、取消时点和 Tool unknown。逐行验证 admission owner、Binding、resolved session key、lease/fencing token、token CAS、effect reservation/postcondition 和 delivery assurance。建议硬门：非首版渠道/会话准入数 0，跨 peer context/effect 0，CAS winner=1，重复 effect 0，未决 `UNKNOWN` 全部可对账；未运行。

教学回放必须能用七级关联键重建一张时序表；缺任一 join key、版本或 owner tuple 时标记 `EVIDENCE_GAP`。跨渠道错 session 注入的预期是模型前阻断且 effect=0，而不是事后补偿。

## 面试映射

“用户连续发三条信息，Agent 正在执行日历写，如何处理？”回答要区分 steer/followup/interrupt，说清同 session lease、参数变更导致 token 失效、已提交 effect 的回读/补偿。参见 [[QB-K04-Agent系统架构#Q-K04-003：有循环和并行分支的状态机如何定义语义？|Q-K04-003]]。

## 官方依据

核验日期：2026-08-27。[Channel routing](https://docs.openclaw.ai/channels/channel-routing) 核验确定性路由和 per-agent session store；[Agent bindings](https://docs.openclaw.ai/concepts/agent-bindings) 核验 binding match/优先级/准入边界；[Session management](https://docs.openclaw.ai/session) 核验 dm/group scope；[Background tasks](https://docs.openclaw.ai/automation/tasks) 核验 Task 是活动账本而非调度器。AssistantRun、lease 和 effect ledger 是项目设计。

## 2026.8.1 版本迭代校正

控制流更新为：`Channel input → visible-session search/memory assembly → structured clarification → model/tool decision → exact-operation permission → sandbox/external effect → progress projection → final delivery`。每一步保存主体、Session、policy、版本和结果状态。

progress card、subagent activity 和 widget 是用户投影；权威状态仍来自 Task/turn、动作回执和业务系统。remote/cloud Session 仅在明确 placement policy 下使用，workspace handoff 与本机 Session owner 必须唯一，避免个人数据复制到未批准执行位置。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-01-项目总览]] · [[OC-P1-02-内部架构与状态]] · [[K04-C03-N03-并行分支汇合取消与竞态]] · [[K04-C10-N02-幂等键去重窗口与并发]] · [[QB-K04-Agent系统架构#Q-K04-003：有循环和并行分支的状态机如何定义语义？|Q-K04-003]]

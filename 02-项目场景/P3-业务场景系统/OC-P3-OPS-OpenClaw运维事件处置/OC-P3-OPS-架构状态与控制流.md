---
id: OC-P3-OPS-ARCHITECTURE
title: OpenClaw 运维事件处置架构状态与控制流
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K08-记忆与状态
  - K11-多Agent系统
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置架构状态与控制流

## 分层与状态所有权

```text
Alert/Webhook/Channel
  -> Gateway admission + Binding
  -> incident-controller Agent / isolated Session
  -> IMS task projection
  -> evidence planner
      -> log specialist?   -> EvidenceEnvelope
      -> metric specialist?-> EvidenceEnvelope
      -> change reviewer?  -> ReviewEnvelope
  -> hypothesis merge -> policy/approval -> action executor
  -> target-system readback -> IMS transition -> channel delivery
```

Gateway 拥有连接、入站路由和 OpenClaw Session；Task/后台执行账本属于目标 OpenClaw 版本的运行时；IMS 拥有事故状态、指挥者、审批和关闭；日志/指标/拓扑/发布系统拥有各自事实；变更平台拥有动作与回执。Controller 只能提出 IMS compare-and-set 事件，聊天和 memory 只缓存 `incident_id + state_version` 投影。

## 状态机与关联标识

```text
OPEN -> TRIAGED -> EVIDENCE_READY -> DIAGNOSED -> ACTION_PROPOSED
  -> APPROVED -> EXECUTED -> VERIFIED -> CLOSED
          \-> REJECTED
EVIDENCE_READY/DIAGNOSED -> NEEDS_HUMAN
EXECUTED -> ROLLBACK_PROPOSED -> ROLLED_BACK -> VERIFIED | NEEDS_HUMAN
```

`EXECUTED` 只表示执行器收到确定回执，不等于服务恢复；`VERIFIED` 需要权威回读和稳定窗口；`CLOSED` 仅 Incident Commander 可提交。全链标识为：

```text
source_event_id -> alert_id -> incident_id/state_version
  -> run_id -> attempt_id -> task_id? -> specialist_id? -> tool_call_id
  -> approval_id? -> change_id? -> verification_id? -> delivery_id?
  -> audit_event_id -> audit_record_id
```

`source_event_id` 由来源系统给出，`alert_id` 是 admission 规范化后的稳定告警标识；`audit_event_id` 在状态/工具事件产生点生成，`audit_record_id` 只有不可变审计库确认持久化后返回。每个状态转移和 `EvidenceEnvelope/ReviewEnvelope/ExecutionReceipt` 至少携带可用的上述前缀与当前 `incident_id/state_version`，receipt 还必须携带 `proposal_id/tenant/risk_level/payload_hash/tool_call_id/change_id/idempotency_key/status/audit_event_id/audit_record_id?`。陈旧 `state_version` 一律拒绝，重试生成新 attempt 但复用业务 idempotency identity。

业务状态机旁有正交审计状态 `AUDIT_PENDING → AUDIT_COMMITTED | AUDIT_RECONCILE_REQUIRED`。副作用完成后，executor 必须先把 receipt、权威 postcondition 回读、`AUDIT_PENDING` 和 outbox 事件原子耐久写入 IMS，随后才尝试不可变审计库；sink 失败不得抹掉或回滚已经发生的副作用，而是保持 tenant/environment 写冻结，由幂等 reconciler 按 `audit_event_id/outbox_id` 补写并对账。只有拿到 `audit_record_id` 且 outbox checkpoint 连续后才能解除冻结。

## `OPS-INC-01` 关联与状态轨迹

使用 `alert_id → incident_id/state_version → child_task_id/evidence_id → proposal_id → approval_id → change_id/idempotency_key → readback_id → outbox_id` 关联。Controller 拥有编排 revision 与预算，不拥有 IMS 事故状态、审批决定或目标变更事实。

late child 只有在 parent 尚接收、incident version 未变且证据仍新鲜时才能合并；否则归档为 stale observation。change 进入 `UNKNOWN` 时暂停新执行，先由目标系统/adapter ledger 回读；audit outbox 与业务 change 分开结算。

## 多 Agent 并行合同

Controller 是唯一计划、预算、合并和取消 Owner。日志、指标、变更 review specialist 是可选的只读 worker：接收冻结 `IncidentSlice`，输出结构化 `EvidenceEnvelope`，无 IMS 写权限、无执行工具、不得互相派生。并行只在证据查询互不依赖且预期区分度高时启用。

合并规则：按 `evidence_id` 去重，验证来源/时间/主体/哈希，冲突并列；每个 specialist 输出 `supported_hypotheses`、`contradicted_hypotheses`、`unknowns` 与 `cost`. 当已有假设达到冻结充分性、预算耗尽、事故已转人工或 state_version 改变时，Controller 取消未完成 child；迟到结果只入审计，不更新当前决策。任一 child 失败不自动递归重启，最多按策略一次重试。

## 恢复顺序

Gateway/Controller 重启后先按 `source_event_id/alert_id/incident_id` 读取 IMS 当前版本，再列出仍在运行的 Task/child，按 `run_id` 对账并取消孤儿；然后查询变更平台确认未知副作用，扫描 IMS/outbox 的 `AUDIT_PENDING/AUDIT_RECONCILE_REQUIRED` 并按 `audit_event_id/audit_record_id` 核对审计落盘，最后才恢复证据采集。恢复流程不得从上一条聊天消息推断“是否已执行”。

## 失败与恢复

事件乱序按 IMS version 拒绝；specialist 超时返回 `PARTIAL`；merge 冲突进入人工；批准时 payload 已变化则重新提案；执行结果未知先回读，不盲重试；投递失败只重投交付，不重做变更；审计 sink 失败只从 IMS/outbox 补审计，冻结期间不接受新写；IMS 不可用时冻结全部写动作并让值班人员按外部 Runbook 接管。

## 安全边界

OpenClaw Agent/Workspace/Session 隔离不替代业务租户与事故隔离。Specialist 只持短期只读能力，输出不被视为可信指令。Controller 本身也无常驻生产写凭据；executor 在审批后获得绑定 target/environment/payload 的 JIT 能力。Sandbox、Tool policy 与 Elevated 是独立门，任何一层拒绝都应失败关闭。

## 验收与证据

用模型化测试覆盖全部合法/非法状态转移、陈旧 version、迟到 child、重复回调、merge 冲突、取消传播、Task orphan 和投递重试；断言只有 IMS 能形成终态，且每条写路径都有 approval/change/readback。保存状态图、逐事件长表、Task/Session 对账、child lineage、取消回执与 replay 结果。

## 面试映射

高频问题“为什么不用多个 Agent 投票”应回答：这里的 specialist 是证据采集并行，不是权威裁决；一个 Controller 负责可解释合并与停止，一个 IMS 负责状态 CAS，避免多 writer、投票掩盖共同偏差和递归扇出。

- [[QB-K04-Agent系统架构#Q-K04-003：有循环和并行分支的状态机如何定义语义？]]
- [[QB-K11-多Agent系统#Q-K11-004：Supervisor 如何避免成为单点瓶颈和错误放大器？]]

## 官方依据

核验日期：2026-08-27。

- [Gateway architecture](https://docs.openclaw.ai/concepts/architecture)：Gateway 承载连接、路由和控制面。
- [Multi-agent routing](https://docs.openclaw.ai/concepts/multi-agent)：Agent 有独立 Workspace、agentDir 和 Session store。
- [Sub-agents](https://docs.openclaw.ai/tools/subagents)：子 Agent 是独立 Session 和后台 Task，可配置并发、超时、深度与 child 数。
- [Background tasks](https://docs.openclaw.ai/automation/tasks)：任务执行状态和结果交付状态分离，适合恢复对账。

## 2026.8.1 版本迭代校正

状态链补充 `worker placement/checkpoint/progress/question/permission/delivery`，但权威事故状态仍在 IMS。推荐链路：`alert → IMS version → diagnostic tasks/subagents → structured question → exact permission → isolated executor → receipt/postcondition → audit outbox → progress/delivery`。

Gateway/worker 重启只能从耐久 checkpoint 恢复计算；若工具调用可能已发送，先按 operation ref 查询外部系统。恢复同一 turn 时不得重复消费批准或重新执行 effect。remote worker 与本地 executor 同时持写权属于 hard fail。

状态回放只重算诊断与合并，不重新执行生产 change。每次恢复先读取 IMS/目标系统，再恢复 OpenClaw Task/Session 投影，顺序反过来会把投影误当事实。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|Gateway 与消息交付]] · [[OC-P1-02-项目总览|Runtime 状态]] · [[OC-P1-03-项目总览|执行安全]] · [[OC-P1-04-项目总览|Task 与自动化]] · [[OC-P1-05-项目总览|诊断与故障转移]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|身份贯穿]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|工具幂等与状态合同]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|状态恢复和人工接管]]。

OC-P2-PA 实现参照：[[OC-P2-PA-架构状态与控制流|Gateway、Session、Task 与业务状态的控制流分层]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-领域地图]] · [[K08-领域地图]] · [[K11-领域地图]] · [[K15-领域地图]] · [[QB-K04-Agent系统架构#Q-K04-003：有循环和并行分支的状态机如何定义语义？|并行状态机题]]

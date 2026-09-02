---
id: OC-P4-05-MULTI-AGENT
title: OpenClaw 多租户平台多 Agent 编排与协作
type: project
maturity: P4
project_code: P4-05
implementation_case: OpenClaw
case_code: OC-P4-05
domains:
  - K04-Agent系统架构
  - K11-多Agent系统
  - K13-数据评测与实验
  - K14-安全权限与治理
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 多租户平台多 Agent 编排与协作

> [!warning] 证据状态
> OpenClaw 官方资料支持确定性 Binding、后台 Sub-agent/Task、Session tools 和显式 A2A 开关；本文的 TaskEnvelope、租户预算继承、合并责任和协作净收益门禁属于平台设计，尚未运行。

## 四类路径不可混用

| 路径 | 控制标记 | 决策时机 | 状态边界 | 允许用途 |
|---|---|---|---|---|
| Inbound Binding | OpenClaw 原生能力 | 消息进入后、运行前 | 被选 Agent 拥有目标 Session | 稳定把 Account/Peer 路由到 Agent |
| Delegation | 平台补充控制 | 业务任务图运行中 | 父任务仍为事实 owner | 将有界节点交给专业能力 |
| Background/Sub-agent | OpenClaw 原生能力 + 平台补充控制 | 长任务或并行工作 | 独立 child session/Task，结果回报父任务 | 研究、慢工具、可独立验证 |
| Agent-to-Agent message | OpenClaw 原生能力 + 平台补充控制 | 显式协作消息 | 两端 Session/可见性独立 | 仅批准的受信 Agent pair |

Binding 不能表达动态委派；Sub-agent 不是新的 Tenant；A2A 不能绕过 TaskEnvelope；“能给另一个 Session 发消息”也不等于能读其 tenant 数据。

## TaskEnvelope 合同

```json
{
  "schema_version": "1.0.0",
  "task_id": "task_01J...",
  "parent_task_id": "incident_77",
  "tenant_id": "tenant-ops-b",
  "application_id": "ops-response",
  "environment_id": "prod-ops",
  "region_id": "cn-east-1",
  "from_agent_id": "ops-controller",
  "to_agent_id": "log-specialist",
  "objective": "验证错误峰值是否与部署版本相关",
  "input_evidence_refs": ["evidence://trace/sha256:..."],
  "allowed_tools": ["telemetry.query.logs"],
  "delegation_scope": {"may_delegate": false, "max_depth": 0},
  "budget": {"account_id": "budget-incident-77", "reservation_id": "res-3", "max_tokens": 12000, "max_tool_calls": 4, "max_cost_minor": 80},
  "expected_result_schema": "schema://diagnostic-finding/2",
  "deadline_at": "2026-08-27T12:00:20Z",
  "cancel_token": "cancel://task_01J",
  "merge_owner": "agent:ops-controller",
  "policy_version": "policy@12",
  "release_id": "release@21",
  "traceparent": "00-..."
}
```

`tenant/application/environment/region` 从冻结父任务复制并签名，child 无权覆盖；预算采用父账户原子预留而非发放新总额；工具是交集而非 child 自报；证据只传不可变引用；结果必须通过 schema 与 provenance 校验；只有 `merge_owner` 能把 child 结果写入父任务判定。

预算继承必须满足 [[OC-P4-05-容量成本与FinOps#分层预算与递归不可绕过|递归预算守恒]]：每个节点的 `budget_current = settled_rollup + outstanding_reserved_rollup + available`，child 未用但尚未释放的额度在 parent 仍算 outstanding；`released` 只记历史 flow，usage 或副作用 `UNKNOWN` 时不释放且停止新增委派。这样 retry、fallback、A2A 与更深层 child 只能消耗同一 root 的可审计余额，不能通过新建子树放大配额。

## Remote worker 关联主线

每个 TaskEnvelope 传播 `tenant_id、cell_id、agent_id、session_key、task/run/attempt、worker_id、policy/release、permission_id、checkpoint_ref`。placement 先验证 worker 属于同一 cell、能力与数据地域匹配；checkpoint 只在同 tenant/cell/release 下恢复。

permission 绑定 exact operation、target、payload digest、tenant/cell、expiry 与 max uses；两个 executor 仍需竞争同一 effect reservation。worker 重启后先读取 checkpoint 与权威 effect，再决定继续；delivery 和 audit 使用独立 ledger。

## 状态、事件与取消

```text
CREATED → RESERVED → DISPATCHED → RUNNING → RESULT_SUBMITTED
      ↘ REJECTED        ↘ CANCEL_REQUESTED → CANCELLED
                                      ↘ UNKNOWN → RECONCILING
RESULT_SUBMITTED → VERIFIED → MERGED | REJECTED_RESULT
```

继承 P1 的 EventEnvelope 语义：每个事件包含 `event_id/source/schema_version/event_time/ingested_at/tenant_id/sequence/idempotency_key/type/record`；同 scope/idempotency key 不同 payload 为冲突；sequence 只在声明了顺序合同的 stream 内严格递增；`UNKNOWN` 不能伪装成功。取消阻止未开始工作；已提交 Tool 副作用必须查询动作账本并进入补偿/人工路径。

## 默认禁用 A2A 与 Pair Allowlist

`OpenClaw 原生能力` 的示例配置把 `tools.agentToAgent.enabled` 设为 `false`。平台即使启用，也要求有向 pair：

```yaml
agent_to_agent:
  enabled: false
  pairs:
    - from: ops-controller
      to: log-specialist
      tenant_id: tenant-ops-b
      message_schemas: [diagnostic-request@2]
      max_calls_per_task: 2
      expires_at: 2026-09-30T00:00:00Z
```

`allow: [A, B]` 只作为 OpenClaw 原生 allowlist 的物化结果；平台仍按 `(tenant, from, to, schema, task, expiry)` 再判定。禁止 wildcard pair、跨 tenant pair、child 自增配额、向人类 Channel 冒充 A2A 或用 A2A 传原始秘密。

## 单 Agent 基线与并行门禁

| 维度 | 单 Agent/确定性 Workflow | 专家并行 | 发布判定 |
|---|---|---|---|
| 质量 | 同一上下文完成 | 独立证据、可分权限 | 任务成功和证据质量显著改善 |
| 时延 | 串行但无汇合 | 最慢分支 + 汇合 | p95 在截止时间内 |
| 成本 | 一份上下文 | 重复 Prompt/Token/Tool | 单位成功任务成本可接受 |
| 风险 | 单一路径错误 | 可能相关错误、互相强化 | 负例与消融证明净降低 |
| 运维 | 简单 | Task tree、取消、孤儿回收 | 故障能有界收束 |

`待实测假设`：日志、指标和变更审查三个 specialist 的并行可缩短 OPS 证据就绪时间。必须做单 Agent、固定 Workflow、双 specialist、三 specialist 四组对照，并计入协调等待、重复调用、人工裁决和错误相关性；不能只比较最终答案。

## 失败与恢复

慢 child 到 deadline 即取消且不无限重启；重复 RESULT 用 task/attempt/idempotency 去重；schema 不符进入 `REJECTED_RESULT`；父 Agent 重启后从 Task ledger 重建未合并节点；Task status 与实际 Tool receipt 冲突时进入 `UNKNOWN` 对账；merge owner 丢失时人工重新指派新 owner，保留旧版本和决策理由。

## 安全边界

child 只能获得 TaskEnvelope 明示的最小工具、证据、预算和时限；父权限不是可继承全集。Session separation 不等于 host/process/network 隔离；A2A allowlist 不替代 tenant authorization；Verifier 不得写被验证对象；Supervisor 不得豁免隔离、审批、预算或 release gate。

## 验收与证据

以 PA 资料研究和 OPS 事件诊断各运行一组单 Agent/并行对照；注入 child 超时、重复消息、跨租户 target、预算耗尽、A2A pair 缺失、schema 错误、父重启和副作用 UNKNOWN。保存 Task tree、EventEnvelope、budget reservation/settlement、tool receipts、cancel propagation、merge decision、消融结果及人工时间。

## 面试映射

回答按“先判是否可拆 → 四类路径分界 → TaskEnvelope → 最小权限/预算 → 取消汇合 → 单 Agent 对照”展开。高频追问是：为什么多 Agent 不是越多越好、Supervisor 如何避免单点、递归如何不突破预算。

- [[QB-K11-多Agent系统#Q-K11-001：什么时候多 Agent 的净收益高于单 Agent？]]
- [[QB-K11-多Agent系统#Q-K11-009：如何阻止级联失败、消息风暴和递归扇出？]]

## 官方依据

核验日期：2026-08-27。

- [Multi-agent routing（OpenClaw 官方文档）](https://docs.openclaw.ai/concepts/multi-agent)：核验 Binding、per-agent state、A2A 默认关闭和 allowlist 配置面。
- [Sub-agents（OpenClaw 官方文档）](https://docs.openclaw.ai/tools/subagents)：核验 child 独立 session、后台 Task、嵌套和成本边界。
- [Session tools（OpenClaw 官方文档）](https://docs.openclaw.ai/session-tool)：核验跨 Session 查询、发送、spawn 与可见性仍受 Tool policy 限制。
- [Background tasks（OpenClaw 官方文档）](https://docs.openclaw.ai/automation/tasks)：核验 Task 状态与交付分离。

易变性说明：Session tools、Sub-agent nesting 和 A2A 配置可能变化；实施时锁定版本、有效 Tool profile 和 task schema。

## 2026.8.1 版本迭代校正

durable progress 与 subagent activity 改善协作可见性，但平台仍以 parent/child Task、delegation budget、checkpoint 和 terminal result 为事实。子 Agent 可见完成不等于父 Session 已接收；失败通知不得泄漏其他租户或私有 worker 细节。

remote/cloud placement 纳入调度决策：每次委托保存 tenant/cell、agentId、session key、worker identity、workspace digest、policy 和 budget。跨 Session messaging 只走支持的路由，禁止用共享 workspace 或非隔离消息总线绕过租户边界。

静态复跑断言 PA/OPS child、checkpoint、permission 和 effect 永不交叉；late child 只归档。远程 worker 在线或 Task complete 都不能代替业务 readback。

## 相关导航

[[OC-P4-05-项目总览]] · [[P4-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-C03-N03-并行分支汇合取消与竞态]] · [[K04-C03-N02-循环终止预算与静默判定]] · [[K04-C05-N03-尝试重跑分叉与执行谱系]] · [[K11-领域地图]] · [[QB-K11-多Agent系统#Q-K11-001：什么时候多 Agent 的净收益高于单 Agent？|多 Agent 净收益题]]

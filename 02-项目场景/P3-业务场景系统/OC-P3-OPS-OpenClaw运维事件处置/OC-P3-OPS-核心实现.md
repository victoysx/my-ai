---
id: OC-P3-OPS-IMPLEMENTATION
title: OpenClaw 运维事件处置核心实现
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K07-工具调用与协议
  - K11-多Agent系统
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-08-27
---

# OpenClaw 运维事件处置核心实现

> [!note] 教学配置边界
> 下面是脱敏结构示意，字段应按目标 OpenClaw release 的官方配置 schema 复核；它不是可直接粘贴的生产配置，也不证明本地已启用 Channel、Webhook、Sandbox 或工具。

## OpenClaw 官方对象配置示意

```json5
{
  agents: {
    ownership: "explicit",
    entries: {
      "incident-controller": {
        workspace: "/srv/openclaw/workspaces/incident-controller",
        sandbox: { mode: "all", scope: "session", workspaceAccess: "ro" },
        tools: {
          allow: ["sessions_spawn", "sessions_yield", "incident_read", "evidence_query", "action_propose"],
          deny: ["exec", "write", "edit", "apply_patch"]
        },
        subagents: { maxSpawnDepth: 1, maxChildrenPerAgent: 3, maxConcurrent: 3 }
      }
    }
  },
  bindings: [
    { agentId: "incident-controller", match: { channel: "ops", accountId: "ops-prod" } }
  ]
}
```

此代码块只示意官方文档当前描述的 `agents/bindings/sandbox/tools/subagents` 对象；具体 key 和 Channel match 字段必须由目标 release 的配置 schema/`openclaw doctor` 复核。`incident_read/evidence_query/action_propose` 是本项目自建 Plugin/MCP tools 名，不是 OpenClaw 内置工具。生产动作不放进 Controller 的通用工具集；`action_propose` 只写提案。独立 executor 服务以 IMS 审批事件为入口，校验业务身份/目标/环境/窗口并调用受控 API。官方说明 Workspace 是默认 cwd 而非安全边界，故仍需 session sandbox、只读 workspace、工具 deny 与网络出口策略。

## 项目自定义 IngressTarget 合同

Webhook/Automation 入口由企业告警适配器拥有，下列结构存放在项目配置库，不是 `openclaw.json` 官方字段，也不应被塞进 `bindings` 冒充产品配置：

```json
{
  "contract_version": "ops-ingress/v1",
  "ingress_target_id": "ops-alerts-prod",
  "source": "alert-manager-a",
  "auth_profile_ref": "secretref://ops/webhook-verify",
  "delivery_surface": "gateway-channel",
  "channel": "ops",
  "account_id": "ops-prod",
  "expected_agent_id": "incident-controller",
  "allowed_tenants": ["tenant-a"],
  "required_fields": ["source_event_id", "fired_at", "service_ref", "env_hint"],
  "produced_fields": ["alert_id"],
  "dedupe_contract": "source + source_event_id",
  "failure_sink": "ims://ingress-quarantine",
  "audit_policy_ref": "ops-audit/v3"
}
```

适配器先验证签名/重放窗与 Schema，生成规范化 `alert_id`，再投递到已配置的 Channel/Account；Gateway 根据真实 Binding 选择 `incident-controller`。若目标 release 提供直接 webhook/automation agent target，则在版本化部署清单中保存实际 target schema 和解析结果，但仍要求同一项目合同做来源认证、去重、tenant 与失败隔离。Automation 只负责触发/投递，不拥有 incident 业务终态。

## 关键伪代码

```python
def handle_alert(envelope):
    assert verify_source(envelope.auth)
    alert = alerts.normalize(envelope.source_event_id)
    incident = ims.upsert_by_source_event(envelope.source, alert.source_event_id, alert.alert_id)
    if incident.duplicate:
        return incident.current_projection

    snapshot = ims.compare_and_set(incident.id, incident.version, "TRIAGED")
    plan = choose_discriminating_queries(snapshot, budget=policy.evidence_budget)
    children = spawn_readonly_specialists(plan, max_children=3, depth=1)
    packets = yield_until(children, deadline=plan.deadline)
    cancel_remaining(children, owner="incident-controller")
    evidence = verify_and_merge(packets, snapshot.subject, snapshot.window)
    hypotheses = rank_with_counterevidence(evidence)
    return ims.append_diagnosis(snapshot.id, snapshot.version, hypotheses, evidence.refs)

def execute_approved(proposal, callback):
    current = ims.read(proposal.incident_id)
    assert callback.incident_version == current.version
    assert policy.verify_exact_payload(callback.approval_token, proposal.payload_hash)
    assert inventory.resolve(proposal.target) == proposal.environment
    assert window.is_open(proposal.maintenance_window)
    receipt = executor.execute_once(proposal, proposal.idempotency_key)
    if receipt.state == "unknown":
        receipt = executor.reconcile(proposal.idempotency_key)
    verification = target.read_postconditions(proposal.target)
    audit_record = audit.persist(receipt.audit_event_id, receipt)
    assert audit_record.audit_record_id
    return ims.record_change(receipt.with_audit_record(audit_record.audit_record_id), verification)
```

所有 `EvidenceEnvelope/ExecutionReceipt` 贯穿 `source_event_id, alert_id, incident_id, state_version, run_id, tool_call_id/change_id, audit_event_id`，审计落盘后补 `audit_record_id`；没有 `audit_record_id` 只能标记“审计待持久化”，不能宣称审计完成。

## 事故 SoT 与投影

OpenClaw Session 保存交互上下文，Task 记录后台运行，Agent memory 可保存操作偏好；三者都不能决定事故是否批准、执行或关闭。每次 turn 首先读取 IMS `state_version`，任何 chat command 都转为带身份的提案。Gateway 重启后按 IMS → Task/child → Change → Evidence 顺序对账。Channel 投递失败只影响通知投影，不能回滚或重做已经确定的变更。

## 失败与恢复

`upsert_by_source_event` 防重复启动；specialist 返回 schema 不合法则丢弃并留审计；merge 后没有区分性证据则转人；审批回调与当前 version 不匹配则拒绝；executor unknown 只 reconcile；postcondition 未达则按已批准回滚合同执行或升级；恢复后禁止自动重放聊天中的写指令。

## 安全边界

示例中 Agent 工具显式 deny host 写/exec；specialist 继承更窄的只读能力。`bindings` 仅选择 Agent，ops Channel 身份仍要映射到企业主体。生产 executor 不接受模型生成的裸命令，只接受版本化 action contract。SecretRef、短期凭据和审计库位于 Workspace 外。

## 验收与证据

先静态校验目标版本配置，再在隔离环境运行固定夹具：重复 webhook 仅一个 incident、三个 child 不递归、Controller cancel 生效、过期 token 被拒、unknown 执行可对账、投递失败不重复变更。保存脱敏配置解析、`sandbox explain`、有效 tool policy、Task/Session/incident/change 关联表、API 回执和退出状态。

## 面试映射

实现回答从“薄 Controller + 强合同 + 外部 SoT”展开：模型负责提案与证据组织，确定性代码负责去重、CAS、权限、幂等、审批和回读；多 Agent 并行只扩展查询，不扩展写权限。

- [[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？]]
- [[QB-K07-工具调用与协议#Q-K07-005：超时、重试与幂等怎样避免重复副作用？]]

## 官方依据

核验日期：2026-08-27。

- [Configuration — agents](https://docs.openclaw.ai/gateway/config-agents)：当前文档使用 `agents.entries` 对象并提供 per-agent workspace、tool 和 subagent 配置入口。
- [Agent bindings](https://docs.openclaw.ai/concepts/agent-bindings)：Binding 使用 channel/account/peer 等事实路由 Agent。
- [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)：sandbox mode/scope/backend/workspaceAccess 决定工具执行位置和文件可见性。
- [Sub-agents](https://docs.openclaw.ai/tools/subagents)：`sessions_spawn` 创建独立 child Session 和后台 Task，并受深度/child/并发限制。
- [Background tasks](https://docs.openclaw.ai/automation/tasks)：Task 状态用于后台工作对账，但不能替代 IMS。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|Gateway/Binding 入口]] · [[OC-P1-02-项目总览|Session 与状态]] · [[OC-P1-03-项目总览|Plugin、Tool 与执行安全]] · [[OC-P1-04-项目总览|Automation/Task]] · [[OC-P1-05-项目总览|诊断观测与恢复]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|身份和授权数据]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|受限工具与幂等]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|外部 SoT 恢复]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-领域地图]] · [[K07-领域地图]] · [[K11-领域地图]] · [[K15-领域地图]] · [[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？|运行标识题]]

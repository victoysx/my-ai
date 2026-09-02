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
updated: 2026-09-02
---

# OpenClaw 运维事件处置核心实现

> [!note] 教学配置边界
> 下面是脱敏结构示意，字段应按目标 OpenClaw release 的官方配置 schema 复核；它不是可直接粘贴的生产配置，也不证明本地已启用 Channel、Webhook、Sandbox 或工具。

## OpenClaw 官方对象配置示意

```json5
{
  mcp: {
    servers: {
      ops: {
        url: "https://ops-tools.internal.example/mcp",
        transport: "streamable-http",
        toolFilter: { include: ["incident_read", "evidence_query", "action_propose"] }
      }
    }
  },
  agents: {
    ownership: "explicit",
    entries: {
      "incident-controller": {
        workspace: "/srv/openclaw/workspaces/incident-controller",
        sandbox: { mode: "all", scope: "session", workspaceAccess: "ro" },
        tools: {
          allow: ["sessions_spawn", "sessions_yield", "subagents", "ops__incident_read", "ops__evidence_query", "ops__action_propose"],
          deny: ["exec", "write", "edit", "apply_patch", "process"],
          sandbox: { tools: { alsoAllow: ["ops__incident_read", "ops__evidence_query", "ops__action_propose"] } }
        },
        subagents: {
          allowAgents: ["ops-log-reader", "ops-metric-reader", "ops-change-review"],
          requireAgentId: true,
          maxSpawnDepth: 1,
          maxChildrenPerAgent: 3,
          maxConcurrent: 3
        }
      },
      "ops-log-reader": {
        workspace: "/srv/openclaw/workspaces/ops-log-reader",
        sandbox: { mode: "all", scope: "session", workspaceAccess: "ro" },
        tools: {
          allow: ["ops__incident_read", "ops__evidence_query"],
          deny: ["ops__action_propose", "exec", "write", "edit", "apply_patch", "process"],
          sandbox: { tools: { alsoAllow: ["ops__incident_read", "ops__evidence_query"] } }
        }
      },
      "ops-metric-reader": {
        workspace: "/srv/openclaw/workspaces/ops-metric-reader",
        sandbox: { mode: "all", scope: "session", workspaceAccess: "ro" },
        tools: {
          allow: ["ops__incident_read", "ops__evidence_query"],
          deny: ["ops__action_propose", "exec", "write", "edit", "apply_patch", "process"],
          sandbox: { tools: { alsoAllow: ["ops__incident_read", "ops__evidence_query"] } }
        }
      },
      "ops-change-review": {
        workspace: "/srv/openclaw/workspaces/ops-change-review",
        sandbox: { mode: "all", scope: "session", workspaceAccess: "ro" },
        tools: {
          allow: ["ops__incident_read", "ops__evidence_query"],
          deny: ["ops__action_propose", "exec", "write", "edit", "apply_patch", "process"],
          sandbox: { tools: { alsoAllow: ["ops__incident_read", "ops__evidence_query"] } }
        }
      }
    }
  },
  tools: {
    subagents: { tools: { deny: ["ops__action_propose"] } }
  },
  bindings: [
    { agentId: "incident-controller", match: { channel: "ops", accountId: "ops-prod" } }
  ]
}
```

此代码块只示意官方文档当前描述的 `mcp.servers`、`agents/bindings/sandbox/tools/subagents` 对象；具体 key 和 Channel match 字段必须由目标 release 的配置 schema/`openclaw doctor` 复核。`ops` 是项目注册的 MCP server，`ops__incident_read/ops__evidence_query/ops__action_propose` 是该 server 暴露后的项目工具名，不是 OpenClaw 内置工具；实际 provider-safe 前缀必须以 `openclaw mcp tools ops` 的发现结果为准。Sandbox 有额外工具门，因此 Controller 和三个 specialist 都在各自 `tools.sandbox.tools.alsoAllow` 中精确列出 MCP 工具，未使用 `group:plugins`。

Controller 显式拥有 `sessions_spawn/sessions_yield/subagents`：它用 `sessions_spawn.agentId` 选择三个已配置只读 specialist，并用 `subagents { action: "cancel", taskId }` 取消未完成 child。`allowAgents + requireAgentId` 阻止隐式落回 Controller profile；三个 specialist 自身只 allow 两个读工具，且 `tools.subagents.tools.deny` 再次禁止所有 child 的 `ops__action_propose`。默认 `maxSpawnDepth: 1` 使这些 leaf 不能继续 spawn。生产动作不放进 Controller 的通用工具集；`ops__action_propose` 只写 IMS 提案。独立 executor 服务以 IMS 审批事件为入口，校验业务身份/目标/环境/窗口并调用受控 API。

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

## 只读最小复跑协议

1. 冻结目标 OpenClaw 版本、脱敏配置/catalog、IMS v17、evidence sources、proposal、approval/target/outbox stub 与可控时钟。
2. 首轮禁用所有写 Tool，只验证 alert 去重、两 child 的只读证据、stale child 丢弃和 proposal/payload digest。
3. 在合成执行器中启用唯一变更，验证批准绑定、change reservation、权威回读和 IMS CAS；重复 approval/worker restart 后 effect 不增加。
4. 注入 unknown change 与 audit sink 失败，先对账业务事实，再独立恢复 outbox。
5. 清理夹具并输出 E0–E2 索引；没有真实环境不得标生产通过。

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
    children = spawn_readonly_specialists(
        plan,
        agent_ids=["ops-log-reader", "ops-metric-reader", "ops-change-review"],
        sandbox="require",
        max_children=3,
        depth=1,
    )
    packets = yield_until(children, deadline=plan.deadline)
    for child in unfinished(children):
        subagents(action="cancel", taskId=child.task_id)  # Controller owns cancel
    evidence = verify_and_merge(packets, snapshot.subject, snapshot.window)
    hypotheses = rank_with_counterevidence(evidence)
    return ims.append_diagnosis(snapshot.id, snapshot.version, hypotheses, evidence.refs)

def execute_approved(proposal, callback):
    current = ims.read(proposal.incident_id)
    assert callback.incident_version == current.version == proposal.incident_version
    assert callback.proposal_id == proposal.proposal_id
    assert callback.tenant == proposal.tenant == current.tenant
    assert callback.risk_level == proposal.risk_level
    assert policy.verify_exact_payload(callback.approval_token, proposal.payload_hash)
    assert inventory.resolve(proposal.target) == proposal.environment
    assert window.is_open(proposal.maintenance_window)

    claim = ims.cas_claim_action(
        incident_id=proposal.incident_id,
        expected_incident_version=proposal.incident_version,
        proposal_id=proposal.proposal_id,
        payload_hash=proposal.payload_hash,
        tenant=proposal.tenant,
        risk_level=proposal.risk_level,
        idempotency_key=proposal.idempotency_key,
        approval_token=callback.approval_token,
        expected_token_state="UNUSED",
        next_token_state="CONSUMED",
    )
    receipt = executor.execute_once(proposal, claim.execution_claim_id)
    if receipt.state == "unknown":
        receipt = executor.reconcile(proposal.idempotency_key)
    verification = target.read_postconditions(proposal.target)

    effect = ims.persist_effect_and_outbox_atomic(
        incident_id=proposal.incident_id,
        execution_claim_id=claim.execution_claim_id,
        receipt=receipt,
        postcondition=verification,
        audit_status="AUDIT_PENDING",
        freeze_new_writes=True,
    )
    try:
        audit_record = audit.persist(effect.audit_event_id, effect.outbox_payload)
    except AuditUnavailable:
        audit_reconciler.enqueue(effect.outbox_id)
        return effect  # side effect and postcondition are already durable in IMS

    ims.mark_audit_committed(
        effect.effect_id,
        audit_record_id=audit_record.audit_record_id,
        expected_audit_status="AUDIT_PENDING",
    )
    policy.unfreeze_writes_after_outbox_checkpoint(proposal.tenant, effect.outbox_id)
    return ims.read_effect(effect.effect_id)
```

所有 `EvidenceEnvelope/ExecutionReceipt` 贯穿 `source_event_id, alert_id, incident_id, incident_version/state_version, run_id, proposal_id?, tenant, risk_level?, idempotency_key?, tool_call_id/change_id, audit_event_id`，审计落盘后补 `audit_record_id`。副作用发生后必须先在同一 IMS 事务中耐久保存 `execution receipt + postcondition + AUDIT_PENDING + outbox`，审计库是否可用都不能阻止这一步；审计失败冻结该 tenant/environment 的后续写动作，由幂等 reconciler 补写并把 `AUDIT_PENDING → AUDIT_COMMITTED`。没有 `audit_record_id` 只能标记“副作用已记录、审计待持久化”，不能漏记副作用，也不能宣称审计完成。

## 事故 SoT 与投影

OpenClaw Session 保存交互上下文，Task 记录后台运行，Agent memory 可保存操作偏好；三者都不能决定事故是否批准、执行或关闭。每次 turn 首先读取 IMS `state_version`，任何 chat command 都转为带身份的提案。Gateway 重启后按 IMS → Task/child → Change → Evidence 顺序对账。Channel 投递失败只影响通知投影，不能回滚或重做已经确定的变更。

## 失败与恢复

`upsert_by_source_event` 防重复启动；specialist 返回 schema 不合法则丢弃并留审计；merge 后没有区分性证据则转人；审批回调与当前 version/tenant/risk/payload 不匹配则拒绝。`cas_claim_action` 在一个事务内绑定 `incident_version + proposal_id + payload_hash + tenant + risk_level + idempotency_key + approval_token` 并把 token 从 `UNUSED` 原子改为 `CONSUMED`；并发重复只能复用同一 execution claim，字段漂移直接拒绝。executor unknown 只 reconcile；postcondition 未达则按已批准回滚合同执行或升级；审计 pending 时从 IMS/outbox 恢复；禁止自动重放聊天中的写指令。

## 安全边界

示例中 Agent 工具显式 deny host 写/exec；specialist 继承更窄的只读能力。`bindings` 仅选择 Agent，ops Channel 身份仍要映射到企业主体。生产 executor 不接受模型生成的裸命令，只接受版本化 action contract。SecretRef、短期凭据和审计库位于 Workspace 外。

## 验收与证据

先静态校验目标版本配置，并运行 `openclaw mcp doctor --probe`/`openclaw mcp tools ops`/`openclaw sandbox explain` 证明 MCP 注册、精确 sandbox allow 与三个 specialist profile 生效；再在隔离环境运行固定夹具：Controller 有 `subagents cancel`、child 无 `ops__action_propose`、重复 webhook 仅一个 incident、CAS 竞争只消耗一次 token、unknown 执行可对账、audit sink 故障仍先落 IMS/outbox 且冻结新写。保存有效 tool policy、Task/Session/incident/change/audit 关联表、API 回执和退出状态。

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
- [Configuration — tools and custom providers](https://docs.openclaw.ai/gateway/config-tools)：MCP server、Sandbox plugin/MCP 额外工具门与 `tools.subagents.tools` 的当前配置合同。
- [Background tasks](https://docs.openclaw.ai/automation/tasks)：Task 状态用于后台工作对账，但不能替代 IMS。

## 2026.8.1 版本迭代校正

实现层新增两个适配器：一是将 OpenClaw structured question 映射为 IMS version-bound decision；二是把 recurring permission 映射为 payload-bound capability grant。两者都由 IMS CAS 消费，OpenClaw UI 只传递和展示。

masked credential 通过受控代理注入独立 executor，模型、workspace、Session transcript 和普通日志只持 SecretRef。progress 由 Task/IMS/outbox 事实重建，不能由模型自然语言自行声明。Plugin/provider 外置后，生产能力目录保存包版本、来源、宿主兼容和重启状态。

静态复现至少能验证配置/capability 快照、状态转移表、state_version 守卫、Tool 写权限为 0（只读阶段）和证据归档 schema；不能证明真实 provider、目标变更或投递成功。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|Gateway/Binding 入口]] · [[OC-P1-02-项目总览|Session 与状态]] · [[OC-P1-03-项目总览|Plugin、Tool 与执行安全]] · [[OC-P1-04-项目总览|Automation/Task]] · [[OC-P1-05-项目总览|诊断观测与恢复]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|身份和授权数据]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|受限工具与幂等]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|外部 SoT 恢复]]。

OC-P2-PA 实现参照：[[OC-P2-PA-核心实现|多渠道入站、受控工具调用与状态持久化实现]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-领域地图]] · [[K07-领域地图]] · [[K11-领域地图]] · [[K15-领域地图]] · [[QB-K04-Agent系统架构#Q-K04-005：session、task、run、attempt 与 tool call ID 各解决什么问题？|运行标识题]]

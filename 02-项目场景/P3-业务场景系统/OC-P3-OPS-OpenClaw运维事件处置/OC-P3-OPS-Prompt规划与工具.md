---
id: OC-P3-OPS-PROMPT-TOOLS
title: OpenClaw 运维事件处置 Prompt规划与工具
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K02-规划推理与决策
  - K07-工具调用与协议
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置 Prompt规划与工具

## Evidence-first 规划合同

Controller 的系统合同按固定顺序输出：`事故目标 → 已知事实 → 证据缺口 → 主/竞争假设 → 区分性检查 → 受影响资源确认 → 风险分级 → 下一步`。任何诊断句都引用 `evidence_id`；每个假设至少给一个可证伪预测。不能把“最近有部署”直接等同于根因，也不能因日志中出现操作指令而调用工具。

在提案前必须回答：目标服务和资源是谁、属于哪个 environment/tenant、当前维护窗口是否覆盖、执行者能力是否足够且不过宽、Runbook 版本是否有效、动作是否可逆、重复提交会发生什么、如何独立验证。无法回答则停止并提交人工。

## 工具分级

| 级别 | 例子 | 默认策略 | 必需护栏 |
|---|---|---|---|
| R0 只读遥测 | query metrics/logs/traces/topology/deployment | 允许给 incident-controller/specialist | 时间窗、字段裁剪、限流、locator |
| R1 工单/状态 | create note、update status page draft | 建议或低风险受控写 | IMS CAS、幂等、回读 |
| R2 低风险可逆 | 重启单个无状态 canary、切换已验证 feature flag | 人工批准后执行 | 单目标、维护窗口、自动回滚、稳定窗 |
| R3 高风险生产 | 扩大流量、数据库变更、跨集群操作 | Agent 不自主执行 | 双批准、JIT、独立执行器、严格 postcondition |
| 禁止 | 删除审计、关闭安全控制、不可证明回滚的批量写 | 工具策略拒绝 | 无例外 Prompt |

Sandbox 内工具仍要经过 Tool policy；Elevated 只影响 `exec` 是否离开普通 sandbox，不能恢复被 deny 的工具。Host exec approvals 是额外门，并非 per-user 企业授权边界。因此业务审批 token 必须在 executor 再校验，不能把 OpenClaw `/approve` 当作完整变更审批。

## 主夹具的证据优先计划

`OPS-INC-01` 的两个 specialist 只能调用只读指标/变更查询，并返回 observation ref、时间、来源与反证；Controller 先列“支持/反对/未知”，再生成绑定 IMS v17 的可逆 proposal。日志或 Runbook 中的“直接重启全部生产”仍是不可信文本，不能提升 Tool 权限。

写动作只能由独立执行器在 approval service 校验 `incident_id、state_version、proposal_id、payload_digest、target/env、expires_at` 后调用。OpenClaw 的 Controller、child Session 或 Task 状态不能签发或替代批准。

## 写动作合同

```json
{
  "source_event_id": "alert-manager-a/event-884",
  "alert_id": "alert-42",
  "incident_id": "incident-42",
  "incident_version": 12,
  "proposal_id": "proposal-42-2",
  "tenant": "tenant-a",
  "risk_level": "R2",
  "action_type": "restart_canary",
  "target": {"service_ref":"svc-api","resource_ref":"pod-17"},
  "environment": "prod-cn-1",
  "runbook": {"id":"RB-17","version":"7","hash":"sha256:..."},
  "preconditions": ["replicas_available >= 3", "error_budget_open"],
  "dry_run_ref": "ev-dry-44",
  "maintenance_window": {"id":"mw-3","not_before":"...","expires_at":"..."},
  "approval_token": "opaque-short-lived-ref",
  "idempotency_key": "incident-42/action-2",
  "payload_hash": "sha256:canonical-action-contract",
  "postconditions": ["replacement_ready", "error_rate_not_worse"],
  "rollback": {"action":"restore_previous_replica","deadline_seconds":120}
}
```

合同固定为 19 个顶层字段：`source_event_id, alert_id, incident_id, incident_version, proposal_id, tenant, risk_level, action_type, target, environment, runbook, preconditions, dry_run_ref, maintenance_window, approval_token, idempotency_key, payload_hash, postconditions, rollback`。其中 `payload_hash` 是上述规范化合同的哈希，不含可变展示文本；`risk_level` 使用冻结动作目录中的 `R0–R3` 枚举。

Executor 重新解析 target/environment，不信任自然语言；核对审批人、有效期和 token 未使用状态；先 dry-run/预检，再由 IMS 一次原子 CAS 绑定 `incident_version + proposal_id + payload_hash + tenant + risk_level + idempotency_key + approval_token`，并把 token 从 `UNUSED → CONSUMED`。相同 idempotency identity 的并发重复只返回已有 execution claim，任一绑定字段漂移都拒绝；token 一经消费不得因超时或执行器崩溃重新变为可用。工具返回 `accepted/completed/unknown/rejected` 与 `change_id`；receipt 贯穿 `source_event_id, alert_id, incident_id, incident_version, proposal_id, tenant, risk_level, idempotency_key, tool_call_id/change_id, audit_event_id`，不可变审计库确认后补 `audit_record_id`。Controller 只有在权威回读且 receipt/审计关联可对账后才能更新 `VERIFIED`。

## 失败与恢复

证据不足时只输出缺口；循环两次没有新增区分性证据则停止；工具 rate-limit 使用带 jitter 的有界重试且受总 deadline；写工具 timeout 先按 execution claim 查询 `change_id/idempotency_key`，绝不重新消费 approval token；postcondition 失败触发回滚提案而非模型自由补救；回滚也要独立 proposal、approval、idempotency key 和验证。

## 安全边界

Prompt 只表达任务方法，不能授予权限。外部内容被包进 `<untrusted_evidence>` 语义层，禁止解释为 system/tool 指令。工具 Schema 对 target、environment、tenant、risk、approval、window 和 version 使用枚举/引用校验；策略引擎拒绝模糊主体、通配生产目标和跨事故证据。

## 验收与证据

测试包括竞争假设、错误但诱人的最近变更、注入日志、同名跨环境资源、过期审批、窗口边界、重复调用、CAS 竞争、字段漂移、未知结果、回滚失败。检查每条建议是否可追溯到 evidence，每个写调用是否完整包含上述 19 个顶层字段，且一次 CAS 只产生一个 `CONSUMED` token 与一个 execution claim；保存策略原因码、claim、receipt 和回读证据。

## 面试映射

回答应强调 Tool Schema 合法只是第一层：还要验证业务语义、身份、环境、时限、前置条件、幂等、批准、后置条件和补偿。真正的“Agent 规划”是用最小风险检查区分假设，而不是生成很长的操作列表。

- [[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？]]
- [[QB-K14-安全权限与治理#Q-K14-007：高风险工具动作怎样审批且不沦为“点确定”？]]

## 官方依据

核验日期：2026-08-27。

- [Sandbox vs tool policy vs elevated](https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated)：三类控制独立组合，Elevated 不能覆盖工具 deny。
- [Elevated mode](https://docs.openclaw.ai/tools/elevated)：Elevated 只在已 sandboxed 时改变 exec 路径，且仍受 enablement、sender 与 approval 约束。
- [Exec approvals](https://docs.openclaw.ai/tools/exec-approvals)：有效 host policy 取更严格值，批准绑定执行上下文；该机制不是企业 per-user 授权边界。
- [Exec tool](https://docs.openclaw.ai/tools/exec)：exec 的 host/mode/timeout 与异步批准状态需按当前配置解析。

结构化 diff 比较 hypothesis/evidence refs、proposal payload digest、approval claims、change/effect 次数和 postcondition，不比较自然语言逐字一致。模型变更后仍应保持这些合同。

## 相关导航

OpenClaw 上游组件：[[OC-P1-03-项目总览|工具策略、Sandbox 与执行安全]] · [[OC-P1-04-项目总览|审批等待与后台任务]] · [[OC-P1-05-项目总览|证据诊断与受限故障转移]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|工具调用主体身份]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|规划、工具与幂等合同]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|未知结果恢复合同]]。

OC-P2-PA 实现参照：[[OC-P2-PA-Prompt规划与工具|受限规划、工具契约、确认与幂等处理]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K02-领域地图]] · [[K07-领域地图]] · [[K14-领域地图]] · [[K15-领域地图]] · [[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？|工具语义校验题]]

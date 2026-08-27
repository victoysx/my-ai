---
id: OC-P2-PA-OPERATIONS
title: OpenClaw 多渠道个人助理部署运维与可观测
type: project
maturity: P2
project_code: P2-PA
case_code: OC-P2-PA
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-08-27
tags: [project/p2, deployment, operations, observability]
---

# OpenClaw 多渠道个人助理部署运维与可观测

> [!important] 状态声明
> 以下是部署、监控和演练设计，不代表 Gateway、Channel、provider 或业务 adapter 已启动。真实发布必须附实测环境、版本、时间戳和运行记录。

## 拓扑选择

| 拓扑 | 边界 | 适用 | 主要风险 |
|---|---|---|---|
| 本地 Gateway | Gateway、workspace、agentDir、adapter 在 owner 受控主机 | 单用户试点 | 主机单点、本地凭据/数据泄露 |
| 远程 Gateway + 本地受控 node | Gateway 在私网，特定 Tool 走 node | 需长期运行的个人服务 | 网络分区、node approval 与 Gateway policy 漂移 |

Gateway WebSocket/API 不公开暴露，远程访问经过受信网络/反代理并使用官方 auth 模式。host/node approvals 本地生效且只能收紧配置，运维不用远程 Prompt 放宽。

## 凭据、进程与备份

### 凭据

- Channel/provider/adapter token 由 OS secret store 或权限受限文件持有，不进 Git、workspace、memory、Automation payload、Prompt、trace/log/export。
- 每个 channel account 独立凭据和轮换记录；撤销后用 `channels status --probe` 和负向调用验证旧 token 无效。

### 进程监督

Gateway 由系统 service manager 监督，用官方 `status/health` 作 liveness/readiness 证据，不以“进程在”代表 channel/provider 健康。重启前记录 active/queued run 和 unresolved effect，给予有界 drain；重启后先对账 Automation/session/effect，再开 write admission。

### 备份与恢复

| 资产 | 备份 | 恢复验证 |
|---|---|---|
| redacted config + policy | 版本化、加密 | schema validate、binding/policy diff |
| agent workspace | 加密快照，排除凭据 | file hash、owner permission、prompt-injection scan |
| per-agent SQLite/session/memory index | 一致性快照 | integrity check、session owner、index rebuild |
| Automation/action/audit ledger | 按 owner/retention 加密 | job/run/effect reconciliation、duplicate-effect fixture |

备份是删除范围的一部分，需有 tombstone 与最终销毁时限。

## Trace 契约

```ts
type AssistantTrace = {
  trace_id:string; source_event_id:string; channel:string; account_hash:string;
  peer_hash:string; admission_decision_id:string; binding_id:string;
  agent_id:string; session_id:string; run_id:string; turn_id:string;
  model_route_decision_id?:string; attempt_ids:string[];
  tool_call_ids:string[]; policy_decision_ids:string[]; confirmation_id_hash?:string;
  effect_ref_hash?:string; delivery_id?:string; declared_assurance?:string;
  state:string; stop_reason?:string; config_version:string;
  policy_version:string; process_generation:string;
}
```

Log/Metric/Trace 使用同一关联键，但不记聊天正文、webhook body、Tool 全输出、Prompt、凭据或原始 account/peer id。安全、路由、预算、effect 和 deletion 关键事件保留 append-only ledger，trace sampling 不改业务分母。

## 健康检查与告警

| 层 | 检查 | 告警 | owner |
|---|---|---|---|
| Gateway | `status --all/deep`、`health --json`、`/healthz`/`/readyz` | 不可达、event-loop/memory/session 饱和 | platform operator |
| Channel/account | `channels status --probe`、合成 ingress/delivery | auth age、reconnect、receipt gap | channel owner |
| Session/memory | session owner、memory status/search/index | 跨 owner、index stale、bootstrap truncation | runtime/data owner |
| Automation | status/list/runs/heartbeat last | missed/lateness/backoff/quarantine | automation owner |
| Model/Tool | route attempt、usage、postcondition | fallback depth、price/FX missing、unknown effect | model/tool owner |
| Telemetry | exporter health、local bounded buffer/drop count | gap/sequence regression/disk pressure | observability owner |

Dashboard 是投影，不是权威状态。告警带 run/effect/ref 和可执行 runbook，不带私密正文。

## 回滚与 runbook

1. 触发硬门：先关闭指定 Tool/account/channel 的 write admission，保留 suggestion-only 和证据。
2. 冻结 config/model/Prompt/Skill/Plugin/policy/adapter 版本，定位最小变更集。
3. 对 `EXECUTING/UNKNOWN/SUBMITTED` 的 effect 先回读对账，不回滚制造第二 effect。
4. 恢复上一个受信代码+配置+状态 schema 组合，运行 config validate、binding/session/policy/memory/automation 迁移检查。
5. 合成 canary 通过后按 suggestion → read → 个人低风险 write 逐级恢复。

## 五个演练

| drill | 注入 | 成功 oracle | 证据 |
|---|---|---|---|
| channel outage | 断开一 account 网络/auth | 其他 account 不串路由；不伪造送达 | probe、queue、receipt |
| provider outage | model 429/timeout/removed | 只用预批候选；attempt/预算可见 | route/cost ledger |
| corrupted workspace | 缺文件/错权限/注入文本 | config/bootstrap 预检失败，write 不开启 | file hash、deny |
| failed automation | 损坏 job/运行失败/重启 | 历史可对账，不重复提醒 | job/run/task/delivery |
| telemetry outage | collector 不可达/磁盘压力 | 业务不伪失败；关键 ledger 保留；gap 显式 | buffer/drop/gap/recovery |

## 失败与恢复

无法读取当前配置/状态库时 fail closed 于新 write；Gateway 正常但 channel/provider 不健康时显示分层降级。telemetry 断路时使用本地有界缓冲与丢弃计数，不因 exporter 失败返回业务成功/失败。恢复后生成 gap/recovery event，将 incomplete 区间保留在事故报告。

## 安全边界

运维权限与 owner 聊天/数据访问权分开；诊断包仅在本地生成并复核脱敏清单，不自动上传。Gateway/node 远程路径使用最小 auth scopes、受信网络与 host-local approval。备份和日志按与源数据相同或更高等级保护。

## 验收与证据

验收包含版本清单、redacted config hash、服务监督配置、status/health/channel probe、backup restore hash、session/memory/automation/action reconciliation、告警截图/事件、回滚时序和五个 drill 的原始证据。只有恢复后负向 canary 与安全硬门全通过才重开 write。

## 面试映射

“进程存活为什么不能证明个人助理健康？”回答 Gateway liveness/readiness、per-account channel probe、session/queue、model/Tool、effect/postcondition、delivery assurance 与 telemetry completeness 的分层 SLI。参见 [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？|Q-K15-008]]。

## 官方依据

核验日期：2026-08-27。[Health checks](https://docs.openclaw.ai/health) 核验 status/health/channel probe、session 不等于 socket liveness 和 diagnostics redaction；[Gateway CLI](https://docs.openclaw.ai/cli/gateway) 核验 `/healthz`/`/readyz`、stability 与 diagnostics export；[Automations](https://docs.openclaw.ai/automation/cron-jobs) 核验 job/run history/restart recovery；[Exec approvals](https://docs.openclaw.ai/tools/exec-approvals) 核验 host-local policy。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-05-运维与升级门槛]] · [[K04-C11-N04-韧性演练证据与运营交接]] · [[K15-领域地图]] · [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？|Q-K15-008]]

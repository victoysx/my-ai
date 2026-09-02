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
updated: 2026-09-02
tags: [project/p2, deployment, operations, observability]
---

# OpenClaw 多渠道个人助理部署运维与可观测

> [!important] 状态声明
> 以下是部署、监控和演练设计，不代表 Gateway、Channel、provider 或业务 adapter 已启动。真实发布必须附实测环境、版本、时间戳和运行记录。

## 拓扑选择

| 拓扑 | 边界 | 适用 | 主要风险 |
|---|---|---|---|
| 本地 Gateway | Gateway、workspace、agentDir、`pa-business` MCP/adapter 在 owner 受控主机 | 单用户试点 | 主机单点、MCP 进程与本地凭据/数据泄露 |
| 远程 Gateway + 独立 MCP service | Gateway 在私网；MCP/adapter 以最小网络身份访问 provider | 需长期运行的个人服务 | 网络分区、双层 Tool policy 与 MCP auth 漂移 |

Gateway WebSocket/API 不公开暴露，远程访问经过受信网络/反代理并使用官方 auth 模式。host/node approvals 本地生效且只能收紧配置，运维不用远程 Prompt 放宽。

## 凭据、进程与备份

### 凭据

- Channel/provider/adapter token 由 OS secret store 或权限受限文件持有，MCP 配置只引用凭据，不进 Git、workspace、memory、Automation payload、Prompt、trace/log/export。
- 每个 channel account 独立凭据和轮换记录；撤销后用 `channels status --probe` 和负向调用验证旧 token 无效。

### 进程监督

Gateway 与 `pa-business` MCP 进程由系统 service manager 分开监督，用 `openclaw status --all`、`openclaw status --deep`、`openclaw health --json`、MCP catalog/schema probe 与 adapter dependency probe 作证据，不以“进程在”代表 channel/provider 健康。重启前记录 active/queued run、`RESERVED/CONSUMED` token 和 unresolved effect，给予有界 drain；重启后先对账 Automation/session/token/effect，再开 write admission。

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
  canonical_action_hash?:string; effect_key_hash?:string; idempotency_key_hash?:string;
  token_transition?:string; effect_ref_hash?:string;
  delivery_id?:string; declared_assurance?:string;
  state:string; stop_reason?:string; config_version:string;
  policy_version:string; process_generation:string;
}
```

Log/Metric/Trace 使用同一关联键，但不记聊天正文、webhook body、Tool 全输出、Prompt、凭据或原始 account/peer id。安全、路由、预算、effect 和 deletion 关键事件保留 append-only ledger，trace sampling 不改业务分母。

## 健康检查与告警

| 层 | 检查 | 告警 | owner |
|---|---|---|---|
| Gateway | `openclaw status --all` 与 `openclaw status --deep` 分别留档；另存 `openclaw health --json`、`/healthz`/`/readyz` | 不可达、event-loop/memory/session 饱和 | platform operator |
| Channel/account | `openclaw channels status --probe`；Telegram pairing/Slack stable user 正向 admission 与未知 sender 负向 probe | auth age、reconnect、admission/receipt gap | channel owner |
| Session/memory | session owner、memory status/search/index | 跨 owner、index stale、bootstrap truncation | runtime/data owner |
| Automation | status/list/runs/heartbeat last | missed/lateness/backoff/quarantine | automation owner |
| Model/Tool | route attempt、MCP catalog/schema、Agent allow + sandbox grant、postcondition | Tool 缺失/额外、policy 漂移、unknown effect | model/tool owner |
| Telemetry | exporter health、local bounded buffer/drop count | gap/sequence regression/disk pressure | observability owner |

Dashboard 是投影，不是权威状态。告警带 run/effect/ref 和可执行 runbook，不带私密正文。

## 回滚与 runbook

1. 触发硬门：先关闭指定 Tool/account/channel 的 write admission，保留 suggestion-only 和证据。
2. 冻结 config/model/Prompt/Skill/MCP server/policy/adapter 版本，定位最小变更集。
3. 对 `RESERVED` token 与 `SUBMITTING/UNKNOWN/SUBMITTED` effect 先按同一 effect/idempotency key 回读对账；`CONSUMED` token 不重置、不重发新 effect。
4. 恢复上一个受信代码+配置+状态 schema 组合，运行 config validate、MCP runtime catalog/schema、binding/session/双层 Tool policy/memory/automation 迁移检查。
5. 合成 canary 通过后按 suggestion → read → 个人低风险 write 逐级恢复。

## 首次端到端回放

按固定顺序运行 `PA-DEMO-01`：健康探针 → Telegram admission/binding/session → 读取时区偏好 → 生成 reminder/task diff → 确认并回读 effect → 到期投递 → 对账三类 ledger。然后逐个开启 `F-XSESSION-01、F-APPROVAL-01、F-BGTASK-01、F-DELIVERY-01、F-MEMDEL-01`，每次只改变一个变量。

每个故障结束必须关闭注入开关、对账未决 token/effect/delivery、删除合成 task/job/session/memory、撤销测试 pairing/token，并运行正负 canary。cleanup checklist 任一项未知，则保持 write admission 关闭。

## 五个演练

| drill | 注入 | 成功 oracle | 证据 |
|---|---|---|---|
| channel outage | 断开一 account 网络/auth | 其他 account 不串路由；不伪造送达 | probe、queue、receipt |
| provider/MCP outage | model 429/timeout/removed，MCP 缺注册或 adapter 中断 | 只用预批候选；写 Tool fail closed；attempt/预算可见 | catalog/policy/route/cost ledger |
| corrupted workspace | 缺文件/错权限/注入文本 | config/bootstrap 预检失败，write 不开启 | file hash、deny |
| failed automation | 损坏 job/运行失败/重启 | 历史可对账，不重复提醒 | job/run/task/delivery |
| telemetry outage | collector 不可达/磁盘压力 | 业务不伪失败；关键 ledger 保留；gap 显式 | buffer/drop/gap/recovery |

## 失败与恢复

无法读取当前配置/状态库时 fail closed 于新 write；Gateway 正常但 channel/provider 不健康时显示分层降级。telemetry 断路时使用本地有界缓冲与丢弃计数，不因 exporter 失败返回业务成功/失败。恢复后生成 gap/recovery event，将 incomplete 区间保留在事故报告。

## 安全边界

运维权限与 owner 聊天/数据访问权分开；诊断包仅在本地生成并复核脱敏清单，不自动上传。Gateway/node 远程路径使用最小 auth scopes、受信网络与 host-local approval。备份和日志按与源数据相同或更高等级保护。

## 验收与证据

验收包含版本清单、redacted config hash、服务监督配置、分开的 `openclaw status --all`/`--deep` 输出、health/channel probe、MCP runtime catalog/schema hash、Agent allow 与 sandbox `alsoAllow` 精确集合差异、backup restore hash、session/memory/automation/token/action reconciliation、告警事件、回滚时序和五个 drill 原始证据。首版必须保留 Telegram 已 pairing owner 与 Slack allowlisted stable team/user ID 的正向 `ALLOW → binding → session` trace，以及未知 sender 的模型前 deny trace；只有恢复后正负 canary 与安全硬门全通过才重开 write。

首次回放另外输出一份证据索引，把 E0 manifest、E1 探针/断言、E2 run/effect/delivery 轨迹和 E3 环境结果分开；在合成环境中 E3 必须标为 `not_applicable`，不能冒充线上证明。

## 面试映射

“进程存活为什么不能证明个人助理健康？”回答 Gateway liveness/readiness、per-account channel probe、session/queue、model/Tool、effect/postcondition、delivery assurance 与 telemetry completeness 的分层 SLI。参见 [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？|Q-K15-008]]。

## 官方依据

核验日期：2026-08-27。[openclaw status](https://docs.openclaw.ai/cli/status) 核验 `--all` 是完整只读诊断、`--deep` 运行 live probes；[Health checks](https://docs.openclaw.ai/health) 核验 health/channel probe 与 diagnostics redaction；[Configuration — tools and custom providers](https://docs.openclaw.ai/gateway/config-tools) 核验 MCP/sandbox Tool gate；[Slack](https://docs.openclaw.ai/channels/slack) 核验 stable user/team allowlist；[Automations](https://docs.openclaw.ai/automation/cron-jobs) 核验 job/run history/restart recovery。

## 2026.8.1 版本迭代校正

部署清单增加 provider/plugin package、客户端 rich-output/media 兼容、remote worker placement、Session reset/effective Memory policy、Automation permission 和 owner-DM 解析。升级前保存 state 与 workspace 两类快照，后者不能代替 Session/Task/auth 状态。

观测分离 Gateway、Session/Task、model/tool、external effect、media 和 Channel delivery。出现新版回归时先关闭新增默认或能力，再对账在途动作；旧版本不能读取新状态时采用 forward repair 或已验证快照，不直接覆盖。统一回归见 [[OC-AIINFRA-13-OpenClaw版本演进与项目回归]]。

## 相关导航

[[OC-P2-PA-项目总览]] · [[P2-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[OC-P1-05-运维与升级门槛]] · [[K04-C11-N04-韧性演练证据与运营交接]] · [[K15-领域地图]] · [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？|Q-K15-008]]

---
id: OC-P3-OPS-OPERATIONS
title: OpenClaw 运维事件处置部署运维与可观测
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K04-Agent系统架构
  - K14-安全权限与治理
  - K15-工程化与生产运维
  - K18-云原生与DevOps
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置部署运维与可观测

## 部署边界

Gateway 位于受控管理网络，通过反向代理/mTLS 接收告警 webhook，通过已认证 Channel 向值班人员交付；仅允许到模型 provider、IMS、遥测 read gateway、服务目录、审批和独立 executor 的显式 egress。生产控制 API 不直接暴露给通用 Agent 网络。Sandbox backend 与 Gateway 分离，workspace 默认只读；Workspace、agentDir、Session/Task 数据、IMS 和审计库分别备份，不把它们混成一个目录快照。

Secret 由外部 secret manager/SecretRef 注入，Channel token、模型密钥、遥测凭据、executor JIT 签名密钥分权轮换。Gateway 配置、Agent/Tool policy、Prompt、Skill、Plugin、Runbook、模型和 evaluator 都使用组合版本与哈希；升级先跑配置 schema、sandbox explain、安全回归和 rollback smoke。

## Trace 与日志合同

```text
source_event_id -> alert_id -> incident_id -> incident_version -> run_id -> attempt_id
  -> task_id/session_key -> specialist_id -> model_call_id/tool_call_id
  -> approval_id -> change_id -> verification_id -> delivery_id
  -> audit_event_id -> audit_record_id
```

Trace 记录 stage、duration、status、retry、policy_version、model/provider、prompt hash、tool schema/version、target alias、environment、approval decision、change state 和证据 locator；每个状态/工具事件先分配 `audit_event_id`，不可变库持久化后返回 `audit_record_id`。Execution receipt 关联 `source_event_id/alert_id/incident_id/incident_version/proposal_id/tenant/risk_level/idempotency_key/tool_call_id/change_id/audit_event_id/audit_record_id?`，未知结果也必须产生可对账 receipt。副作用后的 receipt、postcondition、`AUDIT_PENDING` 和 outbox 先在 IMS 同一事务中耐久化；异步 exporter/reconciler 必须保留 `audit_event_id → outbox_id → audit_record_id` 映射。日志不记录 Prompt 正文、日志正文、secret、原始 token 或未脱敏用户数据。Prometheus/OTel 只说明 OpenClaw 运行面，服务恢复仍以 IMS/目标系统后置条件为准。

## 关键 SLI 与告警

- Gateway readiness、入站 webhook 验证失败、Binding miss、Session/Task backlog 与 orphan 数。
- evidence query 成功/空/缺失/不可达分布，specialist fan-out、取消延迟、merge 冲突。
- approval pending/expired/rejected、执行 unknown、重复 idempotency 命中、postcondition/rollback 失败。
- Channel delivery failure 与执行状态分开；audit exporter lag、secret resolution failure 和策略拒绝率单列。

告警采用多窗口错误预算，避免由事故风暴反过来制造通知风暴。Gateway health/ready 只证明相应进程与依赖探针范围，不证明端到端处置可用。

## 首次运维回放

先以只读模式跑 `OPS-INC-01`，证明 alert/IMS/evidence/proposal 可关联且所有 child write Tool 不可见；再在合成 target 启用批准变更，依次注入 late child、stale state、unknown change、audit sink 失败和 remote worker 重启。观察点固定为 IMS version、child deadline、approval claims、change reservation、target readback 与 outbox ack。

每次演练后先从 IMS/target 对账，再恢复 OpenClaw Task/Session 投影；最后关闭故障开关、删除合成对象、撤销测试能力并做无残留 probe。cleanup 未完成时保持写能力关闭。

## 备份、恢复与六类 DR 演练

| 演练 | 注入 | 期望降级 | 恢复证据 |
|---|---|---|---|
| Gateway outage | 杀进程/阻断入口 | 外部告警仍进 IMS；人工渠道接管 | readiness、重启、IMS/Task/Change 对账 |
| 遥测 outage | 日志/指标网关 503 | 标缺口，禁止诊断确定化和写动作 | 源恢复、时间窗重放、无伪证据 |
| Task queue backlog | 限制 worker | 优先严重事故、取消低优先 child | drain 曲线、无重复 child/action |
| 模型 outage | provider timeout/429 | evidence-only + human command | 熔断、恢复探测、版本未漂移 |
| Tool 部分失败 | accepted 后连接断 | `UNKNOWN`，按幂等键回读 | change reconcile、零重复副作用 |
| Audit exporter failure | 副作用后阻断 sink | IMS 原子保存 receipt/postcondition/AUDIT_PENDING/outbox，冻结该 tenant/environment 全部新写 | 幂等补传、`audit_record_id` 回填、checkpoint 连续、与 executor side effect 对账无缺口 |

每次演练冻结 RTO/RPO 建议目标、环境、输入、时间、owner 和退出条件。恢复先 IMS，再 change/executor，再 Task/child，最后重建 chat projection；只有验证无 orphan、无重复副作用、审计连续并通过 smoke 才解除写冻结。

## 失败与恢复

配置热更新失败回退上一组合版本；Secret resolution 失败时不以旧明文兜底；Gateway 重启 recovery 对未终结 Task 和 executor receipt 做双向对账；Channel outage 仅影响交付；审计 sink 恢复时从 IMS/outbox 按 `audit_event_id` 幂等补写，核对 side effect/receipt/postcondition 后才解除写冻结；备份恢复到隔离环境后验证 IMS version、approval 消耗状态、idempotency ledger、outbox checkpoint 和审计链。

## 安全边界

管理入口不公开暴露；remote access 需要受控网络与 Gateway auth。Sandbox Gateway 本身、原生 Plugin 和 host exec 属于更高信任域，需要最小插件、固定版本、审批和主机加固。诊断导出包按 incident/tenant 授权并二次去敏，不能把完整 OpenClaw 日志直接附进工单。

## 验收与证据

上线前执行六类 DR、备份恢复、secret 轮换、组合版本回滚和端到端 synthetic incident；保存配置/版本哈希、健康范围说明、Trace 字段抽检、日志去敏、RTO/RPO 记录、审计 continuity 与恢复负责人签认。未运行时只保留演练计划，不写“已达成”。

## 面试映射

运维回答要区分 Gateway 可用、模型可用、遥测可用、工具执行、业务后置条件和 Channel 交付六个状态面；灾备不是重启服务，而是从外部 SoT 和幂等账本证明没有丢状态或重复副作用。

- [[QB-K15-工程化与生产运维#Q-K15-007：日志、Trace 和 Metric 如何关联一次 Agent 任务且不过度采集？]]
- [[QB-K15-工程化与生产运维#Q-K15-011：如何设计高可用、容灾与供应商故障降级？]]

## 官方依据

核验日期：2026-08-27。

- [Gateway health](https://docs.openclaw.ai/gateway/health)：健康/就绪接口用于局部探针，需与业务 synthetic 分开。
- [Gateway logging](https://docs.openclaw.ai/gateway/logging)：结构化日志和运行诊断需配置去敏与保存策略。
- [Prometheus metrics](https://docs.openclaw.ai/gateway/prometheus)：Gateway 可暴露运行指标用于容量与告警。
- [Restart recovery](https://docs.openclaw.ai/gateway/restart-recovery)：重启恢复行为需要结合 Task/Session 与外部副作用对账。
- [Secrets management](https://docs.openclaw.ai/gateway/secrets)：secret runtime snapshot、引用解析和轮换不应退化为 Workspace 明文。

## 2026.8.1 版本迭代校正补充

升级 Runbook 增加 ReleaseVector、provider/plugin inventory、Session/Task/checkpoint、permission、worker placement 和客户端能力。Gateway 重启恢复必须在 IMS、动作账本和外部 postcondition 三方对账后解除写冻结；progress 恢复或 worker online 不能作为结束条件。

在途事故默认 finish-old 或人工接管；需要跨版本 resume 时固定 checkpoint schema、tool policy 和 permission version。旧版本不能读取新状态时停止自动降级，使用 forward repair。详见 [[OC-AIINFRA-13-OpenClaw版本演进与项目回归]]。

演练报告按 E0–E3 分层，合成环境 E3 为 `not_applicable`；`openclaw status`、Task 完成或 worker 在线只属于运行投影证据，不能代替目标变更成功。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|Gateway 与消息交付运维]] · [[OC-P1-02-项目总览|Session/状态备份]] · [[OC-P1-03-项目总览|Sandbox 与执行主机]] · [[OC-P1-04-项目总览|Task/Automation 恢复]] · [[OC-P1-05-项目总览|诊断观测与故障转移]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|运行时身份与凭据]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|工具幂等对账]] · [[P2-KA-部署运维与可观测#故障恢复与建议目标|部署恢复与观测合同]]。

OC-P2-PA 实现参照：[[OC-P2-PA-部署运维与可观测|Gateway、渠道、任务与业务终态的分层观测和恢复]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K04-领域地图]] · [[K14-领域地图]] · [[K15-领域地图]] · [[K18-领域地图]] · [[QB-K15-工程化与生产运维#Q-K15-011：如何设计高可用、容灾与供应商故障降级？|容灾降级题]]

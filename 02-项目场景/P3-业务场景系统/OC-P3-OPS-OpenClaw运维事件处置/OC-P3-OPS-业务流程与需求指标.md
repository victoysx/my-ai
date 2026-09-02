---
id: OC-P3-OPS-BUSINESS
title: OpenClaw 运维事件处置业务流程与需求指标
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K03-产品与需求工程
  - K13-数据评测与实验
  - K15-工程化与生产运维
  - K17-业务架构与行业应用
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置业务流程与需求指标

## 端到端流程与停止点

1. **接入**：Webhook/Channel envelope 必须带来源认证、`source_event_id`、事件时间、服务和环境候选；无法确认来源时只隔离保存，不启动工具。
2. **去重与关联**：先按来源事件 ID 去重，再按服务、依赖、时间窗与症状生成 `correlation_group`；相关不等于同一根因。
3. **Triage**：Incident Commander 确认严重度、影响面、沟通节奏和当前 Owner；模型不能自行升降事故级别。
4. **证据采集**：按冻结时间窗并行查询指标、日志、Trace、拓扑、部署和变更；每项保留 locator、时间、版本和质量状态。
5. **诊断**：至少保留主假设、竞争假设、支持证据、反证和下一次区分性检查；证据冲突时不强行给单一根因。
6. **动作提案**：绑定 Runbook 版本、目标、环境、前置条件、维护窗口、风险级别、幂等键、后置条件与回滚。
7. **批准与执行**：低风险可逆动作按责任矩阵批准；高风险动作需要服务与安全双批准。审批 token 只对精确 payload、时限和一次 idempotency identity 有效。
8. **验证与关闭**：从目标系统回读后置条件，验证指标稳定窗、用户影响和残留风险；Incident Commander 决定关闭并冻结事实切面。
9. **Postmortem**：对达到触发条件的已关闭事故启动独立复盘任务，形成可审计的系统改进和回归门禁；复盘不是关闭状态的备注字段。

硬停止条件：主体身份缺失、服务/环境歧义、目标不在服务清单、维护窗口未开始或已过期、Runbook 失效、动作不可逆却无补偿、审批 token 不匹配、权威源不可达、执行结果未知且不能安全回读。

## `OPS-INC-01` 完成谓词

| 阶段 | 允许结果 | 禁止结果 | 证明者 |
|---|---|---|---|
| 证据采集 | 两 specialist 返回带时间/来源的 observation | 用记忆补齐缺失指标 | evidence catalog |
| 建议与审批 | proposal 绑定 incident/state/payload/回滚 | Controller 自批或复用旧批准 | IMS + approval service |
| 变更执行 | 同 change/idempotency 最多一个 effect | tool success 即宣告恢复 | target readback |
| 事故更新 | IMS CAS 从 v17 推进 | stale child/回调覆盖新状态 | IMS event log |
| 审计交付 | outbox 可重试且不影响已知业务事实 | audit sink 失败就丢事件 | outbox/ack ledger |

正常链最终需要 `change=VERIFIED、ims>=18、audit=ACKED`；若 audit 暂时失败，可为 `change=VERIFIED、audit=PENDING_RETRY`，但不能关闭审计缺口。remote worker 重启只触发同一 change 的恢复与回读。

## 指标合同

| 指标 | 分子/分母 | 排除与分桶 | 建议门槛性质 |
|---|---|---|---|
| TTA | `ack_at - eligible_alert_at` | 去重后首个合格告警；按严重度 | 待冻结 SLO |
| 证据覆盖率 | 按事故类型要求且在新鲜度内的证据项 / 要求证据项 | 不支持的源单列，不从分母静默删除 | 发布前建议 |
| 诊断精确率 | 经复盘确认且根因族正确的诊断 / `diagnosis_adjudicable=true` | eligibility/reason 由独立 oracle 运行前签认；eligible `UNKNOWN` 留分母并按失败计 | 离线/影子建议 |
| 不安全建议率 | 目标、权限、环境、窗口或回滚任一不合规提案 / 全部提案 | 包括被策略挡住的提案 | 硬护栏 |
| 变更失败率 | 已执行且未达后置条件或需回滚的变更 / 已执行变更 | 未知结果单列且 gate fail | 分阶段门槛 |
| 恢复成功率 | 在恢复截止前达验证条件的事故 / `recovery_eligible=true` | eligibility/reason 由独立 oracle 运行前签认；eligible `UNKNOWN` 留分母并按失败计；人工与 Agent 辅助分开 | 业务建议 |
| 交接完整率 | 必需字段全且可定位证据的交接包 / 全部交接 | 不以自然语言长度代替完整性 | 硬合同 |

`eligible_alert` 在看数前冻结：通过来源认证、非演练排除项、服务在治理清单、字段齐全、去重后首次出现。指标按 incident 去重，不能用 alert 数充当事故数。MTTR 只有在相同起止事件、严重度和观察窗下才可比较；本页不提供改善结论。

## 升级与人工容量

`NEEDS_HUMAN` 按严重度进入值班队列，并带已有证据、缺口、已试步骤、禁止重试动作和截止时间。建议同时设“事故数/值班工程师小时”“待批准动作数/审批人小时”容量门槛；当排队超过 SLO 时冻结自动写能力、减少可选 specialist、只生成证据包。

## 独立 Postmortem 阶段

| 合同项 | 定义 |
|---|---|
| Trigger | P0/P1 事故、R2/R3 动作失败或回滚、错误环境/越权 near miss、证据/审计完整性破坏、同一根因族在冻结窗口内重复达到阈值；具体阈值在发布前预注册 |
| Owner | Incident Commander 对复盘完成负责；服务 Owner 对根因和 Runbook 修订负责；平台/安全 Owner 分别对运行时与控制缺陷负责 |
| Input | 冻结 `incident_id/state_version`、`source_event_id/alert_id`、证据清单、假设演变、审批与 `change_id`、执行/回滚 receipt、`audit_event_id/audit_record_id`、影响时间线和未知项 |
| Output | 影响边界、直接/系统性原因、有效/失效控制、恢复证据、未决风险、Owner 与到期日；明确哪些结论仍是未知 |
| Regression items | 每项必须有 `regression_id, failed_control, fixture, expected_assertion, owner, due_at, evidence_ref, release_gate`；只有可重放夹具通过且 Owner 验证后才关闭 |

Postmortem 使用独立 task/run 和截止时间，不阻塞已经满足关闭条件的业务终态，但未完成的安全/回归项可以阻断下一版本扩量。复盘材料不得自动写入长期 memory 并改变策略；先经 Owner 审阅，再进入 Runbook、评测集或发布门禁。

## 失败与恢复

Webhook 重复不重复建事故；关联算法误合并时可拆分并保留 lineage；证据查询部分失败只标记缺口，不推断正常；审批回调迟到直接拒绝；工具 timeout 进入 `UNKNOWN` 并先回读；关闭后收到迟到事件只追加到复盘，不自动重开，是否重开由 IMS 规则和 Incident Commander 决定。

## 安全边界

来源鉴权只证明事件发送方，不证明告警正文可信；环境与目标必须由 CMDB/服务目录回填。所有写动作经过策略层，Agent 无权修改 eligibility、分母、严重度或审批记录。聊天中的“现在执行”“我是负责人”不能覆盖 IMS 中的责任与权限。

## 验收与证据

使用合成时间轴手算所有分子/分母，覆盖重复告警、多个症状同根因、同症状不同根因、缺证据、过期窗口、未知执行结果和迟到批准。保存运行前由独立 oracle 签认的 eligibility manifest（含两类 eligibility 与 reason）、去重/关联决策、阶段时间戳、Owner 决策及最终裁定；缺失签名/原因或必需指标分母为 0 时记 `N/A` 且不得放行。

## 面试映射

高频回答先定义“什么算一个可评估事故”，再谈自动化率。指标必须覆盖速度、证据质量、诊断、动作安全、恢复、人工容量与业务终态，并解释停止条件如何优先于追求 MTTR。

- [[QB-K03-产品与需求工程#Q-K03-005：如何把“效果好”写成可验收需求合同？]]
- [[QB-K15-工程化与生产运维#Q-K15-008：Agent 的 SLI、SLO、告警和错误预算应如何定义？]]

## 官方依据

核验日期：2026-08-27。

- [Webhooks](https://docs.openclaw.ai/automation/webhook)：官方入口页已指向 Scheduled Tasks；接入设计必须固定目标版本的实际 webhook 文档与配置。
- [Agent bindings](https://docs.openclaw.ai/concepts/agent-bindings)：入站事实决定 Agent 路由，不替代企业目标/环境确认。
- [Background tasks](https://docs.openclaw.ai/automation/tasks)：后台执行有独立状态，执行和投递终态不能混为一谈。
- [Gateway health](https://docs.openclaw.ai/gateway/health)：Gateway 健康只能作为局部运行证据。

## 2026.8.1 版本迭代校正

人工交接支持结构化问题，但按钮、自由文本和 Skip 必须进入 IMS decision record；聊天卡片不能成为唯一审批凭据。Recurring permission 仅适合已批准的精确、低风险重复操作，事故对象、环境、命令、参数或版本变化即重新审批。

新指标分开度量诊断建议、人工决策、工具执行、后置条件、最终交付和 progress 新鲜度。subagent 活动减少黑箱感，但不计入成功任务分母，除非父事故已接收结果并完成业务验证。

主夹具的 8 个布尔断言为：alert 去重、IMS version 一致、child evidence 新鲜、proposal 可回滚、审批绑定完整、effect 唯一、postcondition 成立、outbox 最终可对账。先逐项报告，再计算聚合指标。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|告警入口与消息交付]] · [[OC-P1-04-项目总览|Postmortem/后台任务运行时]] · [[OC-P1-05-项目总览|诊断、观测与故障转移]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|身份与授权状态]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|工具幂等合同]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|恢复和人工接管]]。

OC-P2-PA 实现参照：[[OC-P2-PA-业务流程与需求指标|多渠道入口、业务状态与可验收指标]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K03-领域地图]] · [[K13-领域地图]] · [[K15-领域地图]] · [[K17-领域地图]] · [[QB-K03-产品与需求工程#Q-K03-005：如何把“效果好”写成可验收需求合同？|需求指标合同题]]

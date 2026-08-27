---
id: OC-P3-OPS-DATA
title: OpenClaw 运维事件处置数据与知识工程
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K06-知识与RAG工程
  - K08-记忆与状态
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-08-27
---

# OpenClaw 运维事件处置数据与知识工程

## 权威源与最小 Schema

| 对象 | 关键字段 | 权威源 | Agent 保存 |
|---|---|---|---|
| Alert | `source_event_id, service_ref, env_hint, fired_at, severity, fingerprint` | 告警平台 | 不可变原始定位与规范化快照 |
| Service/Topology | `service_ref, owner, dependencies, tenant, effective_at, version` | 服务目录/CMDB | 查询版本与边列表 |
| Deployment | `deployment_id, artifact_digest, environment, targets, started_at, status` | 发布平台 | 只读快照 |
| Runbook | `runbook_id, version, owner, applies_to, risk, pre/postcondition, rollback, expires_at` | 经发布的 Runbook 仓 | 精确版本与哈希 |
| Change | `change_id, target, environment, payload_hash, approval_ref, idempotency_key, state` | 变更平台 | 回执与回读引用 |
| Evidence | `evidence_id, kind, locator, observed_at, source_version, subject, redaction, integrity_hash, quality` | 原系统/证据库 | 可验证副本或定位 |
| Incident | `incident_id, state_version, severity, commander, owners, hypothesis_set, action_refs, closed_at` | IMS | 投影版本 |

Evidence 内容还必须标注 `supports[]`、`contradicts[]`、查询时间窗、采集主体和保留策略。模型摘要没有独立事实等级；只有能回到 locator 的句子才可进入诊断证据。

## 新鲜度、冲突与敏感性

拓扑和 Owner 在每次动作前回源；部署/变更以事件时间和 ingestion time 双时间排序；指标、日志与 Trace 使用同一冻结时区和窗口。冲突时并列保存来源、版本、时间与置信理由，不静默覆盖。CMDB 与发布平台环境不一致、Runbook 超期、遥测时钟漂移超过冻结阈值时禁止写动作。

日志在采集端做凭据、Token、Cookie、个人数据和客户负载去敏，模型只看最小必要窗口。原始敏感日志留在原系统；证据库保存 locator、内容哈希、去敏摘要和访问决策。事故关闭后按数据等级执行保留和删除，评测集只使用批准的脱敏快照。

## 不可信内容与知识生命周期

工单、网页、日志字段、Trace attribute、Runbook 注释和工具输出均可能携带 Prompt Injection。解析器把“数据”与“指令”分栏；只有已签名/经审阅发布的 Runbook 结构字段能成为候选操作。Runbook 经 `DRAFT → REVIEWED → PUBLISHED → SUPERSEDED/REVOKED`，执行时绑定精确版本，撤销后旧审批不能继续使用。

OpenClaw Workspace 或 memory 可保存工作方法和短期投影，但不能保存企业密钥、权威事故状态或未经授权的跨事故日志。Agent 重启后从 IMS、证据库和变更平台重建，不从记忆猜测。

## 失败与恢复

源数据缺失时标记 `MISSING`；查询成功但窗口无数据标记 `EMPTY`；源不可达标记 `UNAVAILABLE`，三者不可合并。时钟冲突触发扩窗只读复查；拓扑版本变化使现有 action proposal 失效；证据哈希不匹配隔离该项并告警；删除任务失败时冻结对应评测/检索入口直至可验证完成。

## 安全边界

证据访问先按调用主体、租户、事故、服务和字段级权限裁剪，再进入模型。禁止跨事故缓存未脱敏正文；缓存键至少含主体、租户、incident、数据版本和策略版本。Runbook 发布权、事故指挥权、执行权、审批权分离；Agent 不能依据文档里的角色声明提升权限。

## 验收与证据

建立 Schema contract tests、时间旅行测试、冲突源测试、撤销 Runbook 测试、注入语料测试、跨事故负向检索测试和可验证删除测试。验收包保存 schema/version、source owner 签认、locator 可达性、哈希、脱敏抽检、ACL 决策与 retention job 回执。

## 面试映射

回答“日志都在，为什么还不能诊断”时，应区分来源权威性、新鲜度、时间窗、完整性、冲突、权限和支持关系；聊天摘要与长期记忆都不是 Incident/Change 的 SoT。

- [[QB-K08-记忆与状态#Q-K08-001：怎样区分上下文、长期记忆、RAG 与权威状态？]]
- [[QB-K14-安全权限与治理#Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？]]

## 官方依据

核验日期：2026-08-27。

- [Agent workspace](https://docs.openclaw.ai/agent-workspace)：Workspace 是默认工作目录而非硬安全边界或权威状态库。
- [Multi-agent routing](https://docs.openclaw.ai/concepts/multi-agent)：每个 Agent 有独立 Workspace、agentDir 和 Session store，仍需业务层数据隔离。
- [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)：Sandbox 限制工具文件/进程访问，但 Gateway 和原系统数据治理仍在外部。
- [Secrets management](https://docs.openclaw.ai/gateway/secrets)：敏感引用应通过受控 secret 机制解析，而非写入 Workspace/Prompt。

## 相关导航

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K06-领域地图]] · [[K08-领域地图]] · [[K14-领域地图]] · [[K15-领域地图]] · [[QB-K08-记忆与状态#Q-K08-001：怎样区分上下文、长期记忆、RAG 与权威状态？|权威状态题]]

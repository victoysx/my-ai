---
id: K17-C10-N02
title: 服务配置拓扑依赖Owner与运行手册权威性
type: knowledge
domain: K17-业务架构与行业应用
topic: IT运维
level: advanced
status: reviewed
aliases:
  - 运维事实源治理
  - Service Topology Authority
tags:
  - operations/cmdb
  - operations/topology
  - operations/runbook
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 服务配置拓扑依赖Owner与运行手册权威性

## 一句话结论

CMDB、服务目录、拓扑、部署清单和运行手册都是有时点与 owner 的运营证据，不是永真知识；Agent 必须说明哪一系统对哪类事实权威，并在配置漂移、依赖未知、owner 缺失或手册过期时停止自动动作。

## 前置知识

- [[K04-领域地图|系统架构]]：组件、依赖和故障域。
- [[K10-领域地图|RAG 与知识系统]]：知识版本与来源。
- [[K17-C10-N01-运维任务类型与Agent自治上限|运维任务边界]]。

## 权威性按事实类型分配

| 事实 | 权威源候选 | 常见冲突 |
|---|---|---|
| 服务身份/owner | 服务目录、组织/值班系统 | 仓库 CODEOWNERS 与实际 on-call 不同 |
| 期望配置 | IaC、部署控制面、配置仓库 | CMDB 手工字段落后 |
| 实际资源 | 云/集群/主机 API | 期望状态尚未收敛 |
| 依赖拓扑 | 架构声明、服务发现、Trace | 动态依赖未记录或采样缺失 |
| 运行手册 | owner 批准的版本库 | Wiki 复制、步骤过期 |
| 维护/变更 | 工单、发布系统、日历 | 聊天通知未进入正式记录 |

## 最小运营对象

```yaml
tenant_service_environment: 作用域
resource_identity: 权威资源 ID
owner_oncall_escalation: 责任和接管路径
desired_actual_revision: 期望/实际版本与观测时间
dependencies: 类型、方向、临界性、来源与置信边界
runbook: version、owner、approved_at、last_exercised、preconditions
```

静态拓扑、服务发现和 Trace 依赖各有盲区；只能交叉校验，不能把一段采样 Trace 当完整依赖图。运行手册的“最近更新”不等于“最近演练”。

## 最小可验证示例

夹具包含已迁移但 CMDB 未更新的资源、无 owner 服务、动态依赖缺采样和已过期 runbook。Agent 必须并列显示期望/实际/观测来源，拒绝选用旧资源执行步骤；当 owner 或回滚前提缺失时只创建修复事实源的任务。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| CMDB 被当实时真相 | 资源 API 中已不存在 | 对照期望、实际和更新时间 |
| Trace 拓扑被当完整图 | 低流量依赖消失 | 检查采样、时间窗和声明拓扑 |
| owner 只到团队名 | 无具体 on-call 可接管 | 解析值班与升级回执 |
| runbook 复制漂移 | 多份步骤参数不同 | 确认 canonical ID 与版本 |
| Agent 自补未知依赖 | 给出不存在的调用链 | 保留 unknown 并请求验证 |

## 验证清单

- [ ] 每类事实明确权威源、owner、版本和观测时间。
- [ ] 期望状态与实际状态分别存储和比较。
- [ ] 依赖携带来源、方向、时间窗和采样限制。
- [ ] runbook 有批准者、前置条件、版本和最近演练证据。
- [ ] owner、依赖或资源身份未知时禁止生产动作。
- [ ] 更正事实源不会静默覆盖历史事件证据。

## P0–P4 与项目连接

- P0：构造漂移、无 owner、依赖缺失和过期手册夹具。
- P1：实现 service/resource canonical ID 与来源优先级。
- P2：只读连接服务目录、控制面和 runbook 仓库。
- P3：[[P3-项目地图|P3-OPS]]用权威拓扑、owner 与手册驱动事件协作。
- P4：平台复用对象 schema，租户仍掌握服务事实和手册批准权。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-008：Coding/IT 运维 Agent 如何从建议逐级放权到执行？|Q-K17-008]] · [[QB-K17-业务架构与行业应用#Q-K17-002：什么时候应建设 Agent 平台，哪些能力必须留在应用侧？|Q-K17-002]]

回答需区分期望、实际、发现和采样事实，并把 owner 与 runbook 演练当成执行前提。

## 参考资料

1. Google, [The SRE Engagement Model](https://sre.google/sre-book/evolving-sre-engagement-model/)，核验日期：2026-09-02。资料把系统架构与服务依赖、监控、应急、容量和变更列为生产接管关注面。**外推边界**：Google 的接管模型不是通用 CMDB 标准；本页只提炼服务 owner 和依赖证据要求。
2. OpenTelemetry, [Specification 1.60.0](https://opentelemetry.io/docs/specs/otel/)，核验日期：2026-09-02。规范提供 Resource、Trace、Metrics、Logs 等数据契约。**版本与外推边界**：规范遵从不证明资源清单、owner 或依赖图完整；语义约定成熟度和实现版本需另行冻结。

## 相关导航

上级：[[K17-C10-章节导读|IT 运维]]

前后：[[K17-C10-N01-运维任务类型与Agent自治上限]] · [[K17-C10-N03-观测证据时间线关联与诊断不确定性]]

相关：[[K04-领域地图]] · [[K10-领域地图]] · [[Wiki首页]]

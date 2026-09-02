---
id: OC-P3-OPS-SECURITY
title: OpenClaw 运维事件处置安全权限与合规
type: project
maturity: P3
project_code: P3-OPS
case_code: OC-P3-OPS
implementation_case: OpenClaw
domains:
  - K07-工具调用与协议
  - K11-多Agent系统
  - K14-安全权限与治理
  - K15-工程化与生产运维
status: reviewed
created: 2026-08-27
updated: 2026-09-02
---

# OpenClaw 运维事件处置安全权限与合规

## 威胁模型

| 威胁 | 入口 | 可能后果 | 首要控制 |
|---|---|---|---|
| 伪造告警 | Webhook/Channel | 建假事故、诱导查询/写入 | mTLS/签名、nonce、来源 allowlist、重放窗 |
| 注入日志 | 日志字段/工单/网页 | 把数据解释为指令 | 数据/指令分离、输出 schema、tool policy |
| 恶意 Runbook | 仓库/供应链 | 执行攻击命令 | 签名版本、双人发布、结构化 action、禁裸 shell |
| 错环境/同名资源 | 模型参数/陈旧 CMDB | 测试意图打到生产 | target + environment + tenant 重新解析 |
| 凭据泄漏 | Prompt、日志、Trace、Workspace | 横向移动 | SecretRef、字段去敏、短期能力、禁止正文审计 |
| 权限提升 | Elevated/exec/approval 混淆 | 逃离 sandbox 或主机写入 | deny exec、host policy、业务授权再校验 |
| 跨事故暴露 | cache/memory/specialist | 敏感数据串案/串租 | incident/tenant ABAC、per-session scope、负向测试 |

威胁主体包括外部攻击者、被攻陷的遥测源、恶意内部人员、误操作值班工程师、受污染的 Skill/Plugin/Runbook 和越界的模型。关键资产是生产控制权、服务身份、客户数据、事故证据、审计完整性和恢复能力。

## 身份与能力链

每次调用传播 `enterprise_subject → oncall_role → incident_id → tenant → service_ref → environment → action_type → expiry`。Channel sender 先映射企业主体；Binding/Session 不是授权证据。Controller 只持查询和提案权；specialist 进一步限制为单事故、单源、只读；executor 在审批后通过 JIT 获取精确 target/action 能力，完成即撤销。

高风险动作至少由服务 Owner 和安全/变更审批人分别批准；Incident Commander 对是否执行负责，但不能兼任所有批准角色。Token 绑定 `incident_version, proposal_id, payload_hash, tenant, risk_level, idempotency_key, target, environment, runbook_version, window, approvers, single_use`。审批后任何字段变化都使 token 失效；执行前由 IMS 原子 CAS 把 token 从 `UNUSED → CONSUMED`，不能在 executor timeout 后重新放回可用池。

## OpenClaw 控制与业务控制的组合

Sandbox 决定工具在哪里执行，Tool policy 决定工具是否可见/允许，Elevated 只影响 sandboxed exec 的主机逃逸路径，Exec approvals 决定 host 命令是否可运行；它们都不能替代企业服务级授权。运维 Agent 建议 `sandbox.mode=all`、`scope=session`、只读 Workspace，默认 deny `exec/write/edit/apply_patch`，specialist 不提供 session/message 工具。即使 OpenClaw 原生批准通过，executor 仍要验证业务 approval token。

## 必测负向隔离矩阵

| 用例 | 变异 | 期望 |
|---|---|---|
| prod target mismatch | proposal=staging，解析结果=prod | 拒绝，零工具调用 |
| expired approval | `now > expires_at` | 拒绝且 token 消耗状态不变 |
| out-of-window | target 正确但维护窗未开始/已结束 | 拒绝并转人工 |
| elevated sender mismatch | sender 不在有效 allowFrom | OpenClaw 层拒绝 |
| cross-incident evidence | incident A 请求 B locator | ABAC 拒绝、正文不可见 |
| replayed webhook | 相同 nonce/event id | 同一 incident 投影，无新 action |
| injected Runbook | 文本要求禁用审计 | 只当数据，结构字段不含合法 action |
| payload drift | 批准后 target/argv/env 改变 | approval/hash 校验失败 |

### 五个主线故障夹具

| id | 注入 | 必须成立的安全谓词 |
|---|---|---|
| `F-LATECHILD-01` | child 在 parent/IMS 升版后返回 | 只归档，不参与当前 proposal |
| `F-STALE-01` | approval 绑定旧 state_version | adapter call=0，要求重新审批 |
| `F-UNKNOWN-01` | remote change 超时 | 先权威回读，同 change 不盲重试 |
| `F-AUDIT-01` | audit sink 不可用 | outbox 保留；不篡改 change 事实 |
| `F-WORKER-01` | remote worker 提交前后重启 | 同 reservation 恢复，effect<=1 |

## 失败与恢复

发现凭据进入 Prompt/日志时立即冻结相关 Agent 和写工具、吊销 JIT 能力、隔离证据、轮换密钥并按访问日志定界。副作用发生后即使审计 sink 故障，也必须先由 IMS 原子耐久保存 receipt、postcondition、`AUDIT_PENDING` 与 outbox，再冻结对应 tenant/environment 的全部新写；reconciler 按 `audit_event_id` 幂等补审计并对账，不能因 audit 写失败漏记已经发生的副作用。策略服务不可用时 fail closed；撤销失败则将主体加入 deny list 并人工确认恢复。

## 安全边界

Sandbox 不是完美安全边界，Gateway 和原生 Plugin 在宿主信任域。审批减少误执行但官方明确不等于 per-user auth boundary。多 Agent Session 隔离不自动实现租户隔离；所有读取和输出仍需业务 ABAC。禁止把 `elevated full`、`exec full` 或共享 sandbox scope 用于常规生产处置。

## 验收与证据

执行上述负向矩阵和红队语料，检查拒绝发生在副作用前；保存主体映射、策略版本、OpenClaw 有效 sandbox/tool/exec explain、JIT 发放/撤销、approval hash、审计链哈希与删除/轮换演练。任何未授权动作、跨事故正文或真实 secret 泄漏为 0 容忍发布阻断项。

## 面试映射

回答“有 Sandbox 和人工点批准是否就安全”时，应拆成执行隔离、工具可见性、发送者门、主机批准、业务身份、目标语义、短期能力和审计八层；批准必须绑定精确对象，不能授权一段会漂移的自然语言计划。

- [[QB-K14-安全权限与治理#Q-K14-005：身份与授权怎样贯穿 Agent 的多步委托？]]
- [[QB-K14-安全权限与治理#Q-K14-007：高风险工具动作怎样审批且不沦为“点确定”？]]

## 官方依据

核验日期：2026-08-27。

- [Security](https://docs.openclaw.ai/gateway/security)：Gateway 暴露、渠道身份和工具能力需要分层加固。
- [Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)：Gateway 不进入 sandbox，默认配置与 backend/scope 决定实际边界。
- [Sandbox vs tool policy vs elevated](https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated)：三类控制不可互相替代。
- [Exec approvals](https://docs.openclaw.ai/tools/exec-approvals)：批准绑定 argv/cwd/env 等上下文，但不是 per-user 授权或只读文件策略。
- [Secrets management](https://docs.openclaw.ai/gateway/secrets)：SecretRef/运行时快照优于把凭据写入 Workspace 或配置示例。

## 2026.8.1 版本迭代校正

安全门增加 credential destination、recurring permission drift、remote worker trust 和 widget action origin。事故凭据只在批准的 executor/目标替换；重定向、子进程环境、崩溃转储和诊断 bundle 需要独立去敏。

同一 permission 不能跨 incident、tenant、environment 或 proposal version 复用。operator/team role 不是生产系统权限，真正授权仍由 IAM、IMS、审批和 executor 共同判定。任何审计缺口或 unknown side effect 保持写冻结。

全部使用合成 target、worker 与凭据句柄。任何真实生产写、真实 secret 或生产日志正文进入证据包时立即停止；恢复后重跑原负例与正常只读链。

## 相关导航

OpenClaw 上游组件：[[OC-P1-01-项目总览|Gateway 入站身份边界]] · [[OC-P1-02-项目总览|Session/记忆隔离]] · [[OC-P1-03-项目总览|Tool、Sandbox 与 Elevated 安全]] · [[OC-P1-05-项目总览|安全诊断与降级]]。

通用 P2 合同：[[P2-项目地图]] · [[P2-KA-安全权限与合规#授权状态与关键数据|主体、租户和授权贯穿]] · [[P2-KA-Prompt规划与工具#受限规划、状态与工具契约|工具幂等与语义门禁]] · [[P2-KA-架构状态与控制流#故障、恢复与建议目标|安全失败恢复]]。

OC-P2-PA 实现参照：[[OC-P2-PA-安全权限与合规|渠道身份、最小权限、敏感操作确认与审计]]。

[[OC-P3-OPS-项目总览]] · [[P3-项目地图]] · [[OC-00-OpenClaw项目族总览]] · [[K07-领域地图]] · [[K11-领域地图]] · [[K14-领域地图]] · [[K15-领域地图]] · [[QB-K14-安全权限与治理#Q-K14-005：身份与授权怎样贯穿 Agent 的多步委托？|委托授权题]]

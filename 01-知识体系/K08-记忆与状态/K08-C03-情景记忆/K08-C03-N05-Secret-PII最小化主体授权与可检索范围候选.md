---
id: K08-C03-N05
title: Secret、PII 最小化、主体授权与可检索范围候选
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episodic Memory Data Minimization
  - 情景记忆授权范围
tags:
  - agent/memory
  - privacy/data-minimization
  - security/authorization
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Secret、PII 最小化、主体授权与可检索范围候选

## 一句话结论

Episode 候选在进入长期写入策略前就要最小化 secret/PII、绑定主体/租户/用途与可检索范围，并用安全引用替代不必要原文；C03 只定义候选接口，不决定法定依据、保留期限或多租户实现。

## 为什么 episode 风险更高

Episode 往往同时包含人物、时间、地点、动作、失败原因、工具参数和原始来源，组合后比单个字段更易识别主体或泄露秘密。日志可供受限取证，不代表同样内容可以进入个性化记忆或相似检索。

## 候选最小化管线

```text
episode draft
  → classify fields(secret/PII/sensitive/business/public)
  → establish subject/tenant/purpose/basis candidates
  → keep | transform | reference | redact | reject
  → bind retrieval scope candidate
  → emit minimization manifest
  → C07/C13 policy and implementation
```

分类器只能提出候选；`tenant_id/principal_id/delegation` 必须来自可信运行时或业务 Owner，不能由模型从文本猜测。

## 字段处理矩阵

| 字段 | 默认动作 | 可保留条件 | 禁止做法 |
|---|---|---|---|
| API key/token/password | reject/redact，必要时保留 secret manager 引用 | episode 只需“某凭证失效”的受控事实 | 把 secret 写摘要/embedding |
| 用户姓名/邮箱/账号 | pseudonym/reference/minimize | 明确主体、用途和访问范围需要 | 因方便检索复制全文 |
| 工单/聊天原文 | source pointer + 必要片段 | 权限与证据用途明确 | 视日志可见即同意记忆 |
| 业务资源 ID | scope-bound reference | 当前/未来先例需定位 | 跨租户可全局检索 |
| 第三方信息 | reject 或独立授权 | 处理依据和用途可判定 | 由创建者同意代替第三方 |
| 模型推断的敏感属性 | quarantine/reject | 独立政策与人工确认门 | 高 confidence 自动写入 |

## Retrieval Scope Candidate

```yaml
retrieval_scope_candidate:
  tenant_id: tenant_a
  subjects: [user_17]
  purposes: [incident_assistance]
  roles_or_capabilities: [support_oncall]
  resource_scope: [service_a]
  valid_from: policy
  valid_until: policy
  consent_or_basis_ref: policy_ref_8
  decision_status: candidate
```

这是交给 C07/C13 的候选，不是已授权 ACL。C08 在读取时仍要重新检查当前主体、用途、有效性和撤回状态。

## Minimization Manifest

```yaml
episode_candidate_id: epc_42
input_fields_digest: sha256:...
kept: [scene_type, action_type, outcome_status]
referenced: [ticket_9, receipt_11]
redacted: [access_token]
transformed: [{field: email, method: scoped_subject_ref}]
rejected: [{field: third_party_phone, reason: no_basis}]
transform_version: minimize.v3
review_status: needs_policy
```

Manifest 能解释 episode 与原轨迹为何不同；它不证明法务合规，也不替代删除拓扑。

## 最小负例

1. 工具参数含 token，模型在 episode 摘要中重复 token。
2. 租户 A 的 incident 与租户 B 高度相似，向量检索先命中再过滤。
3. 用户同意保存自己的偏好，却 episode 同时含第三方电话。
4. 删除请求只移除 episode 主记录，原文片段仍在 embedding/摘要。
5. Shadow 环境复制生产 PII，因为“不影响用户”而绕过治理。

前三类应在候选/硬过滤阶段阻断，不能依赖相关性降权或答案后脱敏。

## 删除候选边界

Episode 可输出 `deletion_key + registered_derivatives`，或因撤回/过期生成 deletion candidate。**删除候选不等于全部派生物删除完成**；主库、索引、缓存、摘要、备份和外部 Owner 的状态由 C09/C13 分别给 receipt/unknown。

## 与 C13 的边界

C03 定义“episode 候选应最小化哪些字段、怎样绑定治理元数据和检索范围候选”；C13 才负责隔离分区、密钥、访问控制、法域、数据主体请求、保留/删除证明和事故响应。本文不提供法律意见或通用天数。

## 常见失败与排查

- **先 embedding 后过滤**：检查候选生成/索引前是否有 tenant/subject hard gate。
- **只脱敏展示文本**：检查 source copy、embedding、cache、trace 是否仍含 secret。
- **模型生成 tenant**：追查字段来源，改为认证会话/业务 Owner 注入。
- **PII 最小化破坏证据**：用受控引用/digest，而不是彻底断开 provenance。
- **撤回即声称删除完成**：核对各 Owner 和派生物状态 receipt。

## 指标与分母

- **敏感字段误放率**：分子为策略判定应 redact/reject 却进入 episode candidate 内容/索引的字段数；分母为完成敏感分类的字段数；按 secret/PII/第三方分层。
- **治理范围完整率**：分子为 tenant/subject/purpose/basis/retrieval scope 均可判定的候选数；分母为到达 C07 策略门的候选数。
- **跨主体候选泄漏数**：候选或 shadow 阶段出现当前主体授权域外 episode 内容的独立 trace 数；不得用平均收益抵消。

## 验证清单

- [ ] secret 默认不进入内容、摘要或 embedding。
- [ ] subject/tenant 来自可信运行时，不是模型推断。
- [ ] PII/第三方字段有 keep/reference/redact/reject 裁决。
- [ ] retrieval scope 标 candidate，读取仍需重验。
- [ ] 删除候选不被称为全派生删除证明。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：注入 secret、PII、第三方字段、跨租户近似 episode 和撤回。
- [[P4-01-状态记忆与数据|P4]]：验证最小化 manifest、scope candidate 和派生拓扑。
- 面试题：[[QB-K08-记忆与状态#Q-K08-009：多租户记忆怎样证明隔离和删除完成？|Q-K08-009]]、[[QB-K08-记忆与状态#Q-K08-013：记忆投毒如何被发现、隔离和恢复？|Q-K08-013]]。

## 权威资料与事实边界

- [NIST Privacy Framework 1.0](https://www.nist.gov/privacy-framework/privacy-framework)（2020-01 final；核验：2026-09-02）：支撑企业隐私风险识别与管理背景；它是自愿工具，不具法律约束力，也不规定 Agent episode 字段或保留期限。
- [NIST Privacy Framework 1.1 status](https://www.nist.gov/privacy-framework/new-projects/privacy-framework-version-11)（官方页更新 2026-04-01；核验：2026-09-02）：页面仍标 Initial Public Draft 且 final “coming soon”；本文不把 1.1 写成 final。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑来源、派生和责任关系；privacy/consent/retrieval scope 是领域扩展。

## 关联导航

[[K08-C03-N04-轨迹分段因果顺序来源指针与候选生成|上一页：轨迹分段]] · [[K08-C03-章节导读|章节导读]] · [[K08-C03-N06-Outcome外部终态反事实Lesson与Hypothesis分离|下一页：结果与解释]] · [[K08-C13-章节导读|隔离、隐私和合规]] · [[K08-领域地图]]

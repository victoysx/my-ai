---
id: K08-C05-N02
title: Procedure Envelope：身份、Owner、范围、版本与前后置契约
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Envelope
  - 程序信封
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Procedure Envelope：身份、Owner、范围、版本与前后置契约

## 一句话结论

可发布 procedure 必须把身份、Owner、适用范围、版本、输入输出、前置、后置、不变量和证据装进同一个可验证 Envelope；只有步骤文本的“经验”无法安全选择、迁移、回滚或审计。

## 最小 Procedure Envelope

```yaml
procedure_id: proc.refund_triage
revision: 4
owner: team.support_ops
scope: {tenant: tenant_a, region: CN, purpose: support}
contract:
  input_schema_ref: schema://refund-triage/3
  output_schema_ref: schema://refund-triage-result/2
  preconditions: [order_identity_verified, policy_snapshot_bound]
  postconditions: [case_classified, evidence_refs_recorded]
  invariants: [no_refund_commit, no_cross_tenant_read]
capabilities: [orders.read, tickets.write]
risk_class: bounded_write
compatibility: {toolset: 7, policy_min: 12, data_schema: 5}
provenance: {source_bundle: evb_91, extractor: ext_3}
lifecycle: {status: candidate, supersedes: proc.refund_triage@3}
```

该示例是工程合同，不是 BPMN、JSON Schema 或 W3C PROV 规定的唯一格式。

## 字段职责

| 字段 | 解决的问题 | 缺失后的默认动作 |
|---|---|---|
| `procedure_id/revision` | 选择和回放的是哪一个不可变版本 | 拒绝执行 |
| `owner/scope` | 谁负责、对何租户/用途/法域有效 | 隔离候选 |
| `input/output` | 数据结构和字段错误如何机器判定 | 不进入编译/执行 |
| `preconditions` | 当前是否具备合法执行条件 | `not_eligible` |
| `postconditions` | 怎样由外部证据判定完成 | 无证据则 `unknown` |
| `invariants` | 过程中永远不能破坏什么 | 违反即停止并升级 |
| `compatibility` | 工具、策略、Schema 是否兼容 | 重新验证或降级 |
| `provenance` | 候选从何而来、如何派生 | 不得发布 |

JSON Schema 可以验证输入/输出结构，却不能单独验证“订单属于当前用户”“审批仍有效”或“退款已到账”；业务不变量、授权和外部 SoR 证据必须另建校验器。

## 身份与版本约束

- `procedure_id` 表示稳定概念，`revision` 表示不可变发布物；不要覆盖旧内容后继续使用同一版本号。
- 展示名称和语义身份分开；重命名不自动产生新 procedure，语义改变也不能只改名称。
- `owner` 负责适用性与发布决策，不等于每次业务操作的批准人。
- 依赖引用必须能固定版本或声明兼容范围；“latest”不是可重放证据。

## 最小可验证场景

冻结同一 procedure 的 v3/v4：v4 增加 `policy_snapshot_bound` 前置和 `no_refund_commit` 不变量。用旧工具集、缺审批、新 Schema 字段和正常样本分别执行选择器；只有满足版本与前置的样本可进入 attempt，其他返回稳定 reason code。

## 适用边界

- Envelope 定义 procedure 对象，不实现 C07 的通用记忆写入策略。
- 输入输出合同不替代 [[K07-C04-章节导读|参数和业务校验]]。
- 后置条件描述要证明什么；[[K07-C05-章节导读|K07-C05]] 负责工具结果/错误合同。
- retention、consent 和删除索引沿用 C01/C13，不在正文复制法务规则。

## 常见失败与排查

- **版本号可变**：用旧 receipt 回放内容 hash；不一致即判不可重放。
- **前置写成散文**：构造每个前置为 false 的单变量测试，无法得到机器 reason 即需结构化。
- **后置等同工具返回 OK**：对照 SoR；HTTP/工具成功而业务状态未变时保持 `unknown`。
- **Owner 只写作者**：检查谁能批准范围扩大、撤回和回滚；缺具名责任人不得发布。

## 指标与分母

- **Envelope 完整率**：分子为适用字段齐全、可解析且引用可解析的候选数；eligible denominator 为进入发布评审的候选数。
- **前置判定覆盖率**：分子为每个声明前置均有确定性 verifier 与 reason code 的 procedure 数；eligible denominator 为含至少一个前置的 procedure 数。
- **不可重放版本率**：分子为同一 id/revision 得到不同 artifact hash 的回放数；eligible denominator 为抽检回放数；应为发布红线，具体处置 SLA 为 `calibration_required`。

## 验证清单

- [ ] ID、revision、artifact hash 和 Owner 可解析。
- [ ] 输入/输出、前置/后置、不变量没有混为一栏。
- [ ] 依赖版本、风险类和 provenance 完整。
- [ ] Schema 通过未被写成业务语义正确。

## 项目与面试映射

- [[P4-01-状态记忆与数据|P4]]：把 Procedure Envelope 作为跨产品 canonical artifact。
- [[P1-05-项目总览|P1 Tool Runtime]]：在 attempt 中记录 procedure/tool/policy 版本组合。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-012：Tool Schema 演进时如何兼容旧会话和旧调用方？|Q-K07-012]]、[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]。

## 权威资料与事实边界

- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12)（发布：2022-06-16；核验：2026-09-02）：定义结构验证词汇与方言；不证明授权、来源真实性、业务不变量或后置状态。
- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（Recommendation，2013-04-30；核验：2026-09-02）：支持 Entity/Activity/Agent、derivation 与 revision 表达；不规定 procedure 业务合同。
- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（核验：2026-09-02）：定义工具 input/output schema 和 annotations；annotations 是提示且来自不可信 server 时不能作为决策事实。

## 关联导航

[[K08-C05-N01-程序性记忆与Prompt-Skill工作流工具策略配置边界|上一页：对象边界]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N03-示范轨迹人工规范到Procedure候选的证据提取|下一页：候选证据]] · [[K08-领域地图]]

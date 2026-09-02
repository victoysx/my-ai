---
id: K08-C06-N03
title: Profile Attribute Envelope：属性、来源、用途、同意、有效性、版本与保留契约
type: knowledge
domain: K08-记忆与状态
topic: 用户画像
level: advanced
status: reviewed
aliases:
  - Profile Attribute Envelope
  - 画像属性信封
tags:
  - agent/memory
  - memory/profile
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Profile Attribute Envelope：属性、来源、用途、同意、有效性、版本与保留契约

## 一句话结论

画像属性不能只有 `key=value`；必须把 subject、predicate/value、source/support type、scope、purpose、consent、validity、confidence、Owner、version、retention 和状态同封，才能安全写入、复验、纠正、撤回和删除。

## 最小 Profile Attribute Envelope

```yaml
attribute_id: pat_8f
subject_ref: {namespace: tenant_a, type: person, id: usr_42}
predicate: preference.response_language
value: {literal: zh-CN, datatype: language-tag}
source:
  root_refs: [settings_event_91]
  support_type: user_stated
scope: {level: global, tenant: tenant_a, workspace: null, project: null, channel: null}
purpose: [response_personalization]
consent: {record_ref: con_12, status: given, notice_version: 3}
validity: {valid_from: 2026-09-02T10:00:00+08:00, valid_to: null, as_of: null}
confidence: {score: null, method: explicit_statement}
authority: {owner: usr_42, verifier: profile_service}
version: {revision: 2, supersedes: pat_71, schema_version: 1}
retention: {policy_ref: prof_basic_2, deletion_key: del_usr_42}
status: active
```

示例是工程合同，不是 DPV、GDPR、SCIM 或 NIST 规定的唯一 Schema。

## 字段职责

| 字段 | 回答的问题 | 缺失时动作 |
|---|---|---|
| `subject_ref` | 谁的属性 | 拒绝/隔离 |
| `predicate/value` | 哪个限定属性是什么 | 保持 candidate |
| `source/support_type` | 谁以什么方式支持 | 不得冒充用户事实 |
| `scope/purpose` | 在哪里、为什么可用 | 不得消费 |
| `consent` | 哪个告知/授权记录覆盖 | 重新授权或拒绝 |
| `validity` | 何时有效、查询时点 | `unknown/expired` |
| `confidence/authority` | 推断不确定性与裁决权分别是什么 | 不能互相替代 |
| `version/retention` | 如何纠正、撤回、删除与重放 | 不得发布 |

## 状态机

```text
candidate -> confirmed|authority_verified -> approved_for_write
 -> committed -> active_for_purpose -> consumed
active -> corrected|expired|withdrawn|quarantined|deletion_pending
```

同一个属性可有多个 scope/version，但不能用单一 `active` 布尔值吞掉冲突、撤回或物理清除状态。

## 最小可验证场景

构造两个相同 `language=zh-CN` 条目：一条来自用户设置、global scope；一条来自一次项目对话、project/task scope、model_inferred。只有第一条可作为全局偏好；第二条缺 consent/确认时保持 candidate，不能因 confidence 高而提升 authority。

## 适用边界

- C06 负责 Profile Attribute Envelope；C04 的 Claim Envelope 提供通用命题思路，但没有代替画像治理字段。
- 具体存储表、图模型、JSON/RDF 序列化可以不同，语义合同不变。
- C07 决定是否持久化，C09/C13 负责更新删除传播；本页只定义交接字段。
- retention 不等于永久保存期限；无组织政策/法域判断时写 policy ref 或 `unknown`。

## 常见失败与排查

- **只有 key/value**：无法回答主体、来源、用途和时效，降级为不可消费候选。
- **consent=true**：缺 purpose、notice/version、actor 和时间，不能作为可复验证据。
- **confidence 代替 authority**：检查用户/组织 Owner 和 verifier；高分推断仍是推断。
- **版本覆盖旧值**：要求 revision/supersedes 与原来源保留，支持纠正和历史 as-of。
- **删除无 deletion key**：无法定位索引/缓存/派生，类别不得扩大写入。

## 指标与分母

- **信封完整率**：分子为适用字段齐全、引用可解析且相互一致的属性数；eligible denominator 为进入写入评审的属性数。
- **目的可判定率**：分子为实际消费时能解析 purpose、scope、consent status/version 的属性数；eligible denominator 为影响输出的画像属性数。
- **版本可追溯率**：分子为可回到 root source、前后 revision 和决策 receipt 的活动属性数；eligible denominator 为发生过更新的活动属性数；阈值 `calibration_required`。

## 验证清单

- [ ] subject、source、support type、scope、purpose 和 consent 同封。
- [ ] confidence 与 authority 分栏。
- [ ] validity、revision、supersedes、retention 和 deletion key 可解析。
- [ ] candidate/committed/active/consumed/withdrawn 分层。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：对显式/推断的同值属性验证 Envelope 差异。
- [[P4-01-状态记忆与数据|P4]]：以 Profile Attribute Envelope 作为跨产品 canonical contract。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]、[[QB-K08-记忆与状态#Q-K08-006：用户画像怎样做到可同意、可纠正、可撤回？|Q-K08-006]]。

## 权威资料与事实边界

- [W3C DPV 2.3](https://w3id.org/dpv/)（Community Group Final Report，2026-02-25；核验：2026-09-02）：提供 purpose、personal data、processing、entity、legal basis、rights、context 等术语；不是 W3C Standards Track，也不规定本 Envelope。
- [RFC 7643 SCIM](https://www.rfc-editor.org/info/rfc7643)（2015-09；核验：2026-09-02）：其 attribute 定义包含 type、multi-valued、mutability、returned、uniqueness 等特征；不表达本章完整 consent/purpose/provenance。
- [RFC 9557](https://www.rfc-editor.org/info/rfc9557/)（Standards Track，2024-04；核验：2026-09-02）：扩展 RFC 3339 以携带附加时区信息；不定义画像 validity、expiry 或业务“当前”。

## 关联导航

[[K08-C06-N02-主体账号设备家庭员工客户租户代理合并拆分与共享边界|上一页：主体身份]] · [[K08-C06-章节导读|章节导读]] · [[K08-C06-N04-用户明示确认推断行为推断组织权威与证据层级|下一页：证据层级]] · [[K08-C01-N04-记忆信封字段语义与最小数据契约|记忆总信封]] · [[K08-领域地图]]

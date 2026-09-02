---
id: K07-C12-N06
title: 跨系统语义映射、Schema 演进与 Provenance
type: knowledge
domain: K07-工具调用与协议
topic: 数据库、API 与企业系统集成
level: advanced
status: reviewed
aliases:
  - 企业数据语义映射
  - 跨系统 Provenance
tags:
  - agent/integration
  - data/semantics
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 跨系统语义映射、Schema 演进与 Provenance

## 一句话结论

跨系统集成的难点不是 JSON 能否解析，而是字段、标识、单位、枚举、时间与缺失值是否表达同一业务含义；每次转换必须版本化并保留来源，未知映射应隔离而非按名称猜测。

## 语义映射对象

| 维度 | 常见冲突 | 必须记录 |
|---|---|---|
| 标识 | CRM customer_id 与 ERP account_id 并非一一对应 | namespace、映射版本、有效期、置信/审批 |
| 金额/单位 | 元/分、含税/未税、本币/交易币 | value、unit/currency、scale、rounding、as-of rate |
| 时间 | event time、ingest time、时区、业务日 | 原时区、规范值、解析规则、精度 |
| 枚举 | `closed` 在两个系统含义不同 | source enum、domain enum、映射版本、unknown |
| 缺失 | null/absent/empty/zero | 原值状态和目标语义，不静默合并 |
| Schema | 新字段/收紧/rename/类型变化 | source/target schema digest、migration id |

OpenAPI/JSON Schema 校验只能证明实例满足声明的结构约束；它不能证明两个字段单位、口径、标识和用途相同。

## 转换信封

```yaml
source_system: crm-x
source_record_id: crm:customer:123
source_schema: crm-customer-v7
source_version: 881
observed_at: ...
mapping_id: crm-to-domain-v4
target_schema: domain-customer-v3
field_provenance:
  annual_revenue:
    source_path: $.revenue_cents
    transform: cents_to_cny_v2
    source_value_digest: sha256:...
quality_flags: []
```

W3C PROV-O 提供 Entity/Activity/Agent 等 provenance 表达能力；具体字段级映射信封是工程实现，不要求所有系统完整采用 RDF。

## Schema 演进

- 向后可解析不等于向后语义兼容；枚举扩展、默认变化和字段重用也需业务评审。
- 生产同时存在多个版本时，适配器按 source version 选择显式 mapping，不用一个宽松 parser 吞掉差异。
- incompatible event/data schema 使用新 URI/version；消费者先做兼容测试和双读。
- 删除/重命名前统计真实消费者和字段使用，不以代码搜索覆盖动态查询。

## Provenance 与决策

Agent 输出或写入的关键字段能回溯到源系统、记录版本、观察时间、映射版本和必要变换。若来源冲突，保留多源和冲突状态，不用“最新写入”自动裁决。provenance 说明来自哪里，不证明来源真实、正确或被授权。

## 最小可验证场景

CRM 用“万元含税年收入”，ERP 用“分、未税”。适配器错误按元转换会造成万倍偏差。合同测试固定单位、税口径、汇率时点和 rounding；任何未知 currency/enum 进入隔离队列并阻止自动写入。

## 工程契约

- source/target schema、mapping、reference data 和 transform 分别版本化。
- identity crosswalk 不是永久真理，记录来源、有效期和冲突。
- unknown enum/unit/null semantics 返回机器状态，不猜近义词。
- 关键写入保存字段级 provenance 或可重建转换输入。
- 模型生成的映射建议需数据 owner 审核后才能成为生产规则。

## 指标与分母

- **语义映射覆盖率**：分子为全部关键字段均有已批准映射和 provenance 的记录数；分母为进入跨系统转换的记录数。
- **未知映射隔离率**：分子为 unknown enum/unit/id 在副作用前被隔离的 case 数；分母为注入的已确认 unknown case 数；阈值 `calibration_required`。

## 验证清单

- [ ] 标识、单位、货币、时间、枚举、null 分别建模。
- [ ] Schema 可解析未被当成语义正确。
- [ ] mapping 和 reference data 有版本与 owner。
- [ ] provenance 不被写成真实性/授权保证。
- [ ] unknown 映射会隔离而非猜测。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：定义 MappingEnvelope 与字段 provenance。
- [[P3-项目地图|P3]]：在 CRM/ERP 双写场景注入单位、枚举和标识冲突。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-020：协议或供应商迁移时如何设计兼容层、双跑和回退？|Q-K07-020]]。

## 权威资料与事实边界

- [W3C PROV-O](https://www.w3.org/TR/prov-o/)（英文，核验：2026-09-02）：定义 provenance ontology 及 Entity/Activity/Agent 等概念；不证明来源内容正确。
- [JSON Schema Draft 2020-12 Core](https://json-schema.org/draft/2020-12/json-schema-core)（英文，核验：2026-09-02）：定义 schema/dialect/vocabulary；业务单位、标识和枚举映射超出结构校验。
- [CloudEvents 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md)（英文，核验：2026-09-02）：`dataschema` 可标识事件数据 schema，incompatible change 应反映为不同 URI；不定义领域字段映射。

## 关联导航

[[K07-C12-N05-条件写ETag版本幂等与业务Receipt|上一页：条件写]] · [[K07-C12-章节导读|章节导读]] · [[K07-C12-N07-批量分页Rate-Limit与Backpressure|下一页：批量与背压]] · [[K07-C04-N03-实体时间单位与货币语义归一化|语义归一化]] · [[K07-领域地图]]

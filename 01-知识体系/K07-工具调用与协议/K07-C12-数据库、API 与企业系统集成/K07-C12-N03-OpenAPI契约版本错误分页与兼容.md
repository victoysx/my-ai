---
id: K07-C12-N03
title: OpenAPI 契约、版本、错误、分页与兼容
type: knowledge
domain: K07-工具调用与协议
topic: 数据库、API 与企业系统集成
level: advanced
status: reviewed
aliases:
  - 企业 API 契约
  - OpenAPI 适配器兼容
tags:
  - agent/integration
  - api/openapi
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# OpenAPI 契约、版本、错误、分页与兼容

## 一句话结论

OpenAPI 能描述 HTTP 接口形状，但适配器仍要冻结 operation/version/schema、定义业务错误和分页完整性，并用兼容矩阵证明升级可用；文档可解析、HTTP 成功或示例通过都不等于业务语义正确。

## 契约快照

一次适配器调用至少绑定：

```yaml
provider: crm-x
base_url: https://api.example
oas_version: 3.2.0
description_digest: sha256:...
operation_id: listCustomers
api_revision: 2026-08
request_schema: customer-query-v3
response_schema: customer-page-v4
error_contract: problem-v2
pagination_contract: cursor-v2
adapter_version: crm-adapter-7
```

OpenAPI 3.2.0 于 2025-09-19 发布，是当前已核验的 published version。生产必须固定具体版本/摘要，而不是运行时盲跟 `latest`。

## 五类契约

| 契约 | 必须回答 | 失败信号 |
|---|---|---|
| 请求 | path/query/header/body 怎样序列化，空值/默认是什么 | 结构合法但业务含义错 |
| 响应 | 状态、content-type、schema、缺字段如何处理 | 2xx body 与 schema/业务状态冲突 |
| 错误 | 协议/认证/限流/业务拒绝/unknown 如何机器区分 | 只解析自然语言 message |
| 分页 | cursor/offset、排序、快照、终止和重复如何定义 | `next` 未耗尽却宣称全量 |
| 兼容 | 新增/删除/收紧/枚举扩展对旧调用方影响 | parser 接受但语义漂移 |

RFC 9457 可表达 HTTP API problem details，但 problem `type/status/detail` 仍须映射成稳定领域错误，且不得把含敏感信息的供应商 detail 原样交给模型或用户。

## 版本与兼容策略

- 冻结供应商描述摘要与 adapter 映射版本；发现漂移先隔离。
- 对 unknown 字段默认保留/忽略策略要契约化，不能把新增字段自动当错误或自动进入决策。
- 枚举新增、默认变化、字段语义重用、分页排序变化即使 schema 仍可解析，也可能是业务 breaking change。
- 迁移采用录制响应回放、consumer contract、双读/影子比较和明确回退，不用“线上试一下”验证。

## 分页完整性

适配器结果应返回 `items/page_cursor/next_cursor/snapshot_or_as_of/complete/truncation_reason/source_count_hint`。只有到达协议定义结束条件、所有页成功、去重和快照规则满足时才能 `complete=true`；供应商不给快照时明确可能漂移。

## 最小可验证场景

CRM v2 给客户状态增加 `suspended`。JSON parser 仍能读取字符串，但旧适配器把未知状态当 `active` 会错误跟进。合同测试必须让 unknown enum 返回 `unsupported_mapping`，双跑确认新映射后再切换。

## 工程契约

- HTTP 状态、响应 schema 和领域业务结果三层分开。
- 2xx/202 不能自动标业务成功；需要业务状态/receipt。
- 游标、排序、filter、snapshot 与身份/租户绑定，不能跨查询复用。
- OpenAPI 安全 scheme 是接口描述，不是运行时授权证明。
- 所有供应商能力声明都由实际版本/测试验证，不外推其他供应商。

## 指标与分母

- **契约符合率**：分子为请求/响应/错误/分页均符合冻结合同的调用数；分母为获得可解析供应商响应的调用数；按 operation、API/adapter version 分层。
- **语义兼容逃逸率**：分子为 schema 校验通过但领域 oracle 判错的升级 case 数；分母为合同升级 case 数；阈值 `calibration_required`。

## 验证清单

- [ ] 固定具体 OpenAPI/API/适配器版本和摘要。
- [ ] 错误、分页和兼容不是只靠 schema parser。
- [ ] unknown enum/default/排序变化进入语义测试。
- [ ] 分页未完成不得总结全量。
- [ ] HTTP 成功不等于业务成功。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：生成 adapter skeleton 后补齐错误/分页/业务映射。
- [[P1-05-测试与评测|P1 测试]]：旧/新描述、录制响应、unknown enum 和分页漂移回归。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-012：Tool Schema 演进时如何兼容旧会话和旧调用方？|Q-K07-012]]、[[QB-K07-工具调用与协议#Q-K07-020：协议或供应商迁移时如何设计兼容层、双跑和回退？|Q-K07-020]]。

## 权威资料与事实边界

- [OpenAPI Specification 3.2.0](https://spec.openapis.org/oas/v3.2.0.html)（英文，核验：2026-09-02）：2025-09-19 published version，定义 operations、parameters、responses、callbacks、Schema/security descriptions 等；不保证描述与服务实现一致。
- [JSON Schema Draft 2020-12 Core](https://json-schema.org/draft/2020-12/json-schema-core)（英文，核验：2026-09-02）：定义 JSON Schema core 与 dialect/vocabulary 机制；可验证结构不等于业务语义正确。
- [RFC 9457 Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)（英文，核验：2026-09-02）：定义 problem details 格式；供应商字段到领域错误的映射仍由适配器负责。

## 关联导航

[[K07-C12-N02-用户委托服务身份与主体租户用途传播|上一页：身份传播]] · [[K07-C12-章节导读|章节导读]] · [[K07-C12-N04-数据库只读参数化快照权限与资源预算|下一页：数据库读取]] · [[K07-C02-章节导读|Tool Schema]] · [[K07-领域地图]]

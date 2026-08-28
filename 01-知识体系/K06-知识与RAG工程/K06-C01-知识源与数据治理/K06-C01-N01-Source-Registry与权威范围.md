---
id: K06-C01-N01
title: Source Registry 与权威范围
type: knowledge
domain: K06-知识与RAG工程
topic: 知识源与数据治理
level: advanced
status: reviewed
aliases:
  - 知识源注册表与权威边界
  - Source Registry
tags:
  - agent/rag/governance
  - data/catalog/authority
  - knowledge/source-registry
created: 2026-08-28
updated: 2026-08-28
---

# Source Registry 与权威范围

## 一句话结论

Source Registry 的核心不是“列出抓过哪些 URL”，而是为每个可进入知识链路的来源绑定责任人、权利状态、权威主题、ACL、版本和有效时间，让系统能回答“这份内容可否用于这个主体、这个问题和这个时点”。

## 前置知识

- 理解 RAG 的摄取、chunk、embedding、检索、重排与引用链路。
- 能区分数据集、文档、文档版本和索引副本。
- 知道 ACL 是访问决策输入，不是文档里的自然语言提示。
- 建议先读 [[K06-C01-章节导读|知识源与数据治理章节导读]]。

## 本页要解决的问题

1. 一个来源进入生产索引前，最少登记哪些事实？
2. “权威来源”到底对什么主题、组织、地区和时间成立？
3. 来源相关但不权威、可抓取但不可使用时，系统如何避免混用？

## 准确定义与术语

| 术语 | 定义 | 常见误判 |
|---|---|---|
| Source | 产生或托管知识对象的责任边界，如 HR 制度库、产品手册站点、工单系统 | 把每个 URL 都当独立来源 |
| Source Registry | 保存来源身份、owner、使用条件、权威范围和生命周期状态的控制面记录 | 只做一个爬虫配置表 |
| 权威范围 | 来源有资格作为裁决依据的主题、主体、地域、语言、业务单元与时间区间 | “官网内容对所有问题都权威” |
| 相关性 | 内容对当前问题是否有帮助，由查询和排序上下文决定 | 相关就等于可信或获许可 |
| 抓取能力 | 技术上能否访问、解析并保存内容 | HTTP 200 就等于可使用 |
| 使用许可 | 当前用途是否具有合同、许可、同意或其他已确认依据 | 公开可见就默认授权 |
| ACL | 哪个主体可读取哪个对象或字段的策略结果 | 生成后再让模型自觉删掉 |
| 有效时间 | 事实对业务世界成立的区间 | 用抓取时间代替政策生效时间 |

> [!warning] 六个维度必须正交
> 抓得到、准许使用、具有权威性、与问题相关、调用者有权限、在当前时点有效，是六个不同判断；任何一个 `true` 都不能推出其他维度为 `true`。

## 核心机制

### 1. 以来源身份而不是连接地址建模

同一来源可以有 API、网页和文件导出三种 distribution。Registry 给来源稳定 `source_id`，给每次可审计发布生成 `source_version_id`；URL 变化不应自动生成新的责任主体。

### 2. 权威范围是可判定谓词

建议把范围表达为：

$$
authoritative(source, topic, subject, region, t)=scope\_match \land valid\_at(t) \land status=approved
$$

这只是工程判定模型，不是法律或业务权威的自动结论。`scope_match` 必须来自已确认 owner/治理决策，不能由 embedding 相似度生成。

### 3. 控制面与数据面分离

- 控制面管理 source、owner、许可引用、权威范围、ACL 模板与生命周期。
- 数据面保存原文、chunk、vector、摘要和引用。
- 数据面对象必须携带 registry 版本或不可变快照引用；查询不能只读取“当前配置”后假装历史运行可复现。

### 4. 冲突不靠静态优先级吞掉

候选来源可以按主题声明 `authoritative > official-reference > community > unknown`，但当两个同级权威来源冲突时，应进入显式冲突集合，展示版本、有效时间和责任人，而不是让重排分数静默裁决事实。

## 状态、数据结构与接口

### 来源状态机

`discovered → registered → ownership_verified → scope_approved → active → suspended|retired`

- `registered` 只说明有记录，不代表可摄取。
- `active` 仍需在每次处理时检查许可、ACL 与有效时间。
- `suspended` 禁止新增消费；已有派生物按策略隔离或失效。

### 最小数据结构

```yaml
source_id: src_hr_policy
display_name: 人力资源制度库
owner_id: team_hr_policy
distributions:
  - kind: sharepoint
    locator: sp://hr/policies
authority_scope:
  topics: [leave, attendance]
  subjects: [cn_employees]
  regions: [CN]
rights_ref: rights-2026-014
acl_policy_ref: acl-hr-employee-v4
valid_time_policy: document_declared
registry_version: 17
status: active
```

### 接口边界

```text
POST /source-registry/sources        # 创建草稿，不自动激活
POST /source-registry/{id}/approve  # 绑定审批证据与 scope
GET  /source-registry/{id}?at=t     # 读取指定时点快照
POST /admission/check               # 返回 allow/quarantine/deny + reason_code
```

接口响应必须返回 `decision_id`、`registry_version`、`matched_scope` 和 `reason_code`。RAG worker 只消费 `allow`，不得把超时当默认允许。

## 可复现企业 Agent 示例

### 场景：员工询问“上海办公室 2026 年陪产假是多少天？”

准备三份 fixture：

1. `HR-POLICY-CN-v5.pdf`：owner 为 HR，范围为中国员工，`valid_from=2026-01-01`。
2. `HR-POLICY-CN-v4.pdf`：同一政策旧版，`valid_to=2025-12-31`。
3. `team-blog.md`：相关但 authority tier 为 `community`，没有制度裁决权。

固定测试时点 `2026-08-28T10:00:00+08:00`，查询主体为 `employee_cn`。预期可复核结果：v5 进入权威候选；v4 因有效时间不匹配被过滤；博客可作为解释性候选但不能覆盖制度数值。将时点改为 `2025-08-28` 后，v4 应重新成为有效版本。

该 fixture 只验证规则和 trace，不声称任何真实企业政策内容或效果。

## 工程契约

- **输入契约：** 每个 source 至少提供 owner、rights reference、authority scope、ACL policy、version policy 和生命周期状态。
- **输出契约：** 每个 admission decision 返回不可变 registry 快照、匹配范围与拒绝原因。
- **继承不变量：** chunk、vector、cache、summary、citation 不得扩大 source 的权威范围或可见主体集合。
- **默认行为：** owner、许可或范围未知时进入 `quarantined`，不能用 `unknown` 冒充低置信度 `allow`。
- **审计要求：** 答案引用可反查 `source_id/source_version_id/registry_version`。

## 边界与权衡

- Registry 能记录业务确认的权威范围，但不能替业务 owner 或法务决定谁有权授权。
- 细粒度 scope 降低误用，却增加维护和查询判定成本；应从高风险主题开始分层，而非一次穷举全部分类。
- 高相关低权威内容可帮助导航或形成待核查线索，但不能自动进入事实裁决分支。
- 集中 registry 便于一致治理；领域自治更贴近语义。常见折中是中心 schema + 领域 owner 审批。

## 失败诊断

| 失败 | 可观察证据 | 判定 | 处置 |
|---|---|---|---|
| 搜到旧制度 | trace 显示旧版 `valid_to` 已过 | 查询未应用有效时间谓词 | 隔离该索引快照并重放过滤 |
| 博客覆盖正式制度 | 候选来源 tier 与答案引用不一致 | 权威范围被排序分数替代 | 将 authority 设为硬门控或冲突提示 |
| 新来源直接入库 | 无 `decision_id` 但产生 vector | worker 绕过 admission API | 拒绝提交并补审计告警 |
| 权限正常但内容串组织 | source scope 的 subject 不匹配 | ACL 只判读权限，未判权威主体 | 同时执行 ACL 与 scope 谓词 |
| owner 离职后无人维护 | registry review 逾期且 owner 无效 | 责任链失效 | suspend 来源并升级领域负责人 |

## 指标与分母

- **Registry 完整率（比例）：** 分子为 owner、rights reference、authority scope、ACL policy、版本和有效时间策略均齐全的来源版本数；eligible denominator 为观察窗内提交准入审核的唯一来源版本数；重复重试按 `source_id+version` 去重，测试 fixture 排除；零分母记 `not_applicable`。
- **权威范围命中可解释率（比例）：** 分子为 admission 结果可返回具名 scope 规则与 registry 版本的允许决策数；eligible denominator 为因权威范围进入判定器的允许决策数；仅排除明确不要求权威裁决的导航型查询；零分母记 `not_applicable`。
- **待审来源年龄（非比例）：** eligible sample 为状态仍是 `registered` 或 `ownership_verified` 且拥有创建时间的来源；从创建时间量到快照时点，报告 P50/P95 和最大值，单位小时；已关闭记录不混入当前积压。

## 验证清单

- [ ] 每个生产 chunk 都能回到唯一 source version。
- [ ] admission 超时默认 quarantine/deny，不是 allow。
- [ ] 同一查询在不同 `at` 时点能复现不同有效版本。
- [ ] 相关性排序不会提升来源的 authority tier。
- [ ] ACL、authority scope 与 valid time 均出现在 trace 中。
- [ ] owner 失效与 review 逾期有监控和升级路径。

## P0–P4 项目映射（建议）

| 阶段 | 本页交付 | 验收证据 |
|---|---|---|
| P0 | 定义来源身份、六维边界和 reason code | schema 评审记录与三类反例 |
| P1 | 建立最小 registry 与人工审批 | source 快照、审批回执 |
| P2 | admission API 接入摄取 worker | 绕过测试与 fail-closed trace |
| P3 | 权威范围、ACL、有效时间进入在线检索 | 时点回放与跨主体负例 |
| P4 | owner 复核、冲突升级和运营 SLO | 积压年龄与复核审计报表 |

## 面试追问

### 1. 为什么 source registry 不能只记录 URL 和抓取时间？

- **回答主线：** URL 是 distribution，不是责任主体；抓取时间不是事实有效时间；还缺 owner、许可、authority scope、ACL 与删除责任。
- **失分点：** 只回答“为了方便管理”，没有说明错误版本、越权和不可追溯的具体风险。

### 2. 权威性和相关性冲突时如何排序？

- **回答主线：** 先按权限、许可、有效时间和权威范围做硬过滤，再在允许集合内做相关性排序；低权威内容只能作为线索或显式附注。
- **失分点：** 用 embedding 分数直接推导“更可信”。

### 3. 如何让历史答案可复现？

- **回答主线：** 固定 source version、registry snapshot、策略版本、查询时点和候选 trace，引用回到不可变原文片段。
- **失分点：** 只保存最终答案，没有保存当时的控制面决策。

## 权威资料与事实边界

- [W3C DCAT 3](https://www.w3.org/TR/vocab-dcat-3/)（英文，核验：2026-08-28）：规范提供 catalog、dataset、distribution、版本关系等标准语义。本文将其映射到企业 RAG registry 是工程外推，DCAT 不替企业决定 owner 或权威范围。
- [W3C PROV Overview](https://www.w3.org/TR/prov-overview/)（英文，核验：2026-08-28）：PROV 家族定义 Entity、Activity、Agent 等 provenance 表达。本文的 admission 状态机和字段不是 W3C 强制 schema。
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)（英文，核验：2026-08-28）：AI RMF 是自愿、非行业特定的风险管理框架。本文的 registry 门禁是实现建议，不等同于 NIST 认证或合规结论。

## 关联导航

[[K06-C01-章节导读|上级：知识源与数据治理]] · [[K06-C01-N02-许可同意与知识准入|下一页：许可、同意与知识准入]] · [[K06-C02-章节导读|后续章节：文档解析]] · [[K14-领域地图|跨域：安全权限与治理]]

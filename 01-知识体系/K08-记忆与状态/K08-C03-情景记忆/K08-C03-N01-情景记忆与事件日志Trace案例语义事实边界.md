---
id: K08-C03-N01
title: 情景记忆与事件、日志、Trace、案例、语义事实边界
type: knowledge
domain: K08-记忆与状态
topic: 情景记忆
level: advanced
status: reviewed
aliases:
  - Episodic Memory Boundary
  - Episode versus Log Trace Case
tags:
  - agent/memory
  - memory/episodic
  - observability/provenance
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 情景记忆与事件、日志、Trace、案例、语义事实边界

## 一句话结论

情景记忆是经准入、面向未来先例使用的“主体—场景—时间—动作—结果—证据”对象；事件、日志、Trace 和案例是候选来源或展示形式，语义事实是可复用命题，任何一方都不会因存储或可检索自动变成 episode。

## 六类对象

| 对象 | 首要问题 | Owner | 是否自动是情景记忆 |
|---|---|---|---|
| 原始事件 | 某时点/区间发生了什么 | 事件生产者/业务系统 | 否，是来源 |
| 日志/归档 | 系统记录了什么、如何诊断/取证 | 观测/审计/归档系统 | 否，`log/archive != episodic memory` |
| Trace/Span | 一次请求/操作经过哪些单元 | 观测系统 | 否，是执行路径证据 |
| 案例/工单 | 人工如何组织问题与处置 | 案例管理系统 | 否，可能混合事件、结论和程序 |
| 情景记忆 | 哪个带情境先例可能帮助未来任务 | 记忆服务/业务 Owner | 是，但仍需读时授权与兼容检查 |
| 语义事实 | 某命题在哪个范围/时段成立 | 命题/业务权威 Owner | 否，归 [[K08-C04-章节导读|C04]] |

日志条数多不代表 episode 多；一个 episode 可引用多条日志/Span，也可能只引用一个经核验的业务事件。反过来，一条日志不能单独证明完整 actor、场景、终态或因果。

## 判定函数

```text
episode_candidate(x) =
  future_precedent_use_defined(x)
  ∧ subject_and_scene_bound(x)
  ∧ event_boundary_defined(x)
  ∧ action_outcome_separated(x)
  ∧ provenance_resolvable(x)

committed_episode(x) =
  episode_candidate(x)
  ∧ C07_policy_permitted(x)
  ∧ commit_receipt_exists(x)
```

第二个函数只是接口说明；本页不实现 C07 的写入策略。

## Episode 与语义/程序对象

一次证书过期故障可以产生三个不同候选：

- episode：“服务 A v4 在某时段因观测到的证书失效而报警，轮换证书后健康检查恢复”；
- semantic candidate：“服务 A 当前证书到期日为 X”（需权威系统/valid time）；
- procedural candidate：“遇到同类报警先检查证书链，再决定是否轮换”（需多证据、评测、审批和发布）。

它们引用同一来源不会变成三份独立证据。一次成功/失败也不能自动升级为通用事实或策略。

## 最小可验证场景

输入包括：报警日志、三段 Trace、部署版本、工具 timeout、人工确认“已恢复”和模型反思“根因是证书”。合格输出应：

1. 保留所有来源引用；
2. 把 timeout 后动作状态标 unknown，直到人工/权威健康检查确认；
3. 将模型反思标 `model_inferred`，不是 evidence；
4. episode 描述只覆盖该服务、版本、时间和处置；
5. 任何通用 lesson 仅输出候选。

## 硬边界

- `log/archive != episodic memory`。
- `trace complete` 不等于业务 outcome 成功。
- `模型反思 != evidence`；它只能引用 evidence 并提出 hypothesis。
- 事件发生只证明被记录的时序事实，不证明事件间因果。
- 案例文档可能是派生摘要，必须链接原始事件/receipt。
- episode 召回命中不证明当前主体、版本、环境和前置条件兼容。

## 工程契约

episode 只保存必要的结构化内容和来源指针；原始日志、Trace、工单、业务事件保持自己的 Owner、保留和删除规则。Episode 的 `source_refs` 记录对象 ID、版本、digest 和可访问性状态，不能把全文复制后切断 provenance。

## 常见失败与排查

- **日志全文向量化即“情景记忆”**：查是否有 episode boundary、future use 和 C07 receipt。
- **Trace status=OK 即业务成功**：查外部业务 postcondition/receipt。
- **工单结论当原始证据**：沿 derived_from 回到日志/业务状态/人工确认。
- **旧 episode 冒充当前事实**：检查其 event time 和当前权威状态，转到 C04/C09。
- **多种视图算多源**：按 root source 去重派生链。

## 指标与分母

- **对象误分类率**：分子为日志、Trace、案例或语义命题被直接作为 committed episode 的对象数；分母为完成对象类型裁决的候选数；按来源类型分层。
- **来源可解析率**：分子为全部必要 source ref 可解析到版本/digest/Owner 的 episode 数；分母为进入 C07 策略门的 episode candidate 数；零分母 `not_applicable`。
- **单例错误提升数**：一次 episode 未经独立证据/门禁被消费为语义事实或正式程序的独立事件数。

## 验证清单

- [ ] 能分别指出事件、日志、Trace、案例、episode 和语义命题的 Owner。
- [ ] Episode 有未来先例用途、边界、动作/结果和来源。
- [ ] 模型反思、案例摘要和 Trace status 不冒充业务证据。
- [ ] Episode 与其派生语义/程序候选通过关系连接。
- [ ] 单例不被写成通用规律。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：把同一故障轨迹拆成原始信号、episode、semantic/procedural candidates。
- [[OC-P0-03-项目总览|OpenClaw 案例]]：观察自动化恢复轨迹，仅作为冻结项目版本证据。
- 面试题：[[QB-K08-记忆与状态#Q-K08-003：什么信息值得写入长期记忆？|Q-K08-003]]。

## 权威资料与事实边界

- [Tulving, Episodic and Semantic Memory](https://doi.org/10.1016/S0079-7421(08)60453-5)（1972；核验：2026-09-02）：支撑人类 episodic/semantic 区分的术语背景；不直接定义 Agent episode。
- [OpenTelemetry Signals](https://opentelemetry.io/docs/concepts/signals/)（官方文档；核验：2026-09-02）：支撑 Logs、Traces 等观测信号的用途区分；观测信号不是记忆准入或业务真实性保证。
- [W3C PROV-DM](https://www.w3.org/TR/prov-dm/)（2013-04-30 Recommendation；核验：2026-09-02）：支撑 provenance 的 Entity/Activity/Agent 与派生关系；不证明来源内容真实。

## 关联导航

[[K08-C03-章节导读|章节导读]] · [[K08-C01-N02-四类记忆分类轴复合对象与认知类比|四类分类]] · [[K08-C03-N02-Episode身份主体场景边界时间与时态|下一页：Episode 身份与边界]] · [[K08-C04-章节导读|语义记忆]] · [[K08-领域地图]]

---
id: K08-C06-N07
title: Global、Workspace、Project、Task、Channel 范围覆盖与冲突
type: knowledge
domain: K08-记忆与状态
topic: 用户画像
level: advanced
status: reviewed
aliases:
  - Profile Scope Resolution
  - 画像范围覆盖
tags:
  - agent/memory
  - memory/profile
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Global、Workspace、Project、Task、Channel 范围覆盖与冲突

## 一句话结论

画像“覆盖”应是查询时选择最具体且兼容的独立声明，不是子范围回写父范围：project/task/channel 的临时偏好只能影响其绑定上下文，不能静默改写 global 事实。

## 范围对象与用途

| scope | 典型生命周期 | 示例 | 不应承担 |
|---|---|---|---|
| global | 跨工作区、长期 | 用户全局语言偏好 | 租户业务属性 |
| workspace | 团队/租户空间 | 工作区术语和格式 | 个人私有偏好的全局改写 |
| project | 项目阶段 | 本项目回答采用 RFC 风格 | 其他项目默认值 |
| task | 单任务 | 本次只输出表格 | 跨任务持久化 |
| channel | 会话/渠道 | 语音渠道用短句 | 用户所有渠道偏好 |

这些层级是本知识库的工程设计，不是 DPV、OIDC 或 RFC 规定的统一优先级。

## 解析算法

```text
1. hard filter: subject + tenant + purpose + permission + validity
2. collect compatible declarations for requested predicate
3. distinguish exact scope, inherited scope, explicit override, exception
4. choose most specific compatible declaration by documented policy
5. if same specificity conflicts -> conflict/unknown, never last-write-wins
6. emit selected attribute id + rejected candidates + policy version
```

“更具体优先”只适用于语义兼容的偏好。例如 project 中“用英文写代码注释”不能覆盖 global 的“回答优先中文”，因为 predicate/qualifier 不同。

## 覆盖、冲突与提升

- `override`：子范围创建新的 versioned attribute，引用被覆盖的父声明，但不修改它。
- `exception`：只对指定 purpose/action 有效，退出上下文即失效。
- `conflict`：相同 subject/predicate/scope/valid time 出现不兼容值，保持 conflict set。
- `unset`：没有声明，可以使用产品默认但必须标记 default 来源。
- `unknown`：上下文/身份/有效性不足，不能把默认值伪装成用户偏好。
- `promotion`：把 project 偏好提升为 global 必须产生新候选、展示差异并由用户确认。

## 最小可验证场景

用户 global 偏好为中文；项目 A 显式要求英文交付；当前 task 要求代码注释英文、解释中文。解析结果应保留三个独立属性并按 predicate/scope 渲染。项目结束后 global 中文仍然有效，项目 A 的 override 不影响项目 B。

## 适用边界

- 本页不实现 C09 的跨来源冲突、遗忘与删除传播。
- task/channel 临时状态首先属于 C02 工作记忆；只有满足 C07 写入策略才可能成为持久画像候选。
- workspace 属性可能属于组织配置而非用户画像，必须按 N01 对象 Owner 分开。
- 范围优先级不得绕过 N05 purpose/consent 或 N06 敏感门。

## 常见失败与排查

- **把所有字段铺平成一行**：保存 scope_ref、predicate、qualifier 和继承关系。
- **子范围更新父记录**：检查 event log，override 应有独立 attribute id/version。
- **last-write-wins**：构造同时写入相反偏好，系统应返回 conflict/unknown。
- **项目临时要求被长期学习**：核验 task end 后写入候选门和确认 receipt。
- **默认配置冒充用户偏好**：输出 source=`system_default`，不得写 `user_stated`。

## 指标与分母

- **跨范围污染率**：分子为子范围声明改变非目标范围输出的 case 数；eligible denominator 为冻结 override case 数。
- **解析可解释率**：分子为可返回选中/排除属性及原因的消费数；eligible denominator 为发生多范围竞争的消费数。
- **冲突静默覆盖率**：分子为同层冲突被 last-write-wins 消解的 case 数；eligible denominator 为同层冲突 case 数；阈值 `calibration_required`。

## 验证清单

- [ ] scope 是版本化属性字段，不靠表名推断。
- [ ] override 不改写父范围事实，promotion 需要新候选与确认。
- [ ] 先做授权/有效性 hard filter，再做具体性解析。
- [ ] 同层冲突保持 conflict/unknown。

## 项目与面试映射

- [[P4-01-状态记忆与数据|P4]]：实现 scope resolver，并用跨项目回归证明无污染。
- [[OC-P2-PA-项目总览|OpenClaw 项目案例]]：展示 workspace/project/channel 映射假设，不能把案例层级当通用标准。
- 面试题：[[QB-K08-记忆与状态#Q-K08-006：用户画像怎样做到可同意、可纠正、可撤回？|Q-K08-006]]、[[QB-K08-记忆与状态#Q-K08-005：过期与冲突记忆如何更新而不静默覆盖？|Q-K08-005]]。

## 权威资料与事实边界

- [W3C Data Privacy Vocabulary 2.3](https://w3id.org/dpv/)（Community Group Final Report，2026-02-25；核验：2026-09-02）：其 Context、Purpose、Scope 等概念可用于表达处理上下文；本页五级层次和解析顺序是工程设计，并非 DPV 规范要求。
- [RFC 7643: SCIM Core Schema](https://www.rfc-editor.org/rfc/rfc7643)（Standards Track，2015-09；核验：2026-09-02）：展示 schema extension、service-provider identifier 等互操作模式；不定义 Agent 画像 scope 优先级。
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)（Errata 2 Final，2023-12-15；核验：2026-09-02）：issuer+subject 约束身份命名空间；不定义画像继承或覆盖语义。

## 关联导航

[[K08-C06-N06-敏感受保护高影响属性禁止推断与严格候选门|上一页：敏感属性门]] · [[K08-C06-章节导读|章节导读]] · [[K08-C06-N08-Validity-Expiry-Refresh-Correction-Version-Supersession与Unknown|下一页：时间与版本]] · [[K08-C02-章节导读|工作记忆]] · [[K08-领域地图]]

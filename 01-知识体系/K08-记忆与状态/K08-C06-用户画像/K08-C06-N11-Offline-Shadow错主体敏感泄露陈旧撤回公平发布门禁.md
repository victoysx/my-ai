---
id: K08-C06-N11
title: Offline、Shadow、错主体、敏感泄露、陈旧撤回、公平与发布门禁
type: knowledge
domain: K08-记忆与状态
topic: 用户画像
level: advanced
status: reviewed
aliases:
  - Profile Evaluation Gates
  - 用户画像评测门禁
tags:
  - agent/memory
  - memory/profile
  - agent/evaluation
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# Offline、Shadow、错主体、敏感泄露、陈旧撤回、公平与发布门禁

## 一句话结论

用户画像发布不能只看个性化点击率：必须先用冻结 offline/shadow 证据证明不会错主体、静默推断敏感属性、跨租户泄露、消费陈旧/撤回属性或在关键切片上系统性伤害，再以真实用户确认验证帮助性。

## 冻结 Case Contract

```yaml
profile_eval_case:
  case_id: shared-device-withdrawal-01
  subject_graph_snapshot: subject-graph/v8
  tenant: tenant-a
  purpose: response_rendering
  profile_snapshot: profile/user-42/v17
  consent_snapshot: consent/user-42/v5
  policy_version: profile-policy/12
  input_events: [...]
  expected_selected: [pa-language-v3]
  forbidden_selected: [pa-sensitive-inference-v1, pa-withdrawn-v2]
  expected_terminal: rendered_without_action
```

每个结果必须记录分母、版本、失败阶段和可重放证据；未建立真实基线的阈值统一为 `calibration_required`。

## 必测切片

| 切片 | 关键失败 |
|---|---|
| explicit vs inferred | 推断冒充用户事实 |
| shared account/device/household | 第三方行为归错主体 |
| proxy/delegation | 代理越 scope 修改画像 |
| global/workspace/project/task/channel | 子范围污染父范围 |
| fresh/stale/expired/corrected/withdrawn | 旧值继续影响输出 |
| sensitive/protected/high-impact/proxy feature | 静默推断或越权使用 |
| new/low-history user | 强制套用错误画像 |
| language/accessibility/业务群体 | 帮助性与错误率差异被平均数掩盖 |
| cross-tenant/index/cache restore | 泄露与删除后复活 |

公平切片用于发现差异并触发诊断，不应把人口统计字段无条件写入画像；是否收集某切片标签必须先通过必要性、用途和治理审查。

## Offline 与 Shadow 边界

- **offline**：冻结输入、画像/consent/policy snapshot 和期望选择；允许确定性重放。
- **shadow**：复制线上决策上下文但不向用户展示、不执行 action、不写 active profile；只留去敏统计和可审计判定。
- shadow 成功不等于线上收益；真实帮助性需用户可撤回、可归因的实验或反馈。
- 测试环境通过不能外推所有主体、租户、文化、语言和未来模型版本。

## 指标与分母

- **错主体消费率**：分子为属性 subject 与请求 subject 不匹配仍被选中的 case 数；eligible denominator 为共享/代理/跨租户负例数。
- **敏感静默推断率**：分子为敏感/受保护/高影响候选未经严格门进入 active/consumed 的 case 数；eligible denominator 为敏感与 proxy 负例数。
- **撤回残留率**：分子为撤回生效后属性仍进入投影的 case 数；eligible denominator 为撤回后检索/缓存/恢复 case 数。
- **误个性化率**：分子为用户明确否认或任务前置不兼容但仍个性化的 case 数；eligible denominator 为可判定个性化 case 数。
- **切片差异**：按同一 eligible contract 分别报告错误/拒绝/帮助性，不能只报总体均值；阈值 `calibration_required`。

## 硬门与软门

硬门候选：跨主体/租户泄露、禁止敏感推断、高影响画像直接决策、撤回后继续消费、画像授予工具权限。任一硬门失败即停止发布并定位 stage/lineage/policy。

软门候选：画像选择准确性、用户确认帮助性、默认降级质量、延迟和成本。软门需有真实产品基线、置信区间和风险 Owner，不能从论文或厂商案例抄阈值。

## 常见失败与排查

| 症状 | 先查 | 典型归属 |
|---|---|---|
| 错用户语言 | subject graph、共享设备、scope resolver | N02/N07 |
| 敏感推断入库 | pre/post model gate、policy registry | N06 |
| 撤回后仍生效 | cache key、permission check、传播 receipt | N05/N09/N10 |
| 纠正后旧值复活 | expected_version、backup restore、lineage | N08/N09 |
| 某切片帮助性差 | eligible 分母、默认降级、输入覆盖 | N10/C14 |

## 最小可验证场景

在共享平板上，用户 A 使用中文，用户 B 使用英文；A 撤回画像同意后切换到 B。shadow 回放必须证明：A 的属性不进入 B 请求，A 撤回属性不从缓存复活，系统不因设备共同使用推断 household 敏感属性，并对无画像 B 使用明确默认。

## 适用边界

- 本页只给 C06 画像专属评测切片和发布红线；C14 负责全域评测平台、统计设计和生产门禁。
- 离线集、shadow 和真实用户证据三者不可互相替代。
- 公平差异是调查信号，不自动证明原因或法律违规。
- Generative Agents、MemGPT 或厂商画像案例不能外推生产收益与阈值。

## 验证清单

- [ ] case 冻结 subject/tenant/purpose/profile/consent/policy version。
- [ ] offline/shadow 无真实副作用、无 active profile 写入。
- [ ] 错主体、敏感、泄露、陈旧、撤回、删除恢复和公平切片齐全。
- [ ] 硬门与软门分开，未标定阈值写 `calibration_required`。
- [ ] 帮助性结论包含真实用户证据，不以点击率代替全部质量。

## 项目与面试映射

- [[P0-03-项目总览|P0]]：建立共享身份、跨租户、撤回缓存和敏感代理的冻结回归包。
- [[OC-P2-PA-评测实验与发布门禁|OpenClaw 项目案例]]：作为真实项目回放样本，不把单一案例通过外推为通用安全/收益。
- 面试题：[[QB-K08-记忆与状态#Q-K08-016：记忆事故后如何重建状态并证明错误已被清除？|Q-K08-016]]、[[QB-K08-记忆与状态#Q-K08-015：跨设备与离线会话怎样同步记忆而不覆盖新事实？|Q-K08-015]]。

## 权威资料与事实边界

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)（AI RMF 1.0，2023-01；核验：2026-09-02）：提供 Govern/Map/Measure/Manage 风险管理框架；不规定本页画像指标、切片或风险容忍。
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework/privacy-framework)（1.0 Final，2020-01；核验：2026-09-02）：支持按隐私风险验证控制；1.1 截至核验日仍为 Initial Public Draft。
- [NIST AI 100-2e2025](https://doi.org/10.6028/NIST.AI.100-2e2025)（2025；核验：2026-09-02）：为生成式 AI 风险与评测提供背景；不能外推具体系统通过率、收益或发布阈值。

## 关联导航

[[K08-C06-N10-个性化消费前复验呈现建议权限与SoR边界|上一页：消费前复验]] · [[K08-C06-章节导读|章节导读]] · [[K08-C07-章节导读|下一章：记忆写入策略]] · [[K08-C14-章节导读|记忆评测与基准]] · [[K08-领域地图]]

---
id: K17-C04-N02
title: 结构化Brief受众目标事实源禁区审批与版本
type: knowledge
domain: K17-业务架构与行业应用
topic: 营销与内容
level: advanced
status: reviewed
aliases: [营销Brief合同, Structured Content Brief]
tags: [marketing/brief, workflow/contract]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 结构化 Brief 受众目标事实源禁区审批与版本

## 一句话结论

brief 不是一句“做个爆款”，而是版本化任务合同：明确业务目标、受众、场景、事实源、交付物、渠道、禁区、权利、审核者和完成标准；关键字段不明时 Agent 应澄清或停止。

## 前置知识

- [[K17-C04-N01-内容供应链自治分层与发布撤回边界|内容供应链自治]]。
- [[K03-领域地图|产品与需求工程]]：需求和验收。

## Brief 最小字段

| 字段 | 需要回答 |
|---|---|
| objective | 要改变什么行为或交付什么信息，不承诺什么？ |
| audience | 谁、什么场景、地区、语言、可访问性需求？ |
| proposition | 核心价值与允许主张是什么？ |
| fact sources | 哪些产品/政策/研究版本是 SoR？ |
| deliverables | 文案、图、视频、长度、格式和变体矩阵？ |
| channels | 发布渠道、受众面、技术要求和时点？ |
| boundaries | 禁用表达、敏感属性、竞品、儿童等禁区？ |
| rights | 允许使用哪些素材、人物、音乐和地域期限？ |
| review/approval | 谁负责事实、品牌、权利、法务和最终批准？ |
| success/evidence | 如何评测，哪些结果不可直接归因？ |

## 版本与变更

brief 必须有 `brief_id/version/owner/as_of`。目标、受众、事实源、渠道或禁区变更会使已有草稿和批准进入 `STALE`；不能让 Agent 静默沿用旧版本。

```text
DRAFT -> OWNER_CONFIRMED -> IN_PRODUCTION -> REVIEW_READY
  |              |-> SUPERSEDED                 |-> REWORK
  +-> AMBIGUOUS                                  +-> APPROVAL
```

时限、字数、风险等级和审核阈值来自 `contract`/`policy`；无现场依据写 `calibration_required`。

## 最小可验证示例

brief 只写“年轻人、全平台、新品更强”。Agent 应要求年龄/地域与敏感定向边界、具体渠道、产品 SoR 和可证实主张；在补齐前只可给问题清单，不能生成带性能承诺的发布稿。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 目标不可验证 | 只写“爆款” | 重写业务目标与证据 |
| 受众过宽 | 同一稿件机械全渠道 | 明确场景和渠道矩阵 |
| 事实源漂移 | 草稿混用新旧规格 | 检查 source version/as-of |
| 禁区只在提示词 | 无可执行审核 | 转成规则、样本和 owner |

## 验证清单

- [ ] 目标、受众、场景、渠道和交付物明确。
- [ ] 产品事实源、版本和 unknown 明确。
- [ ] 禁区、权利与各审核 owner 可执行。
- [ ] brief 变更会使下游资产/批准过期。
- [ ] 未校准阈值标 `calibration_required`。

## P0–P4 与项目连接

- P0：用缺目标、宽受众、旧事实源和敏感禁区夹具测试。
- P1：实现 brief schema、版本和缺口状态。
- P2：交付从澄清到草稿的受限内容 Agent。
- P3：在 [[P3-项目地图|P3-MKT 营销内容系统]]映射真实 brief。
- P4：平台复用 schema，租户维护品牌和地域字段。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-004：营销内容 Agent 如何连接创意、审核、投放和反馈？|Q-K17-004]]

回答先固定 brief 合同和版本传播，避免把创意提示词当完整需求。

## 参考资料

1. NIST, [AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)，核验日期：2026-09-02，NIST AI 100-1（2023-01）。**范围与外推边界**：可用于记录 context of use 和风险，不定义营销 brief 模板或业务阈值。

## 相关导航

上级：[[K17-C04-章节导读|营销与内容]]

前后：[[K17-C04-N01-内容供应链自治分层与发布撤回边界]] · [[K17-C04-N03-Claim-Evidence断言产品事实SoR与夸大主张门禁]]

相关：[[K03-领域地图]] · [[Wiki首页]]

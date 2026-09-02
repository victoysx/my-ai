---
id: K17-C04-N03
title: Claim-Evidence断言产品事实SoR与夸大主张门禁
type: knowledge
domain: K17-业务架构与行业应用
topic: 营销与内容
level: advanced
status: reviewed
aliases: [营销断言证据矩阵, Claim Evidence Gate]
tags: [marketing/claims, evidence/provenance]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# Claim-Evidence 断言产品事实 SoR 与夸大主张门禁

## 一句话结论

营销稿中的每个明示或暗示断言都应绑定产品事实 SoR、版本、证据范围与限定条件；找不到支持、证据过期或从局部外推整体时保留 `unknown` 或阻断，而不是让模型补成更有说服力的主张。

## 前置知识

- [[K17-C04-N02-结构化Brief受众目标事实源禁区审批与版本|结构化 brief]]。
- [[K17-C07-N05-Claim-Evidence矩阵冲突反证与Unknown|通用 Claim-Evidence 矩阵]]。

## 营销断言矩阵

| 字段 | 含义 |
|---|---|
| claim_id/span | 文案/画面/音频中的具体断言位置 |
| claim_type | 性能、比较、价格、健康安全、环境、用户背书等 |
| explicit/implied | 字面主张与普通受众可能理解的暗示 |
| product/variant | 适用产品、型号、配置、地区与时间 |
| source/version | 权威事实、测试、研究或批准材料版本 |
| scope/conditions | 测试条件、样本、限定语和不可外推范围 |
| conflict | 反证、旧版本、渠道限制或专业异议 |
| review state | supported、qualified、unknown、blocked、expired |
| owner | 产品、科学、法务或品牌复核角色 |

产品事实 SoR 是组织明确管理的规格、价格、批准研究或政策库；搜索摘要、模型记忆、旧营销稿和竞品转载都不是自动 SoR。

## 门禁逻辑

```text
抽取断言 -> 定位证据 -> 核对产品/版本/条件 -> 查冲突
   |           |缺失                         |有冲突
   |           +-> UNKNOWN/BLOCKED           +-> HUMAN_REVIEW
   +-> 生成限定语与证据包 -> owner 批准
```

## 最小可验证示例

测试报告只支持某型号在实验条件下续航“最高可达”，草稿却写“所有场景续航翻倍”。门禁应标记型号、条件和倍数外推问题，回退为可证实限定语或阻断，不能仅通过软化语气放行。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 事实源非 SoR | 引用旧广告自证 | 追到产品/研究原件 |
| 暗示断言漏审 | 字面没写但画面误导 | 做整体受众解释审查 |
| 条件被省略 | 实验结果写成普遍效果 | 对比 scope/conditions |
| unknown 被润色 | 无证据仍生成肯定句 | 强制 unknown/block 状态 |

## 验证清单

- [ ] 明示、暗示与多模态断言均被抽取。
- [ ] 每项证据绑定产品、型号、版本、时点和条件。
- [ ] 冲突、反证和 unknown 显式保留。
- [ ] 高风险/专业主张由相应 owner 复核。
- [ ] 未把营销稿、搜索摘要或模型记忆当 SoR。

## P0–P4 与项目连接

- P0：用旧规格、条件省略、暗示画面和反证夹具测试。
- P1：实现断言矩阵、SoR 版本和阻断状态。
- P2：交付带证据包的营销草稿 Agent。
- P3：在 [[P3-项目地图|P3-MKT 营销内容系统]]接真实产品事实库。
- P4：平台复用矩阵，领域 owner 定义证据门槛。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-004：营销内容 Agent 如何连接创意、审核、投放和反馈？|Q-K17-004]] · [[QB-K17-业务架构与行业应用#Q-K17-009：金融、医疗、法律等高影响行业怎样划定辅助边界？|Q-K17-009]]

回答按断言抽取、SoR、适用范围、unknown 和专业复核展开。

## 参考资料

1. U.S. FTC, [Advertising and Marketing Basics](https://www.ftc.gov/business-guidance/advertising-marketing/advertising-marketing-basics)，核验日期：2026-09-02。FTC 官方页面说明美国广告主张应真实、非欺骗/不公平且有证据支持。**范围与外推边界**：这是美国法域的一般官方指引，不外推所有地区、产品类别或个案证据充分性；具体适用由专业人员判断。
2. W3C, [PROV-O](https://www.w3.org/TR/prov-o/)，核验日期：2026-09-02，W3C Recommendation（2013-04-30）。**范围与外推边界**：支持来源关系表达，不证明断言真实或证据充分。

## 相关导航

上级：[[K17-C04-章节导读|营销与内容]]

前后：[[K17-C04-N02-结构化Brief受众目标事实源禁区审批与版本]] · [[K17-C04-N04-素材RightsManifest版权肖像地域渠道期限与署名]]

相关：[[K17-C07-N05-Claim-Evidence矩阵冲突反证与Unknown]] · [[Wiki首页]]

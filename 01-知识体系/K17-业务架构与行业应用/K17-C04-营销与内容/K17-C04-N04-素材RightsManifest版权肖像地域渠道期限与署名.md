---
id: K17-C04-N04
title: 素材RightsManifest版权肖像地域渠道期限与署名
type: knowledge
domain: K17-业务架构与行业应用
topic: 营销与内容
level: advanced
status: reviewed
aliases: [素材权利清单, Rights Manifest]
tags: [content/rights, governance/assets]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 素材 Rights Manifest 版权肖像地域渠道期限与署名

## 一句话结论

公开可访问素材不等于获得商用授权；每个图片、音频、视频、字体、人物、商标和数据资产都需 rights manifest，记录来源、权利主体、允许动作、地域、渠道、期限、署名、修改/再授权和证明文件。

## 前置知识

- [[K17-C04-N02-结构化Brief受众目标事实源禁区审批与版本|Brief 权利输入]]。
- [[K11-领域地图|安全、隐私与治理]]：隐私与数据治理。

## Rights Manifest 字段

| 字段 | 需要记录 |
|---|---|
| asset/source | 稳定 ID、原始位置、下载时点和内容 hash |
| rights holder | 声称授权的主体及可核验证明 |
| permission/prohibition | 允许/禁止复制、修改、合成、发布、商业使用等动作 |
| territory/channel | 地域、线上/线下、平台、媒体和广告位范围 |
| validity | 起止时间、撤回、续期和替代版本 |
| attribution | 署名文本、位置、链接和不可省略条件 |
| person/likeness | 肖像、声音、表演、未成年人等单独授权状态 |
| trademark/property | 商标、场地、商品外观等限制 |
| derivatives/model use | 是否允许衍生、训练、参考或风格用途 |
| evidence/owner | 合同/许可文件、审查人、决策时间和 unknown |

manifest 是权利主张与证据的工程容器，不自动证明权利真实、完整或在某法域适用。法律结论由有权限专业人员给出；期限/阈值来自 `contract`/`policy`，否则 `calibration_required`。

## 组合资产传播

成片的可用范围不能简单取最宽授权。组合素材、剪辑、配乐、字幕、人物和渠道政策的限制需逐项求交；任一关键项 `unknown/expired/revoked` 都应阻断发布或替换素材。

## 最小可验证示例

团队从公开社交账号下载人物照片并配上已购音乐。Agent 应把照片肖像/商业使用和音乐渠道/地域/期限分别标记；只证明音乐授权不能使整支视频可发布，照片权利 unknown 时必须停止。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 公开即授权 | 只有 URL 无许可证据 | 查权利主体和允许动作 |
| 单项授权外推组合 | 音乐有权即认为成片有权 | 枚举全部依赖素材 |
| 渠道/地域丢失 | 同一素材全平台投放 | 比较 manifest constraints |
| 署名在适配中消失 | 裁切后无 attribution | 校验最终 payload |

## 验证清单

- [ ] 所有原始与派生素材有稳定 ID/hash 和来源。
- [ ] 权利主体、动作、地域、渠道、期限和署名明确。
- [ ] 肖像、声音、商标与衍生用途单独记录。
- [ ] 组合资产使用限制按依赖逐项核对。
- [ ] manifest 未被表述为法律权利最终证明。

## P0–P4 与项目连接

- P0：用公开素材、过期许可、跨渠道和缺署名夹具测试。
- P1：实现 rights manifest 与约束传播。
- P2：交付只使用已审核资产库的生成 Agent。
- P3：在 [[P3-项目地图|P3-MKT 营销内容系统]]接入真实素材 owner。
- P4：平台复用 manifest schema，租户负责合同与法域判断。

## 面试连接

关联：[[QB-K17-业务架构与行业应用#Q-K17-004：营销内容 Agent 如何连接创意、审核、投放和反馈？|Q-K17-004]] · [[QB-K17-业务架构与行业应用#Q-K17-015：跨地区复制 Agent 时如何处理语言、流程和合规差异？|Q-K17-015]]

回答区分“可访问、可生成、可发布”，再给权利清单和组合约束传播。

## 参考资料

1. W3C, [ODRL Information Model 2.2](https://www.w3.org/TR/odrl-model/)，核验日期：2026-09-02，W3C Recommendation（2018-02-15）。**范围与外推边界**：提供 permission、prohibition、duty、party、asset 和 constraint 的表达模型；机器可读政策不证明授权主体拥有权利，也不替代法律审查。
2. W3C, [PROV-O](https://www.w3.org/TR/prov-o/)，核验日期：2026-09-02。**范围与外推边界**：可记录来源与派生关系，不证明素材权利或肖像同意。

## 相关导航

上级：[[K17-C04-章节导读|营销与内容]]

前后：[[K17-C04-N03-Claim-Evidence断言产品事实SoR与夸大主张门禁]] · [[K17-C04-N05-品牌政策语气视觉禁用表达与审核边界]]

相关：[[K11-领域地图]] · [[Wiki首页]]

---
id: K16-C13-N01
title: A11y I18n L10n Locale语言脚本与责任边界
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent无障碍国际化术语边界, A11y I18n L10n Boundaries]
tags: [ux/accessibility, ux/internationalization]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# A11y、I18n、L10n、Locale、语言与脚本的责任边界

## 一句话结论

可访问性（a11y）回答不同能力的人能否等价完成任务，国际化（i18n）回答产品结构能否适配不同语言与文化约定，本地化（l10n）回答某个目标市场版本如何落地；locale 是一组格式与偏好参数，不等同于语言、国家、脚本或身份。

## 六个对象不要互换

| 对象 | 核心问题 | 典型证据 | 不能推出 |
|---|---|---|---|
| a11y | 不同能力与辅助技术下能否感知、操作、理解、恢复 | 任务走查、语义树、真实用户研究 | 勾选清单后人人可用 |
| i18n | 架构能否接入语言、脚本、格式、排序与方向差异 | 资源外置、Unicode/locale 合同、伪本地化 | 已适合任何市场 |
| l10n | 目标 locale 的文本、素材、格式和流程是否合适 | 语言/业务评审、locale 测试包 | 一次翻译可跨地区复用 |
| language | 信息使用什么语言表达 | BCP 47 language tag、内容语言 | 自动确定货币、日历或时区 |
| script/direction | 字符书写系统与呈现方向 | script subtag、双向文本测试 | 等同语言或地区 |
| locale | 某服务使用的一组语言与区域偏好 | locale id、CLDR/实现版本、用户覆盖项 | 用户国籍、位置或法律适用性 |

`zh-Hans-CN`、`sr-Latn-RS` 等 tag 能表达语言/脚本/区域提示，却不是完整用户画像；时区、货币、单位、日历和无障碍偏好应独立建模并允许用户修正。

## 产品责任合同

```text
ExperienceContext = {
  content_language, language_tag, script, direction,
  locale_id, timezone, calendar, currency, unit_preferences,
  accessibility_preferences, assistive_technology_context,
  source, confirmed_by, version
}
```

- 推断值标 `inferred`，用户确认值标 `confirmed`；缺失或冲突保留 `unknown`。
- 语言切换只改变呈现，不得静默改变主体、租户、工具动作、授权范围或任务终态。
- locale 数据与翻译资源都要有版本；“系统默认”必须能追到宿主、租户或用户偏好来源。

## 边界与相邻页

- 本页只统一概念与责任；[[K16-C13-N06-Locale语言脚本方向复数数字货币日期时区日历单位合同|Locale 合同]]负责具体格式化对象。
- [[K16-C13-N03-语义HTML-ARIA-NameRoleValue键盘焦点与错误恢复|语义与键盘]]负责控件实现；[[K16-C13-N09-任务Locale设备辅助技术故障测试矩阵与真实用户分层|测试矩阵]]负责证据。
- a11y 与 i18n 可协同但不能互相替代：翻译正确不代表键盘可用，读屏可达也不代表日期语义无歧义。

## 最小验证

同一审批任务分别用简体中文、阿拉伯语 RTL 和英文执行，并加入仅键盘与读屏路径。检查语言、方向、日期和金额呈现改变时，规范化动作对象与 `payload_hash` 不变；无法确定时区或币种时必须澄清，不能从语言猜测。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| locale 当语言 | `zh` 自动绑定人民币和北京时间 | 拆开语言、时区、货币来源 |
| 地区当身份 | locale 变化触发权限变化 | 对照主体与授权决策输入 |
| l10n 当 i18n | 新语言大量硬编码溢出 | 审核资源、布局与格式接口 |
| a11y 当清单 | 自动扫描绿但任务失败 | 加真实任务和辅助技术走查 |

## 验证清单

- [ ] a11y、i18n、l10n、locale、language、script 定义分离。
- [ ] 推断值、确认值、默认值和 unknown 可区分。
- [ ] locale 变化不改变规范动作或权限。
- [ ] 用户可覆盖语言、时区、日历、单位等独立偏好。
- [ ] 法律适用性和身份不从 locale 推导。

## P0–P4 与项目连接

- P0：列目标用户、语言、脚本、能力与任务边界。
- P1：建立 ExperienceContext 和三种差异夹具。
- P2：接入版本化 locale/翻译资源与用户确认。
- P3：监测未知、回退和关键组合阻断。
- P4：平台提供合同，不替业务决定目标市场或责任。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]] · [[QB-K16-交互体验与可信呈现#Q-K16-005：主动澄清应在什么时候发生，问到什么程度？|Q-K16-005]]

回答先拆六个对象，再说明 locale 只是服务参数，不能承担身份、权限或法律结论。

## 参考资料

1. W3C, [Localization vs. Internationalization](https://www.w3.org/International/questions/qa-i18n)，核验日期：2026-09-02。**范围与外推边界**：提供 W3C 国际化活动中的工作定义，不证明某产品已适合具体市场。
2. Unicode, [UTS #35 Unicode Locale Data Markup Language](https://unicode.org/reports/tr35/)，核验日期：2026-09-02，CLDR/LDML 48.2。**范围与外推边界**：定义 locale 数据与标识模型，不定义用户身份、授权或法律适用性。
3. IETF/RFC Editor, [RFC 5646：BCP 47 Language Tags](https://www.rfc-editor.org/info/rfc5646/)，核验日期：2026-09-02，Best Current Practice（2009）。**范围与外推边界**：标识人类语言及子标签，不提供完整 locale 或本地化质量结论。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N02-WCAG-POUR与Agent动态长任务生成内容映射]]

相关：[[K16-C12-章节导读|多模态交互]] · [[K16-C14-章节导读|信任与体验评测]] · [[Wiki首页]]

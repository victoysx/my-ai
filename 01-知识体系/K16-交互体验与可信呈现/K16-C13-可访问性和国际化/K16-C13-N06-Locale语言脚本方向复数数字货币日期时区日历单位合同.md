---
id: K16-C13-N06
title: Locale语言脚本方向复数数字货币日期时区日历单位合同
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent Locale数据合同, Internationalized Agent Data Contract]
tags: [ux/internationalization, locale/data-contract]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# Locale、语言、脚本、方向、复数、数字、货币、日期、时区、日历与单位合同

## 一句话结论

国际化不能把业务值只存成已格式化字符串；系统应保留规范值、单位/币种/时区/日历与来源，再按明确 locale 和用户偏好呈现，遇到歧义就澄清而不是从语言、IP 或服务器默认猜测。

## 规范值与呈现值分离

```text
LocalizedField = {
  canonical_value, value_type, unit_or_currency,
  timezone, calendar, precision,
  language_tag, locale_id, numbering_system,
  formatted_value, parser_version, source, confirmed_by
}
```

- **语言/脚本/方向**：语言标签可含 script/region；RTL/LTR 由实际脚本与片段决定，混排内容保持逻辑顺序。
- **复数与语法**：不要拼接英文单复数；使用版本化消息和 CLDR plural categories，并保留完整句子上下文。
- **数字与货币**：规范数值与 ISO 币种代码分离；货币符号不能单独承担币种语义。
- **日期/时间**：存 instant/offset/zone/calendar/precision；只给 `03/04/05`、`明早` 或“下周一”时先澄清。
- **时区**：offset 不是长期时区规则；重复事件需要 zone id 与规则版本。
- **单位**：数值、单位和换算规则分开；显示偏好不能静默改变业务阈值或测量精度。

## Locale 选择与回退

```text
explicit user choice
  > task/document language
  > tenant preference
  > application default
  > safe fallback with disclosure
```

HTTP、浏览器或 IP 提示仅可作为候选，不是身份、位置、货币、时区或法律适用性证据。回退发生时记录 requested/resolved locale、数据/库版本与缺失字段；关键字段不允许无声回退。

## 双向文本与标识符

阿拉伯语/希伯来语与拉丁标识、数字、路径混排需用语义隔离和实际 bidi 测试；不要手工反转字符串。工具 id、订单号、hash 和代码保持规范逻辑顺序，并提供可复制的机器值，避免视觉顺序误导。

## 最小验证

用 `en-US`、`fr-FR`、`ar-EG` 和含非公历偏好的用户夹具呈现同一订单：数量、折扣、两种币种、截止 instant、时区、单位和 RTL 中的订单号。断言解析/格式化往返不改变规范值，歧义输入进入澄清，approval payload 对 locale 变化保持同一 hash。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 服务器 locale 泄漏 | 同用户不同节点格式不同 | 记录 resolved locale 与 runtime |
| offset 当 timezone | 夏令时后会议漂移 | 核对 zone id/规则版本 |
| 符号当币种 | `$` 被误解为同一货币 | 回显 ISO code 与规范金额 |
| 字符串拼复数 | 某些语言语法错误 | 检查消息单元与 plural category |
| 手工反转 RTL | 路径/编号错序 | 用 UAX #9 夹具检查逻辑序 |

## 验证清单

- [ ] 规范值和本地化呈现值分离。
- [ ] language/script/direction/locale/timezone/calendar 独立保存。
- [ ] 货币、单位、精度和版本显式。
- [ ] 歧义进入澄清，回退有记录且可见。
- [ ] bidi、复数和日期时区有往返与故障夹具。

## P0–P4 与项目连接

- P0：定义规范值、歧义输入和禁止猜测项。
- P1：实现少量代表性 locale 与 bidi 夹具。
- P2：版本化 CLDR/Intl 依赖并做往返测试。
- P3：监测回退、解析错误和 locale 漂移。
- P4：平台发布 locale 合同和兼容策略，不统一业务默认值。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-005：主动澄清应在什么时候发生，问到什么程度？|Q-K16-005]] · [[QB-K16-交互体验与可信呈现#Q-K16-009：用户纠正结果后，界面、任务状态和权威数据怎样同步？|Q-K16-009]]

回答用 canonical value 与 localized display 分层，重点讲歧义澄清、时区/日历和审批 hash 不变。

## 参考资料

1. Unicode, [UTS #35 LDML](https://unicode.org/reports/tr35/)，核验日期：2026-09-02，Version 48.2。**范围与外推边界**：覆盖 locale 标识、数字、日期、时区、复数、单位等数据模型；不决定具体业务默认值或解析风险门槛。
2. IETF/RFC Editor, [RFC 5646：BCP 47](https://www.rfc-editor.org/info/rfc5646/)，核验日期：2026-09-02，Best Current Practice。**范围与外推边界**：定义语言标签结构与注册机制，完整 locale 还需其他偏好参数。
3. Ecma International, [ECMA-402 12th Edition / June 2025](https://402.ecma-international.org/12.0/)，核验日期：2026-09-02，ECMAScript 2025 Internationalization API。**范围与外推边界**：规定 ECMAScript 国际化 API，不保证运行时拥有相同 locale 数据版本，也不替代业务语义验证。
4. Unicode, [UAX #9 Unicode Bidirectional Algorithm](https://www.unicode.org/reports/tr9/)，核验日期：2026-09-02，Unicode 17.0.0 对应发布。**范围与外推边界**：定义双向文本显示算法，不解决 UI 布局、可用性或标识符欺骗的全部风险。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N05-视觉听觉运动认知语音多模态等价替代与可访问附件引用]] · [[K16-C13-N07-本地化语义漂移CanonicalIntentPayload与审批绑定]]

相关：[[K16-C05-章节导读|澄清和歧义处理]] · [[K16-C09-章节导读|人工审批和纠错]] · [[Wiki首页]]

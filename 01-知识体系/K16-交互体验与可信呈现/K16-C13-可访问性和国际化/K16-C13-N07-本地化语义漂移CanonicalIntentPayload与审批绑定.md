---
id: K16-C13-N07
title: 本地化语义漂移CanonicalIntentPayload与审批绑定
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent本地化语义安全, Localization Semantic Integrity]
tags: [ux/localization, safety/semantic-drift]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 本地化语义漂移、Canonical Intent/Payload 与审批绑定

## 一句话结论

翻译文本只能呈现规范意图和 payload，不能成为工具路由、授权或审批的权威输入；工具名、风险、否定、范围、法律/业务术语发生语义漂移时必须停止自动动作并交由具备语言与业务责任的人复核。

## 三层表示

```text
canonical layer: intent_code + action + object_id + normalized_payload + policy_version
presentation layer: locale + message_key + translation_version + rendered_text
decision layer: principal + authority + approval + payload_hash + expiry
```

- 本地化文本从 canonical layer 渲染，不能反向用按钮文案或翻译后的工具名推导动作。
- 审批绑定 `canonical_payload_hash`；仅文案修订也需判断是否改变用户理解，语义性修改使旧批准失效。
- 模型翻译属于候选；涉及金额、范围、禁止/允许、法律/医疗/金融/安全术语时加入术语库、双语 diff 与责任人复核。
- 工具稳定 id 不翻译；展示名可本地化，但日志、审计和 receipt 同时保留稳定 id 与版本。

## 漂移类型与停止条件

| 漂移 | 例子 | 处置 |
|---|---|---|
| 强度 | “建议”变成“必须” | 阻断发布并语言/业务复核 |
| 极性 | 否定、例外或条件丢失 | 禁止自动动作 |
| 范围 | “本订单”变成“全部订单” | 作废批准并重建 payload |
| 风险 | “不可撤销”弱化为“稍后可改” | 高风险 locale 下线 |
| 角色 | “审核人”变成“申请人” | 复核职责与授权映射 |
| 术语 | 法律/产品名被自由改写 | 使用版本化术语库并保留原文 |

法律和业务术语的翻译评审是工程治理，不构成法律适用性或专业意见结论。

## 最小验证

冻结五个高风险 canonical actions，生成目标 locale 文案与回译，仅比较语义字段而非字面一致。注入否定丢失、金额单位变化、范围扩张和工具名冲突；断言动作 id/payload 不随文本变化，语义漂移会作废审批并进入人工队列。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 翻译字符串路由工具 | 改文案后调用不同工具 | 查路由输入和 stable id |
| 回译通过就发布 | 两次模型共享同一偏差 | 加术语/业务 owner 复核 |
| locale 切换保留旧批准 | 新文案改变风险理解 | 比较 canonical/semantic diff |
| 本地化日志丢稳定 id | 跨语言无法审计 | 同存 tool_id/message_key/version |

## 验证清单

- [ ] canonical intent/payload 与本地化文案分层。
- [ ] 工具路由、授权和 receipt 使用稳定 id。
- [ ] 批准绑定规范 payload、策略和有效期。
- [ ] 高风险术语有 owner、术语库、版本和停止条件。
- [ ] 语义漂移不会被“翻译自然”或回译分数掩盖。

## P0–P4 与项目连接

- P0：冻结高风险 intent/action/term 清单。
- P1：建立 message key、stable id 和语义 diff 夹具。
- P2：语言与业务 owner 审核受控 locale。
- P3：监测翻译版本、误授权和 locale 回退。
- P4：平台提供 canonical/presentation 接口，不吞业务审批责任。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]] · [[QB-K14-安全权限与治理#Q-K14-005：身份与授权怎样贯穿 Agent 的多步委托？|Q-K14-005]]

回答必须说清“翻译不是授权输入”，并给出 canonical payload、stable id、语义 diff 和批准失效条件。

## 参考资料

1. W3C, [Localization vs. Internationalization](https://www.w3.org/International/questions/qa-i18n)，核验日期：2026-09-02。**范围与外推边界**：说明本地化可能涉及逻辑、视觉和业务惯例适配，不定义 Agent 审批或翻译发布流程。
2. Unicode, [UTS #35 LDML](https://unicode.org/reports/tr35/)，核验日期：2026-09-02，Version 48.2。**范围与外推边界**：提供消息和 locale 数据基础，不验证法律/业务术语的正确翻译。
3. IETF/RFC Editor, [RFC 5646：BCP 47](https://www.rfc-editor.org/info/rfc5646/)，核验日期：2026-09-02。**范围与外推边界**：语言标签标识内容语言，不证明翻译质量或目标市场适用性。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N06-Locale语言脚本方向复数数字货币日期时区日历单位合同]] · [[K16-C13-N08-偏好辅助技术数据隐私用途主体租户与撤回]]

相关：[[K16-C09-章节导读|人工审批和纠错]] · [[K14-领域地图]] · [[Wiki首页]]

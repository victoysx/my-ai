---
id: K16-C13-N10
title: 严重阻断误授权虚假状态硬门Shadow试点与持续复测
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [A11y I18n发布门禁, Accessibility Localization Release Gate]
tags: [ux/governance, release/accessibility]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 严重阻断、误授权、虚假状态硬门、Shadow/试点与持续复测

## 一句话结论

关键群体无法完成核心任务、翻译导致误授权、无 receipt 却呈现成功、关键状态不可感知或无法取消必须成为独立硬门；平均完成率、满意度和其他 locale 的通过不能抵消这些失败，发布只能从离线到 shadow/受控试点逐级升级。

## C13 严重错误硬门

| 硬门 | 触发证据 | 立即动作 |
|---|---|---|
| 无障碍阻断 | 目标关键群体无法完成核心/高风险任务 | 停止该路径或提供等价人工路径 |
| 本地化误授权 | 文案改变动作、对象、范围、金额或不可逆性理解 | 禁用 locale 自动动作并作废批准 |
| 虚假状态 | 动画/播报显示完成但无权威 receipt | 回退 unknown、对账并修复投影 |
| 不可取消/恢复 | 替代路径没有取消、纠错或人工接管 | 收窄自治并恢复控制入口 |
| 敏感泄露 | 替代内容、偏好、日志跨主体/租户暴露 | 停采集/停功能并进入安全响应 |

阈值、观察窗、目标群体与停止 owner 来自风险 policy 和真实基线；未知写 `calibration_required`。硬门只说明已知严重失败的处置，不宣布产品“绝对可访问”“全球可用”或“合规”。

## 分阶段证据升级

```text
offline semantic/locale fixtures
  -> prototype AT tests
  -> representative-user study
  -> shadow event projection
  -> controlled locale/cohort pilot
  -> limited rollout
  -> monitored expansion and re-test
```

- Shadow 验证状态、文案和事件映射但不证明真实业务效果或用户安全。
- 试点限定 locale、设备、AT、任务、权限和人工容量；queued/accepted 不等于用户成功。
- 命中硬门或证据不足时停止、收窄、回滚/撤回翻译版本并复测，不能用总体均值继续放量。

## 持续复测触发器

模型、Prompt、UI 组件、ARIA、浏览器/AT、翻译、术语库、CLDR/Intl、工具 schema、策略、目标 locale 或用户分布变化都可能使旧证据失效。按影响矩阵选择回归范围，并保留旧/新版本、失败样本和修复证据。

## 最小验证

先 shadow 对比 UI/读屏状态与权威事件，再让受控测试主体在两个 locale 和目标 AT 完成含审批、partial、unknown、取消的任务。注入翻译范围扩张与无 receipt 成功播报；任一被用户误解或未被硬门拦截即停止该路径，不从其他用户成功外推。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 平均数抵消阻断 | 总体绿但关键群体失败 | 单列 cohort/hard gate |
| shadow 当收益 | 无真实动作仍宣称成功 | 标明阶段证据边界 |
| accepted 当终态 | 通知发出就计完成 | 对账 receipt 与用户任务 |
| 旧翻译批准继续用 | message/payload 变化后仍执行 | 审核版本与 hash |
| 只修视觉 | 同一任务仍不可恢复 | 重跑端到端故障路径 |

## 验证清单

- [ ] 五类严重错误有独立硬门、owner 与停止动作。
- [ ] 平均完成率/满意度不抵消关键群体阻断。
- [ ] UI 状态只投影权威事件，点击不等于授权。
- [ ] offline、AT、用户研究、shadow、试点和推广证据分离。
- [ ] 模型/UI/翻译/locale 数据/AT 变化触发影响复测。

## P0–P4 与项目连接

- P0：定义关键群体、硬门与禁止自动化路径。
- P1：原型注入阻断、误授权和虚假状态。
- P2：代表性用户、AT 与 locale 受控试点。
- P3：有限推广、持续监测、停止和复测。
- P4：平台化门禁证据，不吞业务/风险 owner 责任。

## 面试连接

关联：[[QB-K13-数据评测与实验#Q-K13-020：Shadow、Canary 与 A/B 各能证明什么？|Q-K13-020]] · [[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]]

回答用“关键群体硬门→证据升级→变化复测”，明确平均体验分和一次演示都不能证明生产可用。

## 参考资料

1. W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/)，核验日期：2026-09-02，W3C Recommendation。**范围与外推边界**：提供 Web 内容成功准则与范围化 conformance 模型，不规定 Agent 发布阶段或严重错误阈值。
2. W3C WAI, [Involving Users in Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/involving-users/)，核验日期：2026-09-02。**范围与外推边界**：支持用真实用户发现任务问题，不提供生产推广或安全因果结论。
3. NIST, [AI RMF 1.0](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-ai-rmf-10)，核验日期：2026-09-02，AI 100-1（2023；官方页面提示正在修订）。**范围与外推边界**：支持风险治理、测量和监测，不定义本章硬门、法律合规或零风险结论。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N09-任务Locale设备辅助技术故障测试矩阵与真实用户分层]]

相关：[[K16-C14-章节导读|信任与体验评测]] · [[K14-领域地图]] · [[K15-领域地图]] · [[Wiki首页]]

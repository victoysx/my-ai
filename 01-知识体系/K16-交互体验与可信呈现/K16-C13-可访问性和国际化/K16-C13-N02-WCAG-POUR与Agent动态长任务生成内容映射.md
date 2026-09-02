---
id: K16-C13-N02
title: WCAG POUR与Agent动态长任务生成内容映射
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent WCAG POUR映射, Accessible Agent Dynamic Content]
tags: [ux/accessibility, wcag/pour]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# WCAG POUR 与 Agent 动态、长任务和生成内容的映射

## 一句话结论

WCAG 的可感知、可操作、可理解、稳健（POUR）应映射到 Agent 的动态生成、长任务、工具动作和失败恢复；通过准则或自动扫描只是必要证据之一，不能冒充目标用户在真实任务中的可用性。

## POUR 到 Agent 风险的映射

| 原则 | Agent 特有对象 | 最低证据 | 常见假通过 |
|---|---|---|---|
| Perceivable | 流式文本、引用、图表、附件、状态变化 | 等价替代、状态可感知、内容关系保留 | 屏幕上可见就算可感知 |
| Operable | 长任务、取消、审批、工具选择 | 键盘完成、焦点可追踪、可暂停/停止 | 有按钮但不可达或不生效 |
| Understandable | unknown/partial、风险、歧义、错误 | 清楚术语、可预测变化、纠错路径 | 语句流畅就算理解 |
| Robust | 语义树、动态更新、多设备/AT | name-role-value、兼容矩阵、降级 | 某一浏览器读屏器通过即泛化 |

## Agent 可访问性对象

1. **草稿与终稿**：流式块未完成时标临时状态，final/receipt 后才呈现终态。
2. **计划与进度**：总量未知时用阶段与已完成证据，不伪造百分比。
3. **引用与附件**：引用定位、链接目的、表格/图像/音视频替代必须可达。
4. **高风险动作**：对象、范围、不可逆性和错误恢复不能只靠颜色或视觉弹窗。
5. **生成内容**：模型输出同样属于网页内容；动态产生不豁免语义、语言、标题层级或替代文本要求。

UI 状态只是权威运行事件的投影。读屏器听到“完成”不能证明外部动作完成；只有对应版本的 receipt 才能支持终态呈现。

## 合规与真实可用的双层证据

```text
standards/conformance evidence
  + semantic/manual review
  + assistive-technology task execution
  + representative-user research
  + fault and recovery tests
= scoped accessibility conclusion
```

结论必须写目标页面/流程、版本、语言、设备、辅助技术和任务范围；不能从一个静态页面外推整个 Agent 产品，更不能给法律合规结论。

## 最小验证

选择“研究结果生成并审批发送”端到端任务，覆盖 loading、引用缺失、权限拒绝、partial、unknown 和 too_late。分别仅键盘与读屏执行，核对用户是否能识别草稿/终稿、理解动作后果、取消或进入人工恢复；阈值未由真实基线定义时写 `calibration_required`。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 报告 A/AA 就结束 | 核心 Agent 任务仍阻断 | 补端到端任务证据 |
| 只测静态页面 | 流式后标题和焦点失序 | 回放动态事件 |
| 文本替代由模型胡编 | alt 与事实/图表不符 | 绑定来源并人工核验 |
| 状态可读但不真实 | 宣布完成无 receipt | 对齐权威事件版本 |

## 验证清单

- [ ] POUR 映射覆盖动态、长任务、生成内容和工具动作。
- [ ] 自动检查、人工审查、AT 测试和用户研究分层。
- [ ] 无 receipt 不呈现业务终态。
- [ ] 错误、拒绝、partial、unknown 和恢复均进入测试。
- [ ] 结论限定页面、版本、用户、设备与任务范围。

## P0–P4 与项目连接

- P0：把 POUR 转为核心任务和严重阻断定义。
- P1：原型覆盖动态状态与键盘/读屏路径。
- P2：受控任务测试正常和故障路径。
- P3：生产监测阻断、虚假状态与版本回归。
- P4：复用测试合同，不宣布全平台自动合规。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-003：长任务的计划、进度与“仍在工作”应怎样可信呈现？|Q-K16-003]] · [[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]]

回答不要停在 POUR 名词，要把动态状态、真实终态、故障恢复和范围化证据讲清楚。

## 参考资料

1. W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/)，核验日期：2026-09-02，W3C Recommendation（2024-12-12 修订发布）。**范围与外推边界**：成功准则适用于 Web 内容且不覆盖所有用户需求；符合准则不证明真实 Agent 任务对所有人可用。
2. W3C WAI, [Evaluating Web Accessibility Overview](https://www.w3.org/WAI/test-evaluate/)，核验日期：2026-09-02。**范围与外推边界**：明确单一工具不能判定可访问性，需要有知识的人类评估；不提供 Agent 专属测试阈值。
3. W3C WAI, [Understanding Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)，核验日期：2026-09-02，WCAG 2.2 Understanding Document。**范围与外推边界**：说明状态消息的辅助技术可感知性，不验证后台状态真实性。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N01-A11y-I18n-L10n-Locale语言脚本与责任边界]] · [[K16-C13-N03-语义HTML-ARIA-NameRoleValue键盘焦点与错误恢复]]

相关：[[K16-C03-章节导读|进度状态]] · [[K16-C14-章节导读|体验评测]] · [[Wiki首页]]

---
id: K16-C13-N03
title: 语义HTML ARIA NameRoleValue键盘焦点与错误恢复
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent语义与焦点管理, Semantic Accessible Agent Controls]
tags: [ux/accessibility, web/aria]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 语义 HTML、ARIA、Name-Role-Value、键盘焦点与错误恢复

## 一句话结论

优先用原生语义 HTML，再以 ARIA 补足确有缺口的自定义控件；每个 Agent 控件必须暴露稳定的 name、role、value/state，具备可预测键盘顺序、可见焦点和错误后的可恢复焦点，而不是靠视觉外观或堆叠 ARIA 属性假装可访问。

## 控件语义合同

```text
AccessibleControl = {
  stable_id, accessible_name, role, value_or_state,
  description, keyboard_contract, focus_entry, focus_exit,
  controlled_object, effect, risk, error_target
}
```

- **Name** 说明具体动作，如“批准 1,200 CNY 报销”，不是“确定”。
- **Role** 反映交互语义；链接、按钮、复选框不能只靠 CSS 外观区别。
- **Value/State** 暴露 expanded、selected、busy、invalid、disabled 等当前状态，并与视觉状态一致。
- 原生元素已有浏览器语义与键盘行为；使用 ARIA 不会自动补出 JavaScript 行为、焦点管理或业务授权。

## 键盘、焦点与错误恢复

1. DOM/逻辑顺序应与阅读和任务顺序一致，避免用正 `tabindex` 修补布局。
2. 焦点、选择和业务执行是三个对象；移动焦点不能静默执行高风险动作。
3. 打开对话框后焦点进入合理位置；关闭后返回触发点或下一个明确任务点。
4. 提交失败时先提供 error summary，再把焦点移动到可恢复位置并关联字段错误。
5. 动态插入结果不得无故抢焦点；若任务上下文切换，说明原因并保留返回路径。
6. `disabled`、只读、策略拒绝和加载中不可用要区分，并提供原因与下一步。

## 与授权和终态的边界

点击、按 Enter 或激活可访问按钮仍只是交互事件。有效授权由主体、权限、动作、对象、规范 payload、策略版本与有效期共同决定；界面必须等待授权或执行 receipt，不得把焦点变化、按钮禁用或成功动画当成真实结果。

## 最小验证

从页面顶部仅用键盘完成“检查差异→修改字段→提交审批→处理权限拒绝→返回草案”。同时检查浏览器 accessibility tree 的 name/role/value，回放每次焦点位置。若错误后焦点丢失、按钮名不能说明对象，或激活控件绕过 payload 复核，均失败。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| div 模拟按钮 | 可点击但 Tab/Enter 无效 | 换原生按钮或实现完整合同 |
| ARIA 冲突 | 可视文本与 accessible name 不同 | 比较语义树与界面 |
| 焦点等于选择 | 箭头浏览即触发动作 | 分离导航、选择与执行 |
| 错误后焦点丢失 | 读屏用户不知道失败位置 | 记录 activeElement 和错误关联 |
| 批准按钮文案泛化 | 用户不能复述对象与后果 | 绑定对象、值与动作动词 |

## 验证清单

- [ ] 原生元素优先，ARIA 只补真实语义缺口。
- [ ] name、role、value/state 与视觉和业务对象一致。
- [ ] 仅键盘可完成且焦点顺序可预测、可见。
- [ ] 错误、拒绝和动态切换后有明确恢复焦点。
- [ ] 点击或焦点状态不被当作授权或终态。

## P0–P4 与项目连接

- P0：定义核心控件的对象、效果与键盘合同。
- P1：原型检查语义树、Tab 顺序和错误焦点。
- P2：在目标浏览器/AT 组合执行端到端任务。
- P3：组件变更加入语义与焦点回归。
- P4：平台提供 paved components 和受控例外，不替业务命名动作。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]] · [[QB-K16-交互体验与可信呈现#Q-K16-009：用户纠正结果后，界面、任务状态和权威数据怎样同步？|Q-K16-009]]

回答应指出 ARIA 不是“越多越好”，并用 name-role-value、焦点恢复和 receipt 边界说明工程闭环。

## 参考资料

1. W3C, [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)，核验日期：2026-09-02，W3C Recommendation。**范围与外推边界**：定义角色、状态与属性语义，不自动提供键盘行为、视觉设计或业务授权。
2. W3C WAI, [ARIA Authoring Practices Guide：Introduction](https://www.w3.org/WAI/ARIA/apg/about/introduction/)，核验日期：2026-09-02。**范围与外推边界**：APG 是 informative 指南而非规范性合规标准；示例必须结合实际技术栈和辅助技术验证。
3. W3C WAI, [Developing a Keyboard Interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)，核验日期：2026-09-02。**范围与外推边界**：提供键盘与焦点惯例，不定义 Agent 高风险动作或授权决策。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N02-WCAG-POUR与Agent动态长任务生成内容映射]] · [[K16-C13-N04-Streaming-LiveRegion状态批次暂停重复与认知负担]]

相关：[[K16-C09-章节导读|人工审批和纠错]] · [[K14-领域地图]] · [[Wiki首页]]

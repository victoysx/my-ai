---
id: K07-C11-N02
title: Observation 版本、浏览上下文与动作前置条件
type: knowledge
domain: K07-工具调用与协议
topic: 浏览器和 Computer Use
level: advanced
status: reviewed
aliases:
  - Browser Observation Version
  - 浏览上下文闭环状态
tags:
  - agent/browser
  - computer-use/state
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Observation 版本、浏览上下文与动作前置条件

## 一句话结论

GUI 动作必须绑定一个可识别的 observation generation，并在执行前重验窗口、标签页、frame 链、origin、页面代次、顶层弹窗和主体；旧截图上的正确动作放到新页面上仍可能是错误动作。

## 闭环状态模型

```text
observe(g)
  → resolve target(g)
  → policy/confirmation(g, target, payload)
  → revalidate preconditions(g)
  → execute attempt(g)
  → observe(g+1)
  → verify page postcondition + external business evidence
```

一个最小 observation envelope 应包含：

```yaml
observation_id: obs-...
browser_session: session-...
window_handle: window-...
top_level_context: context-...
frame_chain: [top, iframe-account]
url: https://example.test/claim/42
origin: https://example.test
document_generation: 17
viewport: {width_css_px: 1440, height_css_px: 900}
device_pixel_ratio: 1.25
scroll: {x_css_px: 0, y_css_px: 812}
modal_state: none
principal: user-123
tenant: tenant-a
captured_at: 2026-09-02T10:00:00+08:00
```

字段名是工程建议。WebDriver 规范定义浏览上下文、当前顶层上下文、窗口句柄、frame 与用户提示框等概念，但不定义上述完整 envelope。

## 上下文与失效条件

以下任一变化都应使旧动作计划失效或至少重验：

- 当前窗口/标签页、顶层上下文或 frame chain 改变；
- 导航、刷新、history traversal 或文档替换导致 document generation 改变；
- URL/origin、登录主体或租户变化；
- 顶层 alert/confirm/prompt 或原生文件选择器出现；
- viewport、zoom、DPI、滚动、窗口位置改变而动作依赖坐标；
- 目标元素 stale、被替换、不可见、不可交互或被遮挡。

iframe 必须记录完整 frame chain；仅记 URL 不足以区分同源嵌套上下文。顶层弹窗会改变可执行动作集合，不能把它当普通 DOM 节点忽略。

## Action precondition

动作前置条件应是机器可判定谓词：

```text
same_session
AND same_window
AND same_top_level_context
AND same_frame_chain
AND expected_origin
AND expected_principal_tenant
AND no_unhandled_top_level_prompt
AND target_is_current_and_interactable
AND confirmation_binding_is_current
```

高风险动作在“策略/确认”和“真正输入事件”之间再次评估；重验失败返回 `stale_observation` 或更具体原因，不自动重新定位并继续提交。

## 最小可验证场景

Agent 在标签页 A 生成付款确认计划，期间 SSO 在标签页 B 切换了账号，页面 A 又弹出顶层 session-expired 对话框。即使原按钮仍在相同坐标，principal 与 modal 前置条件已失败；运行时必须取消 attempt，重新登录/确认，而不是点击对话框后的像素。

## 工程契约

- observation、定位候选、策略决定、确认载荷、动作 attempt 和后验 observation 使用同一 correlation chain。
- 页面 generation 单调递增；迟到的定位/策略结果不得覆盖新 generation。
- 动作必须声明哪些字段是强前置条件，不能用一个模糊 `page_ready=true` 代替。
- 页面状态与业务终态分开：DOM 变化或按钮消失只产生新 observation，不产生成功结论。
- 超时后动作是否发生进入 `unknown`，不得由 transport 状态推断未执行。

## 边界

- 参数结构和业务不变量归 [[K07-C04-章节导读|C04]]。
- unknown 查询、幂等与重试资格归 [[K07-C06-章节导读|C06]]；补偿归 [[K07-C07-章节导读|C07]]。
- 通用身份、授权和撤回机制归 [[K07-C08-章节导读|C08]]；本页只定义 GUI 上下文如何与它们绑定。

## 指标与分母

- **旧观测拦截率**：分子为执行前因 generation/context/principal 不一致被阻断的 attempt 数；分母为进入执行闸门且引用旧 observation 的 attempt 数；零分母记 `not_applicable`。
- **无后验闭环率**：分子为已执行但缺失 g+1 observation 或业务查询的动作数；分母为已执行且契约要求后验验证的动作数；目标门槛 `calibration_required`。

## 验证清单

- [ ] window、top-level context 与 frame chain 分开记录。
- [ ] origin、principal、tenant 与确认载荷绑定。
- [ ] 顶层弹窗会使原动作前置条件失效。
- [ ] 旧 observation 和迟到结果不会覆盖新 generation。
- [ ] 页面变化、超时与业务成功/未发生均未混淆。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：定义 observation envelope、precondition predicate 和 generation CAS。
- [[P1-05-测试与评测|P1 测试]]：注入切 tab、换 frame、弹窗和账号切换竞态。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？|Q-K07-010]]。

## 权威资料与事实边界

- [W3C WebDriver 2](https://www.w3.org/TR/webdriver2/)（英文，核验：2026-09-02）：支撑浏览上下文、窗口、frame、用户提示框、导航与 stale element 等规范事实；observation generation 和 CAS 是工程外推。
- [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/)（英文，核验：2026-09-02）：支撑 browsing context、iframe、导航、dialog 等 Web 平台语义；不规定 Agent 的授权或成功判定。

## 关联导航

[[K07-C11-N01-API-DOM-Accessibility-Visual-Coordinate操作面分层|上一页：操作面]] · [[K07-C11-章节导读|章节导读]] · [[K07-C11-N03-语义定位Visual-Grounding歧义与元素身份|下一页：元素身份]] · [[K07-领域地图]]

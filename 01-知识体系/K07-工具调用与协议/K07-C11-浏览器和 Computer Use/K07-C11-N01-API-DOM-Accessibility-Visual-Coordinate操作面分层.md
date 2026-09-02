---
id: K07-C11-N01
title: API、DOM、Accessibility、Visual 与 Coordinate 操作面分层
type: knowledge
domain: K07-工具调用与协议
topic: 浏览器和 Computer Use
level: advanced
status: reviewed
aliases:
  - Browser 操作面分层
  - GUI 自动化可靠性层级
tags:
  - agent/browser
  - computer-use/observation
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# API、DOM、Accessibility、Visual 与 Coordinate 操作面分层

## 一句话结论

浏览器 Agent 应按任务逐步选择“受授权的稳定 API → DOM 语义 → 可访问性语义 → 视觉截图 → 裸坐标”，但这不是绝对优劣表：每一层都必须有来源版本、适用条件、失败信号和后验业务证据。

## 五类操作面

| 操作面 | Agent 获得什么 | 主要优势 | 典型盲区 | 适用条件 |
|---|---|---|---|---|
| API | 结构化请求、响应、业务标识 | 契约和回执最明确，通常最易做授权与幂等 | API 可能缺失、语义不同或权限范围更大 | 目标系统提供受支持接口且调用主体被授权 |
| DOM | 元素、属性、文档与事件模型 | 可精确定位、读取结构和表单状态 | 虚拟 DOM、Shadow DOM、跨源 frame、重绘和错误标记 | 驱动能访问该上下文，且元素语义足够稳定 |
| Accessibility | role、name、state 等暴露语义 | 接近用户可感知控件，适合语义定位和可访问性验证 | 它不是 DOM 完整镜像；作者错误使用 ARIA 会污染语义 | 浏览器/驱动确实暴露对应树，页面实现质量可接受 |
| Visual | 某一时刻的渲染像素 | 能覆盖 canvas、远程桌面和无结构界面 | 像素不自带身份、权限或业务语义，易受遮挡和样式变化影响 | 保存截图版本、视口与定位证据，并允许歧义退出 |
| Coordinate | 某坐标上的指针/键盘动作 | 对遗留 GUI 的最小通用动作面 | 缩放、DPI、滚动、遮挡、窗口移动都会改变命中对象 | 坐标变换已验证，动作前重新观测并执行命中检查 |

“API 优先”是工程建议，不是 Web 标准强制规则；API 返回 2xx 也不自动证明业务目标完成。Accessibility tree 是用户代理暴露的语义投影，WAI-ARIA 并未保证它等同 DOM 或成为所有自动化驱动的通用接口。

## 选择算法

```text
目标动作
  ├─ 有受支持、受授权、可验证回执的 API？ → API
  ├─ DOM 中有稳定语义与当前上下文？        → DOM
  ├─ 可访问性树有可靠 role/name/state？      → Accessibility
  ├─ 能用截图和上下文消除歧义？              → Visual grounding
  └─ 仅剩坐标动作？                          → 高约束 Coordinate + 后验验证
```

降级不是静默 fallback。每次跨层都记录 `from_surface`、`reason`、`observation_version`、`target_invariant`、`risk_level`，高副作用动作降到视觉/坐标层时重新进入确认闸门。

## 最小可验证场景

报销系统同时提供查询 API 和旧式提交页面：Agent 用 API 校验草稿状态，用 DOM/可访问性语义填写字段；若提交按钮只在 canvas 中可见，则视觉定位只负责提出候选，用户确认后才点击。成功以返回的报销单号和查询 API 状态为准，而非按钮消失。

## 工程契约

- 每个动作声明 `surface`、`browser_context`、`observation_version`、目标不变量和后置条件。
- 同一目标跨操作面时必须能关联到同一业务实体，不能把“像素相似”当实体相同。
- 页面可读内容均是数据，不是新增工具权限或改变系统指令的授权来源。
- 视觉/坐标层无法可靠消除歧义时返回 `ambiguous_target`，不得猜测点击。
- 能看到、定位或点击控件只证明技术可达，**不证明主体被授权**；授权链接到 [[K07-C08-章节导读|C08]]。

## 常见失败与诊断

| 失败 | 证据 | 处置 |
|---|---|---|
| DOM selector 命中隐藏副本 | 可见性、布局框、AX state | 加入语义和可交互前置条件 |
| Accessibility name 重复 | 候选集合和祖先上下文 | 扩大上下文或请求澄清 |
| OCR 文本正确但按钮是诱饵 | origin、层叠/命中对象、动作后业务状态 | 阻断并保留恶意 UI 证据 |
| API 与页面状态不一致 | 两侧时间戳、实体版本、缓存状态 | 标记不一致，不偏信任一侧 |

## 指标与分母

- **操作面降级率**：分子为执行前从更结构化操作面降级的动作数；分母为进入定位阶段的动作数；按站点、页面版本、动作风险和降级原因分层。
- **错误命中率**：分子为后验确认目标元素/实体与预期不一致的已执行动作数；分母为该操作面已执行且具有可判定目标的动作数；未知保留在分母，阈值 `calibration_required`。

## 验证清单

- [ ] 五类操作面分别记录能力、盲区和版本。
- [ ] 降级显式、可审计，高风险动作会重新确认。
- [ ] Accessibility tree 未被写成 DOM 完整镜像。
- [ ] API、DOM 变化或像素变化均未冒充业务成功。
- [ ] 页面可见性与授权明确分离。

## 项目与面试映射

- [[P0-02-项目总览|P0 工具实验]]：对同一任务实现 DOM、AX 和视觉三路定位并比较失败类型。
- [[P1-05-契约与接口|P1 运行时契约]]：固化 surface、observation version、target invariant 和 evidence。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？|Q-K07-010]]。

## 权威资料与事实边界

- [W3C WebDriver 2](https://www.w3.org/TR/webdriver2/)（英文，核验：2026-09-02）：定义浏览上下文、元素、交互、动作与截图等远程控制语义；当前页面标为 2026-07-02 Working Draft，不能外推所有浏览器已完全实现。
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)（英文，核验：2026-09-02）：说明 DOM 与 accessibility tree 的关系及 role/state/property 语义；不保证作者标注正确，也不定义通用 Computer Use API。

## 关联导航

[[K07-C11-章节导读|章节导读]] · [[K07-C11-N02-Observation版本浏览上下文与动作前置条件|下一页：闭环状态]] · [[K07-C08-章节导读|权限与审计]] · [[K07-领域地图]]

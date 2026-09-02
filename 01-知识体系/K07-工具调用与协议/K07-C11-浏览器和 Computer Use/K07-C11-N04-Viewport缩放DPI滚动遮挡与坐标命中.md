---
id: K07-C11-N04
title: Viewport、缩放、DPI、滚动、遮挡与坐标命中
type: knowledge
domain: K07-工具调用与协议
topic: 浏览器和 Computer Use
level: advanced
status: reviewed
aliases:
  - Browser 坐标变换
  - GUI 点击命中证据
tags:
  - agent/browser
  - computer-use/coordinates
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# Viewport、缩放、DPI、滚动、遮挡与坐标命中

## 一句话结论

坐标点击只有在 CSS 像素、截图像素、设备像素与屏幕坐标的变换链被记录，并且目标在当前 viewport 内、未被遮挡、实际 hit-test 命中时，才是可解释动作；“点在框中心”本身不是证据。

## 坐标空间

至少区分：

- **文档坐标**：包含滚动偏移的页面位置；
- **viewport CSS 像素**：`getBoundingClientRect()` 等返回值通常相对 viewport；
- **截图像素**：受截图裁剪、缩放和设备像素比影响；
- **设备/屏幕坐标**：受 OS DPI、窗口边框、显示器缩放和窗口位置影响。

概念换算可写为：

```text
document_css = viewport_css + scroll_offset
screenshot_px = (viewport_css - crop_origin_css) * screenshot_scale
screen_px = window_content_origin_px + viewport_css * effective_scale
```

公式是工程模型，不能假设所有驱动、远程桌面或多显示器环境共享一个 `effective_scale`。每条链必须以已知标记点或实际 hit-test 校验。

## Viewport 与遮挡

动作前检查：目标矩形与 viewport 是否相交、交互点是否在可见区域、sticky header/cookie banner/modal 是否覆盖、动画是否正在改变布局、iframe 是否有额外偏移、滚动是否完成。WebDriver 元素点击对 in-view center point 做命中判断：被其他元素遮挡可返回 `element click intercepted`，超出 viewport/不可交互可返回相应错误；这不代表所有裸坐标工具都自动执行这些检查。

## 点击证据包

```yaml
observation_id: obs-17
target_rect_css: {x: 1012, y: 732, width: 96, height: 40}
chosen_point_css: {x: 1060, y: 752}
viewport_css: {width: 1440, height: 900}
scroll_css: {x: 0, y: 812}
device_pixel_ratio: 1.25
screenshot_size_px: {width: 1800, height: 1125}
hit_test_target: element-ref-88
occluder: null
pre_screenshot_ref: sha256:...
post_screenshot_ref: sha256:...
```

证据包证明“哪个观察上的哪个点试图命中哪个对象”，仍不能证明业务成功；成功必须由后验页面谓词和外部回执验证。

## 最小可验证场景

在 100%、125%、150% OS 缩放和不同 browser zoom、scroll、sticky header 组合下点击同一低风险测试按钮。每个 case 记录矩形、变换与 hit-test，并注入 cookie banner 遮挡。组合数量与通过阈值取决于目标部署基线，未标定写 `calibration_required`。

## 工程契约

- 坐标必须携带 `coordinate_space`；裸 `(x,y)` 不进入执行器。
- observation 后发生 resize、zoom、DPI、scroll、window move 或 frame 变化时，原坐标立即失效。
- 优先实际可交互点和 hit-test，不固定使用几何中心。
- 遮挡检测失败返回机器错误，不通过偏移几像素盲试高风险按钮。
- 执行器保存动作前后截图时必须应用 PII/secret 脱敏和保留期限。

## 常见失败与诊断

| 失败 | 首查 | 收束 |
|---|---|---|
| 高 DPI 点偏 | CSS/截图/设备像素比 | 重建变换并用标记点校准 |
| scroll 后仍点旧位置 | observation 与 scroll generation | 重新截图和定位 |
| transparent overlay 截获点击 | elementsFromPoint/事件目标 | 标记遮挡，不做随机偏移 |
| iframe 内整体偏移 | frame rect 与嵌套坐标链 | 逐层转换并验证 context |

## 指标与分母

- **命中一致率**：分子为实际事件目标与目标元素身份一致的坐标 attempt 数；分母为可读取事件目标的坐标 attempt 数；按 DPR、zoom、viewport、显示器和浏览器分层。
- **遮挡漏检率**：分子为预检未报遮挡但执行时命中非目标对象的 case 数；分母为注入遮挡且实际执行预检的 case 数；发布阈值 `calibration_required`。

## 验证清单

- [ ] 坐标空间、DPR、zoom、viewport、scroll 均可追踪。
- [ ] iframe、window move 和多显示器变化使旧坐标失效。
- [ ] hit-test 与遮挡证据进入 attempt。
- [ ] 坐标命中没有冒充业务成功。
- [ ] 截图证据有敏感字段保护。

## 项目与面试映射

- [[P0-02-项目总览|P0]]：用缩放、滚动、遮挡矩阵验证坐标转换器。
- [[P1-05-测试与评测|P1 测试]]：保存目标 rect、实际命中对象和失败截图。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？|Q-K07-010]]。

## 权威资料与事实边界

- [CSSOM View Module](https://drafts.csswg.org/cssom-view/)（英文，核验：2026-09-02）：支撑 viewport、scroll、DOMRect/client rect 等坐标语义；当前为 Editor's Draft，且不定义 Agent 的 OS 级坐标转换。
- [W3C WebDriver 2](https://www.w3.org/TR/webdriver2/)（英文，核验：2026-09-02）：支撑 in-view center point、element click intercepted、not interactable 与 screenshot 事实；裸坐标工具是否做同等检查取决于实现。

## 关联导航

[[K07-C11-N03-语义定位Visual-Grounding歧义与元素身份|上一页：元素身份]] · [[K07-C11-章节导读|章节导读]] · [[K07-C11-N05-动作原语副作用等级与确认边界|下一页：动作原语]] · [[K07-领域地图]]

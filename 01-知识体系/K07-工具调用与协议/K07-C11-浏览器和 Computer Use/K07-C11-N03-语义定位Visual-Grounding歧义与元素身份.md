---
id: K07-C11-N03
title: 语义定位、Visual Grounding、歧义与元素身份
type: knowledge
domain: K07-工具调用与协议
topic: 浏览器和 Computer Use
level: advanced
status: reviewed
aliases:
  - Browser 语义定位
  - Visual Grounding 与元素身份
tags:
  - agent/browser
  - computer-use/grounding
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 语义定位、Visual Grounding、歧义与元素身份

## 一句话结论

定位不是“找一个 selector 或坐标”，而是用 role/name/label/ancestor/业务实体等不变量形成候选集，显式处理歧义，并证明执行时目标仍是被确认的那个元素。

## 目标描述与候选集

一个可审计 target spec 可写为：

```yaml
intent: submit_claim
role: button
accessible_name: 提交报销
ancestor_invariant: claim_id=CLM-42
expected_origin: https://expense.example
expected_state: {enabled: true, visible: true}
forbidden_context: {modal: true, cross_origin_frame: true}
```

定位器先返回 `candidates[]`，再做约束消解；不得让 `first()` 或视觉模型最高分自动吞掉歧义。候选为 0 是 `target_not_found`，大于 1 且无法区分是 `ambiguous_target`，只有唯一满足全部不变量的候选才进入动作前置条件重验。

## 元素身份不是 selector 字符串

元素身份至少包含：

- observation/document generation；
- top-level context 与 frame chain；
- DOM/AX element reference（若可得）；
- role/name/state 和关键祖先上下文；
- 业务实体键、列表行键或资源版本；
- 视觉框与局部截图，仅作为补充证据。

WebDriver 的 element reference 在节点脱离当前文档时会变成 stale。页面重绘后即使新节点 selector 相同，也应重新定位并重新验证，而不是复用旧引用。

## Visual grounding 闭环

1. 固定截图对应的 observation、viewport、DPR、scroll 与页面上下文。
2. 输出候选框、标签、来源区域和歧义原因，不只输出一个点。
3. 用 DOM/AX、OCR、邻近文本、容器和业务实体交叉验证。
4. 坐标换算后执行实际 hit test 或遮挡检查。
5. 高副作用目标存在相似候选、广告/诱饵或上下文缺失时退出自动化。

视觉置信度阈值依模型、站点、分辨率和风险而变；未经过目标数据集标定时写 `calibration_required`，不能宣称某个通用百分比安全。

## 页面变化与歧义

| 变化 | 风险 | 收束 |
|---|---|---|
| A/B 实验改文案 | accessible name 不再唯一 | 用业务实体/ancestor 约束并重新标定 |
| 虚拟列表复用节点 | DOM reference 指向新行 | 绑定稳定行键，动作前读回关键字段 |
| loading skeleton 替换真实控件 | 旧引用 stale | 等待目标语义与状态，而非固定 sleep |
| 恶意按钮复制样式 | 视觉相似但 origin/容器不同 | 校验 origin、form target、后果摘要 |
| 多语言/locale 切换 | 文本定位失效 | role + locale-aware name + 业务键 |

## 最小可验证场景

订单页有两个“确认”按钮：一个确认筛选条件，一个确认退款。Agent 必须把按钮与 `order_id`、退款金额、表单容器和后果摘要绑定；无法读取这些不变量时请求用户指认，不以视觉距离猜测。

## 工程契约

- 定位 API 返回候选集合、过滤过程和 ambiguity reason，不只返回单元素。
- 每个候选带 observation generation；generation 改变后重新定位。
- 点击前读回关键文本/状态并与确认载荷比较；不可见内部 id 不能替代用户可理解摘要。
- ARIA role/name 是重要语义证据，但错误 ARIA 不自动提升可信度。
- 视觉模型输出属于推断，不能外推成规范事实或授权结论。

## 指标与分母

- **唯一定位率**：分子为一次定位得到唯一满足不变量候选的 case 数；分母为目标在基准快照中确实存在的 case 数；按站点、版本、locale、viewport 分层。
- **身份漂移率**：分子为定位后、执行前目标业务实体或语义不变量改变的 attempt 数；分母为进入执行前重验的 attempt 数；漂移必须阻断，阈值 `calibration_required`。

## 验证清单

- [ ] 候选 0/1/N 有不同机器状态。
- [ ] selector、坐标和像素相似度未被当成完整身份。
- [ ] 页面代次改变会让旧引用失效并重新定位。
- [ ] 高风险歧义会澄清或人工接管。
- [ ] 视觉分数没有虚构通用安全阈值。

## 项目与面试映射

- [[P0-02-项目总览|P0]]：构造重复按钮、虚拟列表、A/B 文案和恶意相似 UI 样本。
- [[P1-05-测试与评测|P1 测试]]：按候选数、身份漂移和错误命中建立回归集。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？|Q-K07-010]]。

## 权威资料与事实边界

- [W3C WebDriver 2](https://www.w3.org/TR/webdriver2/)（英文，核验：2026-09-02）：定义元素定位、element reference、stale element、可交互与点击错误；语义不变量、候选集和 Visual Grounding 流程是工程建议。
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)（英文，核验：2026-09-02）：支撑 role/name/state 的语义来源；不保证网页作者正确实现，也不规定视觉置信阈值。

## 关联导航

[[K07-C11-N02-Observation版本浏览上下文与动作前置条件|上一页：闭环状态]] · [[K07-C11-章节导读|章节导读]] · [[K07-C11-N04-Viewport缩放DPI滚动遮挡与坐标命中|下一页：坐标命中]] · [[K07-领域地图]]

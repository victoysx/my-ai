---
id: K16-C13-N09
title: 任务Locale设备辅助技术故障测试矩阵与真实用户分层
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent无障碍国际化测试矩阵, A11y I18n Test Matrix]
tags: [ux/testing, accessibility/evaluation]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# 任务 × Locale × 设备 × 辅助技术 × 故障测试矩阵与真实用户分层

## 一句话结论

可访问性和国际化证据必须绑定任务、locale、设备/浏览器、辅助技术、版本和故障；自动规则、人工语义审查、AT 兼容测试与代表性真实用户研究各回答不同问题，任何一层都不能独占“可用”结论。

## 测试合同

```text
TestCell = {
  task_id, risk, locale, language, script,
  device, browser, assistive_technology, input_mode,
  system_version, translation_version, locale_data_version,
  fault, oracle, evidence, result
}
```

矩阵不追求所有笛卡尔积，而按用户覆盖、任务风险、差异机制和历史故障选择代表组合；被省略的组合、理由和外推边界必须公开。

## 四层证据

| 层 | 能发现 | 不能证明 |
|---|---|---|
| 自动规则 | 缺标签、对比度、部分结构/代码错误 | 任务可理解、焦点合理、翻译正确 |
| 人工语义审查 | name-role-value、内容顺序、术语和格式问题 | 目标 AT/设备真实兼容 |
| AT/设备测试 | 键盘、读屏、语音、缩放等组合行为 | 代表性用户均能完成任务 |
| 真实用户研究 | 策略、理解、恢复和认知负担 | 所有人群、所有版本或因果收益 |

## 必测故障

- 引用/附件不可访问、翻译缺失、RTL 混排、日期币种歧义。
- 权限拒绝、timeout、partial、unknown、陈旧状态和语言切换。
- 读屏漏播/重复播报、焦点丢失、仅颜色状态、不可取消路径。
- AT 或 locale 数据回退、供应商翻译版本变化、离线/弱网。

每个失败记录受影响任务、关键群体、可恢复性、权威状态与 owner，不把放弃、N/A 或策略拒绝从分母静默删除。

## 最小验证

预注册三类核心任务和高风险故障，为每类选择至少一个 LTR、一个 RTL、一个非默认数字/日期组合，以及键盘和目标读屏组合；具体组合数、通过阈值和样本量均由用户分布与真实基线校准，未校准写 `calibration_required`。自动扫描通过后仍须执行 AT 和真实用户任务。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| 只跑自动扫描 | 绿灯但任务阻断 | 补人工/AT/用户证据 |
| 矩阵爆炸 | 大量低价值组合拖慢发布 | 按机制/风险/覆盖抽样 |
| 单一高手代表全部 | 新手或不同 AT 失败 | 按经验与 AT 切片 |
| N/A 当 0 或通过 | 分母被错误稀释 | 审核 eligibility 与缺失 |
| 一次通过永久复用 | 版本变化后回归 | 绑定所有依赖版本 |

## 验证清单

- [ ] 测试单元绑定任务、locale、设备、AT、故障和版本。
- [ ] 自动、人工、AT 与真实用户证据分层。
- [ ] 正常、拒绝、partial、unknown、回退和恢复均覆盖。
- [ ] 关键群体、放弃、N/A 与缺失单列。
- [ ] 样本与阈值有基线，否则标 `calibration_required`。

## P0–P4 与项目连接

- P0：建立最小风险任务和差异机制矩阵。
- P1：自动规则、人工语义和少量 AT 夹具。
- P2：代表性真实用户与故障任务受控研究。
- P3：版本回归、线上阻断监测和缺陷闭环。
- P4：平台复用矩阵结构，不替产品选择目标人群。

## 面试连接

关联：[[QB-K13-数据评测与实验#Q-K13-002：怎样构造代表性任务集并防止数据泄漏？|Q-K13-002]] · [[QB-K16-交互体验与可信呈现#Q-K16-008：人工审批、纠错、反馈与无障碍如何形成闭环？|Q-K16-008]]

回答讲分层证据和风险抽样，不承诺自动工具、单个读屏器或单个用户代表真实可用性。

## 参考资料

1. W3C WAI, [Evaluating Web Accessibility Overview](https://www.w3.org/WAI/test-evaluate/)，核验日期：2026-09-02。**范围与外推边界**：明确无单一工具可判定可访问性，需要人类评估；不规定 Agent 测试组合或固定阈值。
2. W3C WAI, [Involving Users in Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/involving-users/)，核验日期：2026-09-02。**范围与外推边界**：真实用户能发现合规检查之外的问题，但单个用户不能代表所有同类用户。
3. W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/)，核验日期：2026-09-02，W3C Recommendation。**范围与外推边界**：成功准则是范围化 Web 内容证据，不给 locale×AT×任务抽样方法。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N08-偏好辅助技术数据隐私用途主体租户与撤回]] · [[K16-C13-N10-严重阻断误授权虚假状态硬门Shadow试点与持续复测]]

相关：[[K13-领域地图]] · [[K16-C14-章节导读|体验评测]] · [[Wiki首页]]

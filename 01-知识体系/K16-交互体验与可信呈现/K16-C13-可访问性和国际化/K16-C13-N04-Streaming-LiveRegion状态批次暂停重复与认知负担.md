---
id: K16-C13-N04
title: Streaming LiveRegion状态批次暂停重复与认知负担
type: knowledge
domain: K16-交互体验与可信呈现
topic: 可访问性和国际化
level: advanced
status: reviewed
aliases: [Agent流式无障碍播报, Accessible Streaming Status]
tags: [ux/accessibility, streaming/live-region]
created: 2026-09-02
updated: 2026-09-02
evidence_verified: 2026-09-02
---

# Streaming、Live Region、状态批次、暂停重复与认知负担

## 一句话结论

流式 token、进度事件和工具日志不能逐条塞入 live region；应把权威事件归并成有意义、可暂停、可重复、可跳过的状态批次，并让用户按需领取详情，避免读屏打断和认知过载。

## 三条通道分离

| 通道 | 内容 | 默认播报策略 |
|---|---|---|
| 内容流 | 草稿、段落、引用候选 | 不逐 token；按稳定段落或用户请求读取 |
| 状态流 | queued/running/waiting/partial/unknown/final | 只播有意义状态变化，携带对象和下一步 |
| 警报流 | 高风险失败、即将超时、需要决定 | 稀少且明确，不能让普通进度滥用 alert |

前端 reducer 只能将同一 `task_id/state_version` 的权威事件投影为消息。心跳、动画帧和模型“正在思考”文案不能伪造真实进度。

## 批次播报合同

```text
Announcement = {
  task_id, state_version, kind, object,
  summary, next_action, urgency,
  batch_key, replace_or_append, occurred_at
}
```

- 合并同一阶段的高频更新，只播阶段、可用结果、阻塞和需要用户决定的变化。
- 允许暂停自动播报、重复最近一条、打开完整日志和调整详细度。
- 中断后不要重播全部历史；按已确认 `state_version` 恢复。
- 语言切换或页面恢复时保留任务位置，不把旧消息当新事件。
- `aria-live`、`aria-busy`、atomic/relevant 等属性要按内容语义设计，并在目标 AT 上实测。

## 认知与语言负担

- 一条消息只表达一个状态、一个对象和一个可执行下一步。
- 避免“稍等”“快好了”等无证据安慰；unknown 就说明未知与查询入口。
- 首次出现的工具名、缩写和状态码提供简短解释；允许用户隐藏低价值细节。
- 超时、重复、乱序和 partial 需要一致术语，不能每轮换同义词。

## 最小验证

回放长任务事件：20 个内容块、乱序进度、依赖等待、partial、unknown、final 与一次语言切换。用目标读屏器检查是否只产生预期状态批次，用户能否暂停、重复、找到详细日志，并正确区分“请求已发送”“结果未知”“完成有 receipt”。事件数量和合并窗口由真实基线校准，否则写 `calibration_required`。

## 常见失败与诊断

| 失败 | 信号 | 诊断动作 |
|---|---|---|
| token 全播 | 读屏持续打断操作 | 比较内容流与状态流 |
| alert 滥用 | 普通更新抢占语音 | 审核 urgency 与 role |
| 重连全量重播 | 用户听到过期状态 | 记录 last acknowledged version |
| 动画伪进度 | UI 前进但事件未变 | 对齐权威时间线 |
| 不能暂停 | 用户只能静音整个读屏器 | 提供产品内播报控制 |

## 验证清单

- [ ] 内容流、状态流和警报流分离。
- [ ] 状态按权威版本批次播报，不逐 token。
- [ ] 用户可暂停、重复、跳过和领取详情。
- [ ] 乱序、重连、partial、unknown 和语言切换已回放。
- [ ] 阈值来自目标 AT 研究或标 `calibration_required`。

## P0–P4 与项目连接

- P0：列出必须播报与禁止伪造的事件。
- P1：实现状态批次和暂停/重复原型。
- P2：目标读屏器回放故障时间线。
- P3：监测重复、漏播、陈旧与虚假状态。
- P4：提供可配置通道合同，不统一吞掉业务优先级。

## 面试连接

关联：[[QB-K16-交互体验与可信呈现#Q-K16-002：流式输出如何既缩短等待感又避免“半句话已执行”？|Q-K16-002]] · [[QB-K16-交互体验与可信呈现#Q-K16-003：长任务的计划、进度与“仍在工作”应怎样可信呈现？|Q-K16-003]]

回答要把 token、状态和 alert 分开，再讲批次、暂停、重连去重与权威状态投影。

## 参考资料

1. W3C, [WAI-ARIA 1.2：Live Region Roles and Attributes](https://www.w3.org/TR/wai-aria-1.2/)，核验日期：2026-09-02，W3C Recommendation。**范围与外推边界**：定义 live region 语义，不给 Agent 事件合并窗口或认知负担阈值。
2. W3C WAI, [Understanding WCAG 2.2 SC 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)，核验日期：2026-09-02。**范围与外推边界**：要求状态变化可被辅助技术感知，不证明播报内容真实、简洁或任务可恢复。
3. W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/)，核验日期：2026-09-02，W3C Recommendation。**范围与外推边界**：包含暂停、停止、隐藏等成功准则，但不定义生成式流输出协议。

## 相关导航

上级：[[K16-C13-章节导读|可访问性和国际化]]

前后：[[K16-C13-N03-语义HTML-ARIA-NameRoleValue键盘焦点与错误恢复]] · [[K16-C13-N05-视觉听觉运动认知语音多模态等价替代与可访问附件引用]]

相关：[[K16-C02-章节导读|流式输出]] · [[K16-C11-章节导读|长任务和异步通知]] · [[Wiki首页]]

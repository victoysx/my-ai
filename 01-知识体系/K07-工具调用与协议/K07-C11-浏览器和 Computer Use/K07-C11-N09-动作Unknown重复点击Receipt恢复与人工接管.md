---
id: K07-C11-N09
title: 动作 Unknown、重复点击、Receipt、恢复与人工接管
type: knowledge
domain: K07-工具调用与协议
topic: 浏览器和 Computer Use
level: advanced
status: reviewed
aliases:
  - Browser Unknown 结果恢复
  - GUI 重复点击治理
tags:
  - agent/browser
  - computer-use/recovery
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 动作 Unknown、重复点击、Receipt、恢复与人工接管

## 一句话结论

点击超时、页面崩溃或按钮仍可见时，真实副作用可能已提交；运行时应冻结重复动作，查询外部 receipt/实体状态，无法判定则携带完整上下文交给人工，而不是再点一次“试试看”。

## 结果状态

```text
not_started  尚未越过动作前置闸门
in_flight    输入事件已发送，终态未判定
succeeded    页面后置条件与业务证据满足
failed       有明确拒绝/错误且确认副作用未提交
partial      已发生效果集合与未发生集合都可枚举
unknown      已越过可能提交点，但证据不足以判 success/failure
```

`unknown` 不是通用 error 的别名，而是对证据边界的诚实表达。传输 timeout、驱动断线、tab 被关、页面空白或按钮消失都不能单独把它变成 failed/succeeded。

## Receipt 优先级

1. 目标系统可验证的业务 id、版本和状态查询；
2. 服务端/网关与 attempt 关联的 receipt；
3. 页面结果中的业务编号，并通过独立查询确认；
4. 页面 DOM、toast、按钮状态或截图，仅作界面证据。

receipt 至少绑定 `principal/tenant/action/resource/payload_digest/attempt_id/occurred_at/status`。如果页面展示编号但无法关联主体、实体或载荷，只能作为候选证据。

## Unknown 收束流程

```text
deadline/driver failure
  → mark unknown + freeze duplicate action
  → query by attempt/business key/principal
      ├─ confirmed committed → succeeded + receipt
      ├─ confirmed rejected/not committed → failed; evaluate retry eligibility
      ├─ partial effects → partial; route C07 recovery
      └─ inconclusive → reconcile later or human takeover
```

不要在 GUI 层虚构 exactly-once。若目标系统提供幂等 key，应在 GUI/API 提交链路统一使用；去重范围、重试和查询策略归 [[K07-C06-章节导读|C06]]，补偿语义归 [[K07-C07-章节导读|C07]]。

## 重复点击风险

- 双击、Enter + click、自动化重发、用户并发点击可能产生多个请求；
- 按钮 disabled 只能减少部分重复，不证明服务端去重；
- 浏览器重试导航或用户 refresh 也可能重放表单；
- “按钮仍在”可能只是响应丢失/页面未刷新，不代表未提交。

执行器应把 `action_intent_id` 与每次 `attempt_id` 分开；unknown 时同一 intent 禁止新 attempt，除非查询确认未提交且 C06 规则允许。

## 人工接管包

接管界面应展示：用户目标、当前 principal/tenant/origin、最后可信 observation、目标元素与确认载荷、已发送 attempt、超时/断线点、外部查询结果、可能副作用、禁止重复动作原因和可选下一步。人工接管不是把“unknown”改成成功，而是让人基于同一证据继续。

## 最小可验证场景

Agent 点击“转账确认”后网络断开。页面未跳转，按钮仍在。运行时把 intent 锁定为 unknown，通过客户请求号和账户查询交易；查询仍不确定时停止自动化并交给人工，绝不再次点击。之后若发现已转账，receipt 与原 attempt 关联。

## 工程契约

- 可能副作用的输入事件一经发送，即使本地未收到响应也进入 in-flight/unknown 轨道。
- unknown 不自动 retry；先查询、对账或人工接管。
- UI 证据、工具 receipt、业务 receipt 分层存储，不用截图替代账本。
- 恢复后补写的是最终事实与证据，不篡改原 timeout/unknown 事件。
- C07 定义提交点、Saga 和补偿失败；本页只负责 GUI 侧识别与路由。

## 指标与分母

- **Unknown 收敛率**：分子为在观察窗口内通过 receipt/查询收敛到明确终态的 unknown intent 数；分母为全部进入 unknown 的 intent 数；观察窗口 `calibration_required`。
- **重复副作用率**：分子为同一业务 intent 产生多个非预期外部效果的 intent 数；分母为执行至少一个外部写 attempt 的 intent 数；按站点、动作、失败模式分层。

## 验证清单

- [ ] timeout/断线不被当成未执行。
- [ ] 按钮消失/仍在都不单独决定终态。
- [ ] unknown 会冻结重复动作并优先外部查询。
- [ ] intent_id、attempt_id 和 receipt 可关联。
- [ ] 接管包保留不确定性与当前风险。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：实现 GUI intent/attempt/receipt 状态机。
- [[P1-05-测试与评测|P1 测试]]：在提交前、请求已发、响应已回三个点注入断线。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？|Q-K07-010]]。

## 权威资料与事实边界

- [W3C WebDriver 2](https://www.w3.org/TR/webdriver2/)（英文，核验：2026-09-02）：定义远程命令、timeout、元素点击和错误等自动化事实；不承诺业务 exactly-once，也不定义外部 receipt。
- [NIST AI 600-1 GenAI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)（英文，核验：2026-09-02）：支撑风险测量、监控和人类监督背景；unknown 状态机与接管包是工程外推。

## 关联导航

[[K07-C11-N08-页面不可信间接注入恶意UI与外传防护|上一页：不可信页面]] · [[K07-C11-章节导读|章节导读]] · [[K07-C11-N10-跨浏览器回归故障注入可访问性与安全门禁|下一页：发布门禁]] · [[K07-C06-章节导读|重试与幂等]] · [[K07-C07-章节导读|事务与补偿]]

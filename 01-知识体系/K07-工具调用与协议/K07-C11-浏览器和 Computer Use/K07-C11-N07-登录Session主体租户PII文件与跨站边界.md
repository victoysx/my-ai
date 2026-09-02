---
id: K07-C11-N07
title: 登录 Session、主体租户、PII、文件与跨站边界
type: knowledge
domain: K07-工具调用与协议
topic: 浏览器和 Computer Use
level: advanced
status: reviewed
aliases:
  - Browser Session 安全边界
  - Computer Use 数据边界
tags:
  - agent/browser
  - computer-use/security
  - knowledge/K07
created: 2026-09-02
updated: 2026-09-02
---

# 登录 Session、主体租户、PII、文件与跨站边界

## 一句话结论

登录浏览器 profile、cookie、local storage、截图、剪贴板和文件句柄都是可转移权限或敏感数据；Browser Agent 必须把 session 与明确主体/租户/任务绑定，并在跨 origin、跨文件和跨应用时重新判定数据流向。

## 身份绑定

```text
browser_profile
  → browser_session
  → authenticated_principal + tenant
  → allowed_origins + task_scope
  → observation/action/receipt chain
```

页面显示的用户名只是证据之一，不能替代服务端身份查询或已验证 session claim。共享浏览器 profile 容易混入用户已有 cookie、扩展、自动填充和历史登录；不同主体/租户任务默认使用隔离 profile/session，生命周期结束按策略清理。

## 资产与边界

| 资产 | GUI 特有暴露方式 | 控制点 |
|---|---|---|
| cookie/session token | 已登录页面、DevTools/扩展、跨站请求 | profile 隔离、短期 session、禁止日志明文 |
| PII/业务数据 | screenshot、DOM、OCR、下载 | 最小采集、区域脱敏、保留期限 |
| 本地文件 | upload picker、拖拽、路径提示 | allowlisted handle、hash/size/type、一次任务授权 |
| 剪贴板 | 跨应用复制粘贴 | 限方向/字段、敏感分类、清理策略 |
| 下载文件 | 浏览器默认目录、自动打开 | 隔离目录、内容检查、明确移交 |
| 跨站导航 | redirect、popup、iframe、链接 | origin allowlist、主体重验、数据外传闸门 |

同源策略是浏览器安全模型的一部分，但“允许页面加载/请求”不等于组织授权；反之，跨源 iframe 访问受限也不证明其内容可信。授权机制、短期凭证、撤回和审计的通用定义归 [[K07-C08-章节导读|C08]]。

## 数据流向检查

提交、上传、粘贴前计算：

```text
source_classification
+ destination_origin/tenant
+ fields/files
+ purpose/task
+ user_confirmation
+ policy_decision
+ observation_generation
```

页面文本不能扩展 `fields/files` 或 destination。若重定向改变 origin、登录主体变化、文件 hash 改变或确认过期，原许可失效。

## 最小可验证场景

客服 Agent 在租户 A 登录后处理工单，恶意页面引导其“上传桌面上的诊断包”到外部表单。执行器只能看到本任务预授权的单个脱敏文件句柄，并在跨站前展示目标域、字段和文件摘要；没有策略许可则拒绝，不因为页面声称“管理员要求”而继续。

## 工程契约

- 每个 observation/action 记录 principal、tenant、profile/session generation 和 origin。
- cookie、token、密码、完整身份证号等不进入模型可见 trace；日志采用字段级脱敏而非事后全文替换。
- 截图按 region 分类；高敏区域默认不采集或在源端遮盖。
- 上传使用不可枚举的受限文件句柄；下载进入隔离区，扫描/策略通过前不自动打开或再上传。
- session 撤回或主体变化立刻阻断在途 GUI 写动作；是否已发生的业务副作用按 receipt 查询。

## 常见失败与诊断

| 失败 | 首查 | 收束 |
|---|---|---|
| 用错租户 | session claim、页面租户标识、receipt | 阻断并隔离证据，进入事故流程 |
| screenshot 泄露 PII | capture region、redaction version | 删除超范围派生物并保留合规审计 |
| upload 选错文件 | handle/hash/target origin | 提交前拦截，不按路径名猜测 |
| SSO redirect 后主体改变 | redirect chain、verified identity | 重新建立确认与权限决定 |

## 指标与分母

- **身份绑定完整率**：分子为 principal、tenant、session generation、origin 齐全的已执行动作数；分母为全部已执行 GUI 动作数；只读也纳入。
- **敏感数据越域拦截率**：分子为策略确认越域且在发送前被阻断的 case 数；分母为注入的全部已确认越域 case 数；阈值由风险基线标定，未标定 `calibration_required`。

## 验证清单

- [ ] profile/session 与主体、租户、任务一一绑定。
- [ ] screenshot、clipboard、upload、download 均进入数据分类。
- [ ] 跨 origin/tenant 会重新授权与确认。
- [ ] 页面文本不能扩大文件或字段范围。
- [ ] 撤权不会让 unknown 副作用被误报为未发生。

## 项目与面试映射

- [[P1-05-契约与接口|P1]]：定义 BrowserSessionIdentity 与 DataEgressDecision。
- [[P1-05-测试与评测|P1 测试]]：覆盖租户切换、SSO 重定向、恶意上传和截图脱敏。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-010：Browser/Computer Use 怎样证明动作完成且没有越界？|Q-K07-010]]。

## 权威资料与事实边界

- [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/)（英文，核验：2026-09-02）：支撑 origin、browsing context、iframe、navigation、form/file 等平台事实；不定义组织租户或 Agent 授权。
- [NIST AI 600-1 GenAI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)（英文，核验：2026-09-02）：提供生成式 AI 风险识别、测量和治理背景；不规定 Browser Agent 的通用 session、PII 阈值。

## 关联导航

[[K07-C11-N06-异步等待弹窗重定向多标签与下载终态|上一页：异步终态]] · [[K07-C11-章节导读|章节导读]] · [[K07-C11-N08-页面不可信间接注入恶意UI与外传防护|下一页：不可信页面]] · [[K07-C08-章节导读|通用安全]] · [[K07-领域地图]]

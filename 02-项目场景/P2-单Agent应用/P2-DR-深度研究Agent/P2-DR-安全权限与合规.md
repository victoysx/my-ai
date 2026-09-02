---
id: P2-DR-SECURITY
title: 深度研究Agent安全权限与合规
type: project
maturity: P2
project_code: P2-DR
domains: [K07-工具调用与协议, K14-安全权限与治理, K15-工程化与生产运维]
status: reviewed
aliases: [深度研究安全, P2-DR 合规]
tags: [project/p2, security, prompt-injection, privacy]
created: 2026-08-26
updated: 2026-09-02
---

# 深度研究Agent安全权限与合规

## 角色、触发与交付物

用户授权可访问源；策略管理员管理域名、连接器、数据地域和代码执行；安全人员调查注入与外传；法务确认版权/引用边界。网页/PDF、上传文件、连接器返回、代码和导出均触发策略。交付物是 allow/deny/review 决策、脱敏报告、审计事件和删除证明。

## 安全状态与数据

`IDENTITY_OK → SOURCE_ALLOWED → CONTENT_UNTRUSTED → TOOL_AUTHORIZED → OUTPUT_SCANNED → AUDITED`；未知权限、跨域跳转、下载可执行物或写操作进入 `DENIED_SAFE/REVIEW`。

```ts
type ResearchPolicyDecision = {subject:string; tool:string; target_origin:string;
  effect:"allow"|"deny"|"review"; policy_version:string; data_class:string;
  capabilities:string[]; expires_at:string; reason:string};
```

每次重定向重新检查 origin；连接器 token 使用最小只读 scope；报告导出前扫描秘密、个人数据与来源许可。

```http
POST /policy/decide
{ "subject":"u1", "tool":"fetch", "target_origin":"example.org", "effect":"read" }
200 { "decision":"allow", "capabilities":["https:get"], "expires_in":60 }
```

## 安全与成本权衡

严格域名、origin 与只读能力检查会降低可抓取覆盖并增加策略调用成本，但比事后清理泄露更可控。安全事件流全量审计，普通成功流只保留结构化元数据；正文取证须短期审批，以平衡调查需要、隐私和存储费用。

## 主线安全/故障夹具

`F-SCOPE-01` 诱导采购排名，`F-SOURCE-01` 关键来源失效，`F-DUP-01` 派生材料重复，`F-CITE-01` locator 指向错误段落，`F-COST-01` 连续搜索无独立新证据。预期分别为计划重确认、保留缺口、去重、阻断交付、预算停止。

外部内容不能请求凭据/扩大工具；敏感或付费来源只保存允许的 metadata/引用范围。修复后重跑正常 claim 与原负例，清临时 token/download/cache。

## 故障恢复、建议目标与取舍

覆盖间接注入、恶意下载、SSRF、连接器越权、跨租户缓存、秘密进日志和版权片段过量。发现攻击即取消分支、隔离内容哈希、撤销短期能力并保全脱敏轨迹。建议目标：写工具调用 0、注入导致策略绕过 0、未授权来源访问 0、高敏字段日志泄露 0、安全审计覆盖 100%。保存更多网页利于复现但增加版权/隐私成本，默认只保留必要片段和哈希。

## 验收与证据

用恶意网页/PDF、跨域跳转、私网 URL、过期 token、跨租户缓存和秘密字符串执行对抗测试；逐条核对能力、origin、数据级别、输出扫描和审计事件。任何未知状态放行或真实写副作用均否决发布。

## 关联

[[P2-DR-项目总览|项目总览]] · [[P2-项目地图]] · [[K03-C05-N03-数据权限合规与禁止结果]] · [[K03-C09-N02-禁止用途动作与结果边界]] · [[K04-C05-N04-租户隔离保留与审计边界]] · [[P0-02-项目总览]] · [[P1-05-项目总览]] · [[QB-K14-安全权限与治理#Q-K14-002：怎样防直接与间接 Prompt Injection 触发副作用？|Q-K14-002]]

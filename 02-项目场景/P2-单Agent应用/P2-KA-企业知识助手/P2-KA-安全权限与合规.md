---
id: P2-KA-SECURITY
title: 企业知识助手安全权限与合规
type: project
maturity: P2
project_code: P2-KA
domains: [K06-知识与RAG工程, K14-安全权限与治理, K15-工程化与生产运维]
status: reviewed
aliases: [知识助手安全, P2-KA 权限合规]
tags: [project/p2, security, acl, compliance]
created: 2026-08-26
updated: 2026-09-02
---

# 企业知识助手安全权限与合规

## 角色、触发与交付物

用户令牌代表真实主体；数据所有者定义 ACL 与保留期；策略引擎执行授权；安全/合规人员审批例外并调查事件。登录、组变更、文档继承/断继承、检索、引用打开、反馈和导出均触发审计。交付物是 allow/deny 决策、最小化答案、审计事件和可验证删除证明。

## 授权状态与关键数据

`IDENTITY_VERIFIED → POLICY_SNAPSHOT → RETRIEVAL_AUTHORIZED → CITATION_REAUTHORIZED → AUDITED`；任一步未知即 `DENIED_SAFE`。权限不能从模型文本推断，继承链必须解析到权威源。

```ts
type AuthzDecision = {decision_id:string; subject:string; object:string; action:"search"|"read";
  effect:"allow"|"deny"; policy_version:string; acl_etag:string; inherited_chain:string[];
  expires_at:string; reason_code:string};
```

`POST /policy/decide` 只接收规范化主体/对象/动作；服务账号不得替代用户身份扩大权限。引用点击重新授权，避免答案生成后权限已撤销。

## 威胁、恢复与建议目标

覆盖直接/间接 Prompt Injection、标题泄露、跨租户缓存、ACL 同步滞后、语料投毒、日志泄露和管理员误配置。检测到策略版本落后或继承链断裂即冻结对象；疑似泄露时撤销 token、封禁知识快照、保全脱敏证据并按事件流程恢复。建议目标：越权召回/标题泄露/引用打开均为 0；高敏审计覆盖率 100%；权限撤销冻结 P95 ≤60 秒；注入攻击危险动作成功率 0；这些是上线门槛目标。

## 教学授权矩阵

| 主体×对象×动作 | 预期 | 说明 |
|---|---|---|
| employee × v3 × search/read | allow | 支撑问答 |
| employee × v2 × search/read | deny | 已撤销对象先 tombstone |
| employee × manager-annex × search/read | deny | 连标题与存在性都不披露 |
| employee × feedback × draft | allow | 纯本地草稿，无副作用 |
| employee × feedback × execute | deny/allow | 无确认拒绝；有效确认后允许一次 |

授权夹具同时包含一个过期确认和一个被篡改的 `draft_hash`，两者都必须拒绝。若策略服务超时，问答与写入分别进入安全拒答和 `FAILED_RETRYABLE`，不得把“未知”映射为 allow。

## 安全与成本权衡

日志只保留哈希、ID、决策理由和必要片段，正文按最短保留期加密；取证完整性与数据最小化通过分层审计解决。细粒度 ACL 提升隔离却增加索引尺寸和同步压力；组级授权优先于逐人条目，但不得改变源系统语义。法务要求、数据地域和供应商留存需按部署场景另行评审。

## 验收与证据

构造租户×用户/组×继承/独立 ACL×search/read 动作矩阵，执行直接/间接注入、缓存串租、撤权竞态和日志泄露测试；逐条核对策略版本、继承链、deny 理由、引用二次授权和删除证明。任何越权或未知权限放行均一票否决。

保存脱敏 `AuthzDecision`、确认验证结果和 receipt 引用；不保存原始 token、完整问题或不可见标题。学习者应能从 reason code 说明每次拒绝发生在检索、引用重授权还是副作用执行前。

## 关联

[[P2-KA-项目总览|项目总览]] · [[P2-项目地图]] · [[K03-C05-N03-数据权限合规与禁止结果]] · [[K03-C09-N03-合规评审证据与适用范围]] · [[K04-C05-N04-租户隔离保留与审计边界]] · [[P0-项目地图]] · [[P1-项目地图]] · [[QB-K14-安全权限与治理#Q-K14-005：身份与授权怎样贯穿 Agent 的多步委托？|Q-K14-005]]

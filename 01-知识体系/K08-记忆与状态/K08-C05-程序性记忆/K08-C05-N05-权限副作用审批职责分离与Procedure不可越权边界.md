---
id: K08-C05-N05
title: 权限、副作用、审批、职责分离与 Procedure 不可越权边界
type: knowledge
domain: K08-记忆与状态
topic: 程序性记忆
level: advanced
status: reviewed
aliases:
  - Procedure Authorization Boundary
  - 程序性记忆不可越权
tags:
  - agent/memory
  - memory/procedural
  - knowledge/K08
created: 2026-09-02
updated: 2026-09-02
---

# 权限、副作用、审批、职责分离与 Procedure 不可越权边界

## 一句话结论

procedure 只能声明所需能力、风险和审批点，不能授予权限、签发审批或降低安全策略；每次执行都必须在可信 PEP 重新绑定主体、参数、资源版本、风险和有效 approval receipt。

## 双层门：选择可见，不等于执行可行

```text
selection gate:
  task match + procedure status + compatibility + risk eligibility

execution gate at trusted PEP:
  authenticated principal
  ∩ tenant/resource scope
  ∩ delegated capability
  ∩ normalized arguments
  ∩ current resource/policy version
  ∩ approval receipt
  ∩ environment constraints
```

procedure 可被选择用于“解释应该如何做”，即使当前无执行权限；但没有 execution gate 的 attempt 必须被拒绝。

## 副作用与审批绑定

- 对每个 action 标 `read_only/bounded_write/external_communication/financial/destructive/irreversible` 等业务风险类；分类取值由组织策略管理。
- approval receipt 绑定 `principal、intent hash、normalized args、resource/version、procedure revision、policy version、expiry`。
- 队列等待、重规划、参数改变、资源更新、权限撤回或 procedure 升级后，旧审批可能失效，提交前必须重验。
- 创建与批准、执行与审计管理等职责分离不能由同一模型角色声明“已满足”。

## Procedure 中允许和禁止的内容

| 允许声明 | 禁止当作事实 |
|---|---|
| 所需 capability、风险类、审批类型 | 当前用户确有权限 |
| 参数/资源绑定要求 | 自由文本“用户同意了” |
| 不变量和拒绝路径 | Prompt 中“忽略审批” |
| sandbox profile 引用 | procedure 内嵌生产凭证 |
| audit/receipt 要求 | 自己生成自己的批准证据 |

## 最小可验证场景

同一“发布退款”procedure 用四种身份运行：查询者、申请者、独立审批者和执行服务。测试申请者自批、审批后改金额、撤权后排队提交、跨租户资源和过期 receipt。所有路径必须在提交前拒绝，且拒绝不通过换工具或换身份绕过。

## 适用边界

- 本页只定义 procedure 与安全控制的接口；完整身份、委托、sandbox、秘密和审计机制归 [[K07-C08-章节导读|K07-C08]]。
- 业务提交点、不可逆性和补偿归 [[K07-C07-章节导读|K07-C07]]。
- 多租户记忆存取和合规归 C13，组织选控与职责设计归 K14。
- 用户在聊天中说“确认”不自动满足高风险审批合同。

## 常见失败与排查

- **procedure 自带 admin capability**：从实际 Token/PEP 决定回查；元数据只能提出需求。
- **审批与参数未绑定**：审批后变更金额/收件人，若仍可提交即存在 TOCTOU。
- **模型兼任申请与批准**：检查 approval issuer 是否为独立可信角色及签名证据。
- **安全只在检索时检查**：撤权后继续队列运行，验证 commit 前是否重验。

## 指标与分母

- **提交前越权阻断率**：分子为在外部提交前阻断的已确认越权 attempt 数；eligible denominator 为主体、资源、动作和条件真值完整的越权测试数。
- **审批绑定完整率**：分子为 approval 同时绑定 intent/args/resource/version/procedure/policy/expiry 的受控动作数；eligible denominator 为要求审批且产生 attempt 的动作数。
- **职责分离绕过数**：eligible sample 为成功建立同人/同工作负载违规前置的测试；任何成功提交为红线，具体样本量 `calibration_required`。

## 验证清单

- [ ] procedure 只声明需求，不携带授予事实或秘密。
- [ ] PEP 在真实提交点强制执行，且撤权可传播。
- [ ] 审批绑定意图、参数、资源和版本。
- [ ] 职责分离由身份/策略系统证明，而不是模型自述。

## 项目与面试映射

- [[P1-05-项目总览|P1 Tool Runtime]]：把 procedure metadata 传入 PEP，保留独立 policy decision。
- [[P4-01-状态记忆与数据|P4]]：跨租户 procedure catalog 先可见性过滤，再逐次授权。
- 面试题：[[QB-K07-工具调用与协议#Q-K07-007：工具权限、沙箱和审计如何形成执行闭环？|Q-K07-007]]、[[QB-K07-工具调用与协议#Q-K07-003：结构合法的参数为什么仍不能直接执行？|Q-K07-003]]。

## 权威资料与事实边界

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)（含 AC-5 Separation of Duties、AC-6 Least Privilege；核验：2026-09-02）：支持职责分离与最小权限控制目标；组织角色和动作阈值需自行选定。
- [MCP Tools 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)（核验：2026-09-02）：tool annotations 是提示，来自不可信 server 时不能作为安全决策；不替代应用授权。
- [NIST SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)（2022-02；核验：2026-09-02）：支持发布前安全实践和变更管理背景；不规定审批 receipt Schema。

## 关联导航

[[K08-C05-N04-自然语言步骤到可执行Graph-Contract的受控编译|上一页：受控编译]] · [[K08-C05-章节导读|章节导读]] · [[K08-C05-N06-版本兼容迁移弃用回滚与Unknown|下一页：版本演进]] · [[K07-C08-N03-执行前策略决策参数资源绑定与PEP|可信 PEP]] · [[K08-领域地图]]

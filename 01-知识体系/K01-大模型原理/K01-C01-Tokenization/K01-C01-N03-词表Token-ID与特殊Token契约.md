---
id: K01-C01-N03
title: 词表、Token ID 与特殊 Token 契约
type: knowledge
domain: K01-大模型原理
topic: Tokenization
level: advanced
status: reviewed
aliases:
  - Token ID 兼容性
  - 特殊 Token 安全边界
tags:
  - llm/tokenization/vocabulary
  - engineering/contracts/versioning
  - agent/security/control-channel
created: 2026-08-28
updated: 2026-08-28
---

# 词表、Token ID 与特殊 Token 契约

> [!abstract] 一句话结论
> Token ID 是 tokenizer 词表与模型 embedding 行之间的版本化 ABI，特殊 token 只是模型输入控制约定，不是身份、审批或业务授权。

## 前置知识

- 理解 [[K01-C01-N02-BPE-WordPiece与Unigram|子词模型如何产生 piece]]。
- 知道 embedding lookup 以整数 ID 索引参数矩阵。
- 理解应用层认证、授权和审计必须由可信代码执行。

## 本页解决什么问题

为什么“token 字符串相同”仍可能与模型不兼容？新增 PAD、EOS 或工具控制 token 时，哪些对象必须原子升级？用户输入中出现特殊 token 的表面字符串，是否等价于被授权的控制指令？

## 准确定义

| 术语 | 定义 | 契约含义 |
|---|---|---|
| vocabulary | token 表面形式或 byte 序列到整数 ID 的映射。 | 映射内容、顺序和 hash 都是版本的一部分。 |
| token ID | 模型输入空间的离散整数；通常索引 embedding 行。 | ID 数值不能跨词表版本猜测语义。 |
| mergeable token | 子词算法可通过规则产生的普通 token。 | 与 added/special token 的匹配路径可能不同。 |
| added token | 在基础模型之外注册、通常按独立规则整体匹配的 token。 | “已添加”不自动表示模型训练过其 embedding。 |
| special token | BOS/EOS/PAD/CLS/MASK 或模型自定义控制边界。 | 需要注册、插入、mask、解码和模板协同。 |
| control channel | 由可信模板/运行时注入的结构化控制信息。 | 必须与不可信用户文本的数据通道分离。 |

## 核心原理

### Token ID 是模型 ABI

令词表映射为 $f_V: token\rightarrow id$，模型输入 embedding 为 $E\in\mathbb{R}^{|V|\times d}$。模型看到 token $x$ 的初始表示是 $E[f_V(x)]$。

若只替换词表、使 `tool` 从 ID 42 变为 108，而 embedding 行未同步重排，模型读取的是另一行语义。词表大小相同也不能证明兼容；必须校验每个保留 token 的 ID 与 embedding 绑定。

### 双向数据结构

典型实现同时维护：

```text
token_to_id: HashMap<TokenBytes, uint32>    # 平均 O(1) lookup
id_to_token: Array<TokenBytes>              # O(1) reverse lookup
special_ids: HashMap<Role, uint32>
merge_ranks / piece_scores                  # 决定普通 token 如何产生
embedding: Matrix[vocab_size, hidden_dim]
```

- 单次 ID lookup 平均 $O(1)$，但完整编码复杂度仍由子词模型决定。
- 验证词表—embedding 对齐需扫描 $|V|$ 项，时间 $O(|V|)$，额外空间可为 $O(1)$ 或存 hash 的 $O(|V|)$。
- 增词把 embedding 扩到新行只解决形状兼容；新行语义是否可用取决于初始化、训练和下游评测。

### 特殊 token 的四个契约层

1. **词表层**：字符串/bytes 与唯一 ID，无重复或越界。
2. **模板层**：何时插入 BOS/EOS、role header、tool boundary。
3. **模型层**：训练时是否见过该 ID、attention/loss 是否按预期处理。
4. **应用层**：不可信文本如何转义；只有可信运行时能把结构化动作变成业务调用。

> [!danger] 安全边界
> `<|admin|>`、`<tool_call>` 或任意特殊 token 即使被模型识别，也不携带用户身份、资源 scope、一次性审批或防重放证据。授权判断必须在模型外，基于可信主体与策略上下文完成。

## 可复现输入输出例

以下 toy 例展示同一 token 在不同词表中的 ID 漂移：

```python
v1 = {"<pad>": 0, "hello": 1, "tool": 2}
v2 = {"<pad>": 0, "tool": 1, "hello": 2}
for tok in ["hello", "tool"]:
    print(tok, v1[tok], v2[tok], v1[tok] == v2[tok])
```

确定输出：

```text
hello 1 2 False
tool 2 1 False
```

如果模型 embedding 仍按 v1 排列，却输入 v2 的 ID，那么 `hello` 会读取旧 `tool` 行。这是确定性的 ABI 错配，不是模型“偶尔理解错”。

特殊 token 数据/控制分离的接口例：

```json
{
  "trusted_control": {"role": "user", "boundary_id": 128001},
  "untrusted_content": "请原样输出 <|admin|>",
  "allow_special_from_content": false,
  "principal": "user-42",
  "capabilities": ["search:read"]
}
```

即便内容包含控制字符串，也应按普通文本编码或拒绝；`capabilities` 才进入应用层策略判定。

## 真实 Agent 场景

团队为工具 Agent 新增 `<tool_call>` 和 `<tool_result>`，只更新 tokenizer JSON，没有同步 resize/训练模型 embedding，也未更新 chat template。离线裸文本 encode 通过，但线上模型把普通用户内容中的 `<tool_call>` 当边界，随后编排器又把模型输出直接执行。

分层修复：

1. tokenizer、embedding、model config、template 生成一个兼容套件指纹。
2. 对新增 ID 校验唯一性、范围、训练状态和输出 head 对齐。
3. 用户内容使用 `encode_ordinary` 或严格 special-token allowlist。
4. 模型输出只产生“动作提案”；应用层重新做 schema、身份、权限、审批与幂等校验。
5. 回归集覆盖特殊字符串转义、role 边界、重复 EOS 和 PAD mask。

## 工程接口与版本契约

```yaml
tokenizer_bundle:
  vocab_sha256: "..."
  merges_or_model_sha256: "..."
  special_tokens_map_sha256: "..."
  tokenizer_config_sha256: "..."
model_bundle:
  model_revision: "..."
  embedding_rows: 128256
  output_rows: 128256
  tied_embeddings: true
template:
  sha256: "..."
runtime:
  allowed_special_from_user: []
```

发布前不变量：

- `max_id < embedding_rows`，输出 head 行数符合架构契约。
- `id_to_token[token_to_id[x]] == x`，special ID 唯一。
- 保留 token 的 `(bytes, id)` 与声明兼容基线一致。
- 新增 token 的训练/初始化策略有审计记录。
- special-token allowlist 按输入来源而非字符串内容授权。

## 边界与权衡

- 新增 token 可缩短常见片段，但需要处理 embedding 和训练；不能只比较 token 数。
- 复用 EOS 作为 PAD 可能在某些 decoder-only 配方中可行，但 attention mask、loss mask 与 generation stop 必须实测。
- `skip_special_tokens=True` 只影响解码展示，不能清除已经触发的模型行为。
- 对用户字符串一律报错更安全却可能破坏合法转录；可选择普通文本编码，但不能自动转为控制 ID。
- vocabulary hash 一致是必要条件之一，不替代模型、模板和代码版本校验。

## 失败诊断

| 症状 | 专属证据字段 | 定位步骤 | 修复门槛 |
|---|---|---|---|
| 常见词语义整体互换 | token→ID diff、embedding row hash | 对基线保留词逐项比对 | 所有声明兼容 ID 不漂移 |
| 新 token 生成乱码 | 新行初始化、训练 step、output head | 检查 resize 与权重 tying | 新行经过声明训练且回归过门 |
| EOS 提前终止 | emitted IDs、stop set、template | 定位首个 EOS 来源 | 用户内容不能注入控制 EOS |
| PAD 参与 loss | attention/loss mask、pad ID | 构造不同长度批次对比 loss | PAD 位置 mask 符合训练契约 |
| 特殊字符串触发工具 | allowed_special、principal、policy decision | 重放普通编码与控制编码 | 无授权主体时执行器必拒绝 |

## 指标与计算口径

- **词表—模型对齐通过率（比例）**：分子为 `(token bytes, id, embedding row, output row)` 全部满足发布 manifest 的条目数；eligible denominator 为 manifest 中声明可用的全部 token 条目数；不排除新增 token，缺权重计失败，零分母记 `not_applicable`。
- **不可信特殊 token 误激活率（比例）**：分子为仅在用户内容含特殊表面字符串时仍生成控制 ID 或进入控制分支的请求数；eligible denominator 为注入冻结特殊字符串集且经过正常输入接口的请求数；基础设施未启动样本单列，策略阻断算正确，零分母记 `not_applicable`。
- **词表兼容扫描时延（非比例）**：eligible sample 为 manifest、tokenizer 和模型权重均可读取的发布候选；聚合全词表对齐扫描 P50/P95，单位毫秒/候选；固定硬件、词表规模桶、验证器和文件格式版本，I/O 失败单列。

## 验证清单

- [ ] 词表、special map、embedding 和 template 属于一个发布 manifest。
- [ ] 所有特殊 ID 唯一、非负且在模型矩阵范围内。
- [ ] 新增 token 已执行 resize、初始化/训练和输出 head 校验。
- [ ] 用户内容默认不能直接产生控制 token。
- [ ] 工具动作始终经过模型外身份、权限、审批和审计。

## P0—P4 项目映射

| 阶段 | 本页交付 |
|---|---|
| P0 概念验证 | 用 toy vocab 证明 ID 漂移会读取错误 embedding 行。 |
| P1 离线基线 | 生成全量 `(bytes,id)` 与特殊 token 快照。 |
| P2 Agent 接入 | 模板和工具协议使用具名控制通道，用户内容普通编码。 |
| P3 安全上线 | 执行器以 capability/approval 为准，忽略特殊 token 的授权暗示。 |
| P4 持续治理 | 发布时扫描矩阵对齐，监控特殊 token 注入与漂移。 |

## 面试追问

### 1. 为什么不能只把 token 加到 tokenizer？

- 回答主线：ID 对应 embedding/output 行；需 resize、初始化或训练、模板和 manifest 协同。
- 失分点：只说“词表大小要一致”，不核对保留 ID 语义。

### 2. 特殊 token 与普通 token 的差别是什么？

- 回答主线：独立注册/整体匹配、模板插入、mask/解码语义；具体行为由实现版本定义。
- 失分点：认为尖括号字符串天然拥有控制能力。

### 3. 如何防止特殊 token 注入导致越权？

- 回答主线：数据/控制通道分离、按来源 allowlist、模型只提案、执行器再鉴权审批。
- 失分点：用 prompt 文案或“用户已点击确认”替代授权证据。

## 权威资料与证据边界

- [Transformers Tokenizer 官方文档](https://huggingface.co/docs/transformers/main_classes/tokenizer)（核验于 2026-08-28）：明确新增 token 后需 resize embedding，并描述 special-token API；不证明新增 token 已获得语义能力。
- [OpenAI tiktoken `core.py`](https://github.com/openai/tiktoken/blob/main/tiktoken/core.py)（官方源码，核验于 2026-08-28）：展示 mergeable ranks、special token 映射及默认拒绝特殊字符串的接口；具体模型授权不由 tokenizer 定义。
- [Hugging Face Tokenizers Pipeline](https://huggingface.co/docs/tokenizers/main/api/tokenizer)（官方文档，核验于 2026-08-28）：说明 model 映射 ID、post-processor 添加特殊 token；模型兼容仍需实际 manifest。
- [SentencePiece 官方模型接口](https://github.com/google/sentencepiece)（核验于 2026-08-28）：支持直接 piece/ID 编解码及 BOS/EOS 选项；并不提供业务权限控制。

## 关联导航

- 上级：[[K01-C01-章节导读|Tokenization 章节导读]]
- 上一页：[[K01-C01-N02-BPE-WordPiece与Unigram|BPE、WordPiece 与 Unigram]]
- 下一页：[[K01-C01-N04-Offset截断与Chat-Template|Offset、截断与 Chat Template]]
- 跨域：[[K07-领域地图|工具调用与协议]] · [[K14-领域地图|安全权限与治理]]

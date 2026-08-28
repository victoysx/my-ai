---
id: K01-C01-N04
title: Offset、截断与 Chat Template
type: knowledge
domain: K01-大模型原理
topic: Tokenization
level: advanced
status: reviewed
aliases:
  - Token Offset 与截断
  - Chat Template 输入契约
tags:
  - llm/tokenization/offsets
  - engineering/context/truncation
  - agent/prompting/chat-template
created: 2026-08-28
updated: 2026-08-28
---

# Offset、截断与 Chat Template

> [!abstract] 一句话结论
> offset、截断策略和 chat template 共同决定“哪些原文以什么控制边界进入模型”；只记录 token IDs 而不记录坐标系、模板版本和被删除区间，无法可靠复现 Agent 决策。

## 前置知识

- 了解 [[K01-C01-N01-Unicode字节字符与规范化|raw/normalized 坐标差异]]。
- 了解 [[K01-C01-N03-词表Token-ID与特殊Token契约|特殊 token 与 ID 契约]]。
- 理解上下文窗口按 token 预算而不是肉眼字符数限制。

## 本页解决什么问题

怎样把 token 映回原文证据？截断时如何避免丢掉系统约束、用户问题或工具回执？同样的 messages 为什么经过不同 chat template 会得到完全不同的模型输入？

## 准确定义

| 术语 | 定义 | 必须声明 |
|---|---|---|
| offset mapping | 每个非控制 token 对应输入子串的半开区间 `[start,end)`。 | 坐标系、规范化阶段、特殊 token 的空 offset 表示。 |
| truncation | 为满足最大长度而删除 token/片段的确定策略。 | 方向、保留优先级、stride、预算计算点。 |
| overflow window | 截断后保留的后续窗口，可与前窗重叠。 | 窗口 ID、原文 span、stride 与去重规则。 |
| chat template | 把结构化 messages/tools/documents 渲染成模型训练时约定序列的程序。 | 模板源码 hash、role、special tokens、generation prompt。 |
| prompt budget | `model_limit - reserved_output - fixed_control - safety_margin`。 | 每一项的 tokenizer 版本与计算时点。 |

## 核心原理

### Offset 是跨层映射，不是单个整数

完整链路应保存：

```text
raw UTF-8 bytes
  -> decoded code points
  -> normalized text
  -> pre-token spans
  -> token IDs
  -> template-added control IDs
```

普通 token 可有 raw/normalized span；BOS、role header 等由模板生成，没有原文 span，应使用 `None` 或具名 synthetic source，不能伪装成 `(0,0)` 后再当原文开头。

### 结构感知截断

朴素的右截断复杂度低，却可能删除最后的用户问题；朴素左截断则可能删除系统约束。Agent 更适合先给结构分配预算：

$$
B_{content}=L_{model}-B_{output}-B_{control}-B_{margin}
$$

```text
allocate(messages, B_content):
  keep system policy and latest user goal
  keep unresolved tool calls with matching results
  score older turns by relevance, recency, and dependency
  summarize or drop only whole semantic blocks
  render template, tokenize, and re-check exact length
  if still too long: fail or apply declared fallback
```

- 对 $m$ 个 message 排序选择通常为 $O(m\log m)$；若按稳定队列扫描可为 $O(m)$。
- 最终必须在**渲染模板后**重新编码，因为控制 token、空白和 tool schema 也消耗预算。
- 数据结构：message DAG/配对 ID、segment span、priority queue、overflow window manifest。

### Chat Template 是可执行输入协议

模板把：

```json
[{"role":"user","content":"2+2?"}]
```

渲染为某个模型期望的序列，例如教学格式：

```text
<|user|>\n2+2?<|eos|>\n<|assistant|>\n
```

模板不同，role token、换行、EOS 位置和 generation prompt 都可能不同。不能把其他模型模板复制过来后仅以“能生成文字”判定兼容。

## 可复现输入输出例

以下纯 Python 例明确按 code point 半开区间切片：

```python
text = "A中B"
tokens = ["A", "中", "B"]
offsets = [(0, 1), (1, 2), (2, 3)]
print([text[s:e] for s, e in offsets])
print([(s, e, len(text[s:e].encode("utf-8"))) for s, e in offsets])
```

确定输出：

```text
['A', '中', 'B']
[(0, 1, 1), (1, 2, 3), (2, 3, 1)]
```

这证明 code point offset `[1,2)` 对应的 UTF-8 byte 长度是 3；若下游把 1、2 当 byte offset，会切到非法字节中间。

模板预算的可复现算术例：

```text
model_limit=16, reserved_output=4, control_tokens=5, safety_margin=1
content_budget=16-4-5-1=6 tokens
```

这是教学输入，不代表任何具体模型的真实 token 数；真实预算必须由绑定 tokenizer 对最终模板编码计算。

## 真实 Agent 场景

客服 Agent 把历史、检索证据、tool schema 和用户问题拼入上下文。升级模板后多了 role/EOS token，但预算器仍按旧裸文本 token 数截断，最后一条退款限制被删。模型发起退款工具提案，应用层若没有独立策略门就可能造成高风险副作用。

工程链路：

1. messages、tools、documents 保持结构化直到模板渲染。
2. 为系统约束、当前目标、工具 call/result 对设置不可拆分段。
3. 用最终 tokenizer/template 精确计数后截断。
4. 输出 `kept_spans`、`dropped_segments`、`template_sha` 和预算分解。
5. 即使上下文含“允许退款”，执行器仍重新验证业务授权；模板不是授权层。

## 工程接口与版本契约

```json
{
  "messages_sha256": "…",
  "template_sha256": "…",
  "tokenizer_sha256": "…",
  "model_limit": 8192,
  "reserved_output_tokens": 1024,
  "truncation_policy": "semantic-block/v3",
  "offset_unit": "utf8_byte",
  "kept_raw_spans": [{"start": 0, "end": 120}, {"start": 840, "end": 1020}],
  "dropped_segment_ids": ["turn-4"],
  "input_ids_sha256": "…"
}
```

不变量：

- tool call 与对应 tool result 不允许只保留一半。
- 系统安全约束不可被普通优先级截断。
- `input_ids` 可由 messages + template + tokenizer 重建。
- 所有引用 token 可映回 raw evidence；synthetic token 明确标注。
- 超预算且无安全截断方案时显式拒绝或澄清。

## 边界与权衡

- 截断是信息选择，不是单纯数组切片；保留更多历史会挤压输出和证据预算。
- 摘要可缩短输入，但引入事实丢失与来源映射问题，应保留摘要 provenance。
- stride window 增加覆盖，也制造重复证据与额外成本。
- fast tokenizer 常提供 offset，坐标语义仍要以具体库/normalizer 为准。
- chat template 正确只表示格式符合模型契约，不表示内容真实、工具可执行或用户已授权。

## 失败诊断

| 症状 | 专属证据字段 | 定位步骤 | 修复门槛 |
|---|---|---|---|
| 引用落到相邻字符 | offset unit、raw span、normalizer map | 用多字节字符逐 token 回切 | gold span 完全匹配 |
| 最新问题消失 | dropped segment IDs、budget breakdown | 对模板前后 token 数逐段归因 | 当前目标始终被保留或明确拒绝 |
| tool result 无 call | call_id/result_id、segment decision | 检查原子段分组 | 配对完整率达到发布门 |
| 模型角色混乱 | rendered prompt、template hash、special mask | 与训练模板 gold 序列 diff | 角色边界 ID/顺序完全一致 |
| 升级后频繁超窗 | control/token count diff | 分解 tool schema、role、内容增量 | 新模板容量基线和回滚阈值已批准 |

## 指标与计算口径

- **offset 完全匹配率（比例）**：分子为 token 对应 raw byte span 与人工 gold 半开区间完全相同的 token 数；eligible denominator 为非 synthetic、gold span 完整且严格解码成功的 token 数；特殊控制 token 单列不进入分母，映射缺失计失败，零分母记 `not_applicable`。
- **关键段保留率（比例）**：分子为系统硬约束、当前用户目标和未决 call/result 对全部完整保留的超长请求数；eligible denominator 为渲染前超过预算且存在至少一个关键段的请求数；外部取消单列，无法安全容纳但被显式拒绝算正确处置、不算保留，零分母记 `not_applicable`。
- **模板固定开销（非比例）**：eligible sample 为 messages 结构有效且分别完成“空内容模板”和实际模板编码的请求；按 role/tool 配置桶聚合 synthetic/control token 数 P50/P95，单位 token/请求；固定 tokenizer、template、库版本和窗口，编码失败单列。

## 验证清单

- [ ] offset 字段明确 byte/code point/UTF-16 坐标。
- [ ] synthetic control token 不伪造原文 span。
- [ ] 截断在最终模板编码后复算精确 token 数。
- [ ] 系统约束、当前目标与 call/result 作为不可拆分块。
- [ ] 模板 hash、tokenizer hash 与 model revision 成套回放。

## P0—P4 项目映射

| 阶段 | 本页交付 |
|---|---|
| P0 概念验证 | 用 `A中B` 演示 code point 与 byte offset 差异。 |
| P1 离线基线 | 建多字节引用与模板 gold ID 序列。 |
| P2 Agent 接入 | 结构化预算器输出 kept/dropped span manifest。 |
| P3 安全上线 | 关键段不可拆，超预算 fail closed；执行器独立鉴权。 |
| P4 持续治理 | 监控关键段保留率、模板开销和引用 offset 回归。 |

## 面试追问

### 1. 为什么截断要在应用 chat template 后再做检查？

- 回答主线：模板加入 role/EOS/tool schema 等 token；裸内容预算低估真实长度。
- 失分点：只调用字符串 `len` 或按字符数预算。

### 2. 特殊 token 的 offset 应该是什么？

- 回答主线：它由模板合成，没有原文 span；用 `None`/synthetic source，而非伪造 `(0,0)`。
- 失分点：把所有 offset 当同一坐标系。

### 3. Agent 截断最危险的错误是什么？

- 回答主线：丢系统约束、当前目标、工具回执或证据 provenance；需结构原子性和显式拒绝。
- 失分点：把“模型还能回答”当作截断安全证明。

## 权威资料与证据边界

- [Hugging Face Tokenizers Encoding API](https://huggingface.co/docs/tokenizers/python/latest/api/reference.html)（官方文档，核验于 2026-08-28）：说明 token offsets 与 overflow encoding；具体 offset 单位需按所用实现验证。
- [Transformers Tokenizer 官方文档](https://huggingface.co/docs/transformers/main_classes/tokenizer)（核验于 2026-08-28）：列出 truncation、stride、offset mapping 和 chat-template 参数；默认策略不等于业务安全策略。
- [Hugging Face：Writing a Chat Template](https://huggingface.co/docs/transformers/en/chat_templating_writing)（官方文档，核验于 2026-08-28）：说明模板、role、EOS 与 generation prompt；不保证第三方模型兼容性。
- [Unicode UAX #29](https://unicode.org/reports/tr29/)（核验于 2026-08-28）：提供字素簇边界依据；token offset 仍由 tokenizer 实现定义。

## 关联导航

- 上级：[[K01-C01-章节导读|Tokenization 章节导读]]
- 上一页：[[K01-C01-N03-词表Token-ID与特殊Token契约|词表、Token ID 与特殊 Token 契约]]
- 下一页：[[K01-C01-N05-多语代码效率与Tokenizer迁移|多语、代码效率与 Tokenizer 迁移]]
- 跨域：[[K05-领域地图|上下文工程]] · [[K07-领域地图|工具调用与协议]]

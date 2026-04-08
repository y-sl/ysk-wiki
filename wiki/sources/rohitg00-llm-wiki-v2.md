---
title: Rohitg00 LLM Wiki v2
type: source
status: active
source_kind: article
source_url: https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2
confidence: high
last_confirmed: 2026-04-08
access: public
supersedes: []
superseded_by: []
related_entities:
  - LLM Wiki
  - Knowledge Lifecycle
  - Supersession
  - Crystallized Digest
created: 2026-04-08
updated: 2026-04-08
tags:
  - source
  - llm-wiki
  - v2
---

# Rohitg00 LLM Wiki v2

## TL;DR

这篇文章不是否定 Karpathy 的原始设想，而是在其基础上补齐“规模化后如何继续维护”的机制。

## 基本信息

- 作者: rohitg00
- 时间: 未单独标注
- 链接: <https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2>
- 类型: Gist / 方法论扩展
- 访问级别: public

## 关键信息

- 最小 wiki 架构依然成立，但不应停留在静态页面层
- 知识需要生命周期，例如 `confidence`、`retention`、`supersession`
- 当规模增长后，需要逐步引入结构层、搜索层和自动化层
- 对话和研究过程本身也应被结晶为可复用的知识单元

## 关键结论

- 结论: `schema` 文件决定了系统如何长期演化，因此它是知识库设计的核心。
  - status: active
  - confidence: high
  - source_refs: [[wiki/sources/rohitg00-llm-wiki-v2]]
- 结论: 随着知识量增大，仅靠 `index.md` 会逐渐吃力，需要增加更真实的结构和搜索能力。
  - status: active
  - confidence: medium
  - source_refs: [[wiki/sources/rohitg00-llm-wiki-v2]]
- 结论: 一次高质量的问答不应只产生临时答案，还应产生 digest。
  - status: active
  - confidence: high
  - source_refs: [[wiki/sources/rohitg00-llm-wiki-v2]]

## 提取到的实体与关系

- entities: `topic`, `concept`, `source`, `digest`, `knowledge graph`, `hybrid search`, `automation`
- relations:
  - `supports`: 对原始 LLM Wiki 结构形成方法论补充
  - `supersedes`: 对“纯目录就足够长期演化”的朴素假设形成替代
  - `related_to`: 与 lifecycle、confidence、quality control 高度相关

## 对知识库的意义

- 说明当前知识库可以保持简单起步，但规则层应尽早升级
- 为 digest、lifecycle 和 supersession 提供了直接的方法论依据
- 帮助我们区分“现在该做的轻量升级”和“以后再做的复杂能力”

## 生命周期备注

- last_confirmed: 2026-04-08
- supersedes:
  - “长期只靠 `index.md` 管理全部知识即可”
- superseded_by:

## 相关页面

- [[wiki/topics/llm-wiki]]
- [[wiki/concepts/knowledge-lifecycle]]
- [[wiki/concepts/confidence-scoring]]
- [[wiki/concepts/supersession]]
- [[wiki/concepts/crystallized-digest]]
- [[wiki/digests/2026-04-08-llm-wiki-v2-lite-upgrade]]


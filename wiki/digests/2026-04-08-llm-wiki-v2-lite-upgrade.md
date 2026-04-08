---
title: LLM Wiki v2-lite Upgrade
type: digest
status: active
confidence: high
created: 2026-04-08
updated: 2026-04-08
tags:
  - digest
  - llm-wiki
  - workflow
---

# LLM Wiki v2-lite Upgrade

## TL;DR

- 当前知识库不需要推翻重建，只需要在最小架构上补足生命周期、覆盖关系、digest 和审计轨迹。

## 输入材料

- [[wiki/sources/karpathy-llm-wiki-gist]]
- [[wiki/sources/rohitg00-llm-wiki-v2]]
- [[wiki/sources/meta-knowledge-for-rag]]

## 新形成的洞见

- 最小 wiki 架构和 v2 扩展并不冲突；前者解决起步，后者解决长期维护
- 比起马上上搜索和自动化，更值得优先落地的是 `confidence`、`status` 和 `supersedes`
- 高价值问答应该沉淀为 digest，否则最有价值的综合判断会停留在会话里

## 对现有知识库的影响

- 新增页面:
  - [[wiki/sources/rohitg00-llm-wiki-v2]]
  - [[wiki/concepts/knowledge-lifecycle]]
  - [[wiki/concepts/confidence-scoring]]
  - [[wiki/concepts/supersession]]
  - [[wiki/concepts/crystallized-digest]]
- 更新页面:
  - [[Home]]
  - [[index]]
  - [[log]]
  - `AGENTS.md`
  - [[schema/AGENTS]]
  - [[wiki/topics/llm-wiki]]
- supersedes:
  - “只要能收集页面就已经足够”

## 后续动作

- 每次 ingest 时至少提取 1 组结论状态和置信度
- 当问答本身形成框架时，优先创建 digest
- 等页数明显增加后，再考虑更强的搜索和自动化

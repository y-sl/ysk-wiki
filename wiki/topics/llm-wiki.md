---
title: LLM Wiki
type: topic
status: active
created: 2026-04-08
updated: 2026-04-08
tags:
  - topic
  - llm
  - knowledge-base
---

# LLM Wiki

## TL;DR

LLM Wiki 不是“问一次答一次”的资料检索方式，而是让 LLM 持续维护一个会生长的 Markdown 知识库。新资料进入后，不只是被检索，而是被整合到已有页面、索引和日志中。

## 核心方法

- 保留原始资料层，不直接污染原文
- 维护一个长期存在的 wiki 层，而不是把答案留在聊天记录里
- 用规则文件约束 LLM 的更新方式
- 用 `index.md` 解决快速总览，用 `log.md` 解决演化可追踪

## 为什么这套方式有价值

- 知识会沉淀，不会随着会话结束而消失
- 多个来源之间的关联可以被提前整理
- 历史结论能被持续修正，而不是每次都从零开始
- 很适合个人研究、长期学习、项目跟踪和读书整理

## 与常见 RAG 的区别

- 常见 RAG 更像“临时从文档堆里打捞相关片段”
- LLM Wiki 更像“把知识整理成越来越有结构的第二大脑”
- 二者不是对立关系；当 wiki 体量变大时，可以再给它补一个本地搜索侧车

## 最小落地架构

- `raw/`: 原始资料
- `wiki/`: 结构化知识页
- `schema/`: 维护规则
- `index.md`: 总目录
- `log.md`: 行动日志

## v2-lite 补充

- 给关键结论增加 `status`、`confidence` 和 `last_confirmed`
- 当新结论替代旧结论时，显式记录 `supersedes`
- 将高质量问答和研究结果沉淀为 digest，而不是只留在聊天记录里
- 让 `log.md` 不只是流水账，而是可审计的变更轨迹

## 当前稳定结论

- 结论: 第一版最重要的不是搜索能力，而是先建立稳定的知识更新流程。
  - confidence: high
  - source_refs: [[wiki/sources/karpathy-llm-wiki-gist]], [[wiki/sources/rohitg00-llm-wiki-v2]]
- 结论: 当资料量还小的时候，目录、链接和规则文件比向量库更重要。
  - confidence: high
  - source_refs: [[wiki/sources/karpathy-llm-wiki-gist]], [[wiki/sources/qmd]]
- 结论: 生命周期和覆盖关系应该尽早进入规则层，避免知识库越来越像静态笔记堆。
  - confidence: medium
  - source_refs: [[wiki/sources/rohitg00-llm-wiki-v2]]

## 低置信结论

- 小规模阶段暂时不需要独立知识图谱；目前用页面和关系字段即可。

## 已过时或已被替代的结论

- “只要有 `index.md` 就足够长期扩张”已经不再适合作为默认判断。
  - superseded_by: 当页面规模增大后，需要逐步引入更强的搜索和结构层。

## 工具建议

- 记录和浏览层: Obsidian
- 网页采集层: Obsidian Web Clipper
- 后期搜索层: `qmd` 或类似本地搜索工具

## 当前判断

- 第一版完全不需要复杂数据库
- 先把页面组织、命名、链接和更新规则跑顺
- 只有当资料明显增多、查找明显变慢时，再补搜索和自动化

## 冲突与边界

- 最小架构和 v2 并不冲突；v2 更像是对最小架构的长期维护补丁
- `knowledge graph`、`hybrid search` 和自动化都很有价值，但不应该在起步阶段过度实现

## 相关页面

- [[wiki/projects/personal-knowledge-system]]
- [[wiki/sources/karpathy-llm-wiki-gist]]
- [[wiki/sources/rohitg00-llm-wiki-v2]]
- [[wiki/sources/obsidian-data-storage]]
- [[wiki/sources/obsidian-web-clipper]]
- [[wiki/sources/qmd]]
- [[wiki/sources/meta-knowledge-for-rag]]
- [[wiki/concepts/knowledge-lifecycle]]
- [[wiki/concepts/confidence-scoring]]
- [[wiki/concepts/supersession]]
- [[wiki/concepts/crystallized-digest]]

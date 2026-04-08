---
title: Knowledge Lifecycle
type: concept
status: active
confidence: high
last_confirmed: 2026-04-08
created: 2026-04-08
updated: 2026-04-08
tags:
  - concept
  - lifecycle
---

# Knowledge Lifecycle

## 定义

- 一条知识不应该永远保持同等权重。它需要被标记为当前有效、暂时成立、可能过时，或已被替代。

## 为什么重要

- 没有生命周期的知识库很容易越来越像静态笔记堆
- 旧结论不被区分时，后续问答会误把历史判断当成现行判断

## 在本知识库里的用法

- 使用 `status: active | tentative | stale | superseded`
- 使用 `last_confirmed` 跟踪最近确认时间
- 在 lint 时优先检查 `tentative` 和长期未确认的页面

## 相关关系

- supports: [[wiki/concepts/supersession]]
- related_to: [[wiki/concepts/confidence-scoring]]

## 关键来源

- [[wiki/sources/rohitg00-llm-wiki-v2]]


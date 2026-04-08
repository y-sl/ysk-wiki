---
title: Karpathy LLM Wiki Gist
type: source
status: active
source_kind: article
source_url: https://gist.githubusercontent.com/karpathy/442a6bf555914893e9891c11519de94f/raw/ac46de1ad27f92b28ac95459c782c07f6b8c964a/llm-wiki.md
created: 2026-04-08
updated: 2026-04-08
tags:
  - source
  - llm-wiki
  - karpathy
---

# Karpathy LLM Wiki Gist

## TL;DR

核心主张是把 LLM 从“一次性问答接口”变成“持续维护 Markdown wiki 的协作者”。

## 基本信息

- 作者: Andrej Karpathy
- 类型: Gist / Markdown 说明
- 链接: <https://gist.githubusercontent.com/karpathy/442a6bf555914893e9891c11519de94f/raw/ac46de1ad27f92b28ac95459c782c07f6b8c964a/llm-wiki.md>

## 关键点

- 推荐把知识库拆成 `raw sources + wiki + schema`
- 建议使用 `index.md` 作为总目录，用 `log.md` 记录演化历史
- 重点不是临时检索，而是持续更新知识页、交叉引用和总结页
- LLM 更适合维护、归档、串联知识，而不是替代用户判断

## 对当前知识库的影响

- 当前目录结构直接采用了它的最小思想
- 主题页和来源页被分开，便于后续追溯和整合
- 后续每次问答都可以转化为 wiki 更新，而不仅是聊天输出

## 相关页面

- [[wiki/topics/llm-wiki]]
- [[wiki/projects/personal-knowledge-system]]


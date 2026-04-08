---
title: LLM Wiki Home
type: home
status: active
created: 2026-04-08
updated: 2026-04-08
tags:
  - home
  - llm-wiki
---

# LLM Wiki

这是一个本地优先、Markdown 优先、可由人和 LLM 共同维护的个人知识库。

它的目标不是“把所有资料都塞进来”，而是把高价值信息逐步沉淀为可复用的 wiki 页面：

- `raw/` 保存原始材料，不做改写
- `inbox/` 保存待处理材料
- `wiki/` 保存沉淀后的主题页、概念页、人物页、项目页、来源页和 digest 页
- `schema/` 保存维护规则和模板
- `index.md` 维护全局目录
- `log.md` 记录每次 ingest / query / lint 的动作

## 从这里开始

1. 把网页、PDF、摘录或想法放到 `inbox/`
2. 为每条高价值材料新建一个 `wiki/sources/*.md`
3. 提取关键结论、实体和关系
4. 把可以复用的知识更新到 `wiki/topics/`、`wiki/concepts/`、`wiki/people/`、`wiki/projects/`
5. 如果这次处理本身产出了新洞见，新建一个 `wiki/digests/*.md`
6. 同步更新 `index.md` 和 `log.md`

## 当前种子页面

- [[index]]
- [[log]]
- [[wiki/topics/llm-wiki]]
- [[wiki/projects/personal-knowledge-system]]
- [[wiki/projects/personal-knowledge-system-playbook]]
- [[wiki/sources/karpathy-llm-wiki-gist]]
- [[wiki/sources/rohitg00-llm-wiki-v2]]
- [[wiki/digests/2026-04-08-llm-wiki-v2-lite-upgrade]]
- [[schema/AGENTS]]

## 当前阶段

- 已完成最小可用版骨架
- 已升级到 `v2-lite` 工作流
- 已引入 lifecycle、confidence、supersession 和 digest 机制
- 仍然保持本地优先，不引入复杂自动化

## 当前约束

- 先不接自动化抓取
- 先不接向量库
- 先使用文件夹 + 链接 + 全局索引
- 资料量上来后再考虑接入 `qmd` 这类本地搜索

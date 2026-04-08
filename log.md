---
title: Activity Log
type: log
status: active
created: 2026-04-08
updated: 2026-04-08
tags:
  - log
---

# Activity Log

记录每次重要操作，避免知识库“发生了变化但没人知道为什么”。

## 格式

- 日期
- 动作类型: `ingest` / `query` / `lint` / `refactor` / `supersede`
- 影响页面
- 变更原因
- 生命周期影响
- 简短说明

## Entries

### 2026-04-08

- `ingest`
  - 影响页面: `Home.md`, `index.md`, `log.md`, `AGENTS.md`, `schema/AGENTS.md`, `templates/*`
  - 变更原因: 初始化最小可用知识库
  - 生命周期影响: 无
  - 说明: 建立 `raw + wiki + schema + index + log` 的最小架构
- `ingest`
  - 影响页面: `wiki/topics/llm-wiki.md`, `wiki/projects/personal-knowledge-system.md`, `wiki/sources/*`
  - 变更原因: 建立第一批种子内容
  - 生命周期影响: 新增 `active` 种子页
  - 说明: 新增 LLM Wiki 主题页和 5 个种子来源页
- `refactor`
  - 影响页面: `AGENTS.md`, `schema/AGENTS.md`, `templates/*`, `Home.md`, `index.md`, `log.md`
  - 变更原因: 引入 `v2-lite` 工作流
  - 生命周期影响: 增加 `confidence`、`status`、`last_confirmed` 和 `supersedes` 机制
  - 说明: 将知识库从最小版升级为带 lifecycle、digest 和 audit trail 的工作流
- `ingest`
  - 影响页面: `wiki/sources/rohitg00-llm-wiki-v2.md`, `wiki/concepts/*`, `wiki/digests/2026-04-08-llm-wiki-v2-lite-upgrade.md`, `wiki/topics/llm-wiki.md`
  - 变更原因: 吸收 LLM Wiki v2 的方法论补充
  - 生命周期影响: 新增 `active` 概念页与 digest 页
  - 说明: 将 v2 的 lifecycle、supersession 和 crystallization 落入当前知识库
- `ingest`
  - 影响页面: `wiki/projects/personal-knowledge-system-playbook.md`, `wiki/projects/personal-knowledge-system.md`, `Home.md`, `index.md`, `README.md`, `log.md`
  - 变更原因: 将 7 天上手清单和固定提示词沉淀到知识库
  - 生命周期影响: 新增 `active` 使用手册页
  - 说明: 为知识库补充可直接复用的日常使用场景和提示词清单

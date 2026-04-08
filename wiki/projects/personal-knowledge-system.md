---
title: Personal Knowledge System
type: project
status: active
confidence: high
last_reviewed: 2026-04-08
created: 2026-04-08
updated: 2026-04-08
tags:
  - project
  - knowledge-system
---

# Personal Knowledge System

## 目标

- 建立一个长期可维护的个人 wiki
- 把高价值网页、PDF、摘录和问题沉淀成可复用页面
- 让后续每次提问都能顺手完善这座知识库

## 范围

第一版先覆盖这几类内容：

- AI / LLM 相关文章
- 项目思路和方法论
- 读书摘录
- 重要人物和概念
- 个人长期研究主题

## 当前阶段

- 已完成基础目录结构
- 已完成维护规则和模板
- 已完成 `v2-lite` 升级
- 已完成 1 个主题页、6 个来源页、4 个概念页和 1 个 digest 页
- 尚未建立稳定的批量 ingest 节奏

## 下一步

- 先积累 10-20 条来源页
- 每次 ingest 至少提取一组 `status + confidence + source_refs`
- 当一次问答形成框架时，补一个 `wiki/digests/`
- 建立一条固定流程: 收集 -> 来源页 -> 主题页/概念页 -> digest -> 索引 -> 日志
- 等资料量增加后再考虑接入本地搜索

## 运行中的工作流

- ingest: 链接或资料进入 `inbox/` / `raw/` 后，整理为来源页并更新相关主题
- digest: 高价值问答或比较过程沉淀为 `wiki/digests/`
- lint: 后续按需巡检 `tentative`、`stale` 和 `superseded` 内容

## 风险与待决策

- 目前还没有半自动 ingest 和定期 lint
- `confidence` 的粒度仍偏手工，后续需要在实际使用中逐步校准

## 成功标准

- 你能在 1 分钟内找到某个主题的核心脉络
- 新资料能在一次处理后变成可复用页面
- 之后的问答会越来越依赖 wiki，而不是临时解释

## 相关页面

- [[Home]]
- [[wiki/topics/llm-wiki]]
- [[wiki/projects/personal-knowledge-system-playbook]]

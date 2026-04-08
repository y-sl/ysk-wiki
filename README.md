# LLM Wiki

一个本地优先、Markdown 优先、可由人和 LLM 共同维护的个人知识库。

这个仓库不是传统意义上的代码项目，它更像一个持续演化的知识系统。目标不是把资料简单堆起来，而是把网页、PDF、摘录、问题和对话逐步沉淀成可复用的 wiki 页面。

## 核心思路

- `raw/` 保留原始资料，不直接改写
- `wiki/` 保存沉淀后的知识页
- `schema/` 保存维护规则
- `index.md` 提供总目录
- `log.md` 记录每次 ingest / query / lint / supersede 的轨迹

当前工作流基于 `LLM Wiki` 的最小结构，并补充了一个 `v2-lite` 层：

- `status`: `active` / `tentative` / `stale` / `superseded`
- `confidence`: `low` / `medium` / `high`
- `last_confirmed`: 最近确认时间
- `supersedes`: 新结论替代旧结论的关系
- `digest`: 将高价值问答和研究过程结晶为可复用页面

## 目录结构

```text
llm-wiki/
├─ Home.md
├─ index.md
├─ log.md
├─ AGENTS.md
├─ README.md
├─ inbox/
├─ raw/
│  ├─ web/
│  ├─ pdf/
│  └─ notes/
├─ schema/
├─ templates/
└─ wiki/
   ├─ topics/
   ├─ concepts/
   ├─ people/
   ├─ projects/
   ├─ sources/
   ├─ digests/
   └─ daily/
```

## 从哪里开始

如果你是在仓库外部浏览，推荐先看这些文件：

- `README.md`: 仓库级说明
- `Home.md`: vault 内部首页
- `index.md`: 全局目录
- `log.md`: 最近做了什么
- `schema/AGENTS.md`: LLM 如何维护这座知识库

如果你是在 Obsidian 里使用，直接把这个仓库当成一个 vault 打开即可。

## 日常使用流程

1. 把链接、PDF、摘录或想法放进 `inbox/` 或 `raw/`
2. 为重要资料创建或更新 `wiki/sources/*.md`
3. 提取关键结论、实体和关系
4. 更新对应的 `topic / concept / project / person` 页面
5. 如果这次处理本身形成了新框架或新判断，创建 `wiki/digests/*.md`
6. 更新 `index.md`
7. 在 `log.md` 记录本次变化

## 当前已落地内容

- 最小可用版 wiki 骨架
- `v2-lite` 生命周期规则
- 来源页、主题页、概念页、digest 页模板
- `Karpathy LLM Wiki` 与 `LLM Wiki v2` 的种子来源页

## 关键页面

- `Home.md`
- `index.md`
- `log.md`
- `wiki/topics/llm-wiki.md`
- `wiki/projects/personal-knowledge-system.md`
- `wiki/projects/personal-knowledge-system-playbook.md`
- `wiki/sources/karpathy-llm-wiki-gist.md`
- `wiki/sources/rohitg00-llm-wiki-v2.md`
- `wiki/digests/2026-04-08-llm-wiki-v2-lite-upgrade.md`

## 当前约束

- 先不引入复杂自动化
- 先不接向量库
- 先使用文件夹、链接和全局索引管理知识
- 等页面数量明显增加后，再考虑引入 `qmd` 或其他搜索增强

## 适合这座知识库的内容

- AI / LLM 相关文章
- 方法论和项目思路
- 长期研究主题
- 读书摘录
- 人物、概念和决策记录

## 维护原则

- 原始资料与整理结果分层保存
- 结论优先于摘抄
- 来源透明优先于“看起来像真的”
- 旧结论可以保留，但应明确是否已过时或被替代
- 高价值对话不应只停留在聊天记录里

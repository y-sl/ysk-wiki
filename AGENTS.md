# LLM Wiki Workspace Rules

本目录是一个 Markdown 知识库，而不是普通代码仓库。

## 目标

- 把高价值信息持续沉淀为可复用的 wiki 页面
- 保留原始资料与整理后知识之间的映射
- 让后续的 LLM 协作以“更新知识库”为中心，而不是只产出一次性回答

## 工作方式

1. 新资料先进入 `inbox/` 或 `raw/`
2. 为每条重要资料创建或更新 `wiki/sources/*.md`
3. 提取关键结论、实体和关系
4. 将可复用内容沉淀到 `wiki/topics/`、`wiki/concepts/`、`wiki/people/`、`wiki/projects/`
5. 如果本次问答或研究形成了高价值总结，创建 `wiki/digests/*.md`
6. 更新 `index.md`
7. 在 `log.md` 留下结构化记录

## 硬性规则

- 不要直接改写 `raw/` 中的原始资料
- 不要把推测写成事实；推测请明确标注为“推断”
- 优先更新已有页面，避免制造重复页面
- 页面里的关键结论尽量能追溯到一个或多个来源页
- 删除页面前，先检查是否已有其他页面链接到它
- 回答问题时，优先引用现有 wiki 页面；必要时再引入新来源
- 高价值结论尽量附带 `confidence`、`status` 和 `last_confirmed`
- 当新结论明确替代旧结论时，使用 `supersedes` 或 `superseded_by`
- 当结论之间存在冲突但尚未解决时，明确标记 `contradicts`
- 对一次性高质量分析，优先结晶为 digest，而不是让它只留在聊天记录里

## 页面命名

- 主题页: `wiki/topics/<topic>.md`
- 概念页: `wiki/concepts/<concept>.md`
- 人物页: `wiki/people/<person>.md`
- 项目页: `wiki/projects/<project>.md`
- 来源页: `wiki/sources/<source>.md`
- 结晶页: `wiki/digests/YYYY-MM-DD-<topic>.md`
- 日志页: `wiki/daily/YYYY-MM-DD.md`

## 每次 ingest 的最小产出

- 一个来源页
- 至少一个被更新的知识页
- 必要时新增一个 digest 页
- `index.md` 的必要补充
- `log.md` 的记录

## 轻量结构层

优先从内容里识别这些实体类型：

- `topic`
- `concept`
- `person`
- `project`
- `source`
- `digest`

优先使用这些关系类型：

- `supports`
- `contradicts`
- `supersedes`
- `depends_on`
- `related_to`
- `mentions`

## 生命周期规则

- `status: active`
  目前可作为默认参考的内容
- `status: tentative`
  证据较弱或刚出现，仍需后续确认
- `status: stale`
  可能过时，但还没被明确推翻
- `status: superseded`
  已被更新结论替代，保留仅为追溯

`confidence` 建议使用 `low` / `medium` / `high`。

`last_confirmed` 记录最近一次确认时间，便于后续 lint。

## Digest 结晶规则

以下内容优先结晶为 digest：

- 一次问答产出了新的判断框架
- 多篇来源被比较后得出了新的综合结论
- 一次长期研究形成阶段性总结
- 某个主题的工作流被重新设计

digest 不是来源页，也不是主题页。它是“本次工作产生了什么新洞见”的沉淀层。

## 推荐页面结构

- TL;DR
- 关键事实
- 重要观点
- 与现有知识库的关联
- 未决问题
- 相关页面
- 参考来源

## 输出语言

- 默认使用中文
- 术语首次出现时，可以保留英文原词

## 例外

- 如果用户明确要求只做一次性回答，可以不更新 wiki
- 如果资料价值很低，可以只放在 `inbox/` 等待后续筛选

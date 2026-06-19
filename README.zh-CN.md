# 面向 Agent 可操作性的架构

这是 Agent-Operable Architecture 的中文说明。公开入口以英文 [README.md](README.md) 为主；这份文件保留较完整的中文叙述。

Agent-Operable Architecture 是一套软件架构框架，用来审查一个代码库是否能被人类和 AI agent 理解、修改和验证。

AI Coding 让“写代码”变便宜了，但它没有让真相、审查、验证和仓库上下文变便宜。一个仓库可能很容易被 agent 改动，却仍然很难被人类信任。

这个框架不先问“代码库是否优雅”，也不先检查它是否符合某种架构模式。它问一个更具体的问题：

> 一个容易犯错的 coding agent，和一个时间有限的人类 reviewer，能否在足够小的上下文里完成下一次可能发生的语义变化，并用明确证据证明重要行为没有被改坏？

这不是标准、benchmark、成熟度模型，也不是新的架构流派。它是一套工作中的工程框架，适合用于架构健康体检、仓库腐化诊断、source-of-truth 清理、验证拓扑审查和 AI Coding 可用性审查。

## 核心模型

先做两个校准：

1. **可能发生的变化**：这个仓库未来需要承受哪些变化？
2. **风险画像**：这个仓库实际承担了哪些承诺？

然后问四个问题：

1. **Where is the source of truth?** 真正的 source of truth 在哪里？
2. **Can semantic changes be completed locally?** 语义变化能否局部完成？
3. **What proves important behavior has not broken?** 什么能证明重要行为没有被破坏？
4. **Can repository context mislead humans or agents?** 仓库上下文会不会误导人类或 agent？

这些问题不是 checklist，而是根因定位工具。分层、DDD、Clean Architecture、DRY、生成代码、兼容性、灰度和回滚都不是自动结论。它们只有在连接到真实变化路径和风险画像时才构成架构证据。

## 审查尺度

一个好的 finding 应该回答：

| 维度 | 要回答的问题 |
| --- | --- |
| 变化相关性 | 哪个未来变化可能失败？ |
| 证据质量 | 哪些文件、schema、测试、import、生成产物、文档或 CI 行为支持判断？ |
| 根问题 | 问题属于 TRUTH、LOCALITY、PROOF、CONTEXT，还是它们的组合？ |
| Agent 失败模式 | AI agent 可能怎样改错、复制旧模式或相信错误上下文？ |
| 人类审查难点 | 为什么时间有限的 reviewer 可能漏掉？ |
| 最小修复 | 哪个最小动作能降低未来失败风险？ |
| 验证证据 | 什么可执行或可重复的检查能证明修复有效？ |
| 风险校准 | 建议是否匹配仓库真实承诺，而不是制造兼容性负担？ |

因此，好的 finding 不是“这里违反了某个模式”，也不是“这个文件太大”。好的 finding 会说明：哪个未来变化会失败，为什么当前仓库结构让失败更可能发生，以及什么证据能降低风险。

## 典型例子

详见 [docs/examples.md](docs/examples.md)：

- 同一个业务决策同时散落在 domain、API 和 UI；
- 过期 README 重新激活旧 source of truth；
- 生成代码没有标记，被当成手写模式模仿；
- migration 只有正向证明，没有 rollback 或 restore 证明。

## 仓库结构

- [docs/framework.md](docs/framework.md)：框架总览和审查顺序
- [docs/change-scenarios.md](docs/change-scenarios.md)：如何从未来变化出发
- [docs/risk-profile.md](docs/risk-profile.md)：如何按真实承诺校准审查强度
- [docs/core-questions.md](docs/core-questions.md)：四个核心问题
- [docs/review-protocol.md](docs/review-protocol.md)：只读审查协议和 rubric
- [docs/examples.md](docs/examples.md)：具体 architecture finding 示例
- [docs/evaluation.md](docs/evaluation.md)：如何评估框架使用质量
- [docs/glossary.md](docs/glossary.md)：术语表
- [templates/architecture-finding.md](templates/architecture-finding.md)：finding 模板
- [templates/review-report.md](templates/review-report.md)：review report 模板
- [templates/repo-profile.yaml](templates/repo-profile.yaml)：仓库画像模板
- [evals/rubric.yaml](evals/rubric.yaml)：轻量评估 rubric

## 适合用于

- 架构健康体检；
- source of truth / ownership 清理；
- 验证拓扑审查；
- agent 工作流里的上下文卫生审查；
- AI Coding 可用性审查。

## 不适合用于

- 强制某种架构模式；
- 在没有承诺的地方要求兼容性；
- 把每个坏味道都变成重构任务；
- 替代具体 PR review；
- 没有文件级证据就下结论。

## 相关工作

- [Agent Skill Control Theory](https://github.com/DBvc/agent-skill-control-theory)：用于设计、评估和演进 LLM agent skills 的框架。
- [DBX Skills](https://github.com/DBvc/skills)：用于规划、review、架构健康和工程工作流的 Claude/Codex skills。
- [db.oneir.xyz](https://db.oneir.xyz)：关于 AI Coding、架构、编程基础和软件判断的文章。

## 状态

版本：`0.2`

这个框架故意保持小。它是否有价值，不看措辞是否漂亮，而看它是否能让真实架构 review 少一点装饰性 finding，多一点根因、证据、验证路径，以及更少偏离原始模型的 AI-generated changes。

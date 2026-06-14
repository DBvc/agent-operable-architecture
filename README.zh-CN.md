# 面向 Agent 可操作性的架构

一套用于 AI Coding 仓库架构健康审查的实践框架。

AI Coding 让“写代码”变便宜了，但它没有让真相、审查、验证和上下文变便宜。一个仓库可能很容易被 agent 改动，却仍然很难被人类信任。

面向 Agent 可操作性的架构不先问“这个代码库优不优雅”，而是问一个更具体的问题：

> 一个容易犯错的 coding agent，和一个时间有限的人类 reviewer，能不能在足够小的上下文里，安全完成下一次可能发生的变化，并用明确证据证明没有改坏？

这是一个工作中的工程框架，不是标准。它用于帮助架构体检、仓库防腐和 AI Coding 可用性审查，避免把 review 变成模式崇拜。

## 框架

先做两个校准：

1. **可能发生的变化**：这个仓库需要承受什么变化？
2. **风险画像**：这个仓库实际承担了哪些承诺？

然后审查四个问题：

1. **TRUTH**：真相在哪里？
2. **LOCALITY**：变化能否局部完成？
3. **PROOF**：重要行为靠什么证明？
4. **CONTEXT**：仓库上下文会不会误导人或 agent？

兼容性、迁移、灰度、回滚、版本化不是所有系统都必须背的架构义务。它们只有在仓库真的存在承诺时才重要：public API、持久化数据、外部客户端、发布包、长期用户流程、安全/金钱路径，或者明确的产品承诺。

## 仓库结构

```text
docs/
  framework.md              英文总览
  framework.zh-CN.md        中文总览
  change-scenarios.md       如何从真实变化出发
  change-scenarios.zh-CN.md
  risk-profile.md           如何按真实承诺校准审查强度
  risk-profile.zh-CN.md
  core-questions.md         TRUTH / LOCALITY / PROOF / CONTEXT
  core-questions.zh-CN.md
  review-protocol.md        证据优先的审查协议
  review-protocol.zh-CN.md
  evaluation.md             如何评估框架和基于它的 skill
  evaluation.zh-CN.md
  glossary.md               术语表
  glossary.zh-CN.md

templates/
  repo-profile.yaml
  change-scenario.md
  architecture-finding.md
  review-report.md

scripts/
  collect_repo_signals.py   可选的只读仓库信号收集脚本

evals/
  cases.json
  rubric.yaml
```

## 适合用于

- 架构健康体检；
- 仓库腐化诊断；
- AI Coding 可用性审查；
- source of truth / ownership 清理；
- 验证拓扑审查；
- agent 工作流里的上下文卫生审查。

## 不适合用于

- 强制某种架构模式；
- 在没有承诺的地方强行要求兼容；
- 把每个坏味道都变成重构任务；
- 替代具体 PR review；
- 没有文件级证据就下结论。

## 状态

版本：`0.2`

这个框架故意保持小。它是否有价值，不看措辞是否漂亮，而看它是否能让真实架构 review 少一点装饰性 finding，多一点根因、证据和验证路径。

# 四个核心问题

面向 Agent 可操作性的架构使用四个问题。它们用来寻找根因，不是用来填 checklist。

## TRUTH：真相在哪里？

看事实和决策由谁拥有。

危险信号：

- 同一个状态枚举出现在 domain、API、UI、analytics 多处；
- API DTO 被当成 domain model；
- cache invalidation owner 不清楚；
- fixture 变成隐藏业务规则；
- 两个模块写同一份状态。

好信号：

- 核心状态和规则有明显 owner；
- 边界映射由生成或 exhaustiveness 保护；
- 不变量被命名并被强制执行；
- 示例和 fixture 不会被误当成政策。

## LOCALITY：变化能否局部完成？

看一次语义变化会扩散到多远。

危险信号：

- feature-private 规则从 shared barrel 导出；
- feature 模块互相直接 import；
- 一个常见变化触碰无关 package；
- public surface 意外膨胀；
- 循环依赖或隐式双向耦合。

好信号：

- 变化路径跟随 ownership；
- shared code 确实是 shared；
- public export 有 owner；
- 跨模块变化有契约保护。

## PROOF：重要行为靠什么证明？

看重要行为是否有可执行证据。

危险信号：

- 测试只是复述实现；
- 重要规则只存在于文字里；
- contract 行为没有回归测试；
- CI 有检查，但没保护真正有风险的不变量；
- 有数据承诺时，migration 或 schema 行为没有验证。

好信号：

- 测试命名了领域不变量；
- contract test 保护 public surface；
- type/schema 检查能防止映射过期；
- 高风险流程有明确的手动验证路径。

## CONTEXT：仓库上下文会不会误导人或 agent？

看 coding agent 或新维护者最先会读到什么。

危险信号：

- `AGENTS.md` 或 `CLAUDE.md` 指向过期文件；
- 生成代码没有标记；
- 旧示例看起来像权威规则；
- 模块入口不清楚；
- 规则只存在于老员工记忆里。

好信号：

- 权威文件容易找到；
- 生成代码明确标注；
- 局部文档和代码、测试一致；
- 顶层说明指向当前 source of truth。

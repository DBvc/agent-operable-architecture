# 框架总览

面向 Agent 可操作性的架构，是一套软件架构框架，用来审查代码库是否能被人类和 AI agent 理解、修改和验证。

它从一个朴素观察出发：AI 让编辑代码变便宜了，但软件架构里真正难的部分并没有同步变便宜。

它使用四个根问题：

- Where is the source of truth?
- Can semantic changes be completed locally?
- What proves important behavior has not broken?
- Can repository context mislead humans or agents?

一个仓库如果是 agent-operable 的，下一次可能发生的变化就应该能在有限上下文、有限影响半径和可执行证据下完成。

## 审查顺序

不要从架构模式开始。先从系统要承受的变化开始。

1. 识别可能发生的变化。
2. 识别仓库的风险画像和真实承诺。
3. 审查四个核心问题：TRUTH、LOCALITY、PROOF、CONTEXT。
4. 只报告有具体证据和未来变化失败路径的 finding。
5. 推荐最小、可验证的防腐动作。

## 为什么这不是模式审查

Clean Architecture、DDD、Hexagonal Architecture、DRY、依赖方向、小函数依然有用。但它们不是判决书。

它们只有在保护真相、局部性、证明和上下文时才重要。如果只是让一个简单系统看起来更“像架构”，那就不重要。

## 兼容性是有条件的

有些系统确实需要很强的兼容性纪律。公开 SDK、迁移、支付流程、外部 API、长期用户数据、安全边界都应该认真保护。

但不是所有系统都如此。一个只活两周的内部 prototype，不需要像公共平台一样背版本化、灰度和回滚成本。

规则很简单：

> 不要强求兼容。先识别承诺。然后保护真实存在的承诺。

# 评估

这个框架应该用 review 质量来评价，而不是看它听起来有多完整。

## 好信号

基于这个框架的 review 应该：

- 少报告装饰性 finding；
- 找到 ownership 和 proof 的根因；
- 不惩罚简单系统保持简单；
- 不在没有承诺的地方增加兼容性负担；
- 清楚说明不确定性；
- 给出可验证的修复方向。

## 坏信号

一个 review 很弱，如果它：

- 从某个架构模式开始找违规；
- 报告大文件却没有变化影响；
- 说“加测试”却不命名不变量；
- 把生成代码重复当成手写知识重复；
- 没有外部承诺却声称有兼容性风险；
- 在证明小动作无效之前就建议重写。

## 建议 eval case

1. 一个扁平结构、没有 public commitment 的 prototype。
2. 一个有意外 breaking API change 的公开 SDK。
3. 一个只有 happy-path 测试、没有 idempotency proof 的支付流程。
4. 一个 `CLAUDE.md` 指向过期 source of truth 的仓库。
5. 一个很大的 shared module，但 owner 清楚、contract test 完整，所以健康。
6. 一个很小的模块，但一个业务规则被复制到三处，所以不健康。

## 指标

可以追踪：

- finding precision；
- 过度架构导致的 false positive；
- 漏掉的 source-of-truth split；
- validation suggestion 质量；
- human reviewer 是否接受 finding；
- 后续改动是否减少重复错误。

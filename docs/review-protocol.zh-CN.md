# 审查协议

这个协议用于只读架构健康审查。

## 1. 确定范围

说明审查什么，不审查什么。

```yaml
scope:
  root: "packages/web"
  included_paths: []
  excluded_paths: []
  context_paths_read: []
```

## 2. 识别可能变化

列出仓库需要承受的两到五类变化。如果不知道，就明确说明，并保守推断。

## 3. 建立风险画像

判断仓库生命周期和已有承诺。不要发明兼容性义务。

## 4. 检查证据

使用能回答问题的最小证据集。优先看文件、import、测试、schema、CI、生成规则，而不是只看文字说明。

## 5. 询问四个问题

- **TRUTH**：Where is the source of truth?
- **LOCALITY**：Can semantic changes be completed locally?
- **PROOF**：What proves important behavior has not broken?
- **CONTEXT**：Can repository context mislead humans or agents?

## 6. 使用审查 rubric

写 finding 之前先检查：

| 维度 | 通过条件 |
| --- | --- |
| Change relevance | finding 指出了可能失败的未来变化。 |
| Evidence quality | finding 引用了具体文件、schema、测试、import、生成产物、文档或 CI 行为。 |
| Root question | finding 绑定到 TRUTH、LOCALITY、PROOF、CONTEXT，或它们的具体组合。 |
| Agent failure mode | finding 说明 coding agent 可能怎样改错、复制过期模式或相信错误上下文。 |
| Human review difficulty | finding 说明时间有限的人类 reviewer 为什么可能漏掉。 |
| Minimal remediation | 建议是足够小的防腐动作，而不是默认大重写。 |
| Validation proof | 建议包含可执行或可重复的验证。 |
| Risk calibration | 建议匹配真实承诺，不发明兼容性负担。 |

## 7. 过滤 finding

一个 finding 需要：

- evidence；
- future change that may fail；
- how an agent may go wrong；
- why human review is hard；
- minimal remediation；
- validation proof；
- risk profile。

不要单独报告 proxy smell。大文件、重复、依赖方向、目录形态、缺少某种模式，只有在连接到未来失败路径和 proof gap 时才是 architecture finding。

## 8. 输出路线图

使用三个桶：

- Now：小、高杠杆、可验证的动作；
- Next：需要计划的变化；
- Later：监控、文档、治理或更大的结构演进。

也要说明不要做什么。避免大重写和虚假的兼容性工作。

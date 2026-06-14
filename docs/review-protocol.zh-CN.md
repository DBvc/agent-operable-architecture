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

- TRUTH
- LOCALITY
- PROOF
- CONTEXT

## 6. 过滤 finding

一个 finding 需要：

- 具体证据；
- 未来变化失败路径；
- AI coding failure mode；
- human review impact；
- 有界修复方向；
- 验证路径；
- 置信度。

## 7. 输出路线图

使用三个桶：

- Now：小、高杠杆、可验证的动作；
- Next：需要计划的变化；
- Later：监控、文档、治理或更大的结构演进。

也要说明不要做什么。避免大重写和虚假的兼容性工作。

# 变化场景

架构只有在变化中才有意义。

在评价仓库之前，先问它要承受什么变化。没有可信未来变化的 finding，通常只是坏味道报告，不是架构诊断。

## 常见变化

- 新增实体状态。
- 修改权限规则。
- 增加产品流程。
- 修改 API 或 schema。
- 迁移持久化数据。
- 修改价格、账单或支付行为。
- 升级依赖。
- 拆分或合并模块。
- 生成新的 client 或类型表面。
- 把 prototype 变成产品功能。

## 记录什么

每个可能变化可以这样记录：

```yaml
change_scenario:
  name: "新增 suspended 用户状态"
  expected_owner: "domain/user"
  touched_surfaces:
    - domain model
    - API DTO mapping
    - billing behavior
    - UI labels
    - tests
  risk_if_missed: "billing 可能把 suspended 用户当成 active"
  proof_needed: "状态映射完整性测试"
```

## 为什么变化场景重要

同样的结构，在不同变化下可能健康，也可能不健康。

扁平目录对一个很小的 prototype 可能完全没问题。如果同一个系统要频繁承受 auth、billing、数据生命周期和外部 API 变化，它就可能变成风险。

很厚的兼容层对公开 SDK 可能是必须的。对没有外部消费者的内部工具，它可能只是负担。

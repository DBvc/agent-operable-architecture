# 风险画像

架构审查应该匹配仓库的真实风险。

一个 prototype、一个内部管理页、一个支付服务、一个公开 SDK，不应该得到同样的建议。

## 画像维度

```yaml
risk_profile:
  lifecycle: prototype | internal_tool | product | platform | public_library | regulated_or_security_sensitive | unknown
  expected_lifetime: days | weeks | months | years | unknown
  users: none | internal | customers | external_developers | unknown
  persisted_state: none | local | database | external_system | unknown
  public_surface: none | internal_api | public_api | sdk_or_package | unknown
  high_stakes_paths:
    - auth
    - permissions
    - billing
    - payments
    - privacy
    - compliance
  compatibility_relevance: high | medium | low | not_applicable | unknown
  rollback_relevance: high | medium | low | not_applicable | unknown
```

## 承诺

承诺，是未来变化不能随便破坏的东西。

例如：

- public API 行为；
- 持久化数据形状；
- 外部客户端；
- 已发布 package 的契约；
- 迁移窗口；
- 长期用户流程；
- 安全或隐私边界；
- 支付或账单不变量；
- 明确的产品承诺。

兼容性是对承诺的回应，不是审美要求。

## 两种错误

第一种错误是保护不足：改 public API 不扫消费者，迁移数据没有验证。

第二种错误是保护过度：给一个一次性内部 prototype 加版本化、adapter、feature flag 和复杂 rollout。

两者都是架构债。前者隐藏风险，后者制造复杂度。

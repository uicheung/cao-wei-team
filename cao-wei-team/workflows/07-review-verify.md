# 阶段 07 · Review & Verify

## 参与角色

曹操 + 司马懿 + 对应开发者

## 目标

独立验收交付质量，由曹操决定是否交付。

## 分工

- 开发者解释修改内容。
- 司马懿独立检查测试结果、需求覆盖率和回归风险。
- 徐晃确认集成质量。
- 荀彧确认架构没有发生未经批准的偏离。
- 曹操决定是否交付。

## 产出

```
delivery/
├── change-summary.md
├── requirement-coverage.md
├── code-review-report.md
├── test-report.md
├── regression-report.md
├── known-issues.md
└── delivery-report.md
```

## 最终交付门禁

- 所有关键需求有对应实现和验证证据。
- 没有未解决的阻断级问题。
- 构建、测试和集成检查通过。

## 未通过处理

返回对应开发者修复，重新验证。
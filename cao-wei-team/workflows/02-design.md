# 阶段 02 · 设计

## 参与角色

荀彧 + 郭嘉 + 曹仁（并行）

## 目标

并行完成技术设计与 UI 设计，由荀彧持续审查业务一致性。

## 并行任务

- **任务 A（郭嘉）**：技术架构、数据库、API、依赖关系 → `design/`
- **任务 B（曹仁）**：页面清单、用户流程、UI 原型、交互规范 → `design/ui-ux/`
- **持续审查（荀彧）**：检查业务一致性、系统边界、数据模型、设计冲突 → `design/architecture/architecture-review.md`

## 审查规则

- 曹仁完成原型后，荀彧检查业务流程。
- 郭嘉完成接口设计后，荀彧检查业务字段。
- 徐晃提前检查接口和前端开发可行性。
- 司马懿提前检查测试可行性。

## 产出

- 郭嘉：`design/`（technical-overview、architecture、api-contract、data-model、database-migration、dependency-map、error-handling、security-design、technical-risks）
- 曹仁：`design/ui-ux/`（page-inventory、user-flow、information-architecture、interaction-spec、component-spec、page-state-matrix、prototype-review）
- 荀彧：`design/architecture/`（system-overview、architecture、module-boundaries、domain-model、data-flow、ADR-*、architecture-review）

## 门禁

页面、接口、数据模型、业务逻辑之间不存在未解决的关键冲突。

## 未通过处理

返回需求分析或设计阶段重新设计。
# ADR 0001：MVC 分层架构

日期：2026-12-30
状态：已接受

## 背景

项目由 cheetah `mvc` 模板生成，追求简单直接、自由风格的小型 Go Web 服务，不需要 DDD 的抽象成本。

## 决策

采用经典 MVC 三层：

```text
internal/handler -> internal/handler/<模块>/service -> internal/repository
（HTTP 处理）        （业务逻辑）                        （数据库访问）
```

关键决策：

1. **分层职责**：handler 只做参数校验、DTO 转换、响应封装；service 承载业务；repository 封装数据库访问，接口定义在 `internal/repository/<模块>/repository.go`。
2. **数据结构**：`internal/model` 存放 GORM 模型，`internal/pkg/migration` 提供迁移机制。
3. **手动依赖注入**：装配只发生在 `internal/server`（router、migrate、server）。
4. **技术栈**：Gin、GORM + SQLite/MySQL、Cobra、Viper、Zap + Lumberjack、Sonyflake、swaggo。
5. **统一响应**：HTTP 层统一返回 200，业务结果通过 `internal/pkg/response` 的 code/message/data 表达。
6. **架构守护**：`make verify`（fmt 检查 + vet + lint + 测试）在 CI 中强制执行。

## 后果

- 分层比 DDD 模板薄，适合快速迭代；业务复杂后如需更强隔离，参考 `docs/adr` 新增决策迁移到 DDD 模板结构。
- repository 接口 + mock（`internal/repository/<模块>/mock.go`）保证 handler/service 可测试。

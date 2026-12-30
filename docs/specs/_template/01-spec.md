# <需求名>

## 背景与目标

一句话说明为什么做、做完达到什么效果。
示例：给 `health` 模块增加版本信息查询，便于部署后核对版本。

## 做什么

- 示例：`GET /api/v1/health/version` 返回当前版本号
- 示例：查询结果通过现有 `response.Response` 返回

## 明确不做什么

- 示例：不做版本自动更新，不改动数据库表结构
- 示例：不改动现有 `GET /api/v1/health` 的返回格式

## 对外契约

- 接口路径：`GET /api/v1/...`（请求参数、响应结构）
- 数据结构：示例 `response.Response`（`code / message / data`）
- 错误码：示例在 `internal/handler/<模块>/res/response_code.go` 注册

## 验收条件

- [ ] 示例：调用接口返回 200，`code` 为 0
- [ ] 示例：新增逻辑有单元测试覆盖，`go test ./...` 通过
- [ ] `make verify` 通过

## 尚未确定的问题

- 无（有就逐条列出，不要先按猜测实现）

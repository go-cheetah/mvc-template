# <需求名> 任务

按阶段顺序执行，前一阶段验证通过后再进下一阶段。每条任务都要能单独验证；写不出「怎么验证」，说明还没切够，要再拆。

## 1. 需求与契约

- [ ] 复制 `docs/specs/_template/` 为 `docs/specs/<需求名>/`，填写 `01-spec.md`（验证：背景、做什么、不做什么、对外契约、验收条件均已填写）
- [ ] 确认接口路径与错误码不冲突（验证：`01-spec.md` 中的路径、数据结构、错误码与现有 `res/response_code.go` 一致）

## 2. 数据与接口

- [ ] 建表 / 加字段，迁移可跑（验证：`make run` 后 `./data.db` 中表存在）
- [ ] 列表接口返回空数组（验证：curl 200 且 body 为 `[]`）

## 3. 业务与分层

- [ ] handler 只做参数与响应，业务逻辑在 service，数据库访问在 repository（验证：`go vet ./...` 通过，handler 不直接 import `pkg/database`）
- [ ] 失败路径返回约定错误码（验证：调用失败请求，`code` 与 `message` 与 `res/response_code.go` 一致）
- [ ] 单元测试覆盖新增 service 逻辑（验证：`go test ./...` 通过）

## 4. 装配与文档

- [ ] 在 `internal/server` 完成路由与依赖装配（验证：`make run` 启动正常，新路由可访问）
- [ ] 接口注解变更后执行 `make generate`（验证：本地已安装 swag 时生成成功，`make build` 通过；未跑则记「未验证」）

## 5. 验收与留痕

- [ ] 本地验收通过（验证：`make verify` 通过；lint 未安装时会跳过并打印安装命令）
- [ ] 勾选实际完成的任务，填写 `03-verify.md`（验证：三份文档齐全；没跑过的命令写「未验证」，不写成通过）

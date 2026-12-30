# mvc-template

cheetah 的 MVC 模板仓库（`go-cheetah/mvc-template`）。

使用方式：

```bash
cheetah create mvc -n <project>
```

## 仓库结构说明

- `*.tmpl` 文件在生成时会被渲染（变量：`{{ .Title }}` = 项目名/模块名），后缀 `.tmpl` 会被去掉。
- 其余文件原样复制到生成项目。
- `README.md.tmpl` 渲染后是生成项目的 README（生成时覆盖本仓库 README 的复制副本）。
- `AGENTS.md.tmpl` 渲染后是生成项目的 AI 编码约束（保持 <= 40 行）。

## 维护约定

- 规范优先落到 Makefile（`fmt`/`lint`/`test`/`verify`/`generate`）、`.golangci.yml` 和 CI，而不是写长文档。
- `docs/docs.go.tmpl` 是 Swagger 文档 stub，保证生成项目未跑 `make generate` 也能编译，会被 swag 覆盖。
- `go.mod.tmpl` 需要与代码实际 import 保持一致（SQLite 使用 `github.com/glebarez/sqlite`）。
- 修改后在本仓库同步 `internal/command/templates/mvc` 克隆，并用 cheetah 生成示例项目跑 `make verify` 验证。

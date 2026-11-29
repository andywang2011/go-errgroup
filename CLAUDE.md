# go-errgroup AI 开发上下文

> 单一事实源（中文）。`AGENTS.md` 是指向本文件的符号链接。
> monorepo 规则见 [../AGENTS.md](../AGENTS.md)；建库/发布规范见 [../docs/GO_LIBS.md](../docs/GO_LIBS.md)；职责索引见 [../GO_MODULES.md](../GO_MODULES.md)。

## 定位

- 独立 module `github.com/andywang2011/go-errgroup`：`golang.org/x/sync/errgroup` 增强（**包名 `errgroup`**）——panic 回收、可选 worker 池。
- 零 go-* 依赖的最简工具库；消费方：demo-script worker、各库内部并发。已发布 v0.2.0。

## Commands

```bash
go build ./... && go test ./...
go doc .
```

## API 概览（详见 doc.go / README）

- `group.go`：对齐 x/sync 的 `Go`/`Wait`/`WithContext`/`SetLimit`，额外 **task panic 被 recover 并转为 error 返回**（与上游行为差异点，doc.go 声明）。
- worker 池模式：限制并发数。

## 设计约束（doc.go 为事实源）

- 与上游 x/sync/errgroup 的差异必须写清（panic 回收语义）；不改变首个错误取消 ctx 的语义。
- 纯标准库 + x/sync；无 viper/env/Fatal/单例。

## 改库规则

- panic 回收 / 取消语义变更 = 破坏性 → CHANGELOG + major；行为变更 → CHANGELOG + 提醒人打 tag。
- 不碰应用侧 go.mod、不加 replace。
- 测试：panic 转 error、首错取消、limit 并发数、Wait 返回；`-race` 必跑。
- README 仅四段；Quick start 与 `example_test.go` 逐字一致；导出标识符英文 godoc。

## 文档索引

[doc.go](doc.go) · [README.md](README.md) · [CHANGELOG.md](CHANGELOG.md) · [examples/](examples/) · [../docs/GO_LIBS.md](../docs/GO_LIBS.md)

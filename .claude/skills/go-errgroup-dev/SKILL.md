---
name: go-errgroup-dev
description: >-
  Modify, extend, or fix the go-errgroup library (x/sync/errgroup with panic
  recovery and worker pool). Use when the user asks to change go-errgroup itself
  or a concurrency defect is found. Not for app-side goroutine code.
---

# go-errgroup 库开发

事实以 [CLAUDE.md](../../../CLAUDE.md) 为单一事实源；通用规范见 [docs/GO_LIBS.md](../../../../docs/GO_LIBS.md)。

## Hard rules

- panic 回收与首错取消语义 = 调用方契约，变更 = 破坏性 → CHANGELOG + major。
- 保持与 x/sync/errgroup 对齐的最小差异原则；不加业务耦合功能。
- 提醒人打 tag；不碰应用侧 go.mod。

## 流程

1. 读 [doc.go](../../../doc.go)（差异声明）。
2. 实现 + 测试（panic/取消/limit/Wait 返回；`go test -race ./...` 必跑）。
3. 同步 doc.go / example_test.go / CHANGELOG.md。
4. 提醒打 tag。

## Done checklist

- [ ] race 通过
- [ ] 差异语义有测试与文档
- [ ] CHANGELOG / example 已同步；已提醒打 tag

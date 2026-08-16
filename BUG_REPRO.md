# Bug reproduction

## Bug

外部 ESLint 已取消但进程仍继续运行并写回文件。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestCanceledESLintStopsProcess$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。

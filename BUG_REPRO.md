# Bug reproduction

## Bug

指定项目根目录后仍会把另一个根目录中的扫描记录混入报告。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestCleanRejectsSymlinkEscape$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。

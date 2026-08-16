# Bug reproduction

## Bug

回滚中途失败后部分文件已经替换，原始清单却没有恢复。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestRollbackFailureKeepsOriginalFiles$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。

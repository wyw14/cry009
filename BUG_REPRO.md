# Bug reproduction

## Bug

修复历史重放会漏掉完成事件，恢复点一直显示未完成。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestFixManifestAndFilesCommitAtomically$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。

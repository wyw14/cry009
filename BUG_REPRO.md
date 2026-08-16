# Bug reproduction

## Bug

同一次扫描并发重试会执行多遍并生成不同报告 ID。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestConcurrentScanReportIsStable$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。

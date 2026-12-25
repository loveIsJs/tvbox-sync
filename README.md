# tvbox-sync

定时把 `niubihu1/tvbox` 的上游更新 fast-forward 到 fork `loveIsJs/tvbox`。

- 触发：每天 UTC 21:30（北京时间 05:30），或手动 Run workflow
- 方式：GitHub 官方 `merge-upstream` 接口（等价于页面上的 Sync fork）
- 需要 Secret：`SYNC_TOKEN`，对 `loveIsJs/tvbox` 有 Contents 写权限的 token

目标仓库保持零分叉、无额外提交；上游删库时任务失败并告警，fork 保留最后一次快照。
# tvbox-sync

把 `niubihu1/tvbox` 的上游更新 fast-forward 到 fork `loveIsJs/tvbox`，并按月留快照。

## 工作流

| 文件 | 触发 | 作用 |
|---|---|---|
| `sync.yml` | 每天 UTC 21:30（北京 05:30） | 调官方 `merge-upstream`，只 fast-forward `main` |
| `monthly-snapshot.yml` | 每月 UTC 22:10 / 1 日（北京 2 日 06:10） | 从 `main` 拉出 `backup-YYYY-MM` 分支作为该月快照 |

两者都支持手动 Run workflow。目标仓库的 `backup` 分支已开分支保护（禁强推、禁删除）。

## Secret

`SYNC_TOKEN`：Fine-grained PAT，对 `loveIsJs/tvbox` 有 Contents: Read and write。

## 失败行为

上游删库/转私有 → merge-upstream 返回 404 → 任务失败并告警，fork 保留最后一次快照；快照分支不受影响。
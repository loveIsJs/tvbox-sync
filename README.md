# tvbox-sync

把 `niubihu1/tvbox` 的上游更新 fast-forward 到 fork `loveIsJs/tvbox`，按月留快照，并从 `main` 生成自包含的 `publish` 分支。

## 工作流

| 文件 | 触发 | 作用 |
|---|---|---|
| `sync.yml` | 每天 UTC 21:30（北京 05:30） | 调官方 `merge-upstream`，只 fast-forward `main` |
| `monthly-snapshot.yml` | 每月 UTC 22:10 / 1 日（北京 2 日 06:10） | 从 `main` 拉出 `backup-YYYY-MM` 分支作为该月快照 |
| `publish.yml` | `daily-sync` 完成后 + 每天 UTC 21:50 兜底 + 手动 | 改写自引用并校验，把 `main` 的内容发布到 `publish` |

三者都支持手动 Run workflow。

## 分支（loveIsJs/tvbox）

| 分支 | 说明 |
|---|---|
| `main` | 上游镜像，与 `niubihu1/tvbox` 内容一致，**不要在此分支提交** |
| `publish` | 由 `publish.yml` 生成，自引用已指向本 fork 的 `publish` 分支 |
| `backup` | 手工冻结快照，已开分支保护（禁强推、禁删除） |
| `backup-YYYY-MM` | 每月自动快照 |

## publish 改写了什么

`raw.githubusercontent.com/niubihu1/tvbox/main/` → `raw.githubusercontent.com/loveIsJs/tvbox/publish/`

| 文件 | 改写处 |
|---|---|
| `1.json` | `logo.png`、`live.txt`，2 处 |
| `tv8.json` | `自用仓库.txt`，2 处 |
| `自用仓库.txt` | `1.json`，1 处 |
| `live.txt` | 0 处 |
| `spider`（`1.json` 内） | 1 处，指向本 fork 的 `jar/` |

爬虫（`spider`）默认指向作者放在第三方图床的 jar，那份文件会过期 404，本机直连也打不开。`publish.yml` 会把它改写成仓库内自带的 `jar/<同名文件>`，md5 与仓库文件一致时沿用原 md5，不一致则改用本地 md5 并告警；仓库里找不到同名 jar 时保留原地址并告警。

校验：JSON 能解析且站点数正常、文件不被截断；若仍出现 `niubihu1` 只发 warning 不阻断，避免上游加个无关链接就把发布卡死。

## 订阅地址

自包含（推荐，全部指向本 fork）：

- 影视仓：`https://gh-proxy.org/https://raw.githubusercontent.com/loveIsJs/tvbox/publish/1.json`
- 多仓：`https://gh-proxy.org/https://raw.githubusercontent.com/loveIsJs/tvbox/publish/tv8.json`
- 单仓：`https://gh-proxy.org/https://raw.githubusercontent.com/loveIsJs/tvbox/publish/%E8%87%AA%E7%94%A8%E4%BB%93%E5%BA%93.txt`

镜像原汁原味：把上面 `publish` 换成 `main` 即可。`gh-proxy.org` 可换 `ghfast.top`。`publish` 比 `main` 晚一次工作流运行（分钟级），raw 另有约 5 分钟 CDN 缓存。

## Secret

`SYNC_TOKEN`：Fine-grained PAT，对 `loveIsJs/tvbox` 有 Contents: Read and write。

## 失败行为

上游删库/转私有 → merge-upstream 返回 404 → 任务失败并告警，fork 保留最后一次快照；快照与 `publish` 分支不受影响。

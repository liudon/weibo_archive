# weibo_archive

Scheduled **Weibo scraper & archiver** powered by **GitHub Actions** and a lightweight shell script. Automatically fetches public Weibo posts, expands full text and retweeted posts, deduplicates records, and commits them to this repository as JSON.

- Full Guide (EN): **[How to Scrape Weibo on a Schedule Using GitHub Actions](https://liudon.com/en/posts/using-github-actions-to-schedule-weibo-scraping/)**
- 中文教程：**[利用 Github Actions 定时抓取微博](https://liudon.com/posts/using-github-actions-to-schedule-weibo-scraping/)**
- Author Blog: **[流动 · liudon.com](https://liudon.com/)**

---

## How It Works

1. Calls `https://m.weibo.cn/api/container/getIndex?jumpfrom=weibocom&type=uid&value=$uid&containerid=107603$uid` to fetch the latest posts for each configured user ID.
2. Expands long posts (and any `retweeted_status`) via `https://m.weibo.cn/statuses/extend?id=$id`.
3. Deduplicates entries by `mblog.id`, sorts them in reverse order, and writes them to `weibo_<uid>.json`.
4. Runs on a GitHub Actions `schedule` (`cron`) workflow and commits updates back to the repository.

## Quick Setup

1. Fork this repository (or create your own repo and copy `weibo_archive.sh` and the workflow).
2. Create a Personal Access Token (classic) with repository write permissions and add it under **Settings → Secrets and variables → Actions → Secrets** as `TOKEN`.
3. Under **Settings → Secrets and variables → Actions → Variables**, add `WEIBO_UIDS` with the Weibo user IDs you want to archive, separated by `|` (for example: `1401527553|1670659923`).
4. Enable GitHub Actions and trigger the workflow manually once or wait for the scheduled run.

> Note: GitHub Actions scheduled workflows have a minimum interval of 5 minutes and may be delayed under high load, so very short-lived posts can still be missed.

---

## 中文说明

利用 **GitHub Actions** 定时任务 + Shell 脚本实现的轻量级**微博抓取与归档工具**，按用户 ID 自动抓取最新微博、补全全文与转发内容、去重排序后以 JSON 格式提交保存到仓库。

- 详细教程：**[利用 Github Actions 定时抓取微博](https://liudon.com/posts/using-github-actions-to-schedule-weibo-scraping/)**
- 英文版教程：**[How to Scrape Weibo on a Schedule Using GitHub Actions](https://liudon.com/en/posts/using-github-actions-to-schedule-weibo-scraping/)**
- 作者博客：**[流动 · liudon.com](https://liudon.com/)**

### 使用步骤

1. Fork 本仓库（或新建仓库并复制 `weibo_archive.sh` 与 workflow 配置）。
2. 创建一个有仓库写入权限的 Personal Access Token（classic），在 **Settings → Secrets and variables → Actions → Secrets** 中新增变量 `TOKEN`。
3. 在 **Settings → Secrets and variables → Actions → Variables** 中新增变量 `WEIBO_UIDS`，填入需要抓取的微博用户 ID，多个 ID 用 `|` 分隔。
4. 启用 Actions，手动触发一次或等待定时任务执行即可在根目录生成 `weibo_<uid>.json`。

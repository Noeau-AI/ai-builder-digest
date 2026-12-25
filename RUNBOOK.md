作者：小满

# 每日早报执行手册（定时任务用）

## 1. 取数（无需 API key，公开 feed）

三个中心化 feed（上游每日更新）：

- https://raw.githubusercontent.com/zarazhangrui/follow-builders/main/feed-x.json
- https://raw.githubusercontent.com/zarazhangrui/follow-builders/main/feed-podcasts.json
- https://raw.githubusercontent.com/zarazhangrui/follow-builders/main/feed-blogs.json

可选：在云端临时目录拉取上游脚本 `scripts/prepare-digest.js` 执行，或直接用 curl 拉取上述三个 JSON。输出字段：

- `x[]`：builder（name/handle/bio）+ `tweets[]`（text/createdAt/url/likes/isQuote）
- `podcasts[]`：name/title/url/publishedAt/transcript
- `blogs[]`：文章标题/正文/链接

## 2. 整理成中文简报

按上游 digest 结构组织：

1. X / TWITTER：有新内容的 builder，按 README「整理规则」筛除无效帖子
2. OFFICIAL BLOGS：本期无则写「本期无新文章」
3. PODCASTS：新一期节目，给结论 + 关键洞察 + 链接（feed 只有频道页时如实标注）

写作要求：

- 简体中文，像懂行的朋友聊天；术语与人名保留英文；URL 不改写
- 每条内容必须带原文链接；无链接不写入
- 标题用当天日期（Asia/Shanghai），文件名 `digests/YYYY-MM-DD.md`
- 文件第一行写「作者：小满」
- 文末保留一行：`Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders`

## 3. 推送到 GitHub

目标仓库：`Noeau-AI/ai-builder-digest`（main 分支）

1. 新建/更新 `digests/YYYY-MM-DD.md`
2. 在 `README.md` 的「每日归档」表格追加当天一行
3. commit message：`daily digest: YYYY-MM-DD`

## 4. 异常处理

- 某个 feed 拉取失败：在简报头部注明哪一路缺失，其余照常整理，不编造缺失部分
- 当日全部 feed 无新内容：仍写入一份「本期无新动态」的占位简报，README 照常登记
- GitHub 写入失败：重试一次；仍失败则在对话中报告失败原因，不反复重试

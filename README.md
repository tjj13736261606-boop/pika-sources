# pika-sources

合集阅读器专用源仓库：小说书源、漫画图源、影视配置、音乐源，供 App 一键导入。

本仓库只放源规则文件（JSON），不放小说、漫画、影视、音乐内容本身。

## 目录结构（规划中）

- `books/` — 小说书源（Legado 3.0 格式 JSON）
- `comics/` — 漫画图源（Tachiyomi / Mihon 扩展索引）
- `video/` — 影视配置（TVBox 配置 JSON）
- `music/` — 音乐源（歌单与搜索源）

## 一键导入

在 App 里粘贴以下任一地址即可导入整套源（地址待源文件就绪后生效）：

- 小说：https://raw.githubusercontent.com/tjj13736261606-boop/pika-sources/main/books/index.json
- 漫画：https://raw.githubusercontent.com/tjj13736261606-boop/pika-sources/main/comics/index.json
- 影视：https://raw.githubusercontent.com/tjj13736261606-boop/pika-sources/main/video/tvbox.json
- 音乐：https://raw.githubusercontent.com/tjj13736261606-boop/pika-sources/main/music/index.json

## 维护

- 源失效快，需定期校验；导入后 App 会自动逐条测能不能用。
- 许可证待定。

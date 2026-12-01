# touched.page

> 让人们在作品和文字之间相遇

`touched.page` 是一个跨平台个人媒体库与个人博客空间（`我 · 随笔 · 库`），支持游戏、影视、书籍与声音作品的跨媒介记录、5 档主观评价、自定义主题清单、排榜与随笔写作，并通过开放协议 `touched.json`、OPML 与全量备份保持数据可迁移。

---

## 开源仓库一览

| 仓库 | 说明 |
| --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | 开源单人个人节点（MIT）：内置嵌入式 PGlite / PostgreSQL、SSR 个人空间、`touched.json` / RSS 开放协议与可选云端同步 |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | 开源零数据库 Vercel 个人博客前端模板（GitHub Template）与 `<touched-work-card>` 嵌入组件 |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge（Manifest V3）一键收录扩展、多来源关联与官方 12 站点声明式规则包 |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | 社区声明式站点规则商店索引仓库（`registry.json` + 自动安全校验） |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | Android WebView 薄壳客户端：系统分享收录、零跨域元数据桥接与自建节点切换（Releases 提供 `.apk` 直链下载） |

线上主站：[https://touched.page](https://touched.page)

---

## About (English)

`touched.page` is a cross-platform Personal Media Library and writing space (*where people meet between works and words*).

- **Self-Host Your Own Node**: Deploy [`touched-page/touched-node`](https://github.com/touched-page/touched-node) in one Docker container with embedded PGlite (or PostgreSQL), open `touched.json` / RSS feeds, and optional cloud bridge sync.
- **Zero-DB Frontend Template**: Fork or deploy [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) on Vercel using a server-side scoped API key (`tp_live_...`) or your node's `OWNER_KEY`.
- **Browser Extension & Rule Store**: Capture works and link multi-platform sources with [`touched-page/extension`](https://github.com/touched-page/extension), and install community declarative site rules from [`touched-page/extension-store`](https://github.com/touched-page/extension-store).
- **Android Shell**: Share links straight into your library on Android with [`touched-page/touched-android`](https://github.com/touched-page/touched-android).

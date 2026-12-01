<div align="center">

# touched.page

**Meet people through works, and works through people. · 让人们在作品和文字之间相遇。**

[![Live App](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![Docs (EN)](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![License: MIT](https://img.shields.io/badge/open--core-MIT-059669)](https://touched-page.github.io/guide/contributing)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/discover-light.png" />
  <img alt="touched.page white-box cross-medium discovery stream" src="https://touched-page.github.io/screenshots/discover-light.png" />
</picture>

---

## What We Are Building

`touched.page` is a cross-medium **Personal Media Library**, personal blog, and white-box discovery network spanning games, film/anime, books, and audio. Instead of trapping taste inside single-medium silos and misleading average scores, works and people act as mutual currency—backed by an open, self-hostable **strong-distribution, weak-center** ecosystem.

- **Personal tool first**: Playnite/Emby-style desktop workbench (`Me · Posts · Library`), subjective 5-tier rankings, TierMaker & Poster Studio, custom Theme Lists, and linked essays.
- **Non-adversarial governance**: Pseudonymous by default, non-commentable reviews (commentable essays), same-day batch rating collapse, strictly private mutes, and browser-direct NSFW media separation.
- **Open-Core data sovereignty**: Self-host [`touched-node`](https://github.com/touched-page/touched-node) on embedded PGlite in 3 minutes, export full backups & OPML anytime, and let followers pull your self-hosted `/touched.json` directly over CORS.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/library-light.png" />
  <img alt="touched.page Personal Media Library workbench" src="https://touched-page.github.io/screenshots/library-light.png" />
</picture>

## Ecosystem Architecture

```mermaid
flowchart TB
  subgraph Exchange["Bipartite Taste Exchange (People <-> Works)"]
    Works["Games · Film & Anime · Books · Audio"] <--> Taste["White-Box Taste Overlap"]
    Taste <--> People["Pseudonymous Spaces & Independent Nodes"]
  end
  subgraph Clients["Open-Core Capture & Reading Clients (MIT)"]
    Ext["extension + extension-store"] --> Hub["touched.page Cloud or touched-node"]
    Android["touched-android (ACTION_SEND)"] --> Hub
    Frontend["touched-frontend (Vercel + Widgets)"] --> Hub
  end
  Hub --> Protocol["touched.json v1 (CORS *) · OPML 2.0 · backup/v1"]
  Protocol -. "Direct Browser Pull (Zero SSRF)" .-> People
```

## Open-Core Repositories

| Repository | Role | Docs |
| --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | Single-user self-hosted Personal Media Library, blog & open-protocol node (Docker + embedded PGlite / PostgreSQL) | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | Zero-DB Vercel personal blog & library template + `<touched-work-card>` Web Component | [Frontend & Embeds](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge Manifest V3 1-click capture extension & 12-site starter rule pack | [Extension Guide](https://touched-page.github.io/guide/extension) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | Community declarative site-rules registry (`registry.json` + automated security validator) | [Submit Rule PR](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | Lightweight Android WebView thin-shell with `ACTION_SEND` share capture & zero-CORS native bridge | [Android Shell](https://touched-page.github.io/guide/android) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | Official website, manifesto, `touched.json v1` open protocol & bilingual developer docs | [Live Docs](https://touched-page.github.io/) |

## 5-Minute Ways to Co-Create

| Time | Contribution | Where to Start |
| --- | --- | --- |
| **10 min** | Add 1-click capture support for a book, anime, game, or music site using pure declarative JSON (zero JS) | [`extension-store`](https://github.com/touched-page/extension-store) · [PR Guide](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| **15 min** | Publish `/touched.json` from your existing Hugo, Astro, GitHub Pages, Worker, or FastAPI site | [Protocol & 30-Line Starters](https://touched-page.github.io/guide/protocol) |
| **30 min** | Build a custom Vercel frontend theme or refine `<touched-work-card>` styling | [`touched-frontend`](https://github.com/touched-page/touched-frontend) |
| **Weekend** | Improve self-hosting recipes (NAS / Coolify / NixOS), Android share extractors, or extension UX | [`touched-node`](https://github.com/touched-page/touched-node) · [`touched-android`](https://github.com/touched-page/touched-android) |

---

## 关于 touched.page（简体中文）

`touched.page` 是一个把游戏、影视、书籍与唱片放进同一座工作台的 **跨媒介个人媒体库、个人博客与开放发现协议**。我们相信「由作品发现人，再由人发现跨媒介作品」——产品能力可以厚重，但交互保持克制，并且每一份个人数据都完整属于你自己。

- **线上主站**：[https://touched.page](https://touched.page)
- **官方中文文档**：[https://touched-page.github.io/zh/](https://touched-page.github.io/zh/)（含 [产品理念](https://touched-page.github.io/zh/guide/manifesto)、[三分钟自建指南](https://touched-page.github.io/zh/guide/self-hosting)、[开放协议 `touched.json v1`](https://touched-page.github.io/zh/guide/protocol) 与 [参与共建](https://touched-page.github.io/zh/guide/contributing)）

| 仓库 | 定位 | 文档 |
| --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | 单人自建个人媒体库、博客与开放协议节点（Docker + 嵌入式 PGlite / PostgreSQL） | [自建部署](https://touched-page.github.io/zh/guide/self-hosting) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | 零数据库 Vercel 独立前端模板与 `<touched-work-card>` 独立嵌入卡片 | [前端与卡片](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge（Manifest V3）一键收录扩展与 12 站点官方声明式规则包 | [扩展指南](https://touched-page.github.io/zh/guide/extension) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | 社区声明式站点规则商店注册表（`registry.json` + 自动化安全校验） | [提交规则 PR](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | 轻量级 Android WebView 薄壳客户端（系统分享直收 + 端侧零跨域桥接） | [Android 客户端](https://touched-page.github.io/zh/guide/android) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | 官方网站、产品理念、`touched.json v1` 开放协议与双语开发文档 | [在线中文文档](https://touched-page.github.io/zh/) |

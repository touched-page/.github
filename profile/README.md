<div align="center">

# touched.page

**Meet people through works, and works through people. · 让人们在作品和文字之间相遇。**

[![Live App](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![Android APK](https://img.shields.io/badge/APK-v0.1.0--preview.1-059669?logo=android&logoColor=white)](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) [![License: MIT](https://img.shields.io/badge/open--core-MIT-1D4ED8)](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries)

[Official Site](https://touched.page) · [Manifesto](https://touched-page.github.io/guide/manifesto) · [Architecture & Open-Core](https://touched-page.github.io/guide/architecture) · [Interactive Protocol Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) · [Interactive Rule Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) · [中文文档](https://touched-page.github.io/zh/)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/discover-light.png" />
  <img alt="touched.page white-box cross-medium discovery stream" src="https://touched-page.github.io/screenshots/discover-light.png" />
</picture>

---

## What We Are Building

Every big media tracker locks you into one medium and flattens taste into an average score. `touched.page` puts games, film/anime, books, and albums in one calm **Personal Media Library** and personal blog—using works to find kindred people, and people to uncover cross-medium works you would never have searched for.

- **Personal tool first**: Desktop workbench (`Me · Posts · Library`), subjective 5-tier rankings, TierMaker & Poster Studio, custom Theme Lists, and linked essays.
- **Calm by design**: Pseudonymous by default, non-commentable reviews (commentable essays), same-day rating collapse, private mutes, and browser-direct NSFW media separation.
- **Strong distribution, weak center**: Full JSON/OPML portability, single-container [`touched-node`](https://github.com/touched-page/touched-node) self-hosting, and zero-SSRF browser Direct Node Pull over CORS.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/library-light.png" />
  <img alt="touched.page Personal Media Library workbench" src="https://touched-page.github.io/screenshots/library-light.png" />
</picture>

## Quick Try (Hosted · 30s Self-Host · Android Preview)

- **Use hosted Cloud**: [https://touched.page](https://touched.page) (pseudonymous onboarding, 1-click backup export anytime)
- **[30-second Docker quick start](https://github.com/touched-page/touched-node)**: Prepare the data directory and owner key, then run `docker compose up -d`. [Full setup guide](https://touched-page.github.io/guide/self-hosting).
- **Install Android thin-shell**: **[Download touched-android-v0.1.0-preview.1.apk](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk)** ([guide](https://touched-page.github.io/guide/android))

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

| Repository | Role | Docs & Tools |
| --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | Single-user self-hosted Personal Media Library, blog & open-protocol node (Docker + embedded PGlite / PostgreSQL) | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) · [Architecture](https://touched-page.github.io/guide/architecture) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | Zero-DB Vercel personal blog & library template + `<touched-work-card>` Web Component | [Frontend Guide](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge Manifest V3 1-click capture extension & 12-site starter rule pack | [Extension Guide](https://touched-page.github.io/guide/extension) · [Rule Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | Community declarative site-rules registry (`registry.json` + automated ReDoS/schema validator) | [Submit Rule PR](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | Lightweight Android WebView thin-shell with `ACTION_SEND` share capture & zero-CORS bridge | [Android Shell](https://touched-page.github.io/guide/android) · [Preview APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | Official site, manifesto, Open-Core architecture, `touched.json v1` playground & rule validator | [Live Docs](https://touched-page.github.io/) · [Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) |

## Why Co-Create With Us

Nobody wants to spend a weekend writing a plugin or theme for a walled garden. Every piece that touches personal ownership—[`touched-node`](https://github.com/touched-page/touched-node), [`touched-frontend`](https://github.com/touched-page/touched-frontend), [`extension`](https://github.com/touched-page/extension), [`extension-store`](https://github.com/touched-page/extension-store), [`touched-android`](https://github.com/touched-page/touched-android), and [`touched.json v1`](https://touched-page.github.io/guide/protocol)—lives under the **MIT License** with an explicit [Open-Core boundary table](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries).

| Time | Concrete Contribution | Interactive Tool / Entry |
| --- | --- | --- |
| **10 min** | Add 1-click capture support for a book, anime, game, or music site in pure declarative JSON (zero JS) | [Rule Pack Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) · [`extension-store`](https://github.com/touched-page/extension-store) |
| **15 min** | Serve `/touched.json` from your Hugo, Astro, GitHub Pages, Worker, or FastAPI site | [Protocol Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) · [30-Line Starters](https://touched-page.github.io/guide/protocol) |
| **30 min** | Ship an alternative Vercel frontend theme or refine `<touched-work-card>` | [`touched-frontend`](https://github.com/touched-page/touched-frontend) |
| **Weekend** | Add NAS / Coolify / NixOS deploy recipes, Android share extractors, or offline CSV importers | [`touched-node`](https://github.com/touched-page/touched-node) · [`touched-android`](https://github.com/touched-page/touched-android) |

---

## 关于 touched.page（简体中文）

`touched.page` 把游戏、影视、书籍与唱片收进同一个 **个人媒体库与个人博客**，通过「由作品发现人，再由人发现跨媒介作品」连接同频读者。我们把个人节点、浏览器扩展、社区规则商店、零数据库前端、Android 薄壳与开放协议全部以 **MIT 协议** 公开，个人数据随时完整迁出、永不绑架。

- **快捷入口**：[线上主站](https://touched.page) · [产品理念](https://touched-page.github.io/zh/guide/manifesto) · [系统架构与开源边界](https://touched-page.github.io/zh/guide/architecture) · [在线协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) · [在线规则校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) · [下载 Android APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk)

| 仓库 | 定位 | 文档与在线工具 |
| --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | 单人自建个人媒体库、博客与开放协议节点（Docker + 嵌入式 PGlite / PostgreSQL） | [自建部署](https://touched-page.github.io/zh/guide/self-hosting) · [系统架构](https://touched-page.github.io/zh/guide/architecture) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | 零数据库 Vercel 独立前端模板与 `<touched-work-card>` 独立嵌入卡片 | [前端与卡片](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge（Manifest V3）一键收录扩展与 12 站点官方声明式规则包 | [扩展指南](https://touched-page.github.io/zh/guide/extension) · [规则校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | 社区声明式站点规则商店注册表（`registry.json` + 自动 ReDoS/Schema 校验） | [提交规则 PR](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | 轻量级 Android WebView 薄壳客户端（系统分享直收 + 端侧零跨域桥接） | [Android 客户端](https://touched-page.github.io/zh/guide/android) · [下载 APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | 官方网站、产品理念、系统架构、`touched.json v1` 演练场与规则校验器 | [中文文档](https://touched-page.github.io/zh/) · [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) |

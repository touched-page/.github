<div align="center">

# touched.page

**让人们在作品和文字之间相遇。· Meet people through works and writing.**

[![访问主站](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![English Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20stdio-2563EB)](https://touched-page.github.io/zh/guide/mcp) [![Android APK](https://img.shields.io/badge/APK-v0.1.0--preview.1-059669?logo=android&logoColor=white)](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) [![Licenses: AGPL-3.0 + Apache-2.0](https://img.shields.io/badge/licenses-AGPL--3.0%20%2B%20Apache--2.0-1D4ED8)](https://touched-page.github.io/zh/guide/architecture#_3-%E9%80%8F%E6%98%8E%E7%9A%84-open-core-%E5%BC%80%E6%BA%90%E8%BE%B9%E7%95%8C)

[English](./README.md) | 简体中文 | [访问主站](https://touched.page) | [产品理念](https://touched-page.github.io/zh/guide/manifesto) | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) | [系统架构](https://touched-page.github.io/zh/guide/architecture) | [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/discover-light.png" />
  <img alt="touched.page 白盒跨媒介发现流（纯净碳黑画廊与瓷白亮色）" src="https://touched-page.github.io/screenshots/zh/discover-light.png" />
</picture>

---

## 为什么做 `touched.page`

当下的书影音游平台同时丢掉了两件事：不再是顺手的个人整理工具，也把真实品味压扁成了单一媒介孤岛里的全局均分榜。`touched.page` 把游戏、影视、书籍与唱片收进同一个 **个人媒体库** 与 **个人博客**——由作品发现同频之人，再由人发现跨媒介作品。

- **`N = 1` 个人工具优先**：Playnite 左侧目录树 + Emby 剧场舞台、主观五档排榜（`夯 · 顶级 · 人上人 · NPC · 拉完了`，桌面采用 `96px` 左侧胶囊列 + `#tp-tier-hover-card` 悬浮玻璃卡片，移动端 3 列海报画廊）、全站严格 2 个概念（**评价** + **随笔**，公开评价严格要求 `1..5` 分且自动排除未打分/`ready` 条目）、Tab 3 个人覆盖信息（`custom_title` / `category` / `subtype` / `creator` / `release_year` / 封面 / 背景 / NSFW + `48×72px` 多来源选封面与个人库合并/撤销/拆分）、解耦的个人 `#tag` 与 `/works/:id` 共识标签、随笔正文内实时水合 `<touched-work-card>`、歌单式 `/t/:id` 分享主题（`88×132px` 只读排榜墙）以及个人空间 WebSocket 实时同步。
- **免扩展 URL 直抓与免密钥搜索（`84` 个认证来源）**：直接在 `/works/search` 或移动端 PWA `/share` 粘贴任意作品链接，即可通过独立开源的 AGPL-3.0 [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) Worker（`https://catalog.touched.page`，支持 [Cloudflare Workers 一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge)）自动解析——覆盖 NeoDB 同级站点以及中日韩网文、轻小说文库与出版图书等 `84` 个认证来源，并内置 **15 个免密钥与中日韩书库联邦搜索源**（RanobeDB、小説家になろう、OpenLibrary、MangaUpdates、AniList、IMDb、MAL/Jikan、GOG、Apple Podcasts、MusicBrainz 及微信读书、起点、Naver Series、Novelpia、BookWalker）与浏览器直连开放 API（Bangumi、VNDB、iTunes、Google Books、AniList + 本地 BYOK TMDB/OMDb）。核心服务端对外发起 **0 次** 外部目录 HTTP 请求；MV3 浏览器扩展作为可选伴侣，专门解决 Cloudflare/WAF/需登录站点（`challenge_blocked`）以及浏览时一键收录。
- **默认匿名与完整撤回权**：外部 OAuth 只作登录与防滥用钥匙（绝不自动复制头像、昵称或主页），外链与绑定默认关闭，评价永久禁评（`403`）防评分出警，静音永久私密，OAuth 解绑防锁死（`409`），改名设 7 天冷却，NSFW 封面浏览器直连（`data-no-proxy="1"`），绝不经服务端代理缓存或泄露到 `og:image`。
- **强分布、弱中心与轻快渲染**：静态 CORS `touched.json v1` 与全量 JSON/OPML 备份导入、单容器自建 [`touched-node`](https://github.com/touched-page/touched-node)（内置 PGlite，可选对接独立 [`catalog-edge`](https://github.com/touched-page/catalog-edge)）、浏览器直连同好独立节点、12 个安全工具的官方 [`touched-page/mcp`](https://github.com/touched-page/mcp)（`draft_post` 强制私密草稿）、纯净碳黑画廊（`#09090B`）与瓷白亮色（`#F4F5F8`，`tp_theme` SSR Cookie + `color-scheme: only light`）、纯文字液态玻璃顶栏胶囊（`240ms` Soft-Nav 渐变位移）以及内容哈希不可变静态资源（`/assets/app.<hash>.{css,js}`）。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/library-light.png" />
  <img alt="touched.page 个人媒体库工作台（内置官方 Steam / VN / Bangumi 圆标与纯锁头私密标记）" src="https://touched-page.github.io/screenshots/zh/library-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/tiermaker-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/tiermaker-light.png" />
  <img alt="touched.page 96px 左侧胶囊排榜墙与悬浮玻璃卡片" src="https://touched-page.github.io/screenshots/zh/tiermaker-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/url-extract-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/url-extract-light.png" />
  <img alt="touched.page 新建工作室通过 catalog.touched.page 免扩展直抓作品 URL" src="https://touched-page.github.io/screenshots/zh/url-extract-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/catalog-search-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/catalog-search-light.png" />
  <img alt="touched.page 站内联邦目录搜索（10 源免密钥 + 浏览器直连开放 API）" src="https://touched-page.github.io/screenshots/zh/catalog-search-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/topic-share-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/topic-share-light.png" />
  <img alt="touched.page 歌单式 /t/:id 分享主题页（88x132px 只读排榜墙）" src="https://touched-page.github.io/screenshots/zh/topic-share-light.png" />
</picture>

## 快速上手（主站 · 自建 · MCP · Android）

- **线上主站**：[https://touched.page](https://touched.page)（首次登录自拟马甲、支持匿名邀请码、站内直接粘贴 URL 或搜索 10 个免密钥源入库、随时全量导出 JSON/OPML）
- **30 秒自建（[`touched-node`](https://github.com/touched-page/touched-node)）**：单容器内置嵌入式 PGlite、`/t/:id` 主题页与 `/mcp`；可选搭配独立 [`catalog-edge`](https://github.com/touched-page/catalog-edge)（[一键部署到 Cloudflare Workers](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge)）并填写 `CATALOG_EDGE_URL`，留空则静默跳过边缘目录。[部署文档](https://touched-page.github.io/zh/guide/self-hosting)。
- **直连 Claude / Cursor / OpenCode**：填入远程 `https://touched.page/mcp` 或运行 `npx -y github:touched-page/mcp`。[MCP 指南](https://touched-page.github.io/zh/guide/mcp)。
- **移动端 PWA 与 Android 薄壳（`touched`）**：任意手机浏览器可直接使用 PWA `/share` 粘贴链接入库；Android 用户也可**[下载 touched-android-v0.1.0-preview.1.apk](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk)** 获得系统分享直收与端侧零跨域抓取（[使用说明](https://touched-page.github.io/zh/guide/android)）。

## 生态架构

```mermaid
flowchart TB
  subgraph Exchange["双向二分图品味交换（人 ⇄ 作品）"]
    Works["游戏 · 影视动画 · 书籍 · 唱片"] <--> Taste["白盒五档品味重合度"]
    Taste <--> People["默认匿名空间与独立自建节点"]
  end
  subgraph Clients["免扩展站内采集、边缘解析与 Open-Core 生态（AGPL-3.0 + Apache-2.0）"]
    Studio["站内新建工作室 (/works/search) & PWA /share"] --> Edge["catalog-edge (AGPL-3.0 · Cloudflare Workers)\nURL 智能解析 (/v1/extract) 与免密钥搜索 · 84 认证来源"]
    Studio --> Direct["浏览器直连开放 API (Bangumi / VNDB / iTunes / Google Books / AniList)"]
    Edge --> Hub["touched.page 云端主站或 touched-node (AGPL-3.0)"]
    Direct --> Hub
    Ext["可选：extension (AGPL-3.0) + extension-store (Apache-2.0)"] --> Hub
    Android["touched-android (AGPL-3.0 · 系统分享)"] --> Hub
    Frontend["touched-frontend (Apache-2.0 · Vercel 零库前端 + 卡片)"] --> Hub
    MCP["mcp (Apache-2.0 · 远程 /mcp + 本地 stdio)"] <--> Hub
  end
  Hub --> Protocol["touched.json v1 (Apache-2.0 · CORS *) · OPML 2.0 · backup/v1"]
  Protocol -. "浏览器 CORS 直连拉取（零 SSRF）" .-> People
```

## 开源仓库矩阵（9 个公开仓库）

| 仓库 | 协议 | 定位 | 文档与在线工具 |
| --- | --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | 单人自建个人媒体库与博客（评价 + 随笔），内置嵌入式 PGlite / PostgreSQL、`/t/:id` 主题页与 `/mcp`，可选对接独立 [`catalog-edge`](https://github.com/touched-page/catalog-edge) | [自建部署](https://touched-page.github.io/zh/guide/self-hosting) · [系统架构](https://touched-page.github.io/zh/guide/architecture) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | 独立 Cloudflare Worker 目录边缘服务：覆盖 84 个认证来源的防 SSRF 链接解析（`/v1/extract`）、免密钥与中日韩书库联邦搜索及可选 HMAC `catalogSig` 签名（零运行时依赖） | [一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) · [系统架构](https://touched-page.github.io/zh/guide/architecture) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | 可选 Chrome / Edge（MV3）采集伴侣，用于 Cloudflare/WAF/需登录站点与浏览时一键收录（`84` 个认证来源 + `v1.2.0` 12 站点 14 条声明式规则） | [扩展指南](https://touched-page.github.io/zh/guide/extension) · [规则校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | `AGPL-3.0` | 轻量级 Android 薄壳客户端（桌面短名 `touched`），配合 Mobile PWA `/share` 与 [`catalog-edge`](https://github.com/touched-page/catalog-edge)，支持系统分享直收、端侧零跨域桥接与原生软切页 | [Android 客户端](https://touched-page.github.io/zh/guide/android) · [下载 APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | 零数据库 Vercel 独立前端模板（`我 · 随笔 · 库`）与 `<touched-work-card>` 独立嵌入卡片 | [前端与卡片](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | 社区声明式站点规则商店注册表（`registry.json` + 自动 ReDoS/徽标/Schema 校验） | [提交规则 PR](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | 官方 Model Context Protocol (MCP) 服务端（远程 Streamable HTTP `/mcp` + 本地 `stdio` CLI，12 个安全工具） | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | 官方网站、产品理念、系统架构、`touched.json v1` 演练场与规则/徽标校验器 | [中文文档](https://touched-page.github.io/zh/) · [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | 开源组织主页、全生态 9 仓导航与社区协作约定 | [English](https://github.com/touched-page) · [简体中文](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## 分层开源协议与 10 分钟参与共建

完整应用仓库（`touched-node`、`catalog-edge`、`extension`、`touched-android`）采用 **AGPL-3.0-only** 并附带 `NOTICE` 第 7(b) 条合理署名保留条款；协议、SDK、组件、规则商店与前端模板仓库（`mcp`、`touched-frontend`、`extension-store`、`touched-page.github.io`、`.github`）采用 **Apache-2.0** 与 `NOTICE`，边界透明（见 [Open-Core 开源边界表](https://touched-page.github.io/zh/guide/architecture#_3-%E9%80%8F%E6%98%8E%E7%9A%84-open-core-%E5%BC%80%E6%BA%90%E8%BE%B9%E7%95%8C)）：

| 耗时 | 具体切入点 | 入口 |
| --- | --- | --- |
| **10 分钟** | 用纯声明式 JSON + 安全圆形 `badge` 为常去的站点提一条规则 PR（零 JS） | [规则与徽标校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) · [`extension-store`](https://github.com/touched-page/extension-store) |
| **15 分钟** | 为你的 Hugo / Astro / Worker 或静态博客发布 `/touched.json` | [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) · [开放协议](https://touched-page.github.io/zh/guide/protocol) |
| **15 分钟** | 基于 12 工具 `/mcp` 搭建 AI 跨媒介荐片与读书工作流 | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) · [`mcp`](https://github.com/touched-page/mcp) |
| **30 分钟** | 定制一套新的 Vercel 前端主题或扩展 `<touched-work-card>` | [`touched-frontend`](https://github.com/touched-page/touched-frontend) |
| **一个周末** | 贡献群晖 / NixOS 部署模板、Android 分享清洗规则或离线导入工具 | [`touched-node`](https://github.com/touched-page/touched-node) · [`touched-android`](https://github.com/touched-page/touched-android) |

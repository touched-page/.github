<div align="center">

# touched.page

**让人们在作品和文字之间相遇。· Meet people through works and writing.**

[![访问主站](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![English Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20stdio-2563EB)](https://touched-page.github.io/zh/guide/mcp) [![Android APK](https://img.shields.io/badge/APK-v0.1.0--preview.1-059669?logo=android&logoColor=white)](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) [![License: MIT](https://img.shields.io/badge/open--core-MIT-1D4ED8)](https://touched-page.github.io/zh/guide/architecture#_3-%E9%80%8F%E6%98%8E%E7%9A%84-open-core-%E5%BC%80%E6%BA%90%E8%BE%B9%E7%95%8C)

[English](./README.md) | 简体中文 | [访问主站](https://touched.page) | [产品理念](https://touched-page.github.io/zh/guide/manifesto) | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) | [系统架构](https://touched-page.github.io/zh/guide/architecture) | [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/discover-light.png" />
  <img alt="touched.page 白盒跨媒介发现流（纯净碳黑画廊与瓷白亮色）" src="https://touched-page.github.io/screenshots/zh/discover-light.png" />
</picture>

---

## 为什么做 `touched.page`

当下的书影音游平台同时丢掉了两件事：不再是顺手的个人整理工具，也把真实品味压扁成了单一媒介孤岛里的全局均分榜。`touched.page` 把游戏、影视、书籍与唱片收进同一个 **个人媒体库** 与 **个人博客**——由作品发现同频之人，再由人带你跨过媒介围墙。

- **`N = 1` 个人工具优先**：Playnite 左侧目录树 + Emby 剧场舞台、主观五档（`夯 · 顶级 · 人上人 · NPC · 拉完了`）、全站严格 2 个概念（**评价** + **随笔**）、站内联邦目录搜索（Bangumi / Steam / VNDB / Apple Music / Google Books，可选 TMDB / IGDB）、歌单式 `/t/:id` 分享主题与个人空间 WebSocket 实时热刷。
- **默认匿名与完整撤回权**：外部 OAuth 只作登录与防滥用钥匙（绝不自动复制头像、昵称或主页），外链与绑定默认关闭，评价永久禁评（`403`）防评分出警，静音永久私密，OAuth 解绑防锁死（`409`），改名设 7 天冷却，NSFW 封面客户端直连且绝不经服务端代理缓存。
- **强分布、弱中心，不做过度工程**：借 Nostr 的图文物理分离与 CORS `touched.json v1` 数据主权，而不把高频编辑的个人库改造成事件溯源。随时全量 JSON/OPML 导出、单容器自建 [`touched-node`](https://github.com/touched-page/touched-node)（内置 PGlite）、浏览器直连同好独立节点，以及 12 个安全工具的官方 [`touched-page/mcp`](https://github.com/touched-page/mcp)（强制私密草稿）。
- **纯净碳黑画廊（`#09090B`）与瓷白亮色（`#F4F5F8`）**：中性碳黑画布 + `1px` 柔白顶光突出 2:3 作品海报，Simple Icons 官方矢量标 + 饱满 `VN` 几何圆标，移动端独立走 0ms 软切页悬浮底栏与 iOS 二级钻取 `/settings`。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/library-light.png" />
  <img alt="touched.page 个人媒体库工作台（内置官方 Steam / VN / Bangumi 圆标与纯锁头私密标记）" src="https://touched-page.github.io/screenshots/zh/library-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/work-detail-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/work-detail-light.png" />
  <img alt="touched.page 作品详情页（评价与随笔双 Tab、同频优先排序与双列卡片网格）" src="https://touched-page.github.io/screenshots/zh/work-detail-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/catalog-search-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/catalog-search-light.png" />
  <img alt="touched.page 站内联邦目录搜索（直连 Bangumi / Steam / Apple Music）" src="https://touched-page.github.io/screenshots/zh/catalog-search-light.png" />
</picture>

## 快速上手（主站 · 自建 · MCP · Android）

- **线上主站**：[https://touched.page](https://touched.page)（首次登录自拟马甲、站内搜目录直接入库、随时全量导出 JSON/OPML）
- **30 秒自建（[`touched-node`](https://github.com/touched-page/touched-node)）**：单容器内置嵌入式 PGlite，自带目录搜索、`/t/:id` 主题页与 `/mcp`。[部署文档](https://touched-page.github.io/zh/guide/self-hosting)。
- **直连 Claude / Cursor / OpenCode**：填入远程 `https://touched.page/mcp` 或运行 `npx -y github:touched-page/mcp`。[MCP 指南](https://touched-page.github.io/zh/guide/mcp)。
- **Android 薄壳客户端（`touched`）**：**[直接下载 touched-android-v0.1.0-preview.1.apk](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk)**（[使用说明](https://touched-page.github.io/zh/guide/android)）。

## 生态架构

```mermaid
flowchart TB
  subgraph Exchange["双向二分图品味交换（人 ⇄ 作品）"]
    Works["游戏 · 影视动画 · 书籍 · 唱片"] <--> Taste["白盒五档品味重合度"]
    Taste <--> People["默认匿名空间与独立自建节点"]
  end
  subgraph Clients["Open-Core 采集、目录搜索、AI 与多端客户端（MIT）"]
    Catalog["站内联邦目录搜索（Bangumi / Steam / VNDB / Apple Music / 图书）"] --> Hub["touched.page 云端主站或 touched-node"]
    Ext["extension + extension-store (v1.2.0)"] --> Hub
    Android["touched-android (桌面短名 touched · 系统分享)"] --> Hub
    Frontend["touched-frontend (Vercel 零库前端 + 卡片)"] --> Hub
    MCP["mcp (远程 /mcp + 本地 stdio)"] <--> Hub
  end
  Hub --> Protocol["touched.json v1 (CORS *) · OPML 2.0 · backup/v1"]
  Protocol -. "浏览器 CORS 直连拉取（零 SSRF）" .-> People
```

## 开源仓库矩阵（8 个公开仓库）

| 仓库 | 定位 | 文档与在线工具 |
| --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | 单人自建个人媒体库、博客、站内目录搜索、`/t/:id` 分享主题与 `/mcp` 节点（Docker + 嵌入式 PGlite / PostgreSQL） | [自建部署](https://touched-page.github.io/zh/guide/self-hosting) · [系统架构](https://touched-page.github.io/zh/guide/architecture) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | 零数据库 Vercel 独立前端模板与 `<touched-work-card>` 独立嵌入卡片 | [前端与卡片](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge（Manifest V3）一键收录扩展（`defaultVisibility: public`）与 `v1.2.0` 12 站点声明式规则包 | [扩展指南](https://touched-page.github.io/zh/guide/extension) · [规则校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | 社区声明式站点规则商店注册表（`registry.json` + 自动 ReDoS/徽标/Schema 校验） | [提交规则 PR](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | 轻量级 Android 薄壳客户端（桌面短名 `touched`，支持系统分享直收、端侧零跨域桥接与原生软切页外壳） | [Android 客户端](https://touched-page.github.io/zh/guide/android) · [下载 APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | 官方 Model Context Protocol (MCP) 服务端（远程 Streamable HTTP `/mcp` + 本地 `stdio` CLI，12 个安全工具） | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | 官方网站、产品理念、系统架构、`touched.json v1` 演练场与规则/徽标校验器 | [中文文档](https://touched-page.github.io/zh/) · [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | 开源组织主页、全生态 8 仓导航与社区协作约定 | [English](https://github.com/touched-page) · [简体中文](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## 10 分钟参与共建

所有关乎个人数据主权、采集、多端呈现与协议的能力均以 **MIT 协议** 公开，边界透明（见 [Open-Core 开源边界表](https://touched-page.github.io/zh/guide/architecture#_3-%E9%80%8F%E6%98%8E%E7%9A%84-open-core-%E5%BC%80%E6%BA%90%E8%BE%B9%E7%95%8C)）：

| 耗时 | 具体切入点 | 入口 |
| --- | --- | --- |
| **10 分钟** | 用纯声明式 JSON + 安全圆形 `badge` 为常去的站点提一条规则 PR（零 JS） | [规则与徽标校验器](https://touched-page.github.io/zh/guide/extension#%E5%9C%A8%E7%BA%BF%E8%A7%84%E5%88%99%E5%8C%85%E6%A0%A1%E9%AA%8C%E4%B8%8E-url-%E6%B5%8B%E8%AF%95%E5%99%A8) · [`extension-store`](https://github.com/touched-page/extension-store) |
| **15 分钟** | 为你的 Hugo / Astro / Worker 或静态博客发布 `/touched.json` | [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) · [开放协议](https://touched-page.github.io/zh/guide/protocol) |
| **15 分钟** | 基于 12 工具 `/mcp` 搭建 AI 跨媒介荐片与读书工作流 | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) · [`mcp`](https://github.com/touched-page/mcp) |
| **30 分钟** | 定制一套新的 Vercel 前端主题或扩展 `<touched-work-card>` | [`touched-frontend`](https://github.com/touched-page/touched-frontend) |
| **一个周末** | 贡献群晖 / NixOS 部署模板、Android 分享清洗规则或离线导入工具 | [`touched-node`](https://github.com/touched-page/touched-node) · [`touched-android`](https://github.com/touched-page/touched-android) |

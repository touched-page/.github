<div align="center">

# touched.page

**让人们在作品和文字之间相遇。· Meet people through works and writing.**

[![访问主站](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![English Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![touched 客户端](https://img.shields.io/badge/touched%20app-Win%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20iOS-059669)](https://github.com/touched-page/touched-app) [![Licenses: AGPL-3.0 + Apache-2.0](https://img.shields.io/badge/licenses-AGPL--3.0%20%2B%20Apache--2.0-1D4ED8)](https://touched-page.github.io/zh/guide/architecture#_3-%E9%80%8F%E6%98%8E%E7%9A%84-open-core-%E5%BC%80%E6%BA%90%E8%BE%B9%E7%95%8C)

[English](./README.md) | 简体中文 | [访问主站](https://touched.page) | [客户端](https://touched-page.github.io/zh/guide/app) | [产品理念](https://touched-page.github.io/zh/guide/manifesto) | [自建文档](https://touched-page.github.io/zh/guide/self-hosting) | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) | [问题反馈](https://github.com/touched-page/feedback/issues)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/discover-light.png" />
  <img alt="touched.page 跨媒介发现流界面" src="https://touched-page.github.io/screenshots/zh/discover-light.png" />
</picture>

---

## `touched.page` 是什么

把游戏、影视、动画、书籍与音乐收进同一个个人媒体库和博客。用自己的五档标准打分写评，通过共同喜欢的作品发现同好，同时把全部数据握在自己手里。

- **跨媒介个人媒体库**：在一个地方整理游戏、影视、书籍与音乐，支持自定义五档排榜、可分享主题清单、海报工作室导出、评价与长篇随笔。
- **由作品发现同好**：告别单一媒介的大众均分，直接看到自己与他人的品味重合，关注同好后自然发现跨媒介好作品。
- **默认匿名、减少打扰**：首次登录自拟独立马甲，不自动复制外部账号资料；评价不设评论区，静音仅自己可见，外部链接默认私密。
- **多种方式轻松收录**：站内直接粘贴链接或搜索数十个书影音游站点（含 Steam、Xbox、NeoDB、Bangumi、VNDB、TMDB、IMDb、Open Library 与豆瓣等），支持从公开 Bangumi / AniList 收藏挑选入库，也提供可选浏览器扩展与全平台客户端。
- **覆盖五端的原生客户端**：[`touched-app`](https://github.com/touched-page/touched-app) 支持 Windows、macOS、Linux、Android 与 iOS，提供无边框一体化桌面窗口、系统托盘、原生通知、离线只读媒体库、本机 Steam/GOG/Epic 游戏扫描与启动、Android 系统分享入库、完整本地海报导出与应用内更新检查。
- **数据开放、可随时自建**：支持随时全量导出 JSON 与 OPML、输出 RSS 与 `touched.json`、通过 MCP 接入 AI 助手，也可以用 Docker 自建单人节点。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/zh/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/zh/library-light.png" />
  <img alt="touched.page 个人媒体库界面" src="https://touched-page.github.io/screenshots/zh/library-light.png" />
</picture>

## 快速开始

- **直接使用主站**：访问 [https://touched.page](https://touched.page)，选一个独立昵称即可开始记录（了解 [社区如何共同维护作品库](https://touched.page/docs/community-workdb)）。
- **安装 `touched` 客户端**：在 Windows、macOS、Linux、Android 或 iOS 使用 [`touched-app`](https://github.com/touched-page/touched-app)（[使用指南](https://touched-page.github.io/zh/guide/app) · [查看版本](https://github.com/touched-page/touched-app/releases)），也可在任意手机浏览器直接打开 `/share` 粘贴链接入库。
- **自建单人节点**：通过 [`touched-node`](https://github.com/touched-page/touched-node) 单容器运行，自带本地数据库。[部署指南](https://touched-page.github.io/zh/guide/self-hosting)。
- **接入 Claude / Cursor / OpenCode**：配置远程地址 `https://touched.page/mcp` 或本地运行 `npx -y github:touched-page/mcp`。[MCP 指南](https://touched-page.github.io/zh/guide/mcp)。
- **反馈问题与建议**：前往 [`touched-page/feedback`](https://github.com/touched-page/feedback/issues) 提交 Bug 或功能建议。

## 公开仓库

| 仓库 | 协议 | 用途 | 文档 |
| --- | --- | --- | --- |
| [`touched-page/touched-app`](https://github.com/touched-page/touched-app) | `AGPL-3.0` | 跨平台客户端（`touched`，支持 Windows、macOS、Linux、Android 与 iOS），支持离线阅读、本机游戏扫描、系统分享入库、本地海报导出与节点切换 | [客户端指南](https://touched-page.github.io/zh/guide/app) · [下载版本](https://github.com/touched-page/touched-app/releases) |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | 单人自建个人媒体库与博客节点，支持 Docker 一键启动、RSS、`touched.json` 与内置 MCP | [自建文档](https://touched-page.github.io/zh/guide/self-hosting) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | 独立 Cloudflare Worker，用于站内目录搜索与粘贴链接自动读取作品信息 | [一键部署](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | 可选 Chrome / Edge 浏览器扩展，浏览作品页时一键打分、归类与入库 | [扩展指南](https://touched-page.github.io/zh/guide/extension) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | 可自由定制的 Vercel 个人博客模板与可嵌入任意网页的 `<touched-work-card>` 卡片 | [前端模板](https://touched-page.github.io/zh/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | 浏览器扩展的社区纯 JSON 站点规则目录 | [提交规则](https://touched-page.github.io/zh/guide/extension#%E6%8F%90%E4%BA%A4%E4%BD%A0%E7%9A%84%E7%AB%99%E7%82%B9%E8%A7%84%E5%88%99) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | 官方 MCP 服务，让 Claude、Cursor、OpenCode 直接读取你的个人库与品味画像 | [MCP 指南](https://touched-page.github.io/zh/guide/mcp) |
| [`touched-page/feedback`](https://github.com/touched-page/feedback) | — | `touched.page` 公开问题反馈与功能建议 | [提交反馈](https://github.com/touched-page/feedback/issues) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | 官方网站、使用指南、开放协议文档与在线工具 | [中文文档](https://touched-page.github.io/zh/) · [协议演练场](https://touched-page.github.io/zh/guide/protocol#%E5%9C%A8%E7%BA%BF%E5%8D%8F%E8%AE%AE%E6%A0%A1%E9%AA%8C%E4%B8%8E%E9%A2%84%E8%A7%88%E6%BC%94%E7%BB%83%E5%9C%BA) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | 组织主页与公开仓库导航 | [中文简介](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## 开源协议与参与共建

应用仓库（`touched-app`、`touched-node`、`catalog-edge`、`extension`）采用 **AGPL-3.0-only** 协议并附带 `NOTICE` 署名说明；协议文档、前端模板、规则商店与 MCP 仓库（`mcp`、`touched-frontend`、`extension-store`、`touched-page.github.io`、`.github`）采用 **Apache-2.0** 协议。产品问题与功能建议欢迎提交至 [`touched-page/feedback`](https://github.com/touched-page/feedback/issues)，参与代码与规则共建请阅读 [参与共建指南](https://touched-page.github.io/zh/guide/contributing)。

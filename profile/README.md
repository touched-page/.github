<div align="center">

# touched.page

**Meet people through works and writing. · 让人们在作品和文字之间相遇。**

[![Live App](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![touched App](https://img.shields.io/badge/touched%20app-Win%20%C2%B7%20macOS%20%C2%B7%20Linux%20%C2%B7%20Android%20%C2%B7%20iOS-059669)](https://github.com/touched-page/touched-app) [![Licenses: AGPL-3.0 + Apache-2.0](https://img.shields.io/badge/licenses-AGPL--3.0%20%2B%20Apache--2.0-1D4ED8)](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries)

English | [简体中文](./README.zh-CN.md) | [Official Site](https://touched.page) | [App](https://touched-page.github.io/guide/app) | [Manifesto](https://touched-page.github.io/guide/manifesto) | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) | [MCP Guide](https://touched-page.github.io/guide/mcp) | [Feedback](https://github.com/touched-page/feedback/issues)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/discover-light.png" />
  <img alt="touched.page discovery stream in light and dark themes" src="https://touched-page.github.io/screenshots/en/discover-light.png" />
</picture>

---

## What `touched.page` Is

Track games, films, anime, books, and music in one personal media library and blog. Rate works with your own tier labels, find people who share your taste across different media, and keep full control over your data.

- **One calm library for every medium**: Organize games, films, books, and music with custom 5-tier rankings, shareable topic lists, Poster Studio exports, reviews, and full blog posts.
- **Find people through shared taste**: Skip global average scores. See how your ratings overlap with others, and follow kindred people to discover works across other media.
- **Private by default**: Choose an independent pseudonym on sign-in without copying external profiles. Reviews stay focused without comment piles, mutes stay private, and external links stay hidden unless you opt in.
- **Easy ways to add works**: Paste a link or search across dozens of sites (including Steam, Xbox, NeoDB, Bangumi, VNDB, TMDB, IMDb, Open Library, and Goodreads), pick favorites from public Bangumi and AniList shelves, or use the optional browser extension and cross-platform `touched` app.
- **One native app across 5 platforms**: [`touched-app`](https://github.com/touched-page/touched-app) runs on Windows, macOS, Linux, Android, and iOS—with a frameless desktop window, system tray, native notifications, offline read-only library, local Steam/GOG/Epic game scanner and launch, Android share-to-add, local Poster PNG export, and in-app updates.
- **Open data and self-hosting**: Export your complete library and subscriptions anytime (JSON and OPML), subscribe via RSS or `touched.json`, connect AI assistants via MCP, or self-host your own node.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/library-light.png" />
  <img alt="touched.page personal media library view" src="https://touched-page.github.io/screenshots/en/library-light.png" />
</picture>

## Quick Start

- **Use the hosted site**: Visit [https://touched.page](https://touched.page), pick a handle, and start logging works right away (see [How the Community Curates the Catalog](https://touched.page/docs/community-workdb)).
- **Install the `touched` app**: Get [`touched-app`](https://github.com/touched-page/touched-app) for Windows, macOS, Linux, Android, or iOS ([App guide](https://touched-page.github.io/guide/app) · [Releases](https://github.com/touched-page/touched-app/releases)), or paste links directly at `/share` in any mobile browser.
- **Self-host your own node**: Run [`touched-node`](https://github.com/touched-page/touched-node) in one Docker container with a built-in database. [Setup guide](https://touched-page.github.io/guide/self-hosting).
- **Connect Claude, Cursor, or OpenCode**: Point your MCP client at `https://touched.page/mcp` or run `npx -y github:touched-page/mcp`. [MCP guide](https://touched-page.github.io/guide/mcp).
- **Report bugs or suggest features**: Open an issue in [`touched-page/feedback`](https://github.com/touched-page/feedback/issues).

## Public Repositories

| Repository | License | What it does | Docs |
| --- | --- | --- | --- |
| [`touched-page/touched-app`](https://github.com/touched-page/touched-app) | `AGPL-3.0` | Cross-platform `touched` app for Windows, macOS, Linux, Android, and iOS with offline reading, local game scanning, share-to-add, local poster export, and node switching | [App Guide](https://touched-page.github.io/guide/app) · [Releases](https://github.com/touched-page/touched-app/releases) |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | Self-hosted personal media library and blog with Docker, RSS, `touched.json`, and built-in MCP | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | Cloudflare Worker for searching public catalogs and reading work details from pasted links | [1-Click Deploy](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | Optional Chrome and Edge extension for one-click saving and rating while browsing | [Extension Guide](https://touched-page.github.io/guide/extension) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | Customizable Vercel personal blog template and embeddable `<touched-work-card>` widget | [Frontend Guide](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | Community directory of plain-JSON site capture rules for the browser extension | [Submit a Rule](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | Official MCP server connecting your library and taste profile to Claude, Cursor, and OpenCode | [MCP Guide](https://touched-page.github.io/guide/mcp) |
| [`touched-page/feedback`](https://github.com/touched-page/feedback) | — | Public bug reports, product feedback, and feature requests for `touched.page` | [Open Issue](https://github.com/touched-page/feedback/issues) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | Official website, guides, open protocol docs, and browser tools | [Docs](https://touched-page.github.io/) · [Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | Organization profile and repository directory | [Profile](https://github.com/touched-page) |

## Licensing & Contributing

Applications (`touched-app`, `touched-node`, `catalog-edge`, `extension`) are licensed under **AGPL-3.0-only** with attribution notices in `NOTICE`. Protocol docs, templates, the rule directory, and the MCP server (`mcp`, `touched-frontend`, `extension-store`, `touched-page.github.io`, `.github`) are licensed under **Apache-2.0**. General product feedback lives in [`touched-page/feedback`](https://github.com/touched-page/feedback/issues); see the [contributing guide](https://touched-page.github.io/guide/contributing) to get involved.

<div align="center">

# touched.page

**Meet people through works and writing. · 让人们在作品和文字之间相遇。**

[![Live App](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20stdio-2563EB)](https://touched-page.github.io/guide/mcp) [![Android APK](https://img.shields.io/badge/APK-v0.1.0--preview.1-059669?logo=android&logoColor=white)](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) [![License: MIT](https://img.shields.io/badge/open--core-MIT-1D4ED8)](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries)

English | [简体中文](./README.zh-CN.md) | [Official Site](https://touched.page) | [Manifesto](https://touched-page.github.io/guide/manifesto) | [AI & MCP Guide](https://touched-page.github.io/guide/mcp) | [Architecture](https://touched-page.github.io/guide/architecture) | [Protocol Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/discover-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/discover-light.png" />
  <img alt="touched.page white-box cross-medium discovery stream (Pure Carbon Dark & Porcelain Light)" src="https://touched-page.github.io/screenshots/en/discover-light.png" />
</picture>

---

## Why `touched.page` Exists

Mainstream cultural platforms broke two things at once: they stopped being good personal tools, and they flattened human taste into global average scores inside single-medium silos. `touched.page` puts games, film/anime, books, and records into one **Personal Media Library** and personal blog—using works to find kindred people, and people to surface cross-medium picks you would never search for.

- **`N = 1` personal tool first**: Playnite-inspired library tree + Emby ambient stage, subjective 5-tier scale (`S · A · B · C · D` / `夯 · 顶级 · 人上人 · NPC · 拉完了`), strictly 2 content concepts (**Reviews** + **Posts**), in-app federated official-API catalog search (Bangumi / Steam / VNDB / Apple Music / Google Books + optional TMDB/IGDB), shareable `/t/:id` topics, and real-time WebSocket space sync.
- **Default anonymity & full withdrawal**: External OAuth is strictly a login key (zero profile auto-copy), all external links default private, reviews disable comments (`403`) to prevent score-policing, mutes stay strictly private, OAuth unbind blocks lockouts (`409`), handle changes carry a 7-day cooldown, and NSFW covers load browser-direct with zero server proxying.
- **Strong distribution, weak center**: Borrows Nostr text/media separation and static CORS `touched.json v1` sovereignty without Event-Sourcing bloat. Full JSON/OPML export, single-container [`touched-node`](https://github.com/touched-page/touched-node) on embedded PGlite, zero-SSRF browser Direct Node Pull, and official [`touched-page/mcp`](https://github.com/touched-page/mcp) (12 safe tools + private-only `draft_post`).
- **Pure Carbon Gallery Dark (`#09090B`) & Porcelain Light (`#F4F5F8`)**: Neutral carbon canvas with `1px` specular highlights so 2:3 artwork leads, official Simple Icons + geometric `VN` circular badges, and a native-feel mobile Soft-Nav shell with iOS-style drill-down `/settings`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/library-light.png" />
  <img alt="touched.page Personal Media Library workbench with official Steam, VN, and Bangumi badges" src="https://touched-page.github.io/screenshots/en/library-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/work-detail-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/work-detail-light.png" />
  <img alt="touched.page Work Detail page with Reviews and Posts dual-tab and 2-column review grid" src="https://touched-page.github.io/screenshots/en/work-detail-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/catalog-search-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/catalog-search-light.png" />
  <img alt="touched.page in-app federated official-API catalog search across Bangumi, Steam, and Apple Music" src="https://touched-page.github.io/screenshots/en/catalog-search-light.png" />
</picture>

## Quick Start (Hosted · Self-Host · MCP · Android)

- **Hosted Cloud**: [https://touched.page](https://touched.page) (pseudonymous `/onboarding`, in-app catalog search, 1-click full JSON/OPML backup anytime)
- **30-second self-host ([`touched-node`](https://github.com/touched-page/touched-node))**: Single Docker container with embedded PGlite, federated search, `/t/:id` topics, and built-in `/mcp`. [Setup guide](https://touched-page.github.io/guide/self-hosting).
- **Connect Claude / Cursor / OpenCode**: Point any MCP client at `https://touched.page/mcp` or run `npx -y github:touched-page/mcp`. [MCP guide](https://touched-page.github.io/guide/mcp).
- **Android thin-shell (`touched`)**: **[Download touched-android-v0.1.0-preview.1.apk](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk)** ([guide](https://touched-page.github.io/guide/android)).

## Ecosystem Architecture

```mermaid
flowchart TB
  subgraph Exchange["Bipartite Taste Exchange (People <-> Works)"]
    Works["Games · Film & Anime · Books · Audio"] <--> Taste["White-Box Taste Overlap"]
    Taste <--> People["Pseudonymous Spaces & Independent Nodes"]
  end
  subgraph Clients["Open-Core Capture, Search, AI & Reading Clients (MIT)"]
    Catalog["In-App Federated Catalog (Bangumi / Steam / VNDB / Apple Music / Books)"] --> Hub["touched.page Cloud or touched-node"]
    Ext["extension + extension-store (v1.2.0)"] --> Hub
    Android["touched-android (touched · ACTION_SEND)"] --> Hub
    Frontend["touched-frontend (Vercel + Widgets)"] --> Hub
    MCP["mcp (Remote /mcp + local stdio)"] <--> Hub
  end
  Hub --> Protocol["touched.json v1 (CORS *) · OPML 2.0 · backup/v1"]
  Protocol -. "Direct Browser Pull (Zero SSRF)" .-> People
```

## Public Repositories (8-Repo Open-Core Ecosystem)

| Repository | Role | Docs & Tools |
| --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | Single-user self-hosted Personal Media Library, blog, federated catalog search, `/t/:id` topics & `/mcp` node (Docker + embedded PGlite / PostgreSQL) | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) · [Architecture](https://touched-page.github.io/guide/architecture) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | Zero-DB Vercel personal blog & library template + `<touched-work-card>` Web Component | [Frontend Guide](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | Chrome / Edge Manifest V3 1-click capture extension (`defaultVisibility: public`) & `v1.2.0` 12-site starter rule pack with safe circular badges | [Extension Guide](https://touched-page.github.io/guide/extension) · [Rule Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | Community declarative site-rules registry (`registry.json` + automated ReDoS/badge/schema validator) | [Submit Rule PR](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | Lightweight Android thin-shell (`touched`) with `ACTION_SEND` share capture, zero-CORS bridge & native Soft-Nav mobile shell | [Android Shell](https://touched-page.github.io/guide/android) · [Preview APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | Official Model Context Protocol (MCP) server (Remote Streamable HTTP `/mcp` + local `stdio` CLI) with 12 safe tools | [MCP Guide](https://touched-page.github.io/guide/mcp) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | Official site, founder manifesto, Open-Core architecture, `touched.json v1` playground & badge/rule validator | [Live Docs](https://touched-page.github.io/) · [Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | Organization profile, ecosystem index & community standards | [EN Profile](https://github.com/touched-page) · [简体中文](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## Contribute in 10 Minutes

Everything governing personal ownership lives under the **MIT License** with a transparent [Open-Core boundary table](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries):

| Time | Concrete Contribution | Entry Point |
| --- | --- | --- |
| **10 min** | Add a declarative JSON rule and safe circular `badge` for any media site (zero JS) | [Rule & Badge Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) · [`extension-store`](https://github.com/touched-page/extension-store) |
| **15 min** | Serve `/touched.json` from your Hugo, Astro, Worker, or static blog | [Protocol Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) · [Open Protocol](https://touched-page.github.io/guide/protocol) |
| **15 min** | Build AI reading-list workflows on top of the 12-tool `/mcp` server | [MCP Guide](https://touched-page.github.io/guide/mcp) · [`mcp`](https://github.com/touched-page/mcp) |
| **30 min** | Ship an alternative Vercel theme or refine `<touched-work-card>` | [`touched-frontend`](https://github.com/touched-page/touched-frontend) |
| **Weekend** | Add NAS / NixOS recipes, Android share extractors, or offline CSV importers | [`touched-node`](https://github.com/touched-page/touched-node) · [`touched-android`](https://github.com/touched-page/touched-android) |

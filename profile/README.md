<div align="center">

# touched.page

**Meet people through works and writing. · 让人们在作品和文字之间相遇。**

[![Live App](https://img.shields.io/badge/app-touched.page-2563EB)](https://touched.page) [![Docs](https://img.shields.io/badge/docs-English-0F172A)](https://touched-page.github.io/) [![中文文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-3B82F6)](https://touched-page.github.io/zh/) [![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP%20%2B%20stdio-2563EB)](https://touched-page.github.io/guide/mcp) [![Android APK](https://img.shields.io/badge/APK-v0.1.0--preview.1-059669?logo=android&logoColor=white)](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) [![Licenses: AGPL-3.0 + Apache-2.0](https://img.shields.io/badge/licenses-AGPL--3.0%20%2B%20Apache--2.0-1D4ED8)](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries)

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

- **`N = 1` personal tool first**: Playnite-inspired library tree + Emby theater stage, 5-tier subjective TierMaker (`96px` uniform left pill lane + `#tp-tier-hover-card` floating glass hover card, 3-col gallery on mobile), strictly 2 content concepts (**Reviews** + **Posts**; public reviews strictly require a `1..5` rating and exclude unrated/`ready` works), Tab 3 personal metadata overlays (`custom_title`, `custom_category`, `custom_subtype`, `custom_creator`, `custom_release_year`, `custom_cover_url`, `custom_backdrop_url`, `custom_nsfw` + `48×72px` multi-source cover picker + library duplicate merge/undo/split), decoupled personal `#tag` + `/works/:id` consensus `#tag`, live-hydrated inline `<touched-work-card>` inside native posts, shareable `/t/:id` topics (compact `88×132px` read-only tier wall), and real-time WebSocket space sync.
- **Zero-extension URL-paste & keyless search (`84` verified sources)**: Paste any work URL directly in `/works/search` or Mobile PWA `/share` via the standalone AGPL-3.0 [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) Worker (`https://catalog.touched.page`, [1-click Deploy](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge)) covering full NeoDB parity + CN/JP/KR books, web novels & light novel bunkos (`84` verified sources), **15 keyless & CJK federated search providers** (RanobeDB, Syosetsu, Open Library, MangaUpdates, AniList, IMDb, MAL/Jikan, GOG, Apple Podcasts, MusicBrainz + WeRead, Qidian, Naver Series, Novelpia, BookWalker), plus browser-direct open CORS APIs (Bangumi, VNDB, iTunes, Google Books, AniList + BYOK TMDB/OMDb). The core server makes **0 outbound external catalog HTTP requests**; the MV3 browser extension stays an optional companion for Cloudflare/WAF/login-walled sites (`challenge_blocked`) and 1-click capture while browsing.
- **Default anonymity & full withdrawal**: External OAuth is strictly a login key (zero profile auto-copy), all external links default private, reviews disable comments (`403`) to prevent score-policing, mutes stay strictly private, OAuth unbind blocks lockouts (`409`), handle changes carry a 7-day cooldown, and NSFW covers load browser-direct (`data-no-proxy="1"`) with zero server proxying or `og:image` leaks.
- **Strong distribution, weak center & crisp speed**: Static CORS `touched.json v1` + full JSON/OPML backup/import, single-container [`touched-node`](https://github.com/touched-page/touched-node) on embedded PGlite with optional [`catalog-edge`](https://github.com/touched-page/catalog-edge) integration, zero-SSRF browser Direct Node Pull, official [`touched-page/mcp`](https://github.com/touched-page/mcp) (12 safe tools + private-only `draft_post`), Pure Carbon Gallery Dark (`#09090B`) & Porcelain Light (`#F4F5F8`, `tp_theme` SSR cookie + `color-scheme: only light`), pure-text Liquid-Glass pills (`240ms` Soft-Nav FLIP morph), and content-hashed immutable static assets (`/assets/app.<hash>.{css,js}`).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/library-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/library-light.png" />
  <img alt="touched.page Personal Media Library workbench with official Steam, VN, and Bangumi circular badges" src="https://touched-page.github.io/screenshots/en/library-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/tiermaker-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/tiermaker-light.png" />
  <img alt="touched.page 96px Gallery Pill TierMaker with floating glass hover card" src="https://touched-page.github.io/screenshots/en/tiermaker-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/url-extract-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/url-extract-light.png" />
  <img alt="touched.page zero-extension URL-paste extraction inside Add Work Studio via catalog.touched.page" src="https://touched-page.github.io/screenshots/en/url-extract-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/catalog-search-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/catalog-search-light.png" />
  <img alt="touched.page federated catalog search across 10 keyless providers and open CORS APIs" src="https://touched-page.github.io/screenshots/en/catalog-search-light.png" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://touched-page.github.io/screenshots/en/topic-share-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://touched-page.github.io/screenshots/en/topic-share-light.png" />
  <img alt="touched.page shareable /t/:id topic page with Gallery Pill Tier Wall and 88x132px posters" src="https://touched-page.github.io/screenshots/en/topic-share-light.png" />
</picture>

## Quick Start (Hosted · Self-Host · MCP · Android)

- **Hosted Cloud**: [https://touched.page](https://touched.page) (pseudonymous `/onboarding`, zero-extension `/works/search` URL paste & 10 keyless providers, anonymous invite codes, 1-click full JSON/OPML backup anytime)
- **30-second self-host ([`touched-node`](https://github.com/touched-page/touched-node))**: Single Docker container with embedded PGlite, `/t/:id` topics, and built-in `/mcp`. Optionally pair with standalone [`catalog-edge`](https://github.com/touched-page/catalog-edge) ([1-click Deploy to Cloudflare Workers](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge)) via `CATALOG_EDGE_URL`, or leave unset to skip edge routes gracefully. [Setup guide](https://touched-page.github.io/guide/self-hosting).
- **Connect Claude / Cursor / OpenCode**: Point any MCP client at `https://touched.page/mcp` or run `npx -y github:touched-page/mcp`. [MCP guide](https://touched-page.github.io/guide/mcp).
- **Mobile PWA & Android thin-shell (`touched`)**: Use Mobile PWA `/share` right in any browser, or **[Download touched-android-v0.1.0-preview.1.apk](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk)** for system `ACTION_SEND` & zero-CORS capture ([guide](https://touched-page.github.io/guide/android)).

## Ecosystem Architecture

```mermaid
flowchart TB
  subgraph Exchange["Bipartite Taste Exchange (People <-> Works)"]
    Works["Games · Film & Anime · Books · Audio"] <--> Taste["White-Box Taste Overlap"]
    Taste <--> People["Pseudonymous Spaces & Independent Nodes"]
  end
  subgraph Clients["Zero-Extension Studio, Edge Extractor & Open-Core Ecosystem (AGPL-3.0 + Apache-2.0)"]
    Studio["Add Work Studio (/works/search) & PWA /share"] --> Edge["catalog-edge (AGPL-3.0 · Cloudflare Workers)\nURL Extract (/v1/extract) & Keyless Search · 84 Sources"]
    Studio --> Direct["Browser Open CORS APIs (Bangumi / VNDB / iTunes / Google Books / AniList)"]
    Edge --> Hub["touched.page Cloud or touched-node (AGPL-3.0)"]
    Direct --> Hub
    Ext["Optional: extension (AGPL-3.0) + extension-store (Apache-2.0)"] --> Hub
    Android["touched-android (AGPL-3.0 · ACTION_SEND)"] --> Hub
    Frontend["touched-frontend (Apache-2.0 · Vercel + Widgets)"] --> Hub
    MCP["mcp (Apache-2.0 · Remote /mcp + local stdio)"] <--> Hub
  end
  Hub --> Protocol["touched.json v1 (Apache-2.0 · CORS *) · OPML 2.0 · backup/v1"]
  Protocol -. "Direct Browser Pull (Zero SSRF)" .-> People
```

## Public Repositories (9-Repo Open-Core Ecosystem)

| Repository | License | Role | Docs & Tools |
| --- | --- | --- | --- |
| [`touched-page/touched-node`](https://github.com/touched-page/touched-node) | `AGPL-3.0` | Single-user self-hosted Personal Media Library & blog (Reviews + Posts) with `/t/:id` topics, `/mcp`, embedded PGlite / PostgreSQL, and optional [`catalog-edge`](https://github.com/touched-page/catalog-edge) integration | [Self-Hosting](https://touched-page.github.io/guide/self-hosting) · [Architecture](https://touched-page.github.io/guide/architecture) |
| [`touched-page/catalog-edge`](https://github.com/touched-page/catalog-edge) | `AGPL-3.0` | Standalone Cloudflare Worker for 84-site SSRF-hardened URL metadata extraction (`/v1/extract`), keyless & CJK book federated search, and optional HMAC `catalogSig` signing (zero runtime deps) | [1-Click Deploy](https://deploy.workers.cloudflare.com/?url=https://github.com/touched-page/catalog-edge) · [Architecture](https://touched-page.github.io/guide/architecture) |
| [`touched-page/extension`](https://github.com/touched-page/extension) | `AGPL-3.0` | Optional Chrome / Edge (MV3) companion for Cloudflare/login-walled sites & 1-click capture while browsing (`84` verified sources + `v1.2.0` 12-site / 14-rule starter pack with safe circular badges) | [Extension Guide](https://touched-page.github.io/guide/extension) · [Rule Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) |
| [`touched-page/touched-android`](https://github.com/touched-page/touched-android) | `AGPL-3.0` | Lightweight Android thin-shell (`touched`) complementing Mobile PWA `/share` & [`catalog-edge`](https://github.com/touched-page/catalog-edge) with `ACTION_SEND`, zero-CORS on-device bridge & native Soft-Nav shell | [Android Shell](https://touched-page.github.io/guide/android) · [Preview APK](https://github.com/touched-page/touched-android/releases/download/v0.1.0-preview.1/touched-android-v0.1.0-preview.1.apk) |
| [`touched-page/touched-frontend`](https://github.com/touched-page/touched-frontend) | `Apache-2.0` | Zero-DB Vercel personal blog (`Me · Posts · Library`) & `<touched-work-card>` Web Component | [Frontend Guide](https://touched-page.github.io/guide/frontend) |
| [`touched-page/extension-store`](https://github.com/touched-page/extension-store) | `Apache-2.0` | Community declarative site-rules registry (`registry.json` + automated ReDoS/badge/schema validator) | [Submit Rule PR](https://touched-page.github.io/guide/extension#submit-a-site-rule-pr) |
| [`touched-page/mcp`](https://github.com/touched-page/mcp) | `Apache-2.0` | Official Model Context Protocol (MCP) server (Remote Streamable HTTP `/mcp` + local `stdio` CLI) with 12 safe tools | [MCP Guide](https://touched-page.github.io/guide/mcp) |
| [`touched-page/touched-page.github.io`](https://github.com/touched-page/touched-page.github.io) | `Apache-2.0` | Official site, manifesto, Open-Core architecture, `touched.json v1` playground & badge/rule validator | [Live Docs](https://touched-page.github.io/) · [Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) |
| [`touched-page/.github`](https://github.com/touched-page/.github) | `Apache-2.0` | Organization profile, 9-repo ecosystem index & community standards | [EN Profile](https://github.com/touched-page) · [简体中文](https://github.com/touched-page/.github/blob/main/profile/README.zh-CN.md) |

## Layered Licensing & Contribute in 10 Minutes

Open-core applications (`touched-node`, `catalog-edge`, `extension`, `touched-android`) are released under **AGPL-3.0-only** with polite Section 7(b) attribution preservation in `NOTICE`. Protocol, SDK, component, registry, and template repositories (`mcp`, `touched-frontend`, `extension-store`, `touched-page.github.io`, `.github`) are released under **Apache-2.0** with `NOTICE`. See the [Open-Core boundary table](https://touched-page.github.io/guide/architecture#_3-transparent-open-core-boundaries):

| Time | Concrete Contribution | Entry Point |
| --- | --- | --- |
| **10 min** | Add a declarative JSON rule and safe circular `badge` for any media site (zero JS) | [Rule & Badge Validator](https://touched-page.github.io/guide/extension#interactive-rule-pack-validator) · [`extension-store`](https://github.com/touched-page/extension-store) |
| **15 min** | Serve `/touched.json` from your Hugo, Astro, Worker, or static blog | [Protocol Playground](https://touched-page.github.io/guide/protocol#interactive-protocol-playground) · [Open Protocol](https://touched-page.github.io/guide/protocol) |
| **15 min** | Build AI reading-list workflows on top of the 12-tool `/mcp` server | [MCP Guide](https://touched-page.github.io/guide/mcp) · [`mcp`](https://github.com/touched-page/mcp) |
| **30 min** | Ship an alternative Vercel theme or refine `<touched-work-card>` | [`touched-frontend`](https://github.com/touched-page/touched-frontend) |
| **Weekend** | Add NAS / NixOS recipes, Android share extractors, or offline CSV importers | [`touched-node`](https://github.com/touched-page/touched-node) · [`touched-android`](https://github.com/touched-page/touched-android) |

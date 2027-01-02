# OpenCode Plugins

<div align="center">

<br>

<h3>An open-data trend ranking for the OpenCode plugin / skill catalog — synced daily, all data freely downloadable.</h3>
<h3>🌐 <a href="https://opencode-plugins.zhuikan.com">opencode-plugins.zhuikan.com</a> · Mirror: <a href="https://awesome-market.github.io/awesome-opencode-plugins/">GitHub Pages</a> · <a href="README.zh.md">中文版</a></h3>

[**New Arrivals**](#new-board) • [**Boards**](#boards) • [**Data Sources**](#data-sources) • [**Features**](#features) • [**Architecture**](#architecture) • [**Run Locally**](#run-locally)

<hr>

</div>

<div id="new-board"></div>

<h3>🔥 New Arrivals · Top 20</h3>

<!-- BOARD:TOP20 -->
> Plugins listed in the last 90 days, ranked by current stars (≥10★). Full boards and history curves on the <a href="https://opencode-plugins.zhuikan.com">live site</a>.

| Plugin | Stars | Description |
| :--- | ---: | :--- |
| [**citrolabs/ego-lite**](https://github.com/citrolabs/ego-lite) | 30,886 | Portable ego-browser Skill for AI agent hosts |
| [**different-ai/openwork**](https://github.com/different-ai/openwork) | 24,927 | Use OpenWork Cloud in OpenCode: sign in once, and your organization's AI… |
| [**tuist/tuist**](https://github.com/tuist/tuist) | 5,900 | Run OpenCode's coding tools in Tuist sandboxes on Linux and macOS |
| [**tarquinen/opencode-dynamic-context-pruning**](https://github.com/Tarquinen/opencode-dynamic-context-pruning) | 4,651 | OpenCode plugin that optimizes token usage by pruning obsolete tool outputs… |
| [**@plfavreau/opencode-dcp**](https://github.com/Opencode-DCP/opencode-dynamic-context-pruning) | 4,648 | Temporary build of @tarquinen/opencode-dcp 3.2.0 with the restart cache fix… |
| [**jazzenchen/agent-hud-open**](https://github.com/jazzenchen/agent-hud-open) | 2,737 | A HUD for Claude Code, Codex and 16 more coding agents. Know your quotas,… |
| [**npm/oh-my-agent-opencode**](https://github.com/first-fluke/oh-my-agent) | 1,558 | oh-my-agent hook bridge for OpenCode and Kilo Code |
| [**@kimaki/plugin-grok-bot**](https://github.com/remorses/kimaki) | 1,474 | OpenCode V2 plugin that adds Grok Bot as a provider: every bot is a model,… |
| [**@kimaki/plugin-fallback**](https://github.com/remorses/kimaki) | 1,473 | OpenCode V2 plugin that switches account or model per session on rate limit,… |
| [**hg552/magpie-armor**](https://github.com/hg552/magpie-armor) | 926 | Armor: prompt-hardening, refusal retry and optional best-of-N selection for… |
| [**@magpie-community/opencode-agy-tui-auth**](https://github.com/magpie-community/plugins) | 591 | Magpie/OpenCode model provider that runs Antigravity's models through agy's own… |
| [**@jianmu-plugins/opencode-antigravity-auth**](https://github.com/magpie-community/plugins) | 585 | Sign in to Antigravity with a Google account from OpenCode or magpie: Gemini,… |
| [**@jianmu-plugins/opencode-astudio-auth**](https://github.com/magpie-community/plugins) | 585 | AStudio (iFLYTEK Astron Studio) sign-in as an OpenCode/magpie provider: browser… |
| [**@jianmu-plugins/opencode-atomcode-auth**](https://github.com/magpie-community/plugins) | 585 | AtomCode (AtomGit CodingPlan) for Magpie and OpenCode: browser OAuth or local… |
| [**@jianmu-plugins/opencode-autoclaw-auth**](https://github.com/magpie-community/plugins) | 585 | OpenCode provider plugin for AutoClaw (Zhipu OpenClaw): oversea web sign-in… |
| [**@jianmu-plugins/opencode-cline-auth**](https://github.com/magpie-community/plugins) | 585 | Cline (cline.bot) on your own account — usage billing, ClinePass and the free… |
| [**@jianmu-plugins/opencode-cloudflare-workers-ai-auth**](https://github.com/magpie-community/plugins) | 585 | Cloudflare Workers AI provider plugin for Magpie with template URL and auto… |
| [**@jianmu-plugins/opencode-codearts-auth**](https://github.com/magpie-community/plugins) | 585 | Huawei Cloud in OpenCode and magpie: CodeArts (码道) and OfficeAce (AgentArts),… |
| [**@jianmu-plugins/opencode-commandcode-auth**](https://github.com/magpie-community/plugins) | 585 | Command Code plans (Pro, GOAT, Max, Ultra, Go, Teams) in OpenCode and magpie |
| [**@jianmu-plugins/opencode-copilot-auth**](https://github.com/magpie-community/plugins) | 585 | GitHub Copilot on GitHub.com and GitHub Enterprise, with account quota and… |
<!-- /BOARD:TOP20 -->

## Boards

| Board | Methodology |
|---|---|
| New Arrivals | Listed within the last 90 days, ranked by current stars (≥10★) |
| Debut | Entries first seen in the tracking scope on that day |
| Daily / Weekly / Monthly Surge | Absolute star growth over the window, descending (delta > 0, current ≥30★) |
| Daily / Weekly / Monthly Growth Rate | Relative growth = delta ÷ stars at window start × 100 (base ≥50) |
| Daily Downloads | Real per-day npm download counts, descending (see "Download data" below) |
| Yesterday Downloads | npm per-day downloads for the previous day |
| All-Time | Current cumulative stars, descending |

- Star growth is derived from **daily snapshot diffs**; when a window is incomplete, the earliest available snapshot is used and the actual range is annotated
- Historical browsing by day / month / year: month-end eight-board view, cumulative monthly growth, yearly growth and Top-10 summaries

## Data Sources

| Data | Source | Cadence |
|---|---|---|
| Catalog, stars, 30-day downloads, verification status | Upstream catalog [awesome-opencode-market](https://github.com/awesome-market/awesome-opencode-market) `index.json` | CI twice daily (UTC 03:00 / 15:00) |
| **Per-day downloads** | Official npm stats `api.npmjs.org/downloads/range` | Same as above, incrementally merged and kept long-term |
| Chinese descriptions | [OpenDock](https://github.com/qunqin24/opendock) `plugins.json`, filled in when upstream is missing | Every sync |
| Star history (since 2026-09-13) | OpenDock `history.json`, one-time backfill | Continued by this repo's snapshots afterwards |

The upstream catalog only publishes **rolling-window metrics** (`npmDownloads30d`), so this site maintains two long-term series of its own:

- `data/snapshots/<UTC-hour>.json` — full metric rows per sync (stars / 30-day downloads / month downloads), **committed to git and never deleted**
- `data/dlhist/<owner>__<name>.json` — real per-day download history `{date: count}` per plugin (180-day backfill on first sight, then a rolling 7-day incremental merge)

Entries whose source is GitHub-only (not published to npm) have no download data — stars only. That is a boundary of the data itself.

## Features

- **Bilingual UI**: `EN`/`中` toggle in the top-right corner, persisted locally
- **Dark / light themes**: manual toggle + system-preference fallback, flicker-free boot
- **Plugin detail pages**: metric cards, verification verdicts (verified / failed / flagged / unverified), capabilities & red flags (collapsed by default), version info, star-history curve, share card
- **Social**: sign-up & login, comments, likes, favorites, view counts, user center
- **SEO / GEO**: fully SSR'd detail pages, canonical / OG / JSON-LD, feeds, sitemap, llms.txt

## Architecture

```
awesome-opencode-market index.json        api.npmjs.org/downloads/range
        │  CI twice daily                          │  CI twice daily
        ▼                                          ▼
data/snapshots/*.json  data/repos/*.json   data/dlhist/*.json
        │  (the git repo IS the database — long-term archive)
        └──────────►  scripts/rank.py  ◄──────────┘
                            │  (boards + history + precomputed details)
                            ▼
               site/data/*.json + site/ static pages
                  │                │
        Cloudflare Pages    gh-pages mirror    site-data.db upload
```

- **Zero-dependency Python 3**: collection and computation use the standard library only
- **Pure static frontend**: vanilla HTML/CSS/JS, no build tooling
- **Data as archive**: snapshots and download history are committed to git — the repo itself is a downloadable historical database

## Methodology Notes

- New Arrivals / All-Time rank within **this site's tracking scope** (~5,200 entries, full upstream catalog)
- Growth rate = delta ÷ stars at window start, rounded to integer percent
- `30-day downloads` comes from upstream `metrics.npmDownloads30d` (rolling window); `per-day downloads` comes from official npm stats (UTC calendar days, ~1-day lag, labeled `approx` in the UI)
- `npm/` is a synthetic owner prefix used to normalize bare package names — it does not denote a maintainer
- Data is provided for reference only

## Run Locally

```bash
# Sync the upstream catalog → data/snapshots + data/repos + data/watchlist.json
python3 scripts/sync_catalog.py            # OCM_INDEX_URL overrides the source

# Collect per-day npm downloads → data/dlhist/*.json
python3 scripts/sync_downloads.py          # OCM_DL_LIMIT=8 for a smoke run

# Rebuild boards + site data → site/data + static pages
python3 scripts/rank.py --site-base https://opencode-plugins.zhuikan.com

# One-time OpenDock star-history backfill (optional, already run)
python3 scripts/import_opendock.py --catalog-only
```

## Directory Layout

```
data/snapshots/    Full metric snapshots (one per sync, kept forever)
data/repos/        Per-plugin detail JSON (upstream fields + filled Chinese descriptions)
data/dlhist/       Per-plugin daily npm download history
data/watchlist.json  Tracking roster (first-seen / last-seen dates)
scripts/           sync_catalog / sync_downloads / rank / pack_data / import_opendock
site/              Static frontend + generated data/ and pages (CI artifacts)
```

## License

MIT — data files are published as a repository; remix and re-use welcome.

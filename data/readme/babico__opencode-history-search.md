# @babico/opencode-history-search

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenCode V2](https://img.shields.io/badge/OpenCode-V2-8b7cf6.svg)](https://opencode.ai/docs/)
[![Tests](https://img.shields.io/badge/tests-127%20passed-success.svg)](#development)

**English** · [Türkçe](README.tr.md)

OpenCode V2 server plugin that searches your OpenCode conversation history across **all projects** or within the **current project**. Supports keyword, regex, fuzzy, multi-term AND search, date/role filtering, and file modification tracing.

This is the V2-native fork of [`joeyism/opencode-history-search`](https://github.com/joeyism/opencode-history-search), published under the `@babico` scope. It registers the same `history-search` tool through the OpenCode V2 `Plugin.define` / `ctx.tool.transform` API, uses the plugin location's project ID for scoped searches, and keeps the SQLite + legacy JSON storage backends.

## Features

- **Keyword search** — exact matches across session titles, messages, tool invocations and file paths
- **Regex search** — pattern matches in keyword mode
- **Fuzzy search** — typo-tolerant matching via Fuse.js
- **Multi-term AND search** — find sessions containing all of several concepts (SQLite-only)
- **File tracing** — find which sessions created or modified a given file, with the preceding user prompt and first-touch status
- **Date filtering** — `today`, `yesterday`, `last N days/weeks/months`, `YYYY-MM-DD`, `YYYY-MM`, or `YYYY-MM-DD to YYYY-MM-DD`
- **Role filtering** — search only `user` or only `assistant` messages
- **Global search** — `searchAllProjects: true` searches every project on the machine
- **SQLite + JSON support** — reads the V2/V1.2+ SQLite database (`opencode.db`) and falls back to legacy JSON storage

## Installation

### npm (recommended)

```sh
opencode plugin add @babico/opencode-history-search
```

> Use the OpenCode CLI binary. On systems where `opencode` on your PATH is the Rune desktop app, invoke the CLI directly (for example `opencode-cli plugin add @babico/opencode-history-search`).

Or install straight from GitHub using npm's Git package specifier:

```sh
opencode plugin add github:babico/opencode-history-search
```

### Manual config

Add to your **global** OpenCode V2 config (`~/.config/opencode/opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "@babico/opencode-history-search"
  ]
}
```

Use `plugins` (V2), not the deprecated V1 `plugin` field. Config changes apply live; no restart is required.

## Usage

Once installed, ask OpenCode things like:

- "Search across all my projects for conversations about auth code"
- "Find sessions from the last 7 days where we talked about storage"
- "Find sessions where you touched `src/auth.ts`"
- "Search my messages for 'how do I'"
- "Find sessions related to 'autentication'" *(fuzzy)*
- "Find sessions that mention both 'authentication' and 'rate limiting'" *(multi-term)*

## Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `query` | string | *required unless `terms`/`filePath`* | Search query (keyword, regex, or fuzzy term) |
| `terms` | string[] | *none* | Terms for multi-term AND search; returns sessions containing all terms (SQLite-only; 1 term falls back to `query`) |
| `filePath` | string | *none* | Trace touch history for a file path |
| `searchAllProjects` | boolean | `false` | Search all projects on the machine instead of the current project |
| `mode` | `"keyword"` \| `"fuzzy"` | `"keyword"` | Search mode |
| `regex` | boolean | `false` | Treat `query` as a regex (keyword mode only) |
| `caseSensitive` | boolean | `false` | Case-sensitive search (keyword mode only) |
| `fuzzyThreshold` | number | `0.4` | Fuzzy strictness 0.0–1.0, lower = stricter (fuzzy mode only) |
| `date` | string | *none* | Date filter (see formats above) |
| `limit` | number | `50` | Maximum number of results |
| `role` | `"user"` \| `"assistant"` | *none* | Filter messages by role |

## How it works

- **Storage:** uses `~/.local/share/opencode/opencode.db` (SQLite) when present; otherwise falls back to legacy JSON files under `~/.local/share/opencode/storage/` (respects `XDG_DATA_HOME`).
- **Project scoping:** by default the search is scoped to the current OpenCode project using the plugin location's project ID (`ctx.location.project.id`), so it works even when the server starts in another directory. Set `searchAllProjects: true` to ignore project scoping.
- **V2 tool registration:** the plugin default-exports `Plugin.define({ id: "opencode-history-search", setup(ctx) })` and registers `history-search` through `ctx.tool.transform`.

## Development

```sh
bun install
bun test
bun run typecheck
npm pack --dry-run
```

## Credits

Forked from [`joeyism/opencode-history-search`](https://github.com/joeyism/opencode-history-search) (MIT). Original features, search engine and storage layout by the upstream contributors; V2 plugin port, project scoping and packaging maintained by [babico](https://github.com/babico).

## License

[MIT](LICENSE)

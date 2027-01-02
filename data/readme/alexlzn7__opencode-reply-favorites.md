<div align="center">

# Reply Favorites

**Keep the answers worth keeping.**

Favorites for OpenCode Desktop: save whole assistant replies as snapshots, browse them in a side panel grouped by project → session, and never lose the text when the source session is renamed or deleted.

[![License](https://img.shields.io/github/license/ALEXLZN7/opencode-reply-favorites?color=blue)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-informational)](package.json)
[![OpenCode Desktop](https://img.shields.io/badge/OpenCode%20Desktop-plugin%20contract%201.23-5B5BD6)](https://opencode.ai)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](#)

English | [简体中文](README.zh-CN.md)

</div>

---

## Screenshots

| | |
| --- | --- |
| ![Grouped by project and session automatically](docs/assets/screenshot-grouping.png) | ![Color a reply from the built-in palette](docs/assets/screenshot-color.png) |
| ![Filter by color](docs/assets/screenshot-filter.png) | ![Read the full snapshot and jump back](docs/assets/screenshot-reader.png) |

*Captured with a Chinese interface.*

## Features

- **One-click saving** — a bookmark button sits under every finished assistant reply, and the same action lives in the message context menu. Press it again to remove the favorite; one message never appears twice in a session.
- **A proper panel** — `Ctrl+Shift+F` opens the favorites panel: read the full snapshot, copy it, jump back to the original message, rename, pin, recolor, or remove.
- **Cross-project grouping** — favorites are listed by project, then session. Group names follow renames; deleted sources keep their last known name and are marked as deleted.
- **Makes organizing cheap** — eight colors with contrast-corrected labels, filters for pinned and each color, compact view, newest/conversation/manual sorting, drag-to-reorder, and bulk recolor or remove.
- **Language follows OpenCode** — English by default, Chinese when the OpenCode interface language is Chinese.
- **Agent-friendly** — the model can call `favorites.favorite_reply` to save the latest finished reply, or a specific message by id.

## Install

1. Clone the repository into its own directory and build it:

   ```sh
   git clone https://github.com/ALEXLZN7/opencode-reply-favorites.git
   cd opencode-reply-favorites
   npm ci
   npm run build
   ```

2. Add the absolute path of the plugin root to the `plugins` array in `~/.config/opencode/opencode.jsonc`, keeping your existing settings:

   ```jsonc
   {
     "$schema": "https://opencode.ai/config.json",
     "plugins": ["/absolute/path/to/opencode-reply-favorites"]
   }
   ```

3. When Desktop prompts for the plugin's `server-rpc` capability, approve it.

> [!NOTE]
> Do not also copy the directory into `~/.config/opencode/plugins/`, or the plugin will be loaded twice.

**Requirements:** OpenCode Desktop with plugin contract 1.23 (tested on 2.6.7 and 2.7.0), Node.js with npm.

## Usage

| Where | What it does |
| --- | --- |
| Bookmark button under a reply | Save the reply; press again to remove it. Disabled while the reply is still generating. |
| Message context menu | **Save to favorites** / **Remove favorite** for the same reply. |
| `Ctrl+Shift+F` (command palette: **Open Reply Favorites**) | Open the favorites panel. |
| Row `…` menu | View full text, copy, pin, rename, color, remove. |
| Panel toolbar | Filter by all / pinned / each of the eight colors, and the options menu: sort, compact view, select multiple. |
| Model tool `favorites.favorite_reply` | Save the latest finished assistant reply of the session, or a given `messageID`. |

Inside the panel, clicking a row opens the snapshot in a reader with **Back**, **Copy** and **Jump to original message**. Deleted sources stay readable but can no longer be jumped to.

## How it works

The plugin has two halves in one package:

- **Server half** (`src/server`) runs as TypeScript source. It writes snapshots into `ctx.storage`, exposes the `reply-favorites` RPC service and the `favorites.favorite_reply` model tool, and follows session/project events to keep group names and liveness current.
- **Window half** (`src/gui`, compiled to CommonJS in `gui/`) registers the panel, the message footer button and the context-menu items. It redraws from a single event signal — no polling.

What gets stored:

| Key | Contents |
| --- | --- |
| `fav/groups` | Project and session rows: display name, path, alive flag, last known session titles. |
| `fav/entry/<id>` | One favorite: immutable snapshot (text, reasoning, tool calls, model, tokens, cost) plus editable `title`, `pinned`, `color`, `order`. |

A favorite is deduplicated by `sessionID + messageID` of the reply's first step, so the footer button, the context menu and the model tool all resolve to the same entry. Forked sessions are independent.

## Data, privacy and limits

> [!WARNING]
> A snapshot includes the reply text, its reasoning and its tool calls, and may contain sensitive information. Deleting the source session does **not** clear snapshots — remove the favorite to delete the copy.

- `list` / `sync` reconcile against the current project and session listings, so events missed while the plugin was not loaded are corrected. A project group is marked deleted when none of its favorited sessions can be listed anymore.
- Only whole, finished assistant replies with text are supported. Single snapshots are capped at 2 MiB of UTF-8 JSON; anything larger is rejected as a whole.
- Not included: search, tags, export, cross-device sync, a TUI interface.
- Known limitations: the write lock is per process (several processes each loading the plugin can lose concurrent writes); with thousands of entries `list` rescans everything and slows down.
- This plugin is independent of the upstream [Desktop favorites proposal](https://github.com/anomalyco/opencode/pull/64680): it does not take over the built-in entry points and shares no favorite data.

## Development

```sh
npm ci
npm test          # vitest
npm run check     # tsc --noEmit
npm run build     # transpile src/gui → gui/, validate the manifest
```

`gui/` is committed build output watched by Desktop; edit `src/gui` and rebuild. UI copy lives in `src/gui/messages.ts` (English baseline + Chinese).

Design notes and verification records are in [`docs/`](docs): the [design spec](docs/specs/2026-12-30-reply-favorites-design.md), the [implementation plan](docs/plans/2026-12-30-reply-favorites.md), the [host API spike](docs/spikes/2026-12-30-spike.md) and the [manual regression record](docs/regression/2026-12-30-manual-run.md).

## License

[Apache-2.0](LICENSE). Portions adapted from [opencode-bookmarks](https://github.com/TrogloClanker/opencode-bookmarks) (MIT) — see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

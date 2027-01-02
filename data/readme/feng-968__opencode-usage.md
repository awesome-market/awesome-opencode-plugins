# opencode-usage

Cumulative token usage for an OpenCode session, shown where the session lives:
a pill in the desktop header with a side panel behind it, and a sidebar block
with a `/usage` panel in the TUI.

中文安装与使用说明见 [GUIDE.md](./GUIDE.md)。

Nothing here talks to a model. The plugin only reads what OpenCode already
recorded, so it costs no tokens and never enters the prompt.

## What it shows

- **Session totals** — input, output, reasoning, cache read/write, cost, step
  count and compaction count, accumulated over the whole session, including
  everything before the last compaction.
- **Current window** — how full the context window is after the last
  compaction, plus the model its limit belongs to.
- **Per step** — prompt size, tokens added, tokens carried over, tool calls,
  files, skills, and how the step's tokens split across categories.
- **Categories** — shell, files, code mode, skills, agents, compaction,
  system/tools baseline, reasoning, chat.
- **Compactions** — each summary, its size and what it billed.
- **Subagents** — child sessions listed on their own; the default total can
  include them and the list can be collapsed.

### Reading the numbers

- **Thousands separators** — integer counts include grouping, so a session total
  reads `116,166,795` instead of a run of digits. Step counts, compaction counts
  and character counts are grouped the same way.
- **Exact / Units** — the *Exact* / *Units* control in the panel header (also
  *Token usage: toggle number format* in the command palette) switches token
  counts between full numbers (`116,166,795`) and compact `k` / `M` / `B` units
  (`116.17M`). The default is *Exact*, and the choice is persisted per app. The
  header pill always stays compact to fit the header; its tooltip lists the
  exact grouped counts.

### Exact and estimated numbers

Two layers, kept apart on purpose:

| Layer | Source | Marked |
| --- | --- | --- |
| Totals, per-step billing, cost | OpenCode's own session and message records | exact |
| Category splits for history, character→token ratios | computed locally from part text | `est.` |

Steps inside the current window use the host's own attribution and are marked
exact. The footer always shows a reconciliation row, so a difference between
what was billed and what could be attributed is visible rather than hidden.

## Requirements

- OpenCode **Desktop 2.6.4+** for the header pill and side panel (the Desktop
  GUI is a Psychoscript plugin, contract `1.22`; tested on Desktop 2.6.6).
  OpenCode 2.6.x serves the server and TUI halves.
- No `node_modules` is needed to use the folder or the npm package. `dist/`
  (server and TUI) and `gui/` (`plugin.toml` + compiled `init.js`) are
  committed and shipped in the npm tarball, and OpenCode supplies
  `@opencode/plugin` and `@opencode/ui` at runtime.

## Install

Published on npm as [`@perkinchou/opencode-usage`](https://www.npmjs.com/package/@perkinchou/opencode-usage)
and hosted on GitHub at [feng-968/opencode-usage](https://github.com/feng-968/opencode-usage).

Add the package name to `plugins` in your global `opencode.json` (Desktop only
loads GUI plugins from your global config, from an approved project config, or
from `~/.config/opencode/plugins/`):

```json
{
  "plugins": ["@perkinchou/opencode-usage"]
}
```

Or clone the repository and point `plugins` at the folder instead:

```json
{
  "plugins": ["E:/work/opencode-usage"]
}
```

Restart OpenCode, then check the server side:

```sh
opencode plugin list
# ID      VERSION  SOURCE
# usage   0.2.0    @perkinchou/opencode-usage   (npm install)
# usage   local    E:/work/opencode-usage       (local folder)
```

and the Desktop side: **Settings → Extensions → Plugins** lists the plugin.
Its switch turns off only the desktop UI, and **Reload** loads it again after a
failure. Local project configs may ask you to approve the plugin in Desktop
the first time.

If you are upgrading from 0.1.x (which shipped the legacy Electron `.cjs`
bundle), or the Desktop part does not appear after changing `package.json`
`exports`, restart the OpenCode service / Desktop once: a running service does
not re-read a plugin's exports on its own. A warning such as `legacy Electron
.cjs GUI bundle is no longer supported` in the log means an old copy is still
being loaded.

## Use

| Where | How |
| --- | --- |
| Desktop | pill in the session header (total + window %), click to open the side panel |
| Desktop | `/usage` slash command, or `mod+alt+u` |
| Desktop | command palette → *Show token usage* |
| Desktop | *Subagents* tab: checkbox to include or exclude child sessions in the total |
| Desktop | header *Exact* / *Units* control, or *Token usage: toggle number format*, switches token counts between full numbers and `k` / `M` / `B` units |
| TUI | sidebar block; `/usage` opens the panel |
| TUI | `r` refreshes, `Enter` expands a step, `f` toggles fullscreen, `1`–`4` switch tabs |
| TUI | `i` includes or excludes subagent sessions |
| Both | *Token usage: switch language* toggles 中文 / English |

The language follows the host locale until you pick one explicitly, and the
choice is stored per app, not per session.

## Layout of the code

```
src/index.ts          server plugin — empty, it only makes one config entry load the parts
src/tui.tsx           TUI sidebar block, panel and commands
src/gui/init.ts       Desktop entry (CommonJS defineWindow; bundled to gui/init.js)
src/gui/window.ts     Desktop wiring: host services, panel, header slot, commands
src/gui/state.ts      refresh controller: debounce, visibility, one read in flight
src/gui/adapter.ts    read-only local API transport for Desktop
src/gui/view.ts       Rune ui.* trees for the header pill and the side panel
src/core/collect.ts   builds the report from session, messages and contextUsage
src/core/types.ts     report model
src/core/format.ts    grouped counts, exact/unit tokens, money, percent and bar formatting
src/core/i18n.ts      zh/en dictionary
gui/plugin.toml       Desktop manifest (Psychoscript contract 1.22)
gui/init.js           built Desktop bundle (requires only the host modules)
dist/index.js         built server entry
dist/tui.js           built TUI bundle
```

The two UIs share `src/core`, so both read the same numbers; only the widgets
differ. The Desktop half has no runtime dependency on the TUI half.

## Development

```sh
npm run build      # dist/index.js, dist/tui.js, gui/init.js
npm run check      # tests (collector, TUI smoke, Desktop) + both typechecks
```

- `src/gui/adapter.ts` and `src/gui/state.ts` are plain modules with no ambient
  types; `src/gui/view.ts`, `window.ts` and `init.ts` use the Psychoscript
  declarations from `@opencode/plugin/gui-experimental/opencode.d.ts`.
- `scripts/build-gui.mjs` bundles `src/gui/init.ts` with esbuild into CommonJS
  ES2021 and verifies that `gui/init.js` stays under 2 MiB, contains no ESM
  syntax, and only requires `@opencode/plugin` and `@opencode/ui`.
- `test/gui.test.ts` exercises the adapter, the controller (debounce,
  visibility, failures, session switches), the view builders with a fake host
  and `ui` library, and evaluates the built `gui/init.js` in a `vm` sandbox
  with stubbed `@opencode/plugin` / `@opencode/ui`.

The test fixtures in `test/fixtures` are recorded from a real session
(`ses_d9528b25affeP05vSTys6rqAa8`), so the collector is exercised against
OpenCode's actual payload shapes.

## Notes and limits

- The desktop GUI part only loads in the desktop app. The web UI served at
  `127.0.0.1:<port>` has no GUI plugin host, so a missing panel there means
  nothing.
- Context usage is only reported for the window after the last compaction;
  history comes from the messages themselves. That split is why totals can be
  exact while category attribution for old steps is estimated.
- Everything is read-through: no state is written, so switching sessions or
  restarting never loses a report. Only the three preferences (`lang`,
  `sum-agents`, `number-format`) are kept in the plugin's own store.
- While the agent runs, the panel re-reads after each finished step, at most once
  every 4 s; `session.compaction.ended` forces a read after 0.4 s. Only the
  newest message pages are fetched (earlier messages are cached in memory), so a
  refresh costs one request instead of one per 100 messages. The context window
  is re-read at most every 10 s.
- Only one read per session is in flight at a time; a refresh requested while
  one is running queues a single follow-up. A failed read keeps the last report
  on screen.
- The Desktop UI never suspends: reads are scheduled with `setTimeout(0)` after
  render, results only change plugin state, and one plugin signal asks the
  window to redraw its memoised tree. A refresh therefore repaints the pill or
  panel, not the whole window.
- A panel that is not on screen does no work at all: it reads nothing until it is
  opened or reopened. The pill only reads the light `Session.Info` totals and a
  `topItems=1` window probe while the panel is closed.

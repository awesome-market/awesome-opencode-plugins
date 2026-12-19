# opencode-session-overview-plugin

![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)![NodeJS](https://img.shields.io/badge/node.js-%236DA55F.svg?style=for-the-badge&logo=node.js&logoColor=white)![OpenCode](https://img.shields.io/badge/opencode-%23000000.svg?style=for-the-badge&logo=opencode&logoColor=ffffff)![SolidJS](https://img.shields.io/badge/SolidJS-%232c4f7c.svg?style=for-the-badge&logo=solid&logoColor=c8c9cb)

Displays a live, collapsible **Session models** breakdown in the OpenCode V2
session sidebar (`sidebar.content` slot), plus a `/session_models` (alias
`/session_overview`) slash and command-palette command.

Repository: <https://github.com/amda-phd/opencode-session-overview-plugin>

![Session models panel in the OpenCode sidebar](plugin-screenshot.png)

## Sidebar panel

```text
▼ Session models (3) · 2 subagents
● gemini-4-argon            68%  142K
  4t · 28K (98K) in · 16K out · ctx 14%
  gpt-6.2-sol (C2)          22%  46.1K
  2t sub · 40K in · 6.1K out · ctx 9%
  mimo-v2.6-flash           10%  21.0K
  1t sub · 19.5K in · 1.5K out
```

- Tracks every model used across the current session and its descendant
  subagent tree (`context.data.session.family`).
- Marks the currently selected prompt model with `●`.
- Shows each model's **share percentage (`%`)** of total session tokens and
  compact total token count on the first line.
- Shows turn count (including how many turns ran in subagents), uncached and
  cached `(…)` input tokens, output tokens, and latest-turn context window `%`
  on the detail line.
- Click the header (`▼ Session models`) to collapse or expand the panel. The
  state persists across TUI restarts via OpenCode's plugin storage.

## Slash command

Run `/session_models` (or `/session_overview`, or **Show session models
overview** from the `Ctrl+P` command palette) to open a full-table breakdown dialog.

## Requirements

- OpenCode V2.
- Node.js 22.13+ or 23.4+ to run the tests (OpenCode supplies its own runtime
  for the plugin itself).

## Install

The package is plain TypeScript with no build step, so it loads straight from a
checkout. Choose either option below.

### Option A — discovery directory (recommended)

Clone the repository anywhere, then link the package directory into the global
OpenCode plugins directory, where OpenCode discovers it automatically:

```sh
git clone https://github.com/amda-phd/opencode-session-overview-plugin.git \
  <path-to-checkout>
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/plugins"
ln -s <path-to-checkout> \
  "${XDG_CONFIG_HOME:-$HOME/.config}/opencode/plugins/opencode-session-overview-plugin"
```

A symlink keeps the checkout as the single source of truth: edits under `src/`
take effect when OpenCode reloads or the TUI restarts.

### Option B — explicit configuration

Instead of linking, add the package directory to `plugins` in the global
`opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/opencode-session-overview-plugin"]
}
```

One entry loads both parts: the server part and the TUI sidebar. No separate
`cli.json` entry is needed.

### Verify

`opencode plugin list` should show the plugin as `session-overview` with both
server and TUI features active. If it is missing, check that the configured path
is a directory containing `package.json`, then run `/reload`.

### Uninstall

Remove the symlink under `<config>/plugins`, or delete the `plugins` entry, then
reload OpenCode.

## Testing

```bash
npm test
```

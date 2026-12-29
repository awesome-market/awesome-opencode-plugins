# OpenCode plugins

TUI plugins for OpenCode, published as npm packages.

| Package | What it does |
|---|---|
| [@quincycheng/opencode-live](packages/opencode-live) | Live stats (system, oMLX, today usage) and daily token/context bar charts in the right sidebar |
| [@quincycheng/opencode-sessions](packages/opencode-sessions) | Clickable session list at the bottom of the right sidebar |

The two plugins are designed to render together, in this order:
Live → daily charts → (Subagents) → Sessions last. Together they
replace the stock sidebar's plain session list with a stats panel.

## Install

TUI-only plugins are configured in `cli.json`:

```sh
opencode plugin add @quincycheng/opencode-live@latest
opencode plugin add @quincycheng/opencode-sessions@latest
```

Or add both to `~/.config/opencode/cli.json`:

```json
{
  "plugins": [
    "@quincycheng/opencode-live",
    "@quincycheng/opencode-sessions"
  ]
}
```

Restart the TUI. Requires OpenCode ≥ 2.6.7.

## Development

Each package builds with Bun:

```sh
cd packages/opencode-live
bun install
bun run check   # typecheck + tests
bun run build   # writes dist/tui.js
```

## License

MIT

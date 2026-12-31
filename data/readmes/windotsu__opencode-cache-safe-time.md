<div align="center">

# opencode-cache-safe-time

Stop letting OpenCode bust your cache every day. One volatile date line at the head of the system prompt invalidates
the whole cached prefix — everything after it misses the cache, and the first request re-writes the whole prefix
instead of reading it. With the plugin, the date never changes, so the cache never busts.

For example: at 5 sessions a day with 3 subagents, that's **150 cache busts a month** — **$11.72 of $75.00 a month** on a Mixed OpenCode Go Plan setup. (<span style="font-size: 0.75em">Assumes 33.3% of sessions still running past midnight.</span>)

[![npm version](https://img.shields.io/npm/v/%40windotsu%2Fopencode-cache-safe-time.svg?color=cb3837 "npm version")](https://www.npmjs.com/package/%40windotsu/opencode-cache-safe-time "npm package") [![npm downloads](https://img.shields.io/npm/dm/%40windotsu%2Fopencode-cache-safe-time.svg "npm downloads")](https://www.npmjs.com/package/%40windotsu/opencode-cache-safe-time "npm package") [![CI](https://github.com/windotsu/opencode-cache-safe-time/actions/workflows/ci.yml/badge.svg "CI status")](https://github.com/windotsu/opencode-cache-safe-time/actions/workflows/ci.yml "CI workflow") [![OpenCode V2](https://img.shields.io/badge/OpenCode-v2-black.svg "OpenCode V2")](https://opencode.ai "OpenCode") [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg "License: MIT")](LICENSE "MIT license")

[Features](#features) · [How it works](#how-it-works) · [Install](#install) · [The tool](#the-get_current_datetime-tool) · [Help and contributing](#help-and-contributing) · [Compatibility](#compatibility) · [Examples](EXAMPLES.md) · [Changelog](CHANGELOG.md)

</div>

OpenCode injects a volatile line such as `Today's date: Mon Dec 28 2026` into the system prompt. The line changes
daily, so the cached prefix of the prompt is invalidated every day. This plugin removes it from every outgoing model
request, and adds a `get_current_datetime` tool for when the model actually needs the date.

This is an independent community project. It is not an official OpenCode package.

## Features

- **Stable prompt cache.** Date lines are stripped from every model request kind — agent loop, compaction, generate,
  and title — not just the main loop.
- **On-demand time.** The `get_current_datetime` tool returns the local date and time, the IANA timezone, and a
  whole-second UTC timestamp.
- **No mutation.** Hooks return new system part objects; the input parts are never changed.
- **Graceful errors.** An invalid timezone still returns the UTC timestamp, with an `error` field instead of `local`.
- **Zero config.** No options to set. Drop it in and the cache stops churning daily.

## How it works

- Registers `ctx.session.hook` for `context`, `compaction`, `generate`, and `title`, stripping `Today's date: …`
  lines from text system parts before each model dispatch. Hooks return new part objects; inputs are not mutated.
- Registers the `get_current_datetime` tool via `ctx.tool.transform` with `options: { codemode: false }`, so it is
  always available as a direct tool.

## Install

You need OpenCode V2. See [Compatibility](#compatibility) for the versions.

1. Add the plugin to `~/.config/opencode/opencode.json` for all projects, or to the `opencode.json` of one project:

    ```json
    {
        "plugins": ["@windotsu/opencode-cache-safe-time@latest"]
    }
    ```

2. Restart OpenCode. On the first start, OpenCode downloads the plugin from npm.

You do not need `npm install` or `bun add`. OpenCode keeps its own copy of the plugin. To download it before the
first start, run `opencode plugin add @windotsu/opencode-cache-safe-time@latest`.

`@latest` always fetches the newest release. Pin a version instead (for example `"@windotsu/opencode-cache-safe-time@1.0.0"`)
if you want a fixed one.

### As a local plugin

Copy the repo into `.opencode/plugins/opencode-cache-safe-time` (or point a `plugins` entry at the directory) and
install its dependencies:

```sh
bun install
```

### Update

```sh
opencode plugin update @windotsu/opencode-cache-safe-time
```

Then restart OpenCode. `opencode plugin list` shows the version in use.

## The `get_current_datetime` tool

The tool takes one optional argument, `timezone` (an IANA name such as `America/New_York` or `UTC`). With no argument
it uses the system local timezone. It returns a JSON string with `local`, `timezone`, and `utc` fields. Example
output:

```json
{
    "local": "Thu, Dec 31, 2026, 05:01:15 AM UTC",
    "timezone": "UTC",
    "utc": "2026-12-31T05:01:15Z"
}
```

See [EXAMPLES.md](EXAMPLES.md) for more sample outputs.

## Savings

Assuming 5 sessions a day with 3 subagents (15 contexts a day) and 33.3% of usage at night, that is 5 busts a day,
150 a month. Each bust converts cache reads into writes for the whole context.

| Plan                   | Saving  | Mixed Bust Cost (60% cheap / 40% vs smart) |
| ---------------------- | ------- | ------------------------------------------ |
| OpenCode Go ($10)      | ~15.63% | $11.72 of $75.00 / month of API balance    |
| OpenCode Go Plus ($40) | ~6.98%  | $11.72 of $168.00 / month of API balance   |

| Model                            | Saving  | Bust cost         |
| -------------------------------- | ------- | ----------------- |
| Mixed (60% cheap / 40% vs smart) | ~15.63% | $11.72 of $75.00  |
| Mixed (80% cheap / 20% vs smart) | ~9.97%  | $8.73 of $87.50   |
| MiniMax-M3                       | ~12.00% | $7.20 of $60.00   |
| GLM-5.3                          | ~17.10% | $34.20 of $200.00 |
| DeepSeek V4.1 Flash 1214         | ~5.73%  | $5.73 of $100.00  |
| Muse Ember 1.1                   | ~3.40%  | $2.04 of $60.00   |
| Hy4.1 flash                      | ~2.01%  | $2.01 of $100.00  |

<span style="font-size: 0.85em">Mixed = cheap (DeepSeek only) vs smart (MiniMax-M3, GLM-5.4). Percentages are of the $10/mo Go plan's
monthly limit from [opencode.ai/console/go#limits](https://opencode.ai/console/go#limits). DeepSeek: 70% off-peak /
30% peak. Mixed = weighted average of the single-model bust dollars, divided by the weighted-average limit.

<em>Percentages are of each model's monthly limit; dollars are the monthly bust cost. 5/day, 7 days/week, 3
subagents, 20 req/session, 200k context, 33.3% at night. Rates: [opencode.ai/console/go#pricing](https://opencode.ai/console/go#pricing). Full model data: [go-models.json](data/go-models.json).</em></span>

## Help and contributing

Report a bug or ask for a feature in [GitHub Issues](https://github.com/windotsu/opencode-cache-safe-time/issues).
Give your OpenCode and plugin versions. Remove API keys, tokens, and private paths from logs first.

To contribute, open a pull request to the `develop` branch. Run these commands before you do:

```sh
bun install
bun run typecheck
bun run build
bun run test
```

`bun run check` runs all of the above plus `clean`, `fmt`, `typecheck:tsc`, and the smoke test in one go.

## Compatibility

| Component   | Supported    | Checked with |
| ----------- | ------------ | ------------ |
| OpenCode V2 | `>=2.0.0 <3` | `2.7.0`      |
| Node.js     | `>=22`       | `24.15.0`    |

## License

[MIT](LICENSE).

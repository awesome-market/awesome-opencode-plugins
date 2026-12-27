<h1 align="center">OpenCode Usage Explorer</h1>

<p align="center">
  <b>See where your OpenCode tokens and dollars went, and how much Claude and Codex subscription is left.</b><br>
  Per model, per session, per tool call. A Rune panel, CLI report and local dashboard.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/opencode-usage-explorer"><img alt="npm" src="https://img.shields.io/npm/v/opencode-usage-explorer?style=flat-square"></a>
  <a href="https://www.npmjs.com/package/opencode-usage-explorer"><img alt="npm downloads" src="https://img.shields.io/npm/dm/opencode-usage-explorer?style=flat-square"></a>
  <a href="https://github.com/ABWalters/opencode-usage-explorer/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ABWalters/opencode-usage-explorer?style=flat-square"></a>
  <a href="./LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-yellow?style=flat-square"></a>
  <img alt="OpenCode 2.6.4" src="https://img.shields.io/badge/OpenCode-2.6.4-blue?style=flat-square">
</p>

<p align="center">
  <img src="docs/images/demo.gif" alt="Demo: the Model view, a day picked on the chart, then the Session view and a session's Breakdown" width="600">
</p>
<p align="center"><sub>The demo and the screenshots use synthetic preview data.</sub></p>

<p align="center">
  <img src="docs/images/totals.png" alt="Model view with synthetic preview data and Wednesday selected: tokens per day by model, a donut, and the by-model and by-agent tables" width="720">
</p>
<p align="center"><sub>The Model view with one day selected. The donut and both tables follow the day.</sub></p>

## Install

Build this checkout before installing it:

```sh
pnpm install --frozen-lockfile
pnpm build
```

Add the checkout path to `plugins` in `opencode.json` or `opencode.jsonc`:

```json
{
  "plugins": ["/path/to/opencode-usage-explorer"]
}
```

The package exposes its Rune plugin through `./gui-experimental`. OpenCode
Desktop discovers it and asks you to enable **OpenCode Usage Explorer** with
the `embeds` and `server-rpc` permissions. Review and allow those permissions,
then restart Desktop. Open a session and run **Open token usage** from the
command palette or press `ctrl+cmd+U` on macOS and `ctrl+alt+U` on
Linux/Windows.

For a direct folder install, copy the built `gui` directory contents
(`plugin.toml`, `init.js`, and `bundle.js`) into
`$XDG_DATA_HOME/rune-opencode.stable/plugins/token-usage/` (default:
`~/.local/share/rune-opencode.stable/plugins/token-usage/`). Desktop asks for the
same trust approval on its next launch. This installs only the Rune panel; the
server part must also be loaded from the package through the OpenCode `plugins`
configuration shown above.

This checkout has not been published as an installable package.

## Standalone CLI and dashboard

The checkout includes a Bun executable for a grouped report and a local,
read-only dashboard. Build the Rune panel and dashboard assets from the
checkout:

```sh
pnpm install --frozen-lockfile
pnpm build
```

Run the executable directly, or add this checkout directory to `PATH`:

```sh
export PATH="/path/to/opencode-usage-explorer:$PATH"
./usage-explorer usage --by model
./usage-explorer usage --by agent --this-week --json
./usage-explorer usage --by month --all
./usage-explorer usage --by model --last 7d --vs previous
./usage-explorer sessions --sort cost --last 30d
./usage-explorer session <id>
./usage-explorer cache --last 30d --by model
./usage-explorer context --last 30d
./usage-explorer drivers --agent orchestrator --roots --prices prices.json
./usage-explorer sync --check
./usage-explorer serve
```

The default report is grouped by model for the last seven rolling days in the
local time zone. Use `--last 7d` (any number of days), `--this-week`, `--all`
for the whole history, or both inclusive date endpoints (`--from YYYY-MM-DD
--to YYYY-MM-DD`); `--tz` selects an IANA time zone and `--database` selects a
database. `usage` answers from the disposable store described below, and
`--by` groups by model, agent, tree (a session tree: a root and its
subagents), project, day, week or month. `cache` groups by session instead.
JSON output uses schema version 1.
API-price estimates are off unless `--api-pricing` is supplied; they are read
live and are always separate from recorded USD.

`sessions` lists session trees, largest first by `--sort cost`, `tokens` (the
default) or `resent` (re-sent tokens). `session <id>` shows the tree that holds
one session, over its whole history unless you give a period.

`cache` reports where a session lost its prompt cache, over any period (`--all`
for the whole history). Each row gives the hit rate, the misses, the re-sent
tokens, and the misses by reason: idle, prompt changed, or unexplained. `--by`
can group by model, agent, session or trigger. `cache` first refreshes a
disposable store under `$XDG_CACHE_HOME/usage-explorer/` (default
`~/.cache/usage-explorer/`). Use `--no-sync` to answer from the store as it is.
`sync --check` compares the store with live reads of the last 30 days and exits
1 on any difference; `sync --rebuild` builds the store from scratch. Deleting the
store folder is always safe, because the next command rebuilds it. Agents use
these commands; the store has no SQL interface. See
[the cache spec](docs/specs/cache.md).

`context` reports what a session's first request carries before any work: the
measured prompt size, and the estimated share taken by the skill list,
instructions and the first message. It lists each skill's estimated cost per
session, how often it was advertised, how often it was called and how often the
user invoked it, and the per-session cost of skills that were advertised but
never used. Estimates use
0.25 tokens per character for prompt text (`--ratio` changes it). Sessions in
system temp directories are left out unless `--include-temp` is given, and the
count is printed. Compacted sessions keep their measured start but are left out
of the estimates. It reads OpenCode's database directly and keeps no store. See
[the starting-context spec](docs/specs/context.md).

`usage`, `drivers` and `context` accept `--vs` to compare the period with a second
one. `--vs previous` uses the same number of days just before the period, and
`--vs 2026-01-01..2026-01-07` uses the dates you name. Each table gives both
periods, the change (first period minus second) and the percent of the second
period, and marks rows that appear in one period only. Unequal lengths are
stated, and a period that includes today is marked partial. `usage --vs` does
not take `--by day`, `--by week` or `--by month`. JSON adds one `compare` object
and leaves the other fields as they were.
See [the comparison spec](docs/specs/compare.md).

`serve` binds only to `127.0.0.1` and serves the built dashboard and its
read-only same-origin API from the checkout, independent of the current
working directory. Use `--port` or `--database` to override the defaults.
Keep the server running while the dashboard is open. It serves one local
database and does not include plan limits or machine selection.

## What you get

- **Totals, grouped your way.** Tokens or dollars for the last 24 hours, 7 or 30 days, or for today or
  this week. A switch picks the lens: Group by Model (the default) or Session. In the Model view a
  stacked chart, a donut and two tables (by model and by agent) follow it. Click a bar to select its
  day, and a row to focus it; each filters the other.
  Step back and forward with the arrows (a rolling period steps by its own length), and use
  "Back to now" to return. One click flips every number between tokens and cost.
- **Plan limits ring.** Your Claude and Codex 5-hour and weekly windows, with the time to reset, in
  one ring in the header. Hover for a tooltip, click for every window. Amber from 80% used, red at 100%.
- **Sessions.** Group by Session ranks your top-level sessions in a block map, with subagent usage
  included in the parent. When a session used more than one model or agent, its Breakdown tab (By
  model and By agent) opens first. Otherwise, Breakdown is disabled and Cost drivers opens first.
  Timeline and tool calls are also available when they have content.
- **Subagent timeline.** Every subagent lane on one time axis, nested under its parent, with idle gaps.
  Subagent usage rolls up into the root session.
- **Tool calls.** Which tools ran, how often, how long, how many failed, and the slowest calls.
  Shell calls are grouped by the real command (`git push`, `pnpm test`), file tools by extension,
  web fetches by host. Switch between calls, time and estimated tokens.
- **Several machines.** If Desktop is connected to more than one server, pick whose usage to show.
  Plan limits fall back to the next online machine.
- **Fast on large databases.** Every read is live, in a background worker, and covers at most 30 days.
  Nothing is cached (see [the decision](docs/decisions/2026-12-16-live-reads-capped-at-30-days.md)).

<p align="center">
  <img src="docs/images/plan-limits.png" alt="The plan limits popover showing Claude and Codex 5-hour and weekly windows" width="420">
  <img src="docs/images/sessions.png" alt="The Session view: the largest sessions as a block map and the ranked session list" width="420">
</p>
<p align="center">
  <img src="docs/images/breakdown.png" alt="A session's Breakdown tab: model and agent share strips and tables" width="420">
  <img src="docs/images/tool-calls.png" alt="Tool calls by time: bash and sed calls with the slowest calls listed" width="420">
</p>
<p align="center">
  <img src="docs/images/subagent-timeline.png" alt="Subagent timeline with three subagent lanes nested under the session, on one time axis" width="420">
</p>

## Supported OpenCode

This Rune package targets OpenCode Desktop 2.6.4 (Rune contract 1.22) and the
matching `@opencode/plugin` 2.6.4 server API. Other releases are not verified.

If your OpenCode database does not match what the plugin reads, the panel shows one message in
place of the data. It names the missing item. Plan limits keep working.

The GUI loads from the package export `./gui-experimental`, which points to
`gui/plugin.toml`. The bundled view makes no network, credential, or database
calls. The host brokers only named `token-usage.data` RPC operations through
the selected connected server.

|                                    |                                                            |
| ---------------------------------- | ---------------------------------------------------------- |
| OpenCode Desktop 2.6.4             | Target Rune panel; runtime proof pending                   |
| OpenCode server 2.6.4 (any client) | Data RPC target; runtime proof pending                     |
| Other releases and OpenCode 1.x    | Not verified / not supported                               |
| Runtime                            | The OpenCode server (Bun). Database reads run in a Worker. |

### Recovery

- **Plugin is not listed:** confirm Desktop is 2.6.4, rebuild with `pnpm build`,
  and restart Desktop.
- **Trust prompt appears again:** Desktop asks again when a plugin file changes.
  Review the listed `embeds` and `server-rpc` permissions and approve the new
  files.
- **Blank or unavailable panel:** close and reopen the panel. If it stays
  blank, restart Desktop and check the plugin entry under Settings → Extensions
  → Plugins.
- **No usage data:** confirm the server has loaded this package and the selected
  machine is connected. The embed reports server and schema errors without
  reading a database itself.

## Configuration

Usage Explorer needs no configuration. Put optional settings in the plugin entry of your
OpenCode config (`opencode.jsonc`). To show a separate API-price estimate for supported
ChatGPT subscription usage, set `fillApiPricing` to `true`.

```jsonc
{
  "plugins": [
    {
      "package": "opencode-usage-explorer",
      "options": { "database": "~/.local/share/opencode/opencode.db" },
    },
  ],
}
```

See [Configuration](docs/configuration.md) for all settings.

## What counts as usage

Only assistant messages count, as in OpenCode's own stats. Compaction messages do not count. A fork's
copied messages count once, and a negative token count counts as zero.

## Privacy

- Usage comes from your local `opencode.db`, opened read-only. Nothing is uploaded.
- The `usage`, `sessions`, `session`, `cache` and `sync` commands keep a disposable store in
  your cache folder. It holds request counts, token totals, cost, model and agent names, project
  paths, and notice kinds. It holds no prompts, replies, tool input or output, or commands. Session
  titles are read live from OpenCode when a command prints them, and are never stored. Only you can
  read the store. The usage commands refresh the store, so that folder must be
  writable; `--no-sync` reads without writing. The store also reads OpenCode's project table and message sequence
  numbers, which the plugin does not read; a database without them is refused.
- Plan limits call each provider's own usage endpoint (`api.anthropic.com/api/oauth/usage` for
  Claude, `chatgpt.com/backend-api/wham/usage` for Codex) with the login OpenCode already holds.
  Usage Explorer never stores or logs that credential.
- Optional API-price estimates discover exact OpenAI model IDs from eligible usage and fetch public
  rates from Models.dev. They send no usage data or credentials and make no pricing requests when
  disabled.
- Both endpoints are undocumented and can change without notice. If one breaks, only that provider's
  limits go blank; the rest of the panel keeps working.

## FAQ

**Why is a cost $0?** Usage Explorer shows the cost OpenCode recorded for each message. If a provider or
model has no recorded cost (a subscription plan, a local model), that message adds $0. Token counts
are always shown.

**Why do plan limits not show?** You need to be signed in to Claude or Codex through OpenCode.
A provider you have not connected shows as signed out; a failing endpoint shows the reason.

**How far back does it go?** Each view covers at most 30 days. Step back with the
arrows to see older periods, one window at a time. Session detail covers the whole session. The limit keeps live reads
fast (see [the decision](docs/decisions/2026-12-16-live-reads-capped-at-30-days.md)).

**Does it slow OpenCode down?** The plugin reads the database live in a background Worker, so a slow
read does not hold up the OpenCode server. Nothing is cached on disk.

**Does it work with OpenCode 1?** No. Use V2.

**Can I try it without an account?** Yes: `pnpm install && pnpm preview`, then open
`http://localhost:5191/?machines=one` for synthetic data (`&theme=light`, `&capacity=near`).

## Verify the install

```sh
opencode api post "/api/rpc/token-usage.data/totals?location[directory]=$HOME" -d '{"input":{"tz":"UTC"}}'
```

## Develop

```sh
pnpm install
pnpm dev             # build the Rune package
pnpm build           # build gui/bundle.js from the Solid view
pnpm typecheck
pnpm test            # bun test, TZ=UTC
pnpm check           # typecheck, oxlint, oxfmt --check, fallow and the ownership check
pnpm preview         # browser harness: http://localhost:5191/?machines=one&theme=dark|light|forest
pnpm preview-api     # same harness on your real database, served on :5192
```

Load a local checkout with `"plugins": ["/path/to/opencode-usage-explorer"]` in `opencode.jsonc`. Layout:
`index.ts` (server entry), `gui/plugin.toml` and `gui/init.js` (Rune entry and host bridge),
`src/gui/rune-app.tsx` (embedded Solid entry), `src/wire/contract.ts` (RPC), `src/shared/` (constants and
helpers, no imports), `src/wire/` (schemas for each call), `src/model/` (pure logic, no I/O),
`src/server/` (RPC, options, plan limits), `src/server/db/` (the only code that reads the database), `src/gui/` (panel), `src/gui/ui/` (shared building blocks), `src/fleet/` (machine
selection), `preview/` (harness). Behaviour is specified in [`docs/specs/`](docs/specs/index.md), decisions in
[`docs/decisions/`](docs/decisions/).

### Preview a checkout

In the checkout or worktree you want to see, run `pnpm install` once, then `pnpm preview` and open
`http://localhost:5191/`.

- **Synthetic data:** add `?machines=one&theme=light` to the URL. It is the same fake data in every
  checkout, so two checkouts compare directly.
- **Your own database:** leave `machines` out and run `pnpm preview-api` in a second terminal. It
  reads the database read-only.
- **Screen size:** add `&width=420` for the narrow layout (default 760).
- **Fixed data:** the synthetic data is one fixed cast (3 to 16 Dec 2026, 16 Dec 15:30 local as now),
  so every view can be reproduced. The design frames in `docs/design/usage-views/` use the same cast.

To compare two builds, make a worktree for each (`git worktree add --detach <dir> <ref>`) and run
each preview with its own port, for example `pnpm preview --port 5193`.

## Contributing

Issues and PRs are welcome. Run `pnpm check && pnpm test` before you push. `pnpm format` fixes
formatting (oxfmt), `pnpm lint` runs oxlint (the Cloudflare preset plus a few repo rules, see `oxlint.config.ts`), and `pnpm check:dead` runs fallow. Conventional
commit messages, please. Behaviour changes update the matching spec.

## License

[MIT](./LICENSE)

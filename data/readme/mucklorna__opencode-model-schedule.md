# opencode-model-schedule

[![CI](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/ci.yml/badge.svg)](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![OpenCode plugin](https://img.shields.io/badge/opencode-plugin-blue)](https://opencode.ai/docs/plugins/)
[![npm version](https://img.shields.io/npm/v/@mucklorna/opencode-model-schedule)](https://www.npmjs.com/package/@mucklorna/opencode-model-schedule)
[![zizmor](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/workflows-lint.yml/badge.svg)](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/workflows-lint.yml)
[![CodeQL](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/codeql.yml/badge.svg)](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/codeql.yml)
[![Coverage](https://img.shields.io/badge/coverage-90%25%20gate-brightgreen)](bunfig.toml)
[![Runtime: Bun >=1.4](https://img.shields.io/badge/runtime-Bun%20%3E%3D1.4-black?logo=bun&logoColor=white)](https://bun.sh)
[![npm provenance](https://img.shields.io/badge/npm-provenance-brightgreen?logo=npm)](https://www.npmjs.com/package/@mucklorna/opencode-model-schedule)
[![TypeScript: strict](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)](tsconfig.json)
[![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-blue)](https://github.com/mucklorna/opencode-model-schedule/actions/workflows/ci.yml)
[![Dependencies: Nager.Date](https://img.shields.io/badge/holidays-Nager.Date-0052CC)](https://date.nager.at)
[![Security Policy](https://img.shields.io/badge/security-policy-blue)](SECURITY.md)

Pick the default OpenCode model from a time-based schedule: time windows, weekdays, time zones, date ranges, and public holidays.

The schedule lives in its own JSONC file (`~/.config/opencode/model-schedule.jsonc` by default; `$XDG_CONFIG_HOME/opencode/model-schedule.jsonc` when `XDG_CONFIG_HOME` is set). The plugin applies the first matching rule as the default model whenever the current time changes slot, the schedule file changes, or the holiday data is refreshed. Changes are picked up live, without restarting OpenCode. It sets the default model for new sessions on a schedule; it does not route individual requests.

- **Safe by default** — parse failures keep the last valid schedule; unknown holiday data fails safe; the transform only applies models that still exist in the registry.
- **Complete** — windows (crossing midnight), weekdays, time zones, date ranges, holidays with overrides; status over RPC; `/schedule` in the TUI; a Desktop panel.
- **Zero runtime dependencies** — only `@opencode/plugin`; holidays come from the free Nager.Date API, cached locally.
- **Tested** — 185 tests, 98% line coverage, CI on Linux and Windows.

## Install

From the console (adds the plugin to the global OpenCode configuration):

```sh
opencode plugin add @mucklorna/opencode-model-schedule
```

Update later with `opencode plugin update` and check what is installed with `opencode plugin list`.

Or add the plugin to `~/.config/opencode/opencode.json` (or `opencode.jsonc`) with options:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "@mucklorna/opencode-model-schedule",
      "options": {
        "scheduleFile": "~/.config/opencode/model-schedule.jsonc",
        "intervalMinutes": 15
      }
    }
  ]
}
```

Or use a local directory for development:

```jsonc
{
  "plugins": [
    { "package": "./opencode-model-schedule", "options": { "scheduleFile": "~/.config/opencode/model-schedule.jsonc" } }
  ]
}
```

Options:

- `scheduleFile` — path to the schedule file. `~` is expanded. Default: `$XDG_CONFIG_HOME/opencode/model-schedule.jsonc` or `~/.config/opencode/model-schedule.jsonc`.
- `intervalMinutes` — heartbeat period in minutes, minimum 1. The heartbeat is a safety net (sleep, clock changes, a lost watcher event); slot changes themselves are driven by a timer set to the next boundary. Default: `15`.
- Unknown options are reported as warnings and ignored.

## Schedule format

```jsonc
{
  "rules": [
    // Slot 1: peak hours on weekdays, excluding Chinese public holidays
    {
      "when": {
        "tz": "UTC",
        "windows": ["01:00-04:00", "06:00-10:00"],   // [start, end); crossing midnight is allowed
        "days": ["Mon", "Tue", "Wed", "Thu", "Fri"], // weekday of the current local date in tz
        "holidays": {
          "country": "CN",                            // ISO 3166-1 alpha-2, case-insensitive
          "mode": "exclude",                          // include | exclude
          "dates": ["2026-02-16"],                    // inline dates, YYYY-MM-DD
          "file": "cn-2027.jsonc"                     // relative to this schedule file
        },
        "dateRange": { "from": "2026-01-01", "to": "2026-12-31" } // both ends inclusive
      },
      "model": { "providerID": "Acme", "modelID": "acme-fast" }
    },
    // Slot 2: everything else — no `when` means "always matches"
    { "model": { "providerID": "Acme", "modelID": "acme-budget" } }
  ]
}
```

How matching works:

- **First matching rule wins.** Rules are checked top to bottom. A rule without `when` (or with an empty `when`) matches everything, so it works as a fallback.
- `when` conditions are combined with **and**; all of them must hold.
- `tz` is an IANA time zone (`UTC`, `Asia/Shanghai`, `Europe/Berlin`). When omitted, the server's local time zone is used. Offsets like `UTC+5` are rejected with a warning; use the nearest IANA zone instead.
- `windows` are half-open: `01:00-04:00` matches from 01:00:00 up to but not including 04:00:00. A window crossing midnight (`22:00-02:00`) matches both sides of midnight. Empty windows (`05:00-05:00`) are rejected.
- `days` are checked against the local date of the current moment in `tz`, not the day the window started. So `22:00-02:00` with `days: ["Fri"]` matches Friday 22:00–24:00 and Friday 00:00–02:00, but not Saturday 00:00–02:00 — list both `Fri` and `Sat` for "Friday night".
- `dateRange` is inclusive on both ends, using the local date in `tz`.
- `model` is `{ providerID, modelID }`, using the IDs OpenCode shows for the provider and the model in `opencode.json`. `variant` is not supported in this version: a rule with `variant` is skipped with a warning, because the default model API cannot carry a variant.
- Invalid rules (bad window, unknown day, bad time zone, missing model fields, unknown keys) are skipped with a warning; the rest of the schedule still applies.

## Holidays

Holiday data comes from [Nager.Date](https://date.nager.at) (`GET https://date.nager.at/api/v3/PublicHolidays/{year}/{CC}`, no API key). Only entries with `global: true` are used. No runtime dependency is installed for holidays.

**China fallback**: when Nager.Date does not answer (network error, timeout, non-2xx), for `country: "CN"` only the plugin tries [NateScarlet/holiday-cn](https://github.com/NateScarlet/holiday-cn) — `https://raw.githubusercontent.com/NateScarlet/holiday-cn/master/{year}.json`, then the jsDelivr mirror. Only days with `isOffDay: true` are counted as holidays; adjusted working weekends are ignored. `holiday-cn` is more accurate for China than Nager.Date (which lists only a subset of the statutory days).

- **Cache**: `<cacheDir>/holidays/{CC}-{YYYY}.json`, where `<cacheDir>` is `$XDG_CACHE_HOME/opencode` when `XDG_CACHE_HOME` is set and `~/.cache/opencode` otherwise. An entry is fresh for 24 hours. If the network fails, a stale entry is still used. Entries are written atomically.
- **Background only**: the schedule transformation never touches the network; the cache is read synchronously and stale entries are refreshed in the background. After a refresh the model is recalculated and reloaded if the selection changed.
- **Unknown data fails safe**: if there is no cached entry and no override for a country/date, any rule with that `holidays` condition does not match and a warning is logged. An `exclude` rule is therefore skipped when holiday data is missing.
- **Modes**: `mode: "exclude"` matches only when the date is *not* a holiday; `mode: "include"` matches only when it *is* a holiday.
- **Overrides**: `holidays.dates` (inline) and `holidays.file` (relative to the schedule file; either a flat array of `YYYY-MM-DD` or an object `{ "2027": ["2027-01-01"] }`) are unioned per country and **replace Nager.Date for the country-years they mention** — any year that appears in `dates` or in the file shadows Nager.Date. Other years for the same country still come from the cache. This covers holidays that Nager.Date does not list yet, ahead of the State Council calendar.
- `country` is a two-letter ISO 3166-1 alpha-2 code. Unknown countries produce one warning and no repeated requests.

Example override `cn-2027.jsonc` next to the schedule:

```jsonc
{
  "2027": ["2027-01-01", "2027-02-06", "2027-05-01"]
}
```

## Behaviour

- The default model changes for **new sessions** and for sessions that have no explicit model selection. Sessions with a manually chosen model are not switched; live switching (`switchActive`) is not part of this version.
- After a slot boundary, the path to the model is applied by the next model call; sessions already in progress keep their selection until a new selection is resolved. Changing the default model reloads the model registry.
- The plugin warns through `console.warn` with a `model-schedule:` prefix; each distinct message is printed once and printed again only if the problem clears and later returns.
- If the schedule file is missing or cannot be parsed at startup, the default model stays unchanged. If a later edit breaks the file, the last valid schedule stays active and the error is reported in the status.
- The schedule file and `holidays.file` override files are watched through their directories (atomic saves and renames work) with a 500 ms debounce. The heartbeat re-reads them as a fallback if a watcher event is lost.
- Providers and models that appear after startup (lazy provider loading, newly added provider config) are picked up from registry events (`provider.updated`, `model.updated`, `config.updated`); rules that were skipped at startup because a provider was not available yet start working once it appears.

## Examples

### Off-peak tariff (peak windows use the fast model, everything else the budget model)

Peak hours (01:00–04:00 and 06:00–10:00 UTC, Monday–Friday, excluding public holidays of country `CN`) use one model; everything else uses the off-peak model.

```jsonc
{
  "rules": [
    {
      "when": {
        "tz": "UTC",
        "windows": ["01:00-04:00", "06:00-10:00"],
        "days": ["Mon", "Tue", "Wed", "Thu", "Fri"],
        "holidays": { "country": "CN", "mode": "exclude" }
      },
      "model": { "providerID": "Acme", "modelID": "acme-fast" }
    },
    { "model": { "providerID": "Acme", "modelID": "acme-budget" } }
  ]
}
```

### Working hours in a local time zone

```jsonc
{
  "rules": [
    {
      "when": {
        "tz": "Europe/Berlin",
        "windows": ["09:00-18:00"],
        "days": ["Mon", "Tue", "Wed", "Thu", "Fri"]
      },
      "model": { "providerID": "Acme", "modelID": "acme-fast" }
    },
    { "model": { "providerID": "Acme", "modelID": "acme-budget" } }
  ]
}
```

The model can belong to any provider: `{ "providerID": "OtherProvider", "modelID": "other-model" }`.

## Limits

- Only the default model is set. Per-request routing (`experimental.model.resolve`) is not used: it is experimental and restricted to the same provider.
- `model.variant` is not applied.
- Nager.Date is the primary holiday source; for China it is the fallback to [holiday-cn](https://github.com/NateScarlet/holiday-cn) (two mirrors) when Nager.Date fails. Adjusted Chinese working weekends (`isOffDay: false`) are not modelled as `workdays`.
- Holiday calendars can lag behind official announcements — use `holidays.dates` / `holidays.file` overrides.
- DST transitions: wall-clock windows are interpreted in the rule's time zone. A window that falls entirely inside a skipped hour never matches; a repeated hour matches both occurrences (the local wall time repeats).
- A window cannot span a full day: `24:00` is rejected, so `00:00-23:59` leaves out the last minute of the day. Add a second rule (a fallback without `when`) for the remaining minute.
- Unknown keys in the schedule root discard the whole file (fail-safe against typos like `"ruls"`); unknown keys in a single rule discard only that rule.

## Status in TUI and GUI

The package ships a TUI part and a Desktop GUI part beside the server part. Both read the same status from the server part over RPC (`model-schedule` id: methods `status`, `refresh`, event `updated`) and show: a status badge, the active model and rule, valid/total rule counts, the next change, a human-readable schedule of the valid rules, the schedule file, blocking problems with an actionable hint, and current warnings.

- **TUI**: slash command `/schedule` (alias `/ms`) opens a status dialog with a hint per blocking issue and a note when the last valid schedule is still active; schedule warnings are surfaced as warning toasts for the current location.
- **GUI (Desktop)**: a "Model Schedule" panel with the same status, a Refresh button (calls the `refresh` RPC method), and a command to toggle it (`mod+alt+s`, slash `/schedule`). Missing setup is shown as a calm "Setup needed" card; invalid files and refresh failures show a danger callout with a hint.
- **RPC** (`@mucklorna/opencode-model-schedule/rpc`): `status`, `refresh`, and the `updated` event for other plugins and clients.

### Screenshots

| Active schedule | Setup needed (no file yet) |
| --- | --- |
| ![Active schedule panel with human-readable rules](docs/screenshots/desktop-active.png) | ![Missing schedule file panel with hint](docs/screenshots/desktop-setup-needed.png) |

| Invalid JSON — last valid schedule kept | Every rule is invalid |
| --- | --- |
| ![Invalid JSON callout with hint and last valid schedule](docs/screenshots/desktop-invalid-json.png) | ![Invalid rules with warnings](docs/screenshots/desktop-invalid-rules.png) |

TUI `/schedule` for the active schedule:

```text
Model: Acme/acme-fast (rule 1)
Rules: 2 of 2 valid
Next change: 2026-12-28T10:00:00.000Z
Schedule:
  Rule 1: Mon–Fri 01:00–04:00 (UTC) → Acme/acme-fast  (active)
  Rule 2: Always → Acme/acme-fallback
Schedule file: ~/.config/opencode/model-schedule.jsonc
```

`status` carries structured `issues` (`level`, `code`, `message`, optional `path`), `state` (`ok`, `missing`, `invalid`), `lastGoodKept`, and `schedule` — the valid rules in file order as `{ index, when, providerID, modelID, active }`, where `when` is plain language such as `Mon–Fri 01:00–04:00 (UTC)`, `Daily 22:00–02:00 (next day) (Asia/Shanghai)`, `Except CN holidays`, or `Always`. Error codes: `file-missing`, `file-unreadable`, `invalid-json`, `invalid-schedule`, `no-valid-rules`, `refresh-failed`. Missing or invalid files produce a short human-friendly message (`Invalid JSON at line L, column C: …` for syntax errors) with the path shown separately; if a valid schedule was already applied, it stays active (`lastGoodKept: true`) and the default model stays unchanged.

## Development

```sh
bun install
bun run check      # bun test + tsc --noEmit (src) + tsc --noEmit -p gui
bun run test:coverage
```

CI runs the same checks on GitHub Actions with Bun (`.github/workflows/ci.yml`).
Workflow security is covered by zizmor and actionlint
(`.github/workflows/workflows-lint.yml`, SARIF in code scanning) and the
TypeScript sources by CodeQL (`.github/workflows/codeql.yml`). Dependencies are
updated by Dependabot (bun + github-actions ecosystems). Releases run through
[release-please](https://github.com/googleapis/release-please-action): merging
its release PR tags the version and dispatches the publish workflow, which
verifies the tag, publishes the npm package (Trusted Publishing with an
optional `NPM_TOKEN` fallback), signs the tarball with cosign, and creates the
GitHub Release with artifacts. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
for the module map and the security model.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the workflow, checks and commit
conventions. Report vulnerabilities privately per [SECURITY.md](SECURITY.md).

## License

MIT
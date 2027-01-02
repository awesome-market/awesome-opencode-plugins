# opencode-token-pass-usage

An [OpenCode](https://opencode.ai) V2 TUI plugin that shows your Vercel Token Pass usage in the prompt footer:

```
… 42.1K (21%)  $0.00  ctrl+x p commands  5h 37% (2h14m) mo 12% (30d22h)
```

- **5h**: utilization of the fixed 5-hour window, with the time until it resets. On Token Pass ($5 per month) each window allows up to 20% of your monthly allowance. If the remaining monthly credit is lower than what is left in the window, the 5h indicator is capped by the monthly credit and counts down to the monthly reset instead.

- **mo**: utilization of the monthly Token Pass allowance, with the time until it resets. Token Pass has a **monthly** allowance, not a weekly window, so the second indicator is `mo` rather than `wk`.

- The text is muted normally, turns to the warning colour at 70% or more, and to the error colour at 90% or more.

- It only appears when the selected model comes from a Vercel AI Gateway provider (`vercel`). With any other provider it is hidden and makes no network calls.

## Requirements

- OpenCode V2 (2.4.x or newer).

- Connected to Vercel AI Gateway in OpenCode (the `vercel` provider, for example via `vercel token-pass setup --agent opencode` or the AI Gateway setup). The plugin reuses that credential:

  - Preferred: the Vercel credential from OpenCode's credential store, read through the OpenCode client API.

  - Fallback for older OpenCode versions: `$XDG_DATA_HOME/opencode/auth.json`, or `~/.local/share/opencode/auth.json` if that variable isn't set.

  - Also falls back to the `AI_GATEWAY_API_KEY` environment variable.

- The team that owns the key has an active [Vercel Token Pass](https://vercel.com/docs/ai-gateway/token-pass).

## Install

Plugins are configured in `~/.config/opencode/cli.json` (the TUI config, not `opencode.json`). OpenCode reloads plugins when that file changes. If it doesn't, run `/reload` or restart OpenCode.

### Option 1: from npm (recommended)

Add the package to `plugins`. OpenCode installs it from npm for you:

```
{
  "plugins": ["@itzfaisal/opencode-token-pass-usage"]
}
```

To set options, use the object form:

```
{
  "plugins": [
    {
      "package": "@itzfaisal/opencode-token-pass-usage",
      "options": { "intervalSeconds": 180, "showReset": true, "providers": ["vercel"] }
    }
  ]
}
```

Package page: [https://www.npmjs.com/package/@itzfaisal/opencode-token-pass-usage](https://www.npmjs.com/package/@itzfaisal/opencode-token-pass-usage)

### Option 2: from source

1. Clone the repository somewhere permanent:

```
git clone https://github.com/iTzFaisal/opencode-token-pass-usage.git
```

2. Add the absolute path of the clone to `plugins`:

```
{
  "plugins": [
    {
      "package": "/absolute/path/to/opencode-token-pass-usage",
      "options": { "intervalSeconds": 180, "showReset": true, "providers": ["vercel"] }
    }
  ]
}
```

There's no build step. OpenCode loads `src/tui.tsx` directly through the `./tui` export in `package.json`. If you move the folder, update the path in `cli.json`.

### Uninstall

Remove the entry from `plugins` in `cli.json`.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `intervalSeconds` | `180` | How often usage is refreshed while active. The minimum is 60\. |
| `showReset` | `true` | Show the time until each window resets. |
| `providers` | `["vercel"]` | The provider IDs that make the footer visible. |

## Refreshing

The plugin is conservative so it never gets in the way of your requests:

- **One request for all windows.** The last result is shared through `~/.cache/opencode-token-pass-usage/usage.json` (or `$XDG_CACHE_HOME/opencode-token-pass-usage/`). Every OpenCode window shows it, and only one of them makes a request when it's due. The file holds usage numbers only, never your token.

- **When it refreshes:** when a matching provider's model is selected and the shared result is older than `intervalSeconds`, every `intervalSeconds` while it stays selected, after each completed session run if the result is more than a minute old, and when the Vercel credential changes.

- **At most one request per minute**, across all windows. That includes `/usage`.

- **Backs off after a 429\.** It waits 5 minutes, then doubles the wait after each further 429, up to 30 minutes. A successful request resets this. The last numbers stay visible, marked `(stale)`.

- **`/usage`** (also in the command palette as "Refresh Token Pass usage") refreshes if allowed and shows a toast with the current numbers, or with how long until it may retry.

## How it works

The plugin calls `GET https://ai-gateway.vercel.sh/v1/credits` with `Authorization: Bearer <key>` — the documented [AI Gateway credits endpoint](https://vercel.com/docs/ai-gateway/sdks-and-apis/rest-api#check-credit-balance). From the response it reads:

- `token_pass.window.limit`, `token_pass.window.used`, and `token_pass.window.resets_at` for the fixed 5-hour window (Token Pass, $5 per month).

- `token_pass.granted`, `token_pass.remaining`, and `token_pass.resets_at` for the monthly allowance: usage is `(granted - remaining) / granted`.

- Token Pass Plus, legacy plans, and plans without an active window return `window: null`, so the 5h indicator shows `–`. A team without an active Token Pass returns `token_pass: null`, which is shown as "no active Token Pass".

The token stays on your machine and is only sent to `ai-gateway.vercel.sh`.

## Troubleshooting

- **Nothing shows:** check that the selected model's provider is listed in `providers`. Run `/plugins` to confirm the plugin loaded.

- **`Token Pass usage: no Vercel AI Gateway login found`:** connect the Vercel AI Gateway provider in OpenCode (for example `npx vercel@latest token-pass setup --agent opencode`), or set `AI_GATEWAY_API_KEY`.

- **`Token Pass usage: no active Token Pass`:** the team that owns the key doesn't have an active Token Pass subscription.

- **`Token Pass usage: HTTP 401`:** the key was rejected. Reconnect the Vercel provider in OpenCode, or update `AI_GATEWAY_API_KEY`.

- **`Token Pass usage: HTTP 403`:** the key can't read team credits. Use a team AI Gateway API key for the team with Token Pass.

- **`Token Pass usage: rate limited, retry in 5m`** or **`(stale)`:** AI Gateway is rate-limiting the usage endpoint. The plugin waits and retries on its own. If it keeps happening, raise `intervalSeconds`.

- **Load errors:** look at the `role=cli` lines in `~/.local/share/opencode/log/opencode.log`.

## Development

```
npm install      # only needed for types
npx tsc -p .     # type-check (noEmit)
```

After editing `src/tui.tsx`, run `/reload` in OpenCode. The UI uses OpenTUI Solid JSX (`<box>`, `<text>`), not React.

To release a new version:

```
npx tsc -p .
npm version patch   # or minor / major; commits and tags
npm publish
git push --follow-tags
```

## License

MIT

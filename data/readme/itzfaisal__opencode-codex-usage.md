# opencode-codex-usage

An [OpenCode](https://opencode.ai) V2 TUI plugin that shows your Codex / ChatGPT subscription usage in the prompt footer:

```
… 42.1K (21%)  $0.00  ctrl+x p commands  5h 37% (2h14m) wk 12% (4d3h)
```

- **5h**: utilization of the rolling 5-hour window, with the time until it resets.
- **wk**: utilization of the 7-day window, with the time until it resets.
- The text is muted normally, turns to the warning colour at 70% or more, and to the error colour at 90% or more.
- It only appears when the selected model comes from an OpenAI provider using your ChatGPT subscription (`openai` by default). With any other provider it is hidden and makes no network calls.

## Requirements

- OpenCode V2 (2.4.x or newer).
- Logged in to a ChatGPT subscription through OpenCode's OpenAI provider (ChatGPT OAuth, not an API key). The plugin reuses that login:
  - Preferred: the OpenAI credential from OpenCode's credential store, read through the OpenCode client API.
  - Fallback for older OpenCode versions: `$XDG_DATA_HOME/opencode/auth.json`, or `~/.local/share/opencode/auth.json` if that variable isn't set.
  - Also falls back to a Codex CLI login: `$CODEX_HOME/auth.json`, or `~/.codex/auth.json` if that variable isn't set.

## Install

Plugins are configured in `~/.config/opencode/cli.json` (the TUI config, not `opencode.json`). OpenCode reloads plugins when that file changes. If it doesn't, run `/reload` or restart OpenCode.

### Option 1: from npm (recommended)

Add the package to `plugins`. OpenCode installs it from npm for you:

```json
{
  "plugins": ["@itzfaisal/opencode-codex-usage"]
}
```

To set options, use the object form:

```json
{
  "plugins": [
    {
      "package": "@itzfaisal/opencode-codex-usage",
      "options": {
        "intervalSeconds": 180,
        "showReset": true,
        "providers": ["openai"]
      }
    }
  ]
}
```

Package page: <https://www.npmjs.com/package/@itzfaisal/opencode-codex-usage>

### Option 2: from source

1. Clone the repository somewhere permanent:

   ```sh
   git clone https://github.com/iTzFaisal/opencode-codex-usage.git
   ```

2. Add the absolute path of the clone to `plugins`:

   ```json
   {
     "plugins": [
       {
         "package": "/absolute/path/to/opencode-codex-usage",
         "options": {
           "intervalSeconds": 180,
           "showReset": true,
           "providers": ["openai"]
         }
       }
     ]
   }
   ```

There's no build step. OpenCode loads `src/tui.tsx` directly through the `./tui` export in `package.json`. If you move the folder, update the path in `cli.json`.

### Uninstall

Remove the entry from `plugins` in `cli.json`.

## Options

| Option            | Default      | Description                                                   |
| ----------------- | ------------ | ------------------------------------------------------------- |
| `intervalSeconds` | `180`        | How often usage is refreshed while active. The minimum is 60. |
| `showReset`       | `true`       | Show the time until each window resets.                       |
| `providers`       | `["openai"]` | The provider IDs that make the footer visible.                |

## Refreshing

The usage endpoint is rate limited, so the plugin is conservative:

- **One request for all windows.** The last result is shared through `~/.cache/opencode-codex-usage/usage.json` (or `$XDG_CACHE_HOME/opencode-codex-usage/`). Every OpenCode window shows it, and only one of them makes a request when it's due. The file holds usage numbers only, never your token.
- **When it refreshes:** when a matching provider's model is selected and the shared result is older than `intervalSeconds`, every `intervalSeconds` while it stays selected, and after each completed session run if the result is more than a minute old.
- **At most one request per minute**, across all windows. That includes `/usage`.
- **Backs off after a 429.** It waits 5 minutes, then doubles the wait after each further 429, up to 30 minutes. A successful request resets this. The last numbers stay visible, marked `(stale)`.
- **`/usage`** (also in the command palette as "Refresh Codex usage") refreshes if allowed and shows a toast with the current numbers, or with how long until it may retry.

## How it works

The plugin reads the ChatGPT OAuth access token (and account ID) from OpenCode's `openai` credential and calls `GET https://chatgpt.com/backend-api/wham/usage` with the headers `Authorization: Bearer <token>` and `chatgpt-account-id: <account ID>`. It reads `rate_limit.primary_window` (the 5-hour window) and `rate_limit.secondary_window` (the weekly window) from the response. **This endpoint is undocumented and may change or stop working without notice.** The token stays on your machine and is only sent to `chatgpt.com`.

## Troubleshooting

- **Nothing shows:** check that the selected model's provider is listed in `providers`. Run `/plugins` to confirm the plugin loaded.
- **`Codex usage: no ChatGPT login found`:** connect the OpenAI provider in OpenCode with your ChatGPT subscription (not an API key), or log in with Codex CLI (`codex`, then follow the login prompt).
- **`Codex usage: token expired`:** the stored token has expired. The plugin skips the doomed request and retries automatically as soon as OpenCode refreshes the credential during your next OpenAI request. Use the OpenAI provider once if it stays.
- **`Codex usage: HTTP 401`:** the token was rejected. Use the OpenAI provider in OpenCode once to refresh it, or reconnect the provider. If you rely on a Codex CLI login, run Codex once to refresh it.
- **`Codex usage: rate limited, retry in 5m`** or **`(stale)`**: ChatGPT is rate-limiting the usage endpoint. The plugin waits and retries on its own. Other tools that poll the same endpoint, such as status lines, share the limit. If it keeps happening, raise `intervalSeconds`.
- **Load errors:** look at the `role=cli` lines in `~/.local/share/opencode/log/opencode.log`.

## Development

```sh
npm install      # only needed for types
npx tsc -p .     # type-check (noEmit)
```

After editing `src/tui.tsx`, run `/reload` in OpenCode. The UI uses OpenTUI Solid JSX (`<box>`, `<text>`), not React.

To release a new version:

```sh
npx tsc -p .
npm version patch   # or minor / major; commits and tags
npm publish
git push --follow-tags
```

## License

MIT

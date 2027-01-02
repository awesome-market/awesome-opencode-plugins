# 9router-warm-claude

## Purpose

Keeps Claude's prompt cache warm while you pause in [OpenCode](https://opencode.ai), when Claude is served through a [9Router](https://github.com/decolua/9router) combo. Claude's cache [lasts 5 minutes by default, and each use refreshes it](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#how-prompt-caching-works).

OpenCode has [built-in warming](https://github.com/anomalyco/opencode/blob/v2.6.7/packages/core/src/plugin/warming.ts), but its pings would go through the combo and could reach another provider or an incorrect model. This plugin detects when Claude models have been used and routes the warming requests to the appropriate model.

## How it works

1. You send a prompt. It goes through your combo unchanged, and the plugin notes which model replied.
2. You pause. OpenCode sends a warming ping.
3. The plugin checks 9Router's combos, accounts and quotas:
   - **The same Claude model would serve your next prompt:** the ping goes directly to it, with your last prompt's tools and settings so it matches the cache.
   - **Anything else:** the ping is stopped before it is sent.

## Setup

Requires a working 9Router provider with the ID `9router`. Tested with OpenCode 2.6.7 and 9Router 0.5.123.

Add to your global `opencode.json`:

```json
{
  "plugins": [
    {
      "package": "9router-warm-claude",
      "options": {
        "enabled": true,
        "apiKey": "{file:/path/to/9router-api-key}",
        "dashboardToken": "{file:/path/to/9router-cli-token}"
      }
    }
  ],
  "warming": {
    "prompt": "[keep-alive] Reply with exactly: OK",
    "interval": "285 seconds",
    "duration": "15 minutes"
  }
}
```

- `apiKey`: a 9Router key that can call `cc/` models directly.
- `dashboardToken`: the 9Router CLI token, sent as `x-9r-cli-token`. **It grants admin access.**

## Notes

- The global config must be named `opencode.json`, contain no comments, and set `warming.prompt`. The plugin recognizes pings by that exact text, so don't override it per project.
- Pings use tokens. The settings above send up to three per pause.
- Your combo can contain any models, and normal prompts always work. Only Claude models served through `cc/` are warmed.
- Pings are skipped while a model ahead of Claude in the combo may be available. The plugin can check this for `cc/`, `cx/` and `ag/` models; any other provider ahead of Claude counts as available.
- Pings are also skipped for combos that use a strategy other than `fallback`, such as round-robin.
- Both credentials go to your 9Router address. Use HTTPS or a trusted network.
- Avoid prompts like "Say nothing". 9Router [treats an empty reply as a failure](https://github.com/decolua/9router/blob/v0.5.123/open-sse/services/emptyFailover.js) and tries the next model.

## Multiple Claude accounts

A ping only helps if your next prompt can read the same cache.

- **Same Team plan:** caches should be shared between accounts. Anthropic [isolates caches between organizations](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#cache-storage-and-sharing), and Team members [belong to one organization](https://support.claude.com/en/articles/9267247-get-started-with-the-team-plan). Anthropic doesn't explicitly confirm this for Team seats, and it is untested here.
- **Different organizations:** caches are [never shared](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#cache-storage-and-sharing). If 9Router switches accounts, the ping may warm the wrong one.
- **Account order:** 9Router [defaults to `fill-first`](https://github.com/decolua/9router/blob/v0.5.123/src/sse/services/auth.js). Prefer it over `round-robin` when accounts are in different organizations.

## License

[MIT](LICENSE). Not affiliated with Anthropic, OpenCode or 9Router.

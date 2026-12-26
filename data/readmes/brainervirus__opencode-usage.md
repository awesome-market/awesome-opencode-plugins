# @brainervirus/opencode-usage

A native OpenCode Desktop (`./gui-experimental`) + Server plugin that aggregates all of your readable subscription quotas into one native **Usage** modal and composer pill.

## What It Shows

- **Google AI Ultra (`google-ai-plan`)** — automatically reads `data.google` from OpenCode's `/api/experimental/usage/limits` as soon as upstream PR [#70283](https://github.com/anomalyco/opencode/pull/70283) ships, with an optional opt-in direct reader (`readGooglePlanDirect: true`) if you want it before then.
- **Gemini Agent / Antigravity (`opencode-gemini-agent`)** — reads both the **Gemini Models** and **Claude and GPT models** 5-hour & weekly buckets via `provider-usage.gemini-agent` RPC.
- **Any other OpenCode provider plugin implementing `provider-usage.<providerID>` RPC** — discovered automatically from your active providers.
- **OpenCode Go & OpenCode Console** — Rolling, Weekly, Monthly bars and workspace credit status via `/api/experimental/usage/limits`.

## Native Desktop Surfaces

- **Usage Modal (`Cmd+Shift+U` / `/usage-all` / Command Palette):** Matches OpenCode Desktop's native Usage modal (grouped bordered cards, tabular `% used · Resets in ...`, neutral/amber/red threshold bars, manual Refresh button).
- **Composer Pill:** Subtle pill above the prompt bar showing the tightest active remaining quota window (`warning`/`danger` tone when low), toggleable in **Settings › Plugins**.
- **CLI / Agent Access:** Exposes `usage_limits` tool and `/limits` slash command.

## Permissions & Safety

- Desktop GUI requests **only** `capabilities = ["server-rpc"]` (no `network`, no `process`, no `server-write`).
- By default (`readGooglePlanDirect: false`), the plugin performs **zero** credential or OAuth token reads.

## Install

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "@brainervirus/opencode-usage@latest"
  ]
}
```

Or with options:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    {
      "package": "@brainervirus/opencode-usage@latest",
      "options": {
        "readGooglePlanDirect": false,
        "extraRpcProviders": [],
        "hiddenProviders": []
      }
    }
  ]
}
```

> On first launch in OpenCode Desktop, approve the GUI plugin prompt in **Settings › Extensions › Plugins** (it only requests `server-rpc`).

## License

MIT

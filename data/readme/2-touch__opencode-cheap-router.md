# cheap-router

[![CI](https://github.com/2-TOUCH/opencode-cheap-router/actions/workflows/ci.yml/badge.svg)](https://github.com/2-TOUCH/opencode-cheap-router/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

A small OpenCode V2 plugin that pins each session to the cheapest eligible OpenRouter endpoint, then keeps that pin for the life of the session. It works for any OpenRouter model; the shipped configuration is the DeepSeek V4.1 Flash 1214 preset.

It is upstream-routing only. It does not change the OpenCode model, messages, context limit, compaction, or billing. All requests still go through OpenRouter.

**Requirements:** OpenCode 2.2.0 or newer and an OpenRouter API key configured in OpenCode. See [INSTALL.md](./INSTALL.md) for setup.

## Install

```sh
opencode plugin add github:2-TOUCH/opencode-cheap-router
```

See [INSTALL.md](./INSTALL.md) for configuration, the DeepSeek preset, and generic model setup. OpenCode reads `package.json` from the repository, so no npm publish is required.

For the full selection algorithm, session profiles, provider inventory, and measured cost results, see [COST-ANALYSIS.md](./COST-ANALYSIS.md). The shipped DeepSeek V4.1 Flash 1214 preset is in [presets/deepseek-v4.1-flash-1214.json](./presets/deepseek-v4.1-flash-1214.json); the earlier 1017 preset remains in [presets/deepseek-v4.1-flash-1017.json](./presets/deepseek-v4.1-flash-1017.json).

## What it does

- Fetches current OpenRouter endpoint prices and capabilities.
- Filters by tool, context, cache, and uptime requirements, plus optional allowlist, price, and quantization filters.
- Compares one or more upstream models in the same cycle (for example two DeepSeek Flash revisions).
- Estimates the expected cost of the session, not just the next request.
- Pins one model/provider for the session and injects a strict provider order into outgoing OpenRouter requests, limited to the endpoints the router considers eligible.
- Records actual OpenRouter usage cost and cache tokens for `/router-stats`.
- Leaves the request untouched if anything fails, so the existing `sort: price` config remains the fallback.

## DeepSeek 1214 preset (recommended)

The plugin's own defaults are conservative: `observe` mode, no model filter (`models: []` routes every OpenRouter model), and `debug: false`. The block below is the shipped DeepSeek preset, not the plugin defaults.

```json
{
  "mode": "active",
  "models": ["flash-cheapest"],
  "upstreamModel": "deepseek/deepseek-v4.1-flash-1214",
  "allowlist": [],
  "ignore": ["sail-research", "sail"],
  "maxPrice": null,
  "quantizations": [],
  "minContext": 1048576,
  "minOutput": 393211,
  "expectedTurns": 50,
  "cacheHitRate": 0.96,
  "outputTokens": 1000,
  "minSavingsPct": 5,
  "maxFallbackPremiumPct": 20,
  "repinAfterHours": 24,
  "pinTtlDays": 7
}
```

`models` is the list of OpenCode model IDs to route. An empty list means **all OpenRouter models**. The shipped preset limits it to `flash-cheapest`, which is an example model ID; replace it with your own OpenRouter model ID, or use an empty list to apply the router to every OpenRouter model. `upstreamModel` can be left empty to derive the OpenRouter model slug from the request body.

An empty `allowlist` means all eligible providers. The router requires tools, implicit caching, and a 90% uptime floor. `minContext` / `minOutput` set to `null` derive the limits from the selected model’s configured context and output limits. An empty `quantizations` list allows all precisions; an empty `maxPrice` removes the per-token price caps. The 1214 preset uses `minOutput: 393211` because Tenstorrent reports that value for the model’s 393216 output limit; without it, the cheapest cache endpoint is filtered out.

## Generic use on another model

1. Add the OpenCode model ID to `models`.
2. Leave `upstreamModel` empty, or set it if the request body model differs from the OpenCode model ID.
3. Set `minContext` / `minOutput` to `null` to use that model’s configured limits.
4. Adjust `ignore` / `allowlist` / `maxPrice` / `quantizations` for that model.
5. Set `mode: "observe"` first and inspect `/router-status` before switching to `active`.

Example for an arbitrary OpenRouter model:

```jsonc
{
  "models": ["my-model"],
  "upstreamModel": "",
  "minContext": null,
  "minOutput": null,
  "allowlist": [],
  "ignore": [],
  "maxPrice": null,
  "quantizations": []
}
```

## Mixing models in the same cycle

`upstreamModels` adds upstream OpenRouter slugs to the same cost comparison. The first match wins each new session, then the pin keeps the choice stable for the prompt cache.

```jsonc
{
  "models": ["flash-cheapest"],
  "upstreamModel": "deepseek/deepseek-v4.1-flash-1214",
  "upstreamModels": [
    "deepseek/deepseek-v4.1-flash-1214",
    "deepseek/deepseek-v4.1-flash-1017"
  ],
  "minContext": 1048576,
  "minOutput": 393211
}
```

- `upstreamModels` empty keeps the old single-model behavior.
- `requireImplicitCaching: false` lets in models that do not report implicit caching. Their projection assumes a 0% cache hit, so they only win when their token price is actually better.
- `alwaysReasoningModels` lists models whose endpoints reject requests that disable reasoning. When a session uses a `#none` variant (or sends `reasoning: { enabled: false }`), the router leaves those models out and reselects a compatible provider instead of failing.
- `failureCooldownMinutes` (default 15) skips a model after a provider-level failure (HTTP 402/404/408/429/5xx or an error event in the stream). The pin is cleared so OpenCode's retry falls through to the next cheapest candidate. The cooldown expires on its own; set it to 0 to disable.
- `preferFreeModels: true` drops a paid pin when any zero-cost endpoint is eligible, so a session already pinned to a paid model switches to the free model on its next request instead of waiting for idle/expiry.
- Model changes rebuild the prompt cache. The pin and the 5% repin threshold prevent churn.
- If a pinned model disappears or rate-limits, run `/router-repin` or start a new session.

See [`presets/deepseek-v4.1-flash-1214.json`](./presets/deepseek-v4.1-flash-1214.json) for the complete default example.

## Commands

- `/router-status` — current pin, prices, last request tokens, cache hit, alternatives.
- `/router-repin` — clear this session's pin so the next request selects again.
- `/router-stats` — spend, cache hit rate, routing regret, and provider mix for the last 7 days.

## Changing behavior

Edit the `plugins[0].options` block in your global `opencode.jsonc` (`~/.config/opencode/opencode.jsonc`, or `%USERPROFILE%\.config\opencode\opencode.jsonc` on Windows).

- Set `"mode": "observe"` to log/select without modifying requests.
- Set `"enabled": false` to disable the plugin entirely.
- Set `"debug": true` to write the last request's parameter keys and ranking to plugin storage.
- Add or remove provider slugs in `allowlist`.
- Add model IDs to `models`; use an empty list to apply to all OpenRouter models.
- Leave `upstreamModel` empty to derive it from each request body.
- Set `minContext` / `minOutput` to `null` to derive them from the model’s limits.

## Development

```sh
bun install
bun test
bun run typecheck
```

## License

MIT. See [LICENSE](./LICENSE).

## Notes and limitations

- The cost model is an estimate. It assumes cache hits and output size; `/router-stats` shows actual costs and routing regret so the assumptions can be calibrated.
- Provider pinning uses provider slugs (`pearl-research`, `tenstorrent`, `deepinfra`), not endpoint tags. DeepInfra has two endpoints; the plugin ranks the cheaper `fp8/flex` endpoint, while OpenRouter may choose either DeepInfra endpoint for a request.
- If no eligible provider is available, the request is left unchanged and falls back to the existing provider config.
- If OpenRouter falls back to another eligible provider, the plugin adopts it only when its projected cost is within `maxFallbackPremiumPct` of the pinned provider. The projection currently uses the observed request usage; a cold fallback can still be adopted (see `COST-ANALYSIS.md` for the Wafer caveat).
- The plugin stores state in OpenCode's plugin storage under `pin/...`, `usage/...`, `analytics/...`, and `endpoints/...`.
- The plugin has no telemetry and does not read or store your OpenRouter API key. Routing state stays local to OpenCode.

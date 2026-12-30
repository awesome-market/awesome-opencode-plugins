<h1 align="center">🤖 opencode-swarmi</h1>

<p align="center">A tiny reviewer fleet for <a href="https://opencode.ai">OpenCode</a> — ten specialist reviewer robots gate every change before it is committed.</p>

<p align="center">
  <a href="https://github.com/mxnr/opencode-swarmi/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/mxnr/opencode-swarmi?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square" /></a>
  <img alt="OpenCode 2.7+" src="https://img.shields.io/badge/OpenCode-2.7%2B-8b5cf6.svg?style=flat-square" />
  <img alt="Desktop GUI part" src="https://img.shields.io/badge/Desktop-GUI%20part-orange.svg?style=flat-square" />
</p>

<p align="center">
  <img src="docs/desktop-panel.png" alt="Swarmi in the OpenCode Desktop side panel: full gate PASSED 10/10" width="800" />
</p>

## What it does

Swarmi puts a small swarm of independent reviewers between your agent and `git commit`:

- **`/swarmi <task>`** — the agent does the task itself, then puts every change through the fleet: **core** gate → fix → **full** gate → fix → commit. At most 3 core and 3 full/only rounds, then it reports open findings.
- **`swarmi_review` tool** — any agent can call it on the current uncommitted diff (staged + unstaged vs `HEAD`, plus untracked files): `core`, `full`, or `only` (specific/failed reviewers).
- **10 built-in reviewers + your own, 4 presets** — every reviewer is configurable (instructions, name, title, model, on/off); add custom reviewers with their own instructions. Presets: `full`, `lean`, `security` (+ custom `secrets`), `frontend` (+ custom `a11y`).
- **Fresh, read-only sessions** — each reviewer runs in its own context with the `explore` agent: no shell, edits, subagents or web. The engine collects the diff itself and embeds it in the prompt; verdicts are parsed fail-closed.
- **Live robots everywhere** — TUI footer strip + sidebar section; Desktop **Swarmi** side panel tab and **Settings → Swarmi** (presets, models, toggles, add/edit/remove reviewers).

## Install

```bash
opencode plugin add github:mxnr/opencode-swarmi
```

OpenCode 2.7+, no build step — one entry loads the server, TUI and Desktop GUI parts. Restart OpenCode if it does not appear right away.

<details>
<summary>Manual install via <code>opencode.json</code></summary>

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    { "package": "github:mxnr/opencode-swarmi", "options": { "defaultModel": "opencode-go/deepseek-v4.1-flash" } }
  ]
}
```
</details>

**Model** — a reviewer uses `reviewers.<id>.model`, else `defaultModel`, else the calling session's model (so `/swarmi` works with zero config). Set it in **Settings → Swarmi**, `/swarmi-config`, or options.

## Reviewers

| Id | Name | Core | Lens |
| --- | --- | :-: | --- |
| `rv-correctness` | correctness | ✅ | Logic errors, boundaries, regressions |
| `rv-security` | security | ✅ | Injection, auth gaps, secret leaks, trust boundaries |
| `rv-tests` | tests | ✅ | Missing or vacuous tests, broken assertions |
| `rv-errors` | errors | ✅ | Error handling, cleanup, resource safety |
| `rv-adversary` | adversary | — | Hostile input, bypasses, races |
| `rv-concurrency` | concurrency | — | Async, concurrency, lifecycle |
| `rv-api-compat` | api-compat | — | Contracts, backward compatibility |
| `rv-perf` | perf | — | Performance |
| `rv-simplicity` | simplicity | — | Simplicity, maintainability |
| `rv-integration` | integration | — | Cross-cutting integration and drift |

A run **passes** when no reviewer blocks and `approve >= max(1, floor(total × minApproveRatio))` (default 0.8 → 8/10 full, 3/4 core). Errors and timeouts count as `missing`.

### Presets

Apply in **Settings → Swarmi → Presets**, with `/swarmi-preset [id]`, or via `swarmi.applyPreset`:

| Preset | Reviewers | Core |
| --- | --- | --- |
| `full` — Full fleet | all 10 built-ins | correctness, security, tests, errors |
| `lean` — Lean core | correctness, security, tests, errors | same four |
| `security` — Security & reliability | correctness, security, errors, adversary, concurrency, api-compat + custom `secrets` | security, correctness, errors |
| `frontend` — Frontend & UX | correctness, tests, perf, simplicity, integration + custom `a11y` | correctness, tests, a11y |

A preset replaces the reviewer mix and core gate, keeps per-reviewer models, resets built-ins to shipped instructions, and removes custom reviewers that are not part of it. Preset specialists (`secrets`, `a11y`) ship their own instructions and can be edited like any reviewer.

### Custom reviewers

Any non-built-in key in `reviewers` is a custom reviewer: `lens` is required; `name`, `title`, `model`, `enabled` are optional. Built-ins can be overridden the same way or reset with `null`. Add/edit them in **Settings → Swarmi** (**Add reviewer** / **Edit**), in the TUI with `/swarmi-agent [add | edit | remove | reset]`, or via config/RPC. Custom ids use lowercase letters, digits and hyphens (`rv-docs`, `a11y`); display names must be unique. Custom reviewers follow the same protocol and read-only permissions as built-ins; `only`/`core` accept ids, names and `FAILED:` tokens like `rv-docs(BLOCK)`.

## TUI & Desktop

**TUI** — footer strip (`swarm 🤖✔🤖✖🤖⠋…`: ✔ approve, ✖ block, ⚠ missing, ⠋ working, ○ queued), sidebar section `SWARMI · mode · status`, and commands: `/swarmi-config`, `/swarmi-agent`, `/swarmi-preset`, `/swarmi-strip on|off`.

<p align="center">
  <img src="docs/tui-session.png" alt="OpenCode TUI session with the Swarmi sidebar section and footer robot strip" width="760" />
</p>

**Desktop** — a **Swarmi** tab in the side panel (live status, verdicts, timings) and **Settings → Swarmi**: presets, per-reviewer model, on/off, core, and the reviewer editor (display name, title, instructions; add, remove, reset — with confirmation).

<p align="center">
  <img src="docs/desktop-settings.png" alt="Swarmi settings page in OpenCode Desktop" width="760" />
</p>

**Safety notes.** Git runs inside the engine, hardened (explicit `--git-dir`/`--work-tree`, fsmonitor/hooks/textconv/external-diff disabled, rename+copy detection). Credential-like files (`*.env*`, `*.envrc`, keys, `.npmrc`, `.netrc`, `credentials.json`, `.ssh/.aws/.kube/.git` internals) and every symlink are filtered out of the change set and denied for reading; `.env.example` stays visible; reviews fail closed if symlink enumeration is incomplete (>2,000 symlinks). Reviewer reads are confined to the reviewed repo. Diff, files and `focus` are framed as untrusted; instructions (`lens`/`title`) cannot contain verdict protocol markers; `parseVerdict` accepts only standalone verdict lines and any `BLOCK` wins. Secret filtering is best-effort (cannot detect secrets copied to an unrelated non-credential file outside git's rename/copy detection). Reviewer sessions are removed after the verdict or timeout; stale `running` runs reconcile to `failed` on restart.

## Configuration

Plugin `options` (in `opencode.json`) configure mechanics only; instructions and custom reviewers are accepted only from the **saved user-level overlay** (Desktop Settings, TUI, presets, `swarmi.setConfig` — stored in OpenCode plugin storage, not the repo):

```jsonc
"options": {
  "defaultModel": "opencode-go/deepseek-v4.1-flash",
  "parallel": 4,
  "core": ["rv-correctness", "rv-security", "rv-tests", "rv-errors"],
  "reviewers": {
    "rv-security": { "model": "github-copilot/claude-opus-5.6#high" },
    "rv-perf": { "enabled": false }
  }
}
```

| Key | Default | Notes |
| --- | --- | --- |
| `defaultModel` | `null` | Fallback model; then the calling session's model |
| `agent` | `explore` | Overlay only; read-only permissions always applied |
| `parallel` / `timeoutMs` | `4` / `300000` | Batch size 1–10; per-reviewer timeout 1 000–1 800 000 ms |
| `minApproveRatio` | `0.8` | 0–1 |
| `core` | correctness, security, tests, errors | Ids or names; non-empty |
| `reviewers.<id>.enabled` / `.model` | `true` / `null` | Built-ins in options; any reviewer in overlay |
| `reviewers.<id>.lens` / `.name` / `.title` | built-in | Overlay only; lens ≤ 4000, name ≤ 40, title ≤ 120 chars; no control chars or verdict markers |
| `reviewers.<id>: null` | — | Overlay: reset built-in to shipped definition or remove custom |

Model format: `provider/model`, `provider/model#variant`, `{ providerID, id, variant }`, or `null`. Add a custom reviewer programmatically (or use the UI):

```bash
opencode api POST /api/rpc/swarmi/setConfig --data '{"input":{"config":"{\"reviewers\":{\"rv-docs\":{\"name\":\"docs\",\"title\":\"documentation\",\"lens\":\"Check that docs and examples match the behaviour change.\"}},\"core\":[\"rv-correctness\",\"rv-security\",\"rv-tests\",\"rv-errors\",\"rv-docs\"]}"}}'
```

## RPC

`swarmi` contract (JSON-string payloads): `getState {}`, `getConfig {}`, `setConfig {config}`, `listPresets {}`, `applyPreset {id}`, `review {mode, only?, focus?, sessionID?, directory?}`, event `changed {version}`.

```bash
opencode api POST /api/rpc/swarmi/review --data '{"input":{"mode":"core","directory":"/path/to/repo"}}'
opencode api POST /api/rpc/swarmi/applyPreset --data '{"input":{"id":"security"}}'
```

## Development

```bash
git clone https://github.com/mxnr/opencode-swarmi && ln -s "$PWD/opencode-swarmi" ~/.config/opencode/plugins/swarmi
npm test   # Node 22.7+, no deps: reviewers, presets, config, changes, workflow, engine
```

No build step; OpenCode reloads `~/.config/opencode/plugins/` on change. Log: `~/.local/share/opencode/log/opencode.log`.

`src/` — `index.ts` (RPC, `/swarmi`, tool) · `engine.ts` · `changes.ts` · `reviewers.ts` · `presets.ts` · `config.ts` · `workflow.ts` · `rpc.ts` · `state.ts` · `tui.tsx`; `gui/` — `plugin.toml`, `init.ts`, `icons/`; `tests/`, `docs/`.

## License

[MIT](LICENSE)

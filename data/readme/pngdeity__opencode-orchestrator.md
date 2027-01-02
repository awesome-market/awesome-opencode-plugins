# @pngdeity/opencode-orchestrator

OpenCode V2 plugin for single-session two-phase planner/executor orchestration.
Plans read-only on a strong reasoning model, hands off inline to a fast
executor model within the same session, and escalates back to plan review on
repeated failures, step intervals, or user interruption.

## How it works

An orchestrator session moves through three phases using inline model switching
(`session.switchModel`) while preserving full conversation history:

- **`planner`** — read-only planning phase on the Planner model. Answers pure
  questions directly; hides file-editing tools (`edit`, `write`, `patch`,
  `apply_patch`, `request_plan_review`) and blocks mutating shell commands via
  `permission.hook("evaluate")`.
- **`executor`** — implementation phase on the Executor model. Entered when the
  Planner calls `exit_plan_mode` with a concrete plan; hides `exit_plan_mode`
  and exposes `request_plan_review`.
- **`planner_review`** — read-only review phase on the Planner model, carrying
  the active plan and escalation reason.

Escalation from `executor` to `planner_review` fires when:

- the Executor calls `request_plan_review`,
- consecutive tool or shell failures reach `maxConsecutiveFailures` (reads
  structured `metadata.exit` when available, falling back to exit-code text
  matching in shell output),
- executor steps reach `reviewIntervalSteps` (`0` disables scheduled reviews),
  or
- a user prompt arrives while the Executor is active.

When `sameModelBypass` is `true` and the resolved Planner and Executor refs
match, orchestration locks, phase prompts, and control tools step out of the
way (`DIRECT`).

## Installation

Install from a registry:

```bash
opencode plugin add @pngdeity/opencode-orchestrator
```

Or load a hoisted tarball dependency through thin resolvers under
`~/.config/opencode/plugins/orchestrator/`:

- `plugins/orchestrator/index.ts`:

  ```ts
  export { default } from "@pngdeity/opencode-orchestrator";
  ```

- `plugins/orchestrator/tui.tsx`:

  ```tsx
  export { default } from "@pngdeity/opencode-orchestrator/tui";
  ```

Register the TUI half in `~/.config/opencode/cli.json`:

```jsonc
{
  "plugins": ["./plugins/orchestrator"]
}
```

Define the primary agent in `~/.config/opencode/agents/orchestrator.md` (omit
`model:` so `orchestrator.jsonc` owns role selection; `color` must be a
six-digit hex value):

```markdown
---
mode: primary
color: "#7C3AED"
description: Two-phase planner/executor agent in one session.
steps: 100
---

Read surrounding code before editing, match existing conventions, and run
relevant tests, lint, and typecheck commands after changes.
```

Set `ORCHESTRATOR_DISABLE=1` in the environment to disable both the server and
TUI halves for a session.

## Configuration

The server plugin reads `$XDG_CONFIG_HOME/opencode/orchestrator.jsonc`
(`~/.config/opencode/orchestrator.jsonc` by default), or `options.configPath`
when passed via plugin options. Comments and trailing commas are supported on
read; missing or invalid fields fall back to defaults.

```jsonc
{
  "agent": "orchestrator",
  "activePreset": "parity",
  "maxConsecutiveFailures": 2,
  "reviewIntervalSteps": 12,
  "sameModelBypass": true,
  "disabled": false,
  "presets": {
    "budget": {
      "description": "DeepSeek V4 Pro -> DeepSeek V4.1 Flash (lowest cost)",
      "planner": "deepseek/deepseek-v4-pro#high",
      "executor": "deepseek/deepseek-flash#high"
    },
    "parity": {
      "description": "GPT-6.2 Sol -> DeepSeek V4.1 Flash (parity value sweet spot)",
      "planner": "openai/gpt-6.2-sol#max",
      "executor": "deepseek/deepseek-flash#high"
    },
    "frontier": {
      "description": "GPT-6.3 Astra -> GPT-6.2 Sol (maximum non-Anthropic capability)",
      "planner": "openai/gpt-6.3-astra#max",
      "executor": "openai/gpt-6.2-sol#high"
    },
    "google-1m": {
      "description": "Gemini 4 Carbon -> Gemini Helium (1M flat context, fast executor)",
      "planner": "google/gemini-4-carbon#high",
      "executor": "google/gemini-helium#high"
    }
  }
}
```

Optional top-level `overrides` (`{ "planner": "...", "executor": "..." }`)
replaces individual roles on top of `activePreset`.

### Built-in presets

| Preset      | Planner                         | Executor                       | Notes                            |
| ----------- | ------------------------------- | ------------------------------ | -------------------------------- |
| `budget`    | `deepseek/deepseek-v4-pro#high` | `deepseek/deepseek-flash#high` | Lowest cost                      |
| `parity`    | `openai/gpt-6.2-sol#max`        | `deepseek/deepseek-flash#high` | Default value sweet spot         |
| `frontier`  | `openai/gpt-6.3-astra#max`      | `openai/gpt-6.2-sol#high`      | Maximum non-Anthropic capability |
| `google-1m` | `google/gemini-4-carbon#high`   | `google/gemini-helium#high`    | 1M flat context, fast executor   |

## Usage

Changes made through the picker or `/orchestrator` command persist to
`orchestrator.jsonc` and switch the active orchestrator session immediately.

### Interactive picker

Run `/orchestrator` with no arguments (or choose **Orchestrator** from the
command palette) to:

- select a configured preset (clears custom overrides),
- enter custom `provider/model[#variant]` overrides for Planner and Executor, or
- reset overrides back to the active preset defaults.

### Slash commands

- `/orchestrator status` — print current phase, resolved models, counters, and
  preset list.
- `/orchestrator preset <name>` — switch `activePreset` and clear overrides.
- `/orchestrator planner <provider/model[#variant]>` — override the Planner
  model.
- `/orchestrator executor <provider/model[#variant]>` — override the Executor
  model.
- `/orchestrator reset` — clear role overrides and reset session state to
  `planner`.

### TUI status indicators

- **Prompt footer** (`prompt.footer.status`, shown only on the orchestrator
  agent):
  - `○ orch:<preset> PLAN` — read-only planning phase
  - `● orch:<preset> EXEC <steps>/<limit>` — active execution phase
  - `◐ orch:<preset> REVIEW` — plan review phase
  - `· orch:<preset> DIRECT` — same-model bypass active
- **Sidebar** (`sidebar.content`, appended):
  - `Orchestrator inactive` when another agent is selected
  - Active preset, phase glyph and label, `plan` and `exec` model names, and
    `steps <n>/<limit> · fails <n>/<max>` (or `review: <reason>` during
    `planner_review`)

## Architecture & development

The codebase follows a strict functional core / imperative shell split,
enforced by `tests/architecture.test.ts`:

- `src/core/` — pure, deterministic config parsing, state machine, prompt/guard
  rules, command/RPC decoders, theme roles, and TUI view models (no I/O,
  framework imports, clock, env, or RNG calls).
- `src/shell/` — thin adapters for config persistence, RPC definitions, OpenCode
  server hooks/tools/commands, and SolidJS/OpenTUI rendering.

```bash
bun install
bun test
bun run typecheck
bun run lint
```

## Local development loop (no live reload)

Editing this repository does **not** change what a running OpenCode server loads
when installed as a packed tarball. Keep development in this repo and run
`bun test`, then apply changes explicitly:

```bash
bun pm pack --destination "$HOME/.local/share/opencode/packs"
cd ~/.config/opencode
bun add --force --no-progress --linker=hoisted \
  "file:$HOME/.local/share/opencode/packs/pngdeity-opencode-orchestrator-0.1.0.tgz"
opencode service restart
```

Three rules that make this work:

- **`--linker=hoisted` is required.** The `isolated` layout nests packages under
  `node_modules/.bun/`, where bare specifiers imported from plugin resolvers do
  not resolve.
- **Re-packing over an existing tarball name needs `--force`**; without it bun
  reports "no changes" and keeps the previously installed copy.
- **Keep the tarball outside `/tmp`.** It is referenced by `bun.lock`, so
  deleting it breaks future installs. Use `~/.local/share/opencode/packs/`.

## License

MIT — see [LICENSE](LICENSE).

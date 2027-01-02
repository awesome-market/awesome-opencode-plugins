# opencode-orchestrator

A multi-role **Planner / Reviewer / Worker** Orchestrator plugin for **OpenCode v2** (Server + TUI + CLI launcher), inspired by Antigravity's dual-model Orchestrator — extended to support cross-provider 3-role workflows, independent per-role toggles, zero-intrusion normal sessions, and mobile portrait terminals (e.g. Herd).

## Why

Instead of burning a flagship reasoning model on every routine file edit or locking yourself to a single provider:

- **Planner** (`orchestrator` primary agent): explores read-only, designs the plan, sets verification triggers, and re-plans on friction.
- **Reviewer** (`reviewer` subagent, toggleable ON/OFF): runs in an isolated read-only context to falsify plans and review diffs without planner bias.
- **Worker** (`worker` subagent, toggleable ON/OFF): executes multi-file edits, builds, and tests in an isolated context using a fast, cost-effective model.

Mix and match any providers configured in your OpenCode (`anthropic`, `openai`, `google`, `deepseek`, OpenAI-compatible gateways, ACP bridges, etc.) — and switch models, reasoning efforts, or role toggles live from `/orch`.

```text
Orchestrator                           [opus-gpt5-sonnet]

▸ Planner · 方案
  ▸ Model  ‹ claude-opus-4-5 › (anthropic)
    Effort low  medium  [high]  xhigh

  Reviewer · 审阅 [● 开]
    Model  gpt-5 (openai)
    Effort medium  [high]

  Worker · 执行 [● 开]
    Model  claude-sonnet-4-5 (anthropic)
    Effort low  [medium]  high

  Mode   ● 进入编排主控 (显示顶栏)
  顶栏   编排时显示
```

## Features

- **Zero intrusion on ordinary sessions**: normal `opencode` sessions stay on your default `build` agent with **no status bar**. The compact status bar above the composer only appears in sessions currently using `orchestrator` — and disappears immediately when you press `Shift+Tab` to leave it.
- **Per-role ON/OFF toggles**: toggle `Reviewer` or `Worker` independently (`Space` in `/orch` or `--no-rev` / `--no-work` in `oc-orch`):
  - 3-role full loop: `Planner -> Reviewer -> Worker`
  - 2-role fast loop: `Planner -> Worker` (Reviewer OFF)
  - 2-brain design loop: `Planner -> Reviewer` (Worker OFF)
  - Solo Planner: both OFF
- **Mobile portrait friendly**: stacked vertical layout with `flexShrink={0}` labels and compact status summaries (`● Orch P:opus#h R:gpt-5#h W:sonnet#m`) that stay single-line even on narrow phone terminals.
- **External user presets & aliases**: keep your own private provider names, presets, and short aliases in `~/.config/opencode/orchestrator.json` (never hardcoded in the plugin).
- **Zero runtime dependencies**: loads directly into OpenCode v2's Bun runtime without installing `node_modules`.

## Installation

1. Clone this repository:

```bash
git clone https://github.com/1045245078/opencode-orchestrator.git ~/.local/share/opencode-orchestrator
```

2. Copy the starter agent templates into `~/.config/opencode/agents/` (skip any you already have):

```bash
mkdir -p ~/.config/opencode/agents
cp -n ~/.local/share/opencode-orchestrator/templates/*.md ~/.config/opencode/agents/
```

3. Register the **server** plugin in `~/.config/opencode/opencode.json`:

```json
{
  "plugins": [
    "/absolute/path/to/opencode-orchestrator"
  ]
}
```

4. Register the **TUI** plugin in `~/.config/opencode/cli.json`:

```json
{
  "plugins": [
    "file:///absolute/path/to/opencode-orchestrator"
  ]
}
```

5. *(Optional)* Customize your own presets and short aliases in `~/.config/opencode/orchestrator.json` (see [examples/orchestrator.json](./examples/orchestrator.json)).

6. *(Optional)* Install the `oc-orch` startup launcher on your `PATH`:

```bash
ln -sf /absolute/path/to/opencode-orchestrator/bin/oc-orch.ts ~/.local/bin/oc-orch
chmod +x /absolute/path/to/opencode-orchestrator/bin/oc-orch.ts
```

7. Restart or reload OpenCode (`opencode service restart`).

## Usage

### In-session TUI (`/orch`)

- `/orch` (aliases: `/orchestrator`, `/orchester`) — open the interactive configuration dialog:
  - `↑ / ↓` or `j / k` or `Tab`: move focus vertically
  - `← / →` or `h / l`: cycle quick models, effort levels, or toggle options
  - `Space` (or click a role header): toggle `Reviewer` / `Worker` ON or OFF
  - `/` or `s` (or click a model name): fuzzy-search across all chat models configured in OpenCode
  - `1 / 2 / 3`: apply presets
  - `b`: toggle the composer status bar
  - `Enter`: save, sync agent models & lineup instructions, and apply to the active session
- `/orch 1` / `/orch <preset-id>`: apply a preset directly without opening the dialog
- `/orch-bar`: toggle status bar visibility
- `Shift+Tab`: cycle primary agents (`build` / `plan` / `orchestrator`); the status bar tracks the switch immediately

### CLI Launcher (`oc-orch`)

```bash
oc-orch --pick                                         # Interactive startup picker
oc-orch --preset 1 -- .                                # Launch with preset 1 in current dir
oc-orch --plan opus#high --no-rev --work sonnet#medium # 2-role Planner + Worker
oc-orch --plan opus#high --rev gpt5#high --no-work     # 2-brain Planner + Reviewer
oc-orch --status                                       # Print active lineup
oc-orch --list-presets                                 # List presets from orchestrator.json
```

## Configuration (`~/.config/opencode/orchestrator.json`)

All fields are optional. Environment overrides:
- `OPENCODE_ORCH_CONFIG_PATH` — path to `orchestrator.json`
- `OPENCODE_ORCH_STATE_PATH` — path to persisted `state.json` (default: `$XDG_STATE_HOME/opencode-orchestrator/state.json` or `~/.local/state/opencode-orchestrator/state.json`)
- `OPENCODE_ORCH_AGENTS_DIR` — path to OpenCode agents directory (default: `~/.config/opencode/agents`)

## Development

```bash
bun test
```

## License

[MIT](./LICENSE)

# opencode-worker-switch

An OpenCode v2 plugin that gives you an **orchestrator** plus **worker agents**, and lets you pick a model and
thinking level for each one from OpenCode Desktop. No agent files to write, nothing to edit, no restart.

- **Orchestrator** (primary agent): plans the work, splits it into small tasks, delegates them, and reviews the
  results. It never edits files itself. Run it on a strong model at a high thinking level.
- **Workers** (subagents): `coder` (provided by the plugin), plus OpenCode's built-in `explore` and `general`, and any
  subagent you define yourself. Run them on fast, cheap models.

The orchestrator and its model stay in the usual place under the prompt (`Orchestrator ˅  <model> ˅`). A **Workers**
button next to them sets the worker models.

Built for OpenCode **2.6.x** (Desktop 2.6.6, `@opencode/plugin@2.6.6`, GUI contract 1.22).

## Install

One line, on macOS or Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/8b1t/opencode-worker-switch/main/install.sh | bash
```

The script finds an OpenCode CLI of version 2.6 or newer, preferring the one inside OpenCode Desktop over an older
`opencode` on your PATH, and runs `opencode plugin add` for you. Read it first if you like:
[install.sh](install.sh).

Or run the command yourself:

```bash
opencode plugin add github:8b1t/opencode-worker-switch
```

Or add it to `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "plugins": ["github:8b1t/opencode-worker-switch"]
}
```

Then open or restart OpenCode Desktop. It asks you to enable the plugin's GUI part (capability `server-rpc`): click
**Enable**. Agents, model choices and slash commands work without the GUI too.

## Use

### Under the prompt

- **Agent picker**: choose **Orchestrator** (or Build, Plan, or your own primary agent).
- **Model picker**: the model for this session, as usual. Its default comes from your choice in the panel (below).
- **Workers**: opens a dialog. Choose **All workers** or one worker, then a provider, model and variant (thinking
  level). In a session, the choice applies to that session. In a new, unsent draft, it applies globally. In a narrow
  window, the button shows its icon only.

### Agents panel and Settings → Worker switch

- **Primary agents**: the default model and variant for the orchestrator and any other primary agent. This is global:
  it becomes the agent's model everywhere, so the model picker under the prompt shows it. To change it for one session
  only, use that model picker.
- **Workers**: a model for each worker, or one for **All workers**. Set it globally or for **This session**, where it
  also applies to that session's child sessions. Each worker shows the model it will run on and where that comes from.
- **Default** removes a choice. **Reset** clears a whole level. **Pause** turns every choice off without uninstalling.
- **Provide the Orchestrator and Coder agents** (Settings page): turn this off if you bring your own agents.

### Command palette

Group **Worker switch**: open the agents panel, set a worker model for this session or globally, reset, and pause or
resume.

### Slash commands

These work from the CLI as well.

```text
/worker coder anthropic/claude-sonnet-5-5           this session only
/worker coder openai/gpt-5.2#high                   with a variant
/worker all openai/gpt-5.2-fast                     every worker in this session
/worker coder default                               back to the agent's default
/worker reset                                       clear this session's choices
/worker-global orchestrator openai/gpt-5.2#xhigh    the orchestrator's default model
/worker-global coder openai/gpt-5.2-fast            a worker, globally
/worker-global reset | pause | resume
/workers                                            show what each agent uses
```

The reply appears as a system message in the session. It does not wake the agent.

## Precedence

For a **worker**, the first one that exists wins:

1. a `model` the orchestrator passed itself (only when you ask it to)
2. this session: the choice for that worker
3. this session: All workers
4. global: the choice for that worker
5. global: All workers
6. the agent's own model (from its file or `opencode.jsonc`), or else the parent's model

For a **primary agent**, the model picker under the prompt wins for its session. Otherwise the agent uses your choice
from the panel, or else its own default.

### Your own agent files

An agent file with the same name, such as `~/.config/opencode/agents/orchestrator.md`, wins over the plugin's agent,
field by field. Your prompt replaces the plugin's prompt.

- **Workers**: your choices still apply, even if the file sets a `model:`.
- **Primary agents**: a `model:` in the file wins over the panel. The panel shows **agent file wins**. Remove the
  `model:` line to choose the model in the panel.

## How it works

- **Workers.** The orchestrator starts a worker with OpenCode's `subagent` tool. In 2.6.x that tool accepts an
  optional `model`, which wins over the agent's own model. The plugin hooks the tool (`ctx.tool.hook`,
  `execute.before`) and fills that field with your choice. OpenCode then checks the model and creates the child
  session with it.
- **Primary agents.** The plugin defines its agents with `ctx.agent.transform`. It also writes your chosen model onto
  primary agents, then calls `ctx.agent.reload()` after a change. Every agent list sees the new model.
- **Showing the model used.**
  - The worker's child session records its model, and so does each of its messages.
  - The `subagent` tool result carries `metadata.workerSwitch: { agent, model, source, rootSessionID }`.
  - The server log has lines like `[worker-switch] subagent coder -> child ses_…: openai/gpt-5.2-fast [global:agent]`.

## State

Choices are kept in the plugin's own storage (`ctx.storage`), shared by all projects on the same OpenCode server.

| Key | Holds |
| --- | --- |
| `global` | `{ all?, agents: { <worker>: "provider/model#variant" }, paused? }` |
| `primary` | `{ <primary agent>: "provider/model#variant" }` |
| `settings` | `{ provideAgents }` |
| `session/<rootSessionID>` | `{ all?, agents }`, removed when the session is deleted |

The plugin never touches agent files, `opencode.jsonc` or `auth.json`.

## Turn off or uninstall

- **Pause** (panel, Settings or `/worker-global pause`): the plugin stays loaded but changes nothing. Its agents
  remain available.
- The toggle in **Settings → Extensions → Plugins** turns off the GUI part only. To turn the plugin off completely, add
  `"-worker-switch"` to `plugins`.
- **Uninstall**: `opencode plugin remove github:8b1t/opencode-worker-switch`, or remove the entry from `plugins`. Saved
  choices stay in OpenCode's database, but nothing reads them.

## Develop

```bash
npm install
npm run build:gui   # builds gui/init.js: one CommonJS file, @opencode/* provided by the host
npm run typecheck   # server part and GUI part
npm test            # unit tests for the precedence rules
```

To load a local checkout, put its folder path in `plugins`. It must be a folder, not a file. OpenCode does not install
a local plugin's dependencies, so run `npm install` in it first. The desktop asks you to enable the GUI again after
every change to `gui/init.js`.

Commit `gui/init.js` after building it: a Git install uses the committed file. Keep the package free of `build`
and `prepare` scripts, because OpenCode 2.6.6 fails to install a Git package that has one.

The integration test runs against a separate server with the plugin loaded:

```bash
OPENCODE_URL=http://127.0.0.1:4096 OPENCODE_SERVER_PASSWORD=… WS_DIR=/path/to/test/project \
  WS_MODEL=provider/model node test/integration.mjs smoke
```

`smoke` changes settings and puts them back. `all` also runs the orchestrator four times on a tiny task and checks
the model each worker really used. Each run costs a few tokens.

## Known limits

- The GUI API is experimental (contract 1.22) and may change between OpenCode releases. The server part uses the more
  stable `tool.hook`, `agent.transform`, `rpc`, `command.transform` and `storage` APIs.
- Worker choices apply only to workers started through the `subagent` tool. Code Mode scripts that call `agent()`
  bypass them.
- A choice applies to new delegations, and to follow-ups sent to an existing child. A worker already running does not
  switch models mid-step.
- If a chosen model becomes unavailable (provider disconnected, model retired), the plugin skips it, logs a warning,
  and the worker falls back to its own model.
- A primary agent's model is global only. For a single session, use the model picker under the prompt.

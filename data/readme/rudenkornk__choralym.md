# ![Choralym](https://raw.githubusercontent.com/rudenkornk/choralym/main/docs/assets/choralym.webp)

Choralym is an OpenCode plugin for running scripts, agent assignments and human decisions in sequence.
Define the steps and their possible outcomes in `workflow.yaml`.
The server saves progress so you can close the terminal, come back to a decision or recover an interrupted step.

- **First run:** [Install the plugin](#installation) and [try a workflow without a model](#your-first-workflow).
- **Returning to a run:** use `/choralym` to open it and `/choralym resume` to continue.
- **Writing a workflow:** start with the [YAML reference](#workflow-language) or a [recipe](#cookbook).

## Contents

| Guide                                             | Jump to                                                                                                                 |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| [Getting started](#getting-started)               | [Installation](#installation) · [First workflow](#your-first-workflow) · [Examples](#try-the-bundled-examples)          |
| [Core concepts](#core-concepts)                   | [Locations](#workflow-locations) · [Run selection](#which-run-opens)                                                    |
| [Using workflows](#using-workflows)               | [Commands](#commands) · [Navigation](#follow-a-run) · [Decisions](#discuss-a-decision)                                  |
| [Workflow lifecycle](#workflow-lifecycle)         | [Multiple runs](#multiple-runs) · [Troubleshooting](#troubleshooting)                                                   |
| [Workflow language](#workflow-language)           | [Nodes](#node-fields) · [Routes](#routes-and-outcomes) · [Validation](#validation-stages)                               |
| [Artifacts](#artifacts)                           | [Versions](#storage-and-versions) · [Initialization](#initialization-and-resume) · [Schemas](#artifact-schemas)         |
| [Worktrees](#worktrees)                           | [Selection](#select-a-checkout) · [Revisions](#pass-a-commit) · [Files](#pass-a-file) · [Drivers](#worktree-drivers)    |
| [Messages and templates](#messages-and-templates) | [Capture](#response-capture) · [Delivery](#message-delivery) · [Variables](#template-reference)                         |
| [Agents](#agents)                                 | [Settings](#agent-settings) · [Repair](#result-repair) · [Consultation and delegation](#consultation-and-delegation)    |
| [Scripts](#scripts)                               | [Context](#context-version-1) · [Result](#script-result)                                                                |
| [Processors](#processors)                         | [Pipelines](#binding-a-pipeline) · [Redirection](#continuation-and-redirection)                                         |
| [Permissions](#permissions-and-isolation)         | [Workspace](#workspace-access) · [Rules](#permission-rules) · [Precedence](#rule-precedence)                            |
| [Recovery](#persistence-and-recovery)             | [Directory identity](#workspace-identity) · [Checkpoints](#checkpoint-contents) · [Retries](#retrying-interrupted-work) |
| [Cookbook](#cookbook)                             | [Approval](#collect-a-request-and-revise-a-draft) · [Import](#import-a-workspace-file) · [Counter](#maintain-a-counter) |
| [Development](#development)                       | [Source map](#source-map) · [Tests](#tests) · [Session probe](#session-probe)                                           |

## Getting started

### Installation

Add the npm package to `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["choralym"],
}
```

To pin a release, use `choralym@0.1.0` instead of `choralym`.
Open OpenCode in your project and run `/choralym list` to check that the command is available.
The [first workflow](#your-first-workflow) works without global settings.

#### Install from a local checkout

The flake targets `x86_64-linux` and tests the plugin with OpenCode 2.4.1.
To try a local checkout, run `nix build` in the repository root.
Add the absolute path of the resulting plugin directory to `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/choralym/result"],
}
```

#### Install with Home Manager

The flake exports the same plugin directory as `packages.x86_64-linux.default` and `packages.x86_64-linux.choralym`.
It contains the server and TUI entry points, the Git driver and runtime dependencies.
Add this input to your flake:

```nix
inputs.choralym.url = "github:rudenkornk/choralym";
```

For an unpublished local checkout, use `path:/absolute/path/to/choralym` as the input URL instead.
Pass `inputs` to your Home Manager module, for example through `extraSpecialArgs`, and add:

```nix
{ inputs, pkgs, ... }:
{
  xdg.configFile."opencode/choralym.path".text =
    "${inputs.choralym.packages.${pkgs.stdenv.hostPlatform.system}.default}";
}
```

Reference the generated file from `opencode.jsonc` so Home Manager updates the store path when you change the pinned revision:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["{file:./choralym.path}"],
}
```

#### Global settings

Put global settings in `$XDG_CONFIG_HOME/opencode/choralym.yaml`, normally `~/.config/opencode/choralym.yaml`.
The file and each of its four maps are optional.
Both local and global workflows use these defaults. Individual definitions still live in `choralym/workflows/<name>/workflow.yaml`.

```yaml
model_profiles:
  light: openai/gpt-6-luna-fast#low
  balanced: openai/gpt-6.2-sol-fast#medium
agents:
  build: { model_profile: balanced, interactive: true }
permission_presets:
  writer:
    rules:
      - { action: shell, resource: "*", effect: deny }
      - { action: subagent, resource: "*", effect: deny }
```

Add [worktree drivers](#worktree-drivers) to the same file for repositories other than Git.
Validation and new runs read the file again. Resuming a run uses its saved settings.
The [headline example](examples/.opencode/choralym/workflows/headline/workflow.yaml) uses `light` and `balanced`.

| Feature                                                  | Additional requirements                                                    |
| -------------------------------------------------------- | -------------------------------------------------------------------------- |
| Human dialogs without an agent                           | None.                                                                      |
| Scripts                                                  | The executable and its dependencies on the server.                         |
| Named worktrees                                          | A committed base and Git with Node.js 24+ or a configured external driver. |
| Agent assignments, consultations and discussion sessions | Select an [enabled model](#model-selection) from OpenCode's catalog.       |
| TypeScript artifact schemas                              | OpenCode's Bun runtime and the plugin's Zod dependency.                    |

Only validate or run trusted definitions.
Validation can execute TypeScript schemas, and scripts run with the server user's access.
See [permissions and isolation](#permissions-and-isolation) before running a workflow from another project.

### Your first workflow

Create `.opencode/choralym/workflows/hello/workflow.yaml` in a project.
This complete example needs no credentials, prompt files or scripts.

```yaml
start: ask
artifacts:
  name: { type: string, location: inline }
nodes:
  ask:
    human:
      message: Who should I greet?
    routes:
      enter:
        label: Enter a name
        input: text
        outputs: [$response:name]
        to: greet
  greet:
    inputs: [name]
    human:
      message: "Hello, ${name}!"
```

1. Open the project in OpenCode and run `/choralym validate hello`.
1. Run `/choralym hello`. Close the question preview, choose **Enter a name** and type `Ada`.
1. The plugin displays `Hello, Ada!` and reports success. `greet` has no routes, so it needs no further decision.
1. Run `/choralym hello` again. The previous run finished, so you get a fresh question.
   Choose **Leave waiting** and use `/choralym` to reopen that same question.

### Try the bundled examples

From the plugin source directory, launch a disposable project:

```bash
project=$(mktemp -d)
cp -R examples/.opencode "$project/"
opencode "$project"
```

- **[Note](examples/.opencode/choralym/workflows/note/workflow.yaml)** uses only dialogs and a script.
  Run `/choralym`, choose `local:note`, select **Write note** and enter `A first draft`.
  Close the preview and choose **Replace text** to revise it.
  Choose **Leave waiting**, then `/choralym resume` and **Save**.
  Look for `note.md` at the reported published path, not in the project directory.
- **[Headline](examples/.opencode/choralym/workflows/headline/workflow.yaml)** adds a persistent writer, a length check and a fresh reviewer.
  Run `/choralym headline`, choose **Enter announcement** and enter `The city library will open on Sundays starting in June`.
  At approval, choose **Type your own answer** to ask the writer about the wording.
  Use `/choralym resume` to reopen the decision, then **Request revision** to send specific feedback.
  The same writer revises the headline. A new reader checks it before you approve or reject it.
- **[Worktrees](examples/.opencode/choralym/workflows/worktrees/workflow.yaml)** needs Git and a configured commit identity, but no model.
  In a disposable project, run `git init` and `git commit --allow-empty -m "Initial commit"` before launching OpenCode.
  Run `/choralym worktrees`. The script commits a sample file in `development` and reads the commit from `inspection`.
  Choose **apply** to cherry-pick it into `inspection`, or **skip** to leave that checkout at the base.
  The launch directory receives neither change. Inspect `/choralym status`, then run `/choralym cleanup`.

## Core concepts

| Term              | Meaning                                                                                                                   |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Definition        | A named directory containing `workflow.yaml` and any prompts, scripts, schemas and agent files it uses.                   |
| Run               | One execution of a definition in a working directory. It has a unique ID, checkpoint, managed artifacts and sessions.     |
| Node              | A named step. An agent, a script or a human supplies its result.                                                          |
| Visit             | One arrival at a node. A loop creates another visit. Repairing an agent response stays in the same visit.                 |
| Route             | A possible outcome of a node, identified by a key such as `approve`. A transition follows the selected route.             |
| Processor         | A reusable step on a transition. It can continue the pipeline or redirect the run.                                        |
| Artifact          | Named, typed data. A binding records the current version and its value, path or revision. It survives intervening steps.  |
| Worktree          | A run-owned checkout. Select it to work there, or declare it as an input to read its published revision.                  |
| Message           | Text sent on one transition. The receiver must opt in. It does not become a reusable artifact automatically.              |
| Agent and session | An agent defines a role. An OpenCode session holds a conversation for that role. The same role can have many sessions.    |
| Checkpoint        | The server's saved record of a run. It identifies the current step, saved decisions, published data and conversation IDs. |

For example, the note workflow sends the text you enter as a **message** to a script.
The script writes a Markdown **artifact**. The review node reads that artifact and offers three **routes**.
Choosing **Replace text** starts another **visit** to the script in the same **run**.

## Using workflows

### Workflow locations

```text
project/
└── .opencode/choralym/workflows/release/
    ├── workflow.yaml
    ├── agents/author.md
    ├── draft.md
    ├── schemas/plan.ts
    └── verify.mjs
```

Only `workflow.yaml` is required. The directory name is the workflow name.

| Scope            | Discovery                                                                                                                                 |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `local:release`  | Search `.opencode/choralym/workflows/release/` from the current directory up to the project root, inclusive. The nearest definition wins. |
| `global:release` | Look under `$XDG_CONFIG_HOME/opencode/choralym/workflows/release/`, normally `~/.config/opencode/choralym/workflows/release/`.            |

**Working directory** means the directory where you start a run, even if the definition lives in a parent directory.
**Workflow directory** means the selected definition directory. Prompt and schema paths are relative to it.
Use `${workflow_dir}` when a script lives beside `workflow.yaml`.

### Commands

| Command                     | Action                                                                                                                        |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `/choralym`                 | Open an unfinished run here, or start a workflow if there are none.                                                           |
| `/choralym <name>`          | Open or start a workflow matching the name. Use `local:name` or `global:name` to restrict the scope.                          |
| `/choralym new [name]`      | Start a separate run, even if the same workflow already has an unfinished run.                                                |
| `/choralym list`            | Browse all runs, including finished ones, and all discovered definitions. Choose a `+` entry to start a new run.              |
| `/choralym validate <name>` | Check the current definition without starting it. See [validation stages](#validation-stages).                                |
| `/choralym tools`           | Search registered tools, including plugin and MCP tools, their permission actions and known resource types.                   |
| `/choralym status`          | Show the run ID, status, current node, message, artifact paths, worktrees, published revisions and usage.                     |
| `/choralym budget`          | Inspect usage or extend an exhausted [budget](#budgets) for this run.                                                         |
| `/choralym sessions`        | Open a participant's conversation, including archived one-shot sessions and consultations.                                    |
| `/choralym history`         | Inspect visits, newest first. Open an agent session, see validation warnings, inspect a consultation or read a script result. |
| `/choralym pause`           | Interrupt active work or put a pending decision on hold.                                                                      |
| `/choralym resume`          | Reopen a decision, continue from a checkpoint or confirm a retry of interrupted work.                                         |
| `/choralym cancel`          | Permanently stop this run. Keep its saved history, artifacts and conversations.                                               |
| `/choralym cleanup`         | Confirm removal of a finished run's [worktrees](#worktree-cleanup). Keep the checkpoint and publications.                     |

Use a qualified name for a definition named like a command, for example `/choralym local:status`.
Launch commands take a name only. Collect a request in a [human node](#human-nodes) or read a [workspace input](#workspace-inputs).

### Which run opens?

1. `/choralym [name]` first looks for unfinished runs in this working directory.
   An unqualified name matches runs in either scope, even if a different definition would win on a new launch.
1. One match opens directly. Several matches open a searchable picker.
   Search by workflow, short run ID or node. Entries show status and last update time.
1. With no matches, or with `new`, choose a definition.
   An unqualified name prefers local over global. Without a name, consider local definitions if any exist, otherwise global ones.
   A sole candidate starts immediately. Several candidates open a picker.

Definitions never merge. An invalid local definition reports an error instead of falling back to a global one.
Opening a saved run uses its original definition and directory.

**Management commands** (`status`, `budget`, `sessions`, `history`, `pause`, `resume`, `cancel`, `cleanup`) target the run that owns the current session.
Outside a workflow session, the plugin selects the sole candidate or asks you to choose.
`pause`, `resume` and `cancel` consider only unfinished runs in that picker.
`cleanup` considers finished runs with remaining worktrees.
For a run without any sessions, use these commands outside another run's session.

### Follow a run

The first participant session takes focus. Each additional agent can open a background tab on first use with `tab: true`.
Reopening a run focuses its discussion or most recent assignment when available and restores the configured tabs.
Use `/choralym sessions` to reach other conversations.

- **Sidebar:** click the run heading for status, a node for visits or a pending decision, and an agent for sessions.
  `▸` marks the displayed agent, `●` beside an agent means an active session, `×N` counts repeated visits and `⚠` counts warnings.
- **Composer:** the locked line shows the session's agent, model, variant and activity.
  `Assignment` identifies the executing agent, `Consultation` a responding consultant and `Discussion` a session between tasks.
  The right side shows the run's current node and [state](#workflow-lifecycle), which can refer to work in another tab.
  Click the line to resume a waiting or stopped step, or to inspect status otherwise.
- **Appearance:** the agent's `color` or a stable theme color identifies the role. The lock glyph needs a Nerd Font.
  Narrow windows prioritize the role and activity. A native decision form temporarily replaces the indicator.
- **Selection:** the workflow controls the agent, model, speed and variant in its sessions.
  Selection commands explain the restriction. OpenCode 2.4.1 may still display an internal ID or default below the input.
  Check the locked line above it. The server restores the workflow selection before processing a prompt.

### Discuss a decision

A human node with a discussion agent opens a native form in that agent's session **without starting a model turn**.
If it opens in another tab, run `/choralym resume` from the same run to jump to it.

1. Select a route to decide. If it requires text, enter the response in the additional field.
1. To talk first, choose **Type your own answer** or dismiss the form with `Esc` and send a normal message.
   Typing a route name in chat never selects it.
1. Reopen the form with `/choralym resume` or the composer indicator.
   The agent can call `present_decision()` with no arguments to show the current form.
   It cannot select a route. Ordinary chat replies do not reopen the form automatically.

Without a discussion agent, a standalone dialog shows the message and then the choices.
**Leave waiting** or dismissing the form keeps the decision pending.
`/choralym pause` changes the state to `paused` and suspends the decision until you resume.
Only a reply for the current run, session and checkpoint can advance a native form.

## Workflow lifecycle

**Opening** a run restores its UI. **Resuming** authorizes progress.
Opening a waiting run shows its decision. Opening a paused or interrupted run shows status without retrying work.

```mermaid
flowchart LR
    Start([New run]) --> Step[Execute step]
    Step -->|Human choice| Waiting
    Waiting -->|Submit| Step
    Step -->|Pause| Paused
    Waiting -->|Pause| Paused
    Paused -->|Resume decision| Waiting
    Paused -->|Resume work| Step
    Step -->|Server stops mid-step| Interrupted
    Interrupted -->|Confirm retry| Step
    Step --> Success
    Step --> Failure
```

You can cancel any unfinished run. The server can also stop between steps, leaving a `ready` checkpoint.

| Indicator | State         | What happens next                                                                                   |
| --------- | ------------- | --------------------------------------------------------------------------------------------------- |
| `●`       | `running`     | The server drives the run. Pause to interrupt a script, assignment or active consultations.         |
| `◉`       | `waiting`     | A human must select a route. Reopening the decision does not repeat the preceding step.             |
| `⚠`       | `budget`      | Inspect usage with `/choralym status`. Use `/choralym budget` or `/choralym resume` to extend.      |
| `Ⅱ`       | `paused`      | Resume restores the saved decision or continues work. Interrupted work requires retry confirmation. |
| `!`       | `interrupted` | A step began without a recorded result. Inspect side effects before retrying or cancelling.         |
| `○`       | `ready`       | The next step is known and has no in-progress attempt. Resume continues without a retry prompt.     |
| `✓`       | `success`     | A route ended at `$success` or a node completed without routes.                                     |
| `×`       | `failure`     | A route ended at `$failure` or a step failed.                                                       |
| `×`       | `cancelled`   | You permanently abandoned the run with `/choralym cancel`.                                          |

The last three states are final. Use `/choralym list` to inspect them and `/choralym new` to start over.
A route named `cancel` that goes to `$failure` records **failure**. Only the management command records **cancelled**.

### Multiple runs

Keep any number of unfinished runs, including several of the same definition.
Only one run can execute per working directory.
While a run executes, the server refuses another start, execution resume or decision submission.
Pause the running one manually first. There is no queue or automatic pause.
Waiting and paused runs leave the directory available. You can still inspect other runs and discuss their results with read-only tools.

Each run owns its checkpoint, managed artifacts, named worktrees and sessions. **Files in the launch directory are shared.**
Neither pausing nor cancelling undoes writes.
See [persistence and recovery](#persistence-and-recovery) for restart behavior and retry guarantees.

## Workflow language

### Definition fields

Each definition is a YAML mapping. Unknown fields and YAML aliases are rejected.
The plugin reads exactly one `workflow.yaml` per definition.

| Key                  | Required | Meaning or default                                                                          |
| -------------------- | -------- | ------------------------------------------------------------------------------------------- |
| `start`              | Yes      | Name of the first ordinary node.                                                            |
| `nodes`              | Yes      | Map of node IDs to agent, script or human steps.                                            |
| `budget`             | No       | Cumulative [run limits](#budgets). The default is `visits: 256`.                            |
| `artifacts`          | No       | Named [artifact declarations](#artifacts). Empty by default.                                |
| `agents`             | No       | Per-agent [settings](#agent-settings) for this workflow. Empty by default.                  |
| `permission_presets` | No       | Named [rule lists](#permission-rules). Workflow presets override same-named plugin presets. |
| `processors`         | No       | Reusable [transition steps](#processors). Empty by default.                                 |

Workflow, node, processor, route, preset and artifact names start with an ASCII letter.
Use letters, digits, `_` and `-` after it. Names inherited from `Object.prototype`, such as `constructor`, are reserved.
Artifact names also exclude `workflow_dir`, `artifacts_dir`, `node` and `sender`.
[Agent IDs](#agent-definitions) follow different rules.

Relative paths must have nonempty components and no leading slash, `.` or `..` components or NUL characters.
Quote `?`-suffixed inputs in YAML flow lists, for example `inputs: ["draft?"]`.

### Node fields

Pick exactly one execution kind: `agent`, `run` or `human`.
The start node follows the same rules as every other node.
Agents and scripts start work immediately. A human start with choices waits for input.

| Key           | Applies to      | Meaning or default                                                                                                       |
| ------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `inputs`      | All             | List of artifact names and optionally `$message`. Append `?` for optional inputs. Default `[]`.                          |
| `budget`      | All             | Cumulative [limits](#budgets) across all visits to this node or applications of this processor.                          |
| `outputs`     | All             | Publications required on every route. Human outputs must be text captures. Default none.                                 |
| `routes`      | All             | Map of route IDs to destinations or route objects. Default `{}` for ordinary nodes.                                      |
| `workspace`   | Agents, scripts | [Checkout selection](#select-a-checkout) and [access](#workspace-access). Defaults to `write` in the inherited checkout. |
| `agent`       | Agent           | Required role ID.                                                                                                        |
| `prompt`      | Agent           | Required path to a prompt file in the workflow directory.                                                                |
| `retries`     | Agent           | Repair turns after an invalid result, integer `0`–`10`, default `2`.                                                     |
| `permissions` | Agent           | Optional preset and rules for this assignment.                                                                           |
| `consult`     | Agent           | Replaces the role's consultation list. `[]` disables consultation.                                                       |
| `run`         | Script          | Required nonempty array: executable followed by string arguments.                                                        |
| `stdin`       | Script          | String sent to the process, default empty.                                                                               |
| `timeout_ms`  | Script          | Integer `1`–`2147483647`, default `60000` (one minute).                                                                  |
| `human`       | Human           | Required object with `message` and optional `discuss`.                                                                   |

### Budgets

Use the same `budget` fields on the workflow, agents, nodes and processors.
Each limit lasts for one run, including retries, pauses and restarts.
Every applicable limit must allow the next operation.

```yaml
start: implement
budget: { tokens: 2000000, time: 2h, visits: 256, consultations: 30 }
agents:
  developer:
    model_profile: balanced
    budget: { tokens: 1200000, time: 1h30m }
nodes:
  implement:
    agent: developer
    prompt: implement.md
    budget: { visits: 5, consultations: 3 }
```

Only the workflow has a default limit: **256 visits in total**, even when you set only `tokens` or `time`.
Counts are positive integers. Omit other limits to collect statistics without setting a cap.

- **`visits`** counts entries into agent, script and human nodes and each processor invocation.
  An agent spends one visit per assignment across all sessions and worktrees.
  Reopening a decision, repairing a result and retrying interrupted work consume no additional visit.
- **`consultations`** counts accepted `consult` calls, including follow-ups, against the requester, its node and the workflow.
  The consultant spends time and tokens but no visit or consultation allowance.
- **`time`** counts active elapsed time, including tools and scripts. Use whole hours, minutes and seconds in order, such as `1h30m` or `45s`.
  Parallel work counts once. Pauses, human decisions, idle discussion and time when all active sessions await questions or permissions do not count.
  Script `timeout_ms` still terminates a stuck command independently.
- **`tokens`** counts weighted usage, including reasoning, compaction, repairs, consultations and helpers.
  The requester also pays for delegated work at the executing model's rates. The workflow counts that usage once.
  Agent totals can overlap, so use the workflow row for the total.

The plugin estimates weights from OpenCode's local model catalog, including context tiers.
When the selected provider lists no rates, the plugin looks up the matching OpenRouter catalog entry locally.
If a `-fast` model lacks its own rates, it uses twice the base rates.
If neither lookup succeeds, it uses weights of 1 for input and cache writes, 0.05 for cache reads and 5 for output and reasoning, before the speed adjustment.
Rates are saved on first use per model and run. These estimates do not measure your remaining subscription allowance.

**Exhaustion suspends work.** The engine checks before a new visit, consultation or model request.
An operation already in progress may exceed the limit. A successful final result still counts.
Agents see their remaining allowances and warnings at 75% and 90%.
Use `/choralym status` for cumulative usage and raw model statistics, or `/choralym history` for individual visits.

Choose `/choralym budget` to add an allowance, remove the exhausted limit for this run or leave the run suspended.
Extensions do not change the YAML. A live assignment keeps its session and occupies the working directory until you continue, pause or cancel.
After a server restart, extend the budget and [confirm the retry](#retrying-interrupted-work) for an interrupted assignment.

### Human nodes

`human.message` is a nonempty [template](#template-reference).
If the node accepts an incoming message, the plugin shows that message and its sender before the question.
With no routes, the node displays its final message and succeeds without opening a decision.
With routes, even a single choice needs a human response.

The plugin chooses the discussion agent in this order:

1. The explicit `human.discuss` agent.
1. The agent that originated the incoming transition, including through a continuing processor pipeline.
1. The only distinct agent among outgoing destinations, ignoring non-agent destinations.
1. If none is unique, use a standalone dialog.

The plugin reuses the role's persistent session or its most recent assignment session in the current worktree if available.
Otherwise it creates a discussion session. Set `persistent: true` to carry an initial discussion into later assignments.
To pass a specific answer independently of conversation history, use a route with `input: text`.

### Routes and outcomes

The short form `accept: publish` means `accept: { to: publish }`.
The key `accept` is the route ID. `publish` is the destination. `next` has no special meaning.

| Route field | Meaning                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `to`        | Required on ordinary routes. A node ID, `$success` or `$failure`. Processors can also use `$continue` or leave the target for the caller. |
| `label`     | Nonempty display text. Defaults to the route ID and never changes the ID returned by a producer.                                          |
| `input`     | Human routes only. `text` requires a nonblank answer. Without it, the choice takes no text.                                               |
| `outputs`   | Additional publications required only when this route is selected.                                                                        |
| `through`   | Ordered list of processors to run before reaching `to`, including before explicit outcomes.                                               |

| Declared routes | Agent or script                                                                       | Human                            |
| --------------- | ------------------------------------------------------------------------------------- | -------------------------------- |
| None or `{}`    | Publish node outputs, then succeed.                                                   | Display the message and succeed. |
| One             | Take it automatically if the result omits the route. An explicit ID must still match. | Wait for confirmation.           |
| Several         | Return exactly one declared route ID.                                                 | Wait for the user to select one. |

The engine combines node outputs with the selected route's outputs, validates them and publishes them before following the transition.
This also applies to an explicit `$failure` route. A script error or invalid result does not select a route named `failure`.
To handle an expected rejection in the graph, return a valid result choosing that route.

### Validation stages

| Stage                       | Checks                                                                                                                                 |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Editor                      | The exported JSON Schema describes the allowed structure and field types.                                                              |
| `/choralym validate <name>` | Check YAML, processors, graph, data flow, prompts, roles, profiles, presets, schemas and `initial` values.                             |
| New run                     | Repeat definition checks, initialize artifacts and validate required and present optional external inputs.                             |
| Execution                   | Resolve actual template values, create sessions, check model availability and permissions, run commands and validate selected results. |

From the repository root, export the editor schema with `nix develop -c npm run --silent schema > workflow.schema.json`.
Use `/choralym validate <name>` for checks that require the complete definition.
Validation does not run scripts, start model turns or guarantee that workspace files exist.

The graph must satisfy these rules:

- Every ordinary node is reachable from `start` and at least one reachable path can finish.
  Cycles are allowed. The engine checks [visit budgets](#budgets) before entering a node, including human nodes.
  Each processor application has its own visit count.
- Each required artifact must be available on **every** incoming path, including the first pass through a loop.
  An output on one branch alone cannot satisfy a required input after a join.
- Declare every artifact. Do not list the same input twice, even once as optional.
  The combined node and route outputs cannot repeat a target, including `draft` and `$response:draft` together.
- Messages must have a receiver. Processor overrides must bind all routes and leave a continuation.
  See [message delivery](#message-delivery) and [processors](#processors).

## Artifacts

Use an artifact when a result must survive later transitions or be available to multiple consumers.
For a single handoff, consider a [message](#message-delivery) instead.
The following fragment shows the forms accepted under `artifacts`:

```yaml
artifacts:
  draft: markdown
  count: { type: integer, location: inline, initial: 0 }
  plan: { schema: schemas/plan.ts, location: planning/plan.json }
  source: { type: text, location: workspace:README.md }
  published: { type: markdown, location: "workspace:" }
  development: worktree
```

| Field      | Meaning                                                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `type`     | Required unless `schema` supplies the default `json`. A bare type name abbreviates `{ type: ... }`.                             |
| `schema`   | Optional `.json` or `.ts` path relative to the workflow directory. Only valid for `json` or `yaml`.                             |
| `location` | Storage and path. Omitted means managed storage with a derived filename, except for `worktree`.                                 |
| `initial`  | A typed starting value, available on all paths. Only for inline or managed values, never `file`, `directory` or workspace data. |

### Types and encoding

| Type                           | File or captured response representation                                    | Default managed suffix     |
| ------------------------------ | --------------------------------------------------------------------------- | -------------------------- |
| `string`                       | Raw UTF-8 string, without JSON quotes                                       | `.json`                    |
| `text`, `markdown`             | Raw UTF-8 text                                                              | `.txt`, `.md` respectively |
| `boolean`, `number`, `integer` | JSON scalar of the declared type                                            | `.json`                    |
| `json`                         | JSON value                                                                  | `.json`                    |
| `yaml`                         | YAML decoded to a JSON-compatible value                                     | `.yaml`                    |
| `file`, `directory`            | Regular file or directory. No inline value, response capture or `initial`.  | No suffix                  |
| `worktree`                     | [Committed revision](#pass-a-commit). No `location`, `schema` or `initial`. | No file                    |

The default filename is the artifact name plus the suffix. For example, `draft: markdown` produces `draft.md`.
Inline metadata and `initial` use actual typed values. Write `initial: 0` for an integer, not `initial: "0"`.

### Storage and versions

| Location                          | What the binding holds                       | When the version advances                                                |
| --------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------ |
| `inline`                          | Value in the checkpoint                      | The JSON serialization changes.                                          |
| Omitted, `path` or `managed:path` | Path to an independent published copy        | The digest of file contents, file modes and directory structure changes. |
| `workspace:path`                  | Fixed path relative to the working directory | Every successful publication, even with identical contents.              |
| `"workspace:"`                    | Workspace path selected by the producer      | Every successful publication.                                            |

The first publication is version 1. Later publications of an unchanged inline or managed value keep the previous binding.
Workspace versions count publications, not edits made outside the workflow.
For a dynamic workspace output, return `{ "path": "relative/path" }` on first publication.
Later publications can reuse that path or supply a new one.

Managed paths cannot coincide or contain one another.
Workspace paths cannot pass through symlinks. Managed publications also reject symlinks and special files in the published tree.

### Initialization and resume

`initial` publishes the first version **once per new run**, before the start node.
It satisfies required inputs even when no producer has run.
It is not a fallback for invalid output or missing files.
Resume loads the saved binding, even if you have edited the definition since launch.

For the inline `count` above:

| Action                                            | Value | Version |
| ------------------------------------------------- | ----: | ------: |
| Start the run                                     |     0 |       1 |
| A node publishes `5`                              |     5 |       2 |
| Another node publishes `5` again                  |     5 |       2 |
| Pause, restart OpenCode and resume                |     5 |       2 |
| Publish `6`                                       |     6 |       3 |
| Start a separate run with the original definition |     0 |       1 |

### Workspace inputs

The engine infers external dependencies from the graph.

- A fixed workspace path that a node reads and no node or applied processor produces is an external input.
  If any consumer requires it, the file must exist and validate at startup, even if execution later takes another branch.
- With only optional consumers, an absent path is allowed. A present but invalid file still prevents startup.
  Creating a previously absent file later does not establish a binding by itself.
- If **any** route produces the artifact, an existing file cannot stand in for the producer on another path.
  To import an original before overwriting it, use separate input and output names. See [import a workspace file](#import-a-workspace-file).
- A dynamic workspace path has no initial source. A producer must bind it before a required read.

Workspace bindings point to live files in their source checkout. An edit there can change what a later step reads without changing the saved version.
Runs with named worktrees also save [snapshots for other checkouts](#pass-a-file). Resume does not reimport external inputs.

### Inputs, outputs and publication

1. **Prepare.** The engine exposes declared inputs and the possible output targets for this visit.
   Use `inputs: [plan]` to require `plan` or `inputs: ["plan?"]` to omit it from the input map when unbound.
   Other bindings carry forward without appearing in this step's inputs.
1. **Work.** The engine verifies managed inputs against their published digests and copies them into a per-visit working directory.
   Published copies and input-only copies are read-only. The engine checks input-only copies again before publication.
   Declare an artifact as both input and output to edit a copy of the previous version.
   An output alone does not request the old contents.
   Each agent has a stable symlink to its current working directory. Use the supplied paths instead of caching resolved targets.
1. **Select.** The selected route determines which additional outputs are required.
   Write ordinary file outputs to their supplied paths. Return inline values and dynamic paths as result metadata.
   Use [response capture](#response-capture) to publish text directly.
1. **Publish.** The engine validates all required outputs before replacing the bindings.
   Undeclared metadata is an error. A file written for an unselected route is not published by that route.
   If any output fails, the previous bindings remain current. Unpublished working files may remain on disk.

**Workspace writes take effect immediately**, including writes made before another output fails validation.
Publish managed data first and use a separate export step if the project should change only after approval.

### Artifact schemas

Use a JSON Schema file (draft 7, or set `$schema` for 2020-12) or a TypeScript module with a default Zod export.
For the `plan` declaration above, `schemas/plan.ts` could contain:

```ts
import { z } from "zod";

export default z.array(z.strictObject({ title: z.string().min(1) }));
```

JSON and YAML inputs are decoded before schema validation.
Zod checks can include asynchronous refinements. Transformations do not replace the submitted value.
The run saves JSON Schema source or a bundle of the TypeScript schema and its local imports.
Resume uses those saved schemas.

## Worktrees

Declare a `worktree` artifact once. It has two uses:

- `workspace: development` runs a step in the mutable `development` checkout.
- `inputs: [development]` supplies its last published commit. The step can inspect it from another checkout without changing its own files.

Workflows without a `worktree` declaration need no version control system.
With one or more declarations, the driver records the committed revision of the launch directory **once at startup**.
It creates each named checkout on first use from that same base, even after a restart or a branch change in the launch directory.
For a launch in a repository subdirectory, the Git driver opens the corresponding subdirectory in every checkout.
Local edits and untracked files stay in the original checkout unless you [pass them explicitly](#pass-a-file).

### Select a checkout

The full form is `workspace: { mode: write, worktree: $continue }`. Both fields are optional and show their defaults here.

| `workspace` value                      | Execution directory                                             | Mode     |
| -------------------------------------- | --------------------------------------------------------------- | -------- |
| Omitted, `$continue` or `write`        | Inherit the incoming checkout. Start in `$root`.                | `write`  |
| `read` or `none`                       | Inherit the incoming checkout.                                  | As given |
| `development`                          | Use the declared `development` worktree.                        | `write`  |
| `$root`                                | Return to the original launch directory, including local edits. | `write`  |
| `{ worktree: inspection, mode: read }` | Use `inspection` with [read access](#workspace-access).         | `read`   |

Use these forms on agents, scripts and their processor equivalents. Routes cannot override the checkout.
Human steps inherit it. A processor that switches checkouts passes the new selection on to the next step.
The names `read`, `write` and `none` are reserved for access modes.

Different agents can share a checkout. A persistent agent has a separate session in each checkout, including `$root`.
Consultations and discussions use the current checkout. The session picker and history identify the worktree.
Discovery, `${workflow_dir}`, run management and checkpoints stay with the original location. Steps still run sequentially.

### Pass a commit

Each named worktree starts **unpublished**. After a successful `write` step there, the driver publishes its current committed revision.
The first publication is version 1, even if the checkout still points at the base. An unchanged revision keeps its version.
Failed steps and `read` or `none` steps leave the previous binding alone. Never list a worktree under `outputs`.

The engine does not commit edits, merge branches or apply a revision on receipt.
Ask the agent to commit its work or run a command explicitly. A dirty checkout is allowed: other consumers see the last commit, not the edits.
Selecting that same checkout again gives the next step its live files, including uncommitted work.

For example, after a write in `development`, inspect its commit without checking it out:

```yaml
inspect:
  workspace: { worktree: inspection, mode: read }
  inputs: [development]
  run: [git, show, --stat, "${development.commit}"]
```

The required input must be published on every incoming path. Use `inputs: ["development?"]` if it may be absent.
The [complete Git example](examples/.opencode/choralym/workflows/worktrees/workflow.yaml) adds an explicit integration step after approval.

### Pass a file

Use `location: workspace:path` or a dynamic workspace path for files that must appear in another checkout.
In runs with named worktrees, each publication saves a snapshot as well as the live source path.
External inputs use `$root` as the source and startup as the publication time.

For example, publish `report: { type: text, location: workspace:out/report.txt }` in `development`.
An `inputs: [report]` step in `development` reads the live file. The same input in `inspection` or `$root` receives the saved bytes at `out/report.txt`.
Later edits to the source file do not change that snapshot.

**Preparation replaces the destination**, even for tracked files, local changes and read-only consumers.
It creates parent directories and replaces a directory as a whole, removing extra entries. Paths cannot traverse symlinks.
`workspace: none` rejects workspace file inputs and outputs. Use managed artifacts to avoid replacing project files.

### Worktree drivers

The default [Git driver](src/git.mjs) creates detached linked worktrees and retains the base and published commits under `refs/choralym/<run-id>/`.
For another VCS, register an executable in `choralym.yaml` alongside `model_profiles`.

```yaml
worktree_drivers:
  custom:
    directories: ["~/projects/example/**"]
    command: [node, /absolute/path/to/worktree-driver.mjs]
    instructions: Use full revision IDs when referring to commits.
```

The plugin matches directory globs against the canonical launch directory, expanding a leading `~/`.
One matching driver wins. Multiple matches fail startup. No match selects Git.
The checkpoint pins the selected command, driver name and optional assignment instructions.

The plugin runs the command in the launch directory with one extra argument: the operation name.
Read a single JSON object from stdin. Every request includes `version: 1`, `root`, `run_id`, `state_dir` and `name`.
`state_dir` is a private directory for this run's driver files. Write only the result to stdout. Report failures on stderr and exit nonzero.

| Operation       | Additional request fields                                                      | Result                                                                 |
| --------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `publish`       | `path` and saved `data`. The first call uses `name: "$root"` and `path: root`. | Nonempty revision object such as `{"commit":"<full hash>"}`.           |
| `get_or_create` | `base` plus the saved `path` and optional `data` on reopen.                    | `{"path":"/canonical/project/directory"}` with optional JSON `data`.   |
| `remove`        | The saved `path` and optional `data`.                                          | Exit successfully when the owned checkout is gone. No output required. |

Keep the revision object stable for an unchanged commit. The engine compares it as JSON data and passes it through to consumers.
`get_or_create` must reopen an existing checkout without resetting it, remount if necessary and return the same handle.
Report a missing or replaced saved checkout instead of silently recreating it. Only remove checkouts owned by this run.

### Worktree cleanup

Worktrees survive success, failure, cancellation, pauses and restarts. Inspect paths and revisions with `/choralym status`.
Once a run finishes, save any remaining work and use `/choralym cleanup` from the original location.
Confirm the listed paths. The bundled Git driver uses normal removal checks without forcing removal.
If removal stops, resolve the reported problem and run cleanup again. The checkpoint records each successful removal.
Cleanup keeps the history, saved artifact snapshots and revision descriptors. It never removes `$root`.

## Messages and templates

### Response capture

| Output               | Meaning                                                                           |
| -------------------- | --------------------------------------------------------------------------------- |
| `draft`              | The producer supplies the file, inline value or dynamic path.                     |
| `$response:draft`    | Capture the response body as `draft`, decoding it according to the artifact type. |
| `$response:$message` | Deliver the nonblank response body to the next node.                              |

The body comes from the agent's final Markdown without its control trailer, the script result's `message` field or the human's selected text response.
Capturing into a file requires a nonblank body. For structured data, return the encoded value without a Markdown fence.
`outputs: [$response:draft, $response:$message]` both saves the draft and forwards its contents.
Do not also supply a captured inline value in result metadata.

Human routes may publish only `$response:` outputs and only with `input: text`.
They can target managed or inline values or `$message`, never workspace files.
Node-level human outputs therefore require text on every route.

### Message delivery

| Receiver inputs         | Allowed incoming transitions                                                       |
| ----------------------- | ---------------------------------------------------------------------------------- |
| No message input        | No message.                                                                        |
| `inputs: [$message]`    | Every incoming path must supply a message. The start node has no incoming message. |
| `inputs: ["$message?"]` | Both with and without a message.                                                   |

An ordinary transition starts a new handoff, recording the logical sender, destination and route even without a message.
The previous message stops there unless a new response explicitly sends another.
An outcome such as `$success` cannot receive a message.
[Continuing processors](#messages-in-a-pipeline) can pass a message through without reading it.

The engine shows an incoming message before a human question, supplies it to an agent with the assignment or exposes it as `dialogue` to a script.
An untransformed human message enters an agent session as user text, with the task instructions in the model context.
Other assignments use workflow-generated messages. Use `inputs` for `$message`, not a `${message}` template.

### Template reference

Templates work in agent prompt files, script arguments including the executable, `stdin` and `human.message`.
Substitution happens once, verbatim. Values containing `${...}` are not expanded again.

| Reference                       | Availability and result                                                                                                                      |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `${workflow_dir}`               | Absolute definition directory.                                                                                                               |
| `${artifacts_dir}`              | Working artifact root for an agent or script. Unavailable in human messages.                                                                 |
| `${node.name}`, `${node.visit}` | Node or processor name and its one-based visit number.                                                                                       |
| `${sender.name}`                | Message author or transition origin: `User`, an agent ID or a step name. No sender at launch.                                                |
| `${count}`                      | Declared inline input. Strings are literal. Other values use JSON serialization.                                                             |
| `${plan.content}`               | Declared value input. Inline values render as above. File-backed values embed the UTF-8 source up to 1 MiB. Excludes `file` and `directory`. |
| `${plan.path}`                  | Managed path relative to the artifact root or absolute workspace path. Requires a non-inline input or output with a known path.              |
| `${development.commit}`         | Top-level field of a declared worktree input's revision. Git supplies `commit`. Other drivers can expose other field names.                  |

An unknown or incompatible reference fails definition loading.
A valid reference with no value fails when rendered, even when the input is optional.
Check the manifest for optional inputs. Use `${artifacts_dir}/${plan.path}` for an absolute **managed** path.
When invoking a shell explicitly, pass untrusted text as a separate argument or through `stdin` rather than interpolating it into shell code.

## Agents

### Agent definitions

Use an existing [OpenCode agent](https://opencode.ai/docs/agents) by ID or place Markdown files under `agents/` beside `workflow.yaml`.
OpenCode supplies visible global, project and built-in agents.
A bundled agent is private to the run and shadows a same-named native agent, including its plugin settings.
For example, `agents/author.md`:

```md
---
description: Writes release notes.
mode: all
model: openai/gpt-6-luna-fast#low
---

Write short release notes based on the supplied changes.
```

The Markdown body is the agent's system prompt. The node's `prompt` is a separate task file.
Agent IDs can contain subdirectories. They must be nonempty and cannot use `Object.prototype` names or the private `wf_<UUID>_` namespace.
Bundled frontmatter accepts these fields:

| Field         | Meaning                                                                                            |
| ------------- | -------------------------------------------------------------------------------------------------- |
| `name`        | Defaults to the path relative to `agents/` without `.md`. Each bundled ID must be unique.          |
| `description` | Short role description for selection and tool catalogs.                                            |
| `mode`        | `primary` (default) for workflow participation, `subagent` for delegation only, `all` for both.    |
| `model`       | `provider/model#variant` or an object with `providerID`, `model` and optional `variant`.           |
| `color`       | Six-digit hex color such as `"#CBA6F7"`.                                                           |
| `steps`       | Positive integer limiting native agent steps. Independent of graph visits and result repairs.      |
| `hidden`      | Boolean. A hidden bundled agent can participate directly but is unavailable as a delegated helper. |
| `disabled`    | Boolean. A disabled definition cannot be selected.                                                 |
| `request`     | Optional `headers` map of strings and `body` map of JSON values for the model request.             |
| `permissions` | Ordered list of workflow rules, applied before presets and inline rules.                           |

### Agent settings

Set `agents.<id>` in `choralym.yaml` for global defaults or in `workflow.yaml` for one workflow.
A workflow entry **replaces the whole global entry** for that ID. A bundled agent takes settings only from the workflow.
These settings configure an existing agent. They do not define its system prompt or create a missing role.

| Field                 | Default                | Effect                                                                                            |
| --------------------- | ---------------------- | ------------------------------------------------------------------------------------------------- |
| `model_profile`       | Agent's model          | Select a named plugin profile.                                                                    |
| `budget`              | No agent limit         | Set [limits](#budgets) for this participant across the run.                                       |
| `persistent`          | `false`                | Reuse the participant's session across visits and consultations in the same run and worktree.     |
| `interactive`         | `false`                | Permit the `question` tool during assignments. Independent of human nodes and permission prompts. |
| `tab`                 | Value of `interactive` | Open a background tab on first use after the first focused participant.                           |
| `global_instructions` | `false`                | Include global OpenCode `AGENTS.md` and `~/.claude/CLAUDE.md` instructions.                       |
| `local_instructions`  | `true`                 | Include project `AGENTS.md` and `CLAUDE.md`, including nested discovery.                          |
| `consult`             | `[]`                   | Participant IDs the agent can ask for advice.                                                     |
| `permissions`         | No added rules         | Optional `preset` and `rules`. See [permission rules](#permission-rules).                         |

Instruction settings apply to model context, including instruction updates and compaction.
They do not restrict file access or erase information already in conversation history.

### Model selection

Define `model_profiles` in `choralym.yaml`. Values use `provider/model` or `provider/model#variant`.
Fast models have their own catalog IDs.
An explicit `model_profile` wins over the agent's model. An unknown profile is an error.
Graph agents, discussion agents and consultants need a model or profile. A delegated helper can inherit the parent's model.

Agents and helpers in the same workflow can use different providers.
OpenCode handles authentication and routing for each provider. Usage may incur charges under your provider's plan.
When creating a session, Choralym checks that OpenCode has enabled the selected model and lists the requested variant.
Even an initial discussion needs a valid session, though opening it sends no prompt.

### Assignment and response

By default, each assignment visit gets a fresh session. The plugin archives one-shot assignments after use.
A persistent role keeps its conversation within the run and checkout, including earlier discussion.
Chat during an assignment steers the active task. Between tasks, chat is read-only and cannot approve a transition.

The model receives the task, workspace access, inputs, possible output paths and route contract.
For a simple text response with no routing choice or metadata, reply in ordinary Markdown.
When choosing among routes, returning inline values or supplying dynamic paths, finish with one fenced `workflow` block.
For example, if `revise` declares inline `count` and `$response:$message`:

````markdown
Please correct the error in the third example.

```workflow
{"route":"revise","outputs":{"count":3}}
```
````

Only `route` and `outputs` are recognized in the trailer.
The text above it is the body. The trailer must be last and is excluded from captured artifacts and messages.
The TUI can display a route-only trailer as a transition label.

### Result repair

Invalid agent results can trigger up to `retries` additional turns in the **same visit and session**.
For a malformed trailer or invalid route with a usable body, the engine preserves the body and requests only corrected metadata with tools disabled.
For publication errors, the agent can repair the result in its existing working directory.
The visit records validation warnings. Exhausting the repair budget fails the run.
This budget does not retry failed scripts, connection errors or interrupted assignments.

### Consultation and delegation

| Feature        | `consult`                                                    | `subagent`                                                    |
| -------------- | ------------------------------------------------------------ | ------------------------------------------------------------- |
| Purpose        | Ask a workflow participant for advice.                       | Assign work to a native child session.                        |
| Eligible roles | `primary` or `all`, named in the requester's `consult` list. | Visible `subagent` or `all` helpers allowed by policy.        |
| History        | Reuse a persistent session or start fresh per call.          | Follow up with the same helper under the same parent.         |
| Tools          | Read-only, subject to both participants' restrictions.       | Subject to both the invoking node and helper restrictions.    |
| Result         | The caller receives a Markdown reply directly.               | The engine waits for reports and the parent's final response. |

#### Consultation

An agent calls `consult({ agent: "architect", message: "Why did we choose a shared cache?" })`.
The plugin supplies the requester's identity, node and visit number.
The reply does not advance the graph, publish artifacts or send a `$message`.
The consultant needs no node of its own.

An agent node or processor's `consult` list replaces the inherited list. `[]` disables the tool.
Self-consultation is invalid. The `consult` permission can further restrict targets by agent ID.
Calls to the same consultant within an assignment run in order, even after a failed call.
An error returns to the requester, which can retry or continue. Pausing interrupts active work and discards queued requests.

The consultant can inspect the requester's managed working directory, including unpublished changes, and normally the project.
Only `read`, `glob` and `grep` are available, subject to both participants' workflow rules and native permissions.
With `workspace: none`, only `read` inside the working artifact directory is available.
Consultants cannot ask questions, delegate or make further consultations.

#### Delegation

Use `subagent` rules with public agent IDs. To allow only `reviewer`, deny `subagent` for `*` and then allow it for `reviewer`.
Bundled helpers shadow native ones. Native OpenCode rules still see the actual internal IDs.
A native denial for the original `reviewer` does not name its private replacement. A wildcard can match both.

The plugin selects the helper's configured model or inherits the invoking agent's model, overriding any caller-supplied model.
Helpers inherit instruction settings unless explicitly configured.
They cannot ask questions, consult or delegate further.

## Scripts

### Execution environment

`run` is an argument array. The engine substitutes templates and launches the executable directly.
There is no implicit shell, word splitting, glob expansion or automatic newline on `stdin`.
The process inherits the server environment and receives two additional variables pointing to files:

| Variable           | Direction       | Purpose                                                     |
| ------------------ | --------------- | ----------------------------------------------------------- |
| `WORKFLOW_CONTEXT` | Read            | JSON description of this visit and its data.                |
| `WORKFLOW_RESULT`  | Write if needed | JSON result with routing, response text or output metadata. |

The working directory is the selected checkout for `write` and `read`, or the working artifact directory for `none`.
Use the absolute paths from the manifest. For example, to turn a JSON `plan` input into a managed `report` file:

```js
import { readFileSync, writeFileSync } from "node:fs";

const { inputs, outputs } = JSON.parse(
  readFileSync(process.env.WORKFLOW_CONTEXT, "utf8"),
);
const plan = JSON.parse(readFileSync(inputs.plan.path, "utf8"));
writeFileSync(outputs.report.path, plan.map((item) => item.title).join("\n"));
```

### Context version 1

| JSON field      | Contents                                                                                                                    |
| --------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `version`       | `1`.                                                                                                                        |
| `workflow`      | Qualified `name`, `run_id` and absolute definition `directory`.                                                             |
| `node`          | `name`, one-based `visit`, execution record `id` and `attempt` (currently `1` for scripts).                                 |
| `processor`     | Only in a processor: `name` and zero-based `index` within its pipeline.                                                     |
| `workspace`     | `access` and, unless access is `none`, the working directory `path`. Worktree runs also supply `worktree` and `driver`.     |
| `artifacts_dir` | Absolute working artifact root for this visit.                                                                              |
| `inputs`        | Map of bound, declared artifact inputs. Missing optional inputs are absent.                                                 |
| `outputs`       | Map of possible artifact targets across all routes, including captures. The chosen route determines what must be published. |
| `handoff`       | When present: transition `id`, `from`, logical `to` and optional `route`.                                                   |
| `dialogue`      | When received: message `id`, `sender`, `text` and optional `transformedBy` list.                                            |

Each artifact entry has `type` and, if declared, `schema`. Inputs include `version`.
Inline inputs carry `value`. Filesystem entries carry absolute `path` values when known.
Worktree inputs carry `driver` and `revision`, for example `inputs.development.revision.commit`, without the producer's directory.
A new dynamic workspace output has no path yet.
`$message` is delivered through `dialogue`, not `inputs`.
Participants in `from`, `to`, `sender` and `transformedBy` have `node` and `visit`, plus `agent` for an agent or `human: true` for a human.

### Script result

Exit with status zero after writing the required files.
If no route selection, message or output metadata is needed, omit the result file.
Otherwise write one JSON object to `WORKFLOW_RESULT`. For example:

```json
{
  "route": "ready",
  "message": "The document is ready.",
  "outputs": { "count": 3, "published": { "path": "docs/approved.md" } }
}
```

- `route` is a declared route ID. It is required for multiple routes.
- `message` is the body for `$response:` captures. Printing to stdout does not set it.
- `outputs` maps inline names to typed values and dynamic workspace names to relative paths in `{ "path": "..." }` objects.
  The script must create the actual workspace files. Do not return path metadata for fixed or managed outputs.

Unknown result fields, invalid JSON, a nonzero exit, a timeout or a missing required output fail the step.
Timeout and explicit interruption stop the script's process group.
Successful history retains the last 4096 characters of stdout and stderr separately.
An interrupted script [retries from the beginning](#retrying-interrupted-work).

## Processors

Use `through` to run a check or transformation between a producer and its destination.
A processor uses the same agent, script or human syntax as a node, but declares routes for its callers to bind.
Only ordinary nodes can be named directly as destinations.

### Binding a pipeline

These fragments come from the [headline example](examples/.opencode/choralym/workflows/headline/workflow.yaml).
The processor declares a continuation and leaves the rejection target to its caller:

```yaml
processors:
  measure:
    run: [node, "${workflow_dir}/measure.mjs"]
    inputs: [headline]
    routes:
      valid: $continue
      shorten:
        outputs: [$response:$message]
```

The `draft` node binds `shorten` to another visit to `draft`:

```yaml
routes:
  ready:
    to: review
    through:
      - use: measure
        routes: { shorten: draft }
```

```mermaid
flowchart LR
    Draft[draft] -->|ready: publish headline| Measure{measure}
    Measure -->|valid: continue| Review[review]
    Measure -->|shorten: send feedback| Draft
```

`measure` reads the published headline.
On `valid`, `review` sees `draft` as the transition origin.
On `shorten`, `draft` receives feedback from `measure` and must accept `$message`.
Since the first visit has no feedback, the example uses `"$message?"`.

### Continuation and redirection

- `through: [normalize, measure]` runs two processors in order.
  Use `{ use: measure, routes: { shorten: draft } }` to bind or replace destinations for a particular application.
  Overrides preserve labels, declared outputs, human input requirements and nested pipelines.
- A processor route with no `to`, including `shorten: null`, needs a binding.
  Every application must bind all routes, override only known IDs and leave at least one `$continue` destination.
- `$continue` is valid only in processors. It advances to the next processor and finally to the enclosing destination.
  This also works for a pipeline leading to `$success` or `$failure`.
- Processor routes can have their own `through` lists.
  For `A → [B, C] → D`, if `B` continues through `[X, Y]`, the order is `A → B → X → Y → C → D`.
  Recursive processor expansion is invalid.
- A route to an ordinary node starts a new handoff and leaves the enclosing pipeline.
  An explicit outcome ends the run after that route's own processors.
  A failing processor does not roll back publications from earlier steps.

### Messages in a pipeline

`$continue` preserves the logical handoff and passes an existing message through, even if the processor does not declare it.
Only processors with `$message` or `"$message?"` as an input can read the message through the execution interface.
On a continuation, `$response:$message` replaces the body and appends the processor to `transformedBy` while preserving original authorship.
If no message existed, the processor becomes its author.

## Permissions and isolation

### Workspace access

| Mode    | Declared workspace artifacts | Direct agent tools                                                                 | Script working directory   |
| ------- | ---------------------------- | ---------------------------------------------------------------------------------- | -------------------------- |
| `write` | Inputs and outputs           | Direct edits in the selected project directory and to managed outputs              | Selected checkout          |
| `read`  | Inputs only                  | Direct edits only to managed outputs                                               | Selected checkout          |
| `none`  | Neither                      | Also restricts direct reads to working artifacts and disables shell, glob and grep | Working artifact directory |

These modes constrain the graph and agent tool checks. **They are not a filesystem sandbox.**
A permitted shell command can do more than the direct edit tool. Scripts do not run through agent permission checks.
`workspace: none` changes a script's working directory and omits the workspace path from its context. It does not revoke OS access.

### Artifact protection

Declaring a workspace file or directory protects it during every agent and script visit, including processors that do not list it as an input.
Only an output on the node or its selected route authorizes changes.
Two fixed names for the same path share authorization. For nested declarations the most specific path wins:
writing `docs/` does not authorize changing a separately declared `docs/spec.md`, and writing the spec does not authorize changing its siblings.
Dynamic paths become protected after publication. A new dynamic destination cannot overlap an existing artifact path.

Direct editing tools can target any potential output until the route is known, subject to the ordinary permission rules.
The same restrictions apply to delegated helpers. Consultants remain read-only.
Direct edits cannot target other checkouts, checkpoints, published versions or undeclared files in the working artifact directory.
Use the supplied paths. Direct edits reject symlink traversal and files with multiple hard links.

After [transferring inputs](#pass-a-file), the engine records the state of protected paths in the selected checkout.
It checks contents, modes, directory entries and missing paths before publishing, including outputs on routes that were not taken.
It scans declared directories recursively, not whole worktrees. An interrupted visit retains its baseline across retries.
A mismatch fails the run without publishing the visit's outputs or undoing filesystem changes.
Inspect the reported paths before starting another run.

These checks detect changes left behind by tools or scripts, including concurrent edits by another user.
They do not detect changes reverted before inspection, protect unrelated files against shell commands or verify Git history.

### Permission rules

OpenCode and the workflow evaluate separate [permission rules](https://opencode.ai/docs/permissions).
The more restrictive decision wins: `deny` beats `ask`, and `ask` beats `allow`.
For example, allowing `read` in a workflow preserves native approval prompts for environment files.
An `ask` can prompt even when the agent is not interactive.

Each rule requires `action`, `resource` and `effect`. Define a preset as a name with a `rules` list.
An agent or agent node can specify `permissions.preset`, `permissions.rules` or both.

```yaml
permission_presets:
  researcher:
    rules:
      - { action: "*", resource: "*", effect: deny }
      - { action: read, resource: "*", effect: allow }
      - { action: glob, resource: "*", effect: allow }
      - { action: grep, resource: "*", effect: allow }
      - { action: "docs_*", resource: "*", effect: allow }
      - { action: subagent, resource: explore, effect: allow }
agents:
  author:
    model_profile: balanced
    persistent: true
    permissions:
      preset: writer
      rules:
        - { action: websearch, resource: "*", effect: deny }
nodes:
  investigate:
    agent: author
    prompt: investigate.md
    permissions:
      preset: researcher
      rules:
        - { action: webfetch, resource: "*", effect: ask }
    routes: { next: draft }
  draft:
    agent: author
    prompt: draft.md
    permissions:
      rules:
        - { action: edit, resource: "*", effect: deny }
        - { action: edit, resource: "docs/*.md", effect: allow }
start: investigate
```

This definition uses the `writer` preset from [installation](#installation), an `author` agent and two prompt files.
`investigate` starts fresh from `researcher` and asks before fetching a URL.
`draft` inherits `writer` and the role's `websearch` denial, then limits edits to Markdown files under `docs/`.
Both tasks share a conversation. They do not share the same effective tool list.

### Rule precedence

1. A preset in `workflow.yaml` replaces a same-named preset in `choralym.yaml`. Other global presets remain available.
   Presets cannot inherit from each other. An unknown preset is a definition error.
1. Start with the bundled agent's Markdown rules, if any. Native agents retain their native OpenCode rules.
1. Append the agent's preset and then its inline rules.
1. Append node rules last. If the node selects a preset, replace the agent's preset and inline rules with the node preset and rules.
   Keep the bundled Markdown rules at the beginning.
1. Within the resulting workflow list, the **last matching rule wins**. No match adds no restriction.
   Combine this decision with OpenCode's decision and the restrictions for the current task.

### Matching actions and resources

- `action` and `resource` match the whole value. `*` matches any number of characters including `/`, and `?` matches one.
  A shell pattern ending in a space and `*` also matches the bare command. For example, `git status *` matches `git status`.
  For `read`, `edit` and `external_directory`, a leading `~` or `$HOME` expands to the home directory.
- Use `edit` for `patch`, `write` and `edit`. Use `<server>_<tool>` for MCP tools.
  Rules can name tools that are not installed. Run `/choralym tools` for the registry and resource hints.
- A call must pass for every checked resource.
  Resource types include paths for `read` and `edit`, commands for `shell`, URLs for `webfetch`, queries for `websearch` and agent IDs for `consult` and `subagent`.
  `glob` and `grep` match their search patterns. Tools without a resource use `*`.
- Only an explicit `external_directory` action restricts external access beyond native rules.
  `interactive` controls `question`. Wildcards skip it and an explicit `question` rule is invalid.
- Fully denied tools are hidden. A tool with possible resource exceptions can remain visible until the concrete call is checked.
  Denying every tool from an MCP server also removes its instructions.
  Denying `execute` exposes permitted Code Mode tools directly. Nested tool calls still follow the rules.

Between assignments the role's policy applies with only `read`, `glob` and `grep` available.
The current waiting discussion can also use `present_decision`.
If a preset denies all tools, explicitly allow `present_decision` or `consult` where needed.
Eligibility still depends on the session's role, current task and pending decision.

## Persistence and recovery

### Workspace identity

The plugin keys a workspace by the SHA-256 hash of the **canonical working directory path**.
Only runs declaring [worktrees](#worktrees) capture a base revision. Switching the execution checkout does not change run identity.
OpenCode supplies the project root for definition discovery.

| Change                                      | Effect                                                                                       |
| ------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Reopen the same directory through a symlink | The canonical path identifies the same runs.                                                 |
| Switch branches in place                    | The same runs remain visible. Workspace files and scripts can now differ.                    |
| Open a subdirectory or another worktree     | Different path, separate runs and execution lock, even if the same definition is discovered. |
| Move the project                            | The new path does not discover the old checkpoints.                                          |

The Linux execution lock is scoped to the user and canonical directory.
It releases when the owning process exits. It cannot prevent another program or a run rooted in another directory from editing the same files.

### Checkpoint contents

The default state directory is `~/.local/state`. Set `XDG_STATE_HOME` to use another location.

```text
$XDG_STATE_HOME/choralym/<directory-hash>/<run-id>/
├── checkpoint.json
├── worktrees/         # Driver state and run-owned checkouts, when used
└── artifacts/
    ├── visits/       # Per-visit working files and script manifests
    ├── working/      # Links to current working copies
    └── published/    # Managed versions and cross-worktree file snapshots
```

Use `/choralym status` for the actual paths.
Each checkpoint records the loaded definition, current node, visit counts, history, session IDs, artifact bindings, handoff, pending decision or interrupted work and outcome.
OpenCode stores the conversations. The plugin replaces each checkpoint atomically and assigns a fresh revision to reject stale replies.

| Saved with the run                                                           | Read again as work proceeds                                             |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Name, definition directory, expanded graph, prompts and bundled agents       | Scripts under `${workflow_dir}`, other executables and files they read  |
| Resolved workflow policies, selected models and instruction flags            | Native permissions, credentials, available models and instruction files |
| Schema source or bundle, inline values, managed bindings and workspace paths | Actual workspace file contents                                          |
| Pending human question, prior visits and session IDs                         | OpenCode conversation history for those sessions                        |

Use `/choralym new` to pick up a revised graph, prompt, schema or `initial` value.
Editing a script can affect an existing run. Workspace files stay live in the source checkout even when other checkouts receive snapshots.

### Retrying interrupted work

Closing a client leaves the run on the server if the server stays up.
After a server restart, open the same directory, run `/choralym` and inspect `/choralym status` or `/choralym history`.
The server does not automatically repeat an unfinished assignment.

| Last saved point         | `/choralym resume`                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Decision                 | Reopen the saved question and discussion session. Do not rerun its producer.                                                               |
| Between steps            | Start the next step from the checkpoint.                                                                                                   |
| Script in progress       | Ask before restarting the command with a new record and fresh working artifacts. The graph visit number stays the same.                    |
| Agent in progress        | Ask before recovering the same visit, session and working files. Reuse an identifiable completed response or retry the interrupted prompt. |
| Consultation in progress | Stop unfinished consultant work during recovery. The requesting assignment owns the retry.                                                 |

**Before retrying**, check whether the previous process is still running and what it already changed.
A crash can occur after an external side effect but before the next checkpoint.
The engine cannot guarantee exactly-once execution. Decline the retry to leave the checkpoint in place.
If repeating the step would be unsafe, cancel the run and reconcile the workspace before starting another.

## Cookbook

### Collect a request and revise a draft

Use an [author agent](#agent-definitions) and a `draft.md` prompt containing `Write a proposal based on our discussion and the latest request.`
This workflow carries discussion history in the author session, keeps the proposal as a managed artifact and sends requested changes as one-hop feedback.

```yaml
start: request
artifacts:
  proposal: markdown
agents:
  author:
    model_profile: balanced
    persistent: true
nodes:
  request:
    human:
      message: What should the proposal cover?
    routes:
      submit: { input: text, outputs: [$response:$message], to: draft }
      cancel: $failure
  draft:
    agent: author
    workspace: read
    prompt: draft.md
    inputs: [$message]
    outputs: [$response:proposal]
    routes: { next: approve }
  approve:
    inputs: [proposal]
    human:
      message: "${proposal.content}"
      discuss: author
    routes:
      accept: { label: Approve, to: $success }
      reject: $failure
      revise:
        label: Request revision
        input: text
        to: draft
        outputs: [$response:$message]
```

Both `submit` and `revise` supply `$message`, so `draft` can require it.
For a request that several agents need to read, capture it in a named artifact instead, as in [headline](examples/.opencode/choralym/workflows/headline/workflow.yaml).

### Import a workspace file

This complete definition reads `README.md` from the launch directory and publishes a managed copy.
The script uses `stdin` for the file contents and needs no shell.

```yaml
start: snapshot
artifacts:
  source: { type: markdown, location: workspace:README.md }
  original: markdown
nodes:
  snapshot:
    workspace: read
    inputs: [source]
    run:
      - node
      - -e
      - |
        const fs = require("node:fs");
        const { outputs } = JSON.parse(fs.readFileSync(process.env.WORKFLOW_CONTEXT, "utf8"));
        fs.writeFileSync(outputs.original.path, fs.readFileSync(0));
    stdin: "${source.content}"
    outputs: [original]
```

For files larger than the [template limit](#template-reference), copy `inputs.source.path` to `outputs.original.path` directly instead of embedding the contents.
To overwrite `README.md` later, declare a separate workspace output in `artifacts` at the same path.
The managed `original` retains the imported contents.

### Maintain a counter

This complete workflow increments an inline integer until you choose **Finish**.
The script reads a typed value from `inputs` and returns the new value as metadata.
Pausing at `review` keeps the counter. A new run starts at zero.

```yaml
start: increment
artifacts:
  count: { type: integer, location: inline, initial: 0 }
nodes:
  increment:
    inputs: [count]
    outputs: [count]
    run:
      - node
      - -e
      - |
        const fs = require("node:fs");
        const { inputs } = JSON.parse(fs.readFileSync(process.env.WORKFLOW_CONTEXT, "utf8"));
        const count = inputs.count.value + 1;
        fs.writeFileSync(process.env.WORKFLOW_RESULT, JSON.stringify({ outputs: { count } }));
    routes: { next: review }
  review:
    inputs: [count]
    human: { message: "Count: ${count}" }
    routes:
      again: { label: Increment, to: increment }
      finish: { label: Finish, to: $success }
```

### Check a draft before review

Use the [measurement pipeline](#binding-a-pipeline) and [measure.mjs](examples/.opencode/choralym/workflows/headline/measure.mjs) to check a headline before the reader sees it.
The script chooses `valid` for one nonempty line of at most 80 characters.
For an invalid headline, it exits successfully with `route: "shorten"` and a feedback message.
That distinction lets the writer revise the draft instead of terminating the run on a script error.

### Ask another participant for advice

In this fragment, the developer can consult the architect during `implement`, either participant during `fix` and neither during `finalize`.
Supply the three agents and prompt files in your definition.

```yaml
agents:
  architect: { persistent: true }
  developer: { consult: [architect] }
nodes:
  implement:
    agent: developer
    prompt: implement.md
    routes: { next: fix }
  fix:
    agent: developer
    prompt: fix.md
    consult: [architect, reviewer]
    routes: { next: finalize }
  finalize:
    agent: developer
    prompt: finalize.md
    consult: []
start: implement
```

For a complete example with a deny-by-default preset, see the reader and writer in [headline](examples/.opencode/choralym/workflows/headline/workflow.yaml).

## Troubleshooting

| Symptom                                      | What to check                                                                                                                  |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `/choralym` shows an old run                 | It prefers unfinished runs. Use `/choralym new <name>` for a fresh definition or `/choralym list` to inspect all runs.         |
| Missing or unexpected definition             | Check the launch directory, `workflow.yaml` filename, project boundary and [scope](#workflow-locations). Try a qualified name. |
| A run disappeared after changing directories | Return to the original canonical working directory and check `XDG_STATE_HOME`.                                                 |
| `Workflow ... is already running`            | Open the executing run and pause it there before starting or resuming another.                                                 |
| A decision disappeared or a reply was stale  | Open the owning run and use `/choralym resume` to show the current checkpoint's form.                                          |
| Validation succeeds but launch fails         | Check external inputs, model availability, provider credentials and server-side executable paths.                              |
| `Artifact ... may be unavailable`            | Check every branch and first loop pass. Make the input optional, supply `initial` or produce it on every required path.        |
| `Missing workflow value`                     | Check optional inputs, missing senders at launch and unbound dynamic paths. Read optional data from the manifest.              |
| An output is missing or invalid              | Check the route, path, type, schema and response capture. Inspect `/choralym history` for repair warnings.                     |
| A script prints a result but routing fails   | Write JSON to `WORKFLOW_RESULT`. Stdout and stderr are diagnostic streams.                                                     |
| A tool is missing or denied                  | Check `/choralym tools`, role mode, task type, `workspace`, node preset, rule order and native permissions.                    |
| `Budget exhausted`                           | Inspect `/choralym status` and `/choralym history`. Use `/choralym budget` to extend or `/choralym cancel` to stop.            |
| An interrupted step may have changed files   | Inspect the workspace and processes before confirming a [retry](#retrying-interrupted-work).                                   |

## Development

Run `nix develop` in the checkout, or run `direnv allow` once to load the shell through [`.envrc`](.envrc).
The development shell includes interactive Bash so command-line editing works under direnv.
The shell links `node_modules` to the dependencies that Nix builds from `package-lock.json`. The link points to a read-only directory.
To update dependencies, unlink the generated symlink, run `npm install --package-lock-only --ignore-scripts` with the desired package arguments inside the shell, then re-enter it.

| Command                       | Purpose                                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `nix run .#format`            | Format tracked source, scripts, examples and configuration.                                                  |
| `nix run .#format -- --check` | Check formatting without editing files.                                                                      |
| `nix run .#lint`              | Run TypeScript, type-aware ESLint, language linters, spelling checks and secret scans. Use a full Git clone. |
| `nix run .#test`              | Run offline tests against the checkout.                                                                      |
| `nix run .#integration`       | Exercise the checkout in an isolated OpenCode terminal.                                                      |
| `nix build`                   | Build the runtime plugin and run its offline tests.                                                          |
| `nix build .#npm`             | Build the npm tarball. `result` points to the archive.                                                       |
| `nix flake check`             | Validate the flake, test the Nix build and exercise the installed npm tarball in OpenCode.                   |

[GitHub Actions](.github/workflows/ci.yml) runs `format`, `lint` and `test` independently on pull requests to `main`.
The [Publish workflow](.github/workflows/publish.yml) calls the same checks on pushes to `main`.
The `test` job runs `nix flake check`, including an offline npm installation in a clean consumer project.
None of the checks requires model credentials.

### Publish to npm

The committed `package.json` sets the version for both npm and Nix. Use stable `0.x.y` versions.
To release a fix, run `nix develop -c npm version patch --no-git-tag-version` from a clean checkout.
Use `minor` instead of `patch` for a feature or breaking change.
Review and commit both `package.json` and `package-lock.json`, then merge the change into `main`.

On a push to `main`, CI compares the version before and after the entire push.
An unchanged version skips publication. A decrease fails the check.
When the version increases and all checks pass, the publishing job downloads the tested tarball and publishes it with npm provenance.
Only that job can request a GitHub OIDC token.

For a transient failure, rerun the failed job for the original commit.
If the artifact has expired, **Actions → Publish → Run workflow** on `main` checks and publishes the current version even without a bump.
Use this only for an unpublished version. npm versions are immutable.

#### One-time registry setup

1. In GitHub, create the `npm` environment and restrict deployments to the `main` branch.

1. For the first release, sign in to npm with two-factor authentication and check out the reviewed `main` commit.
   Run `nix flake check`, then publish the same archive from the repository root:

   ```bash
   archive=$(nix build .#npm --no-link --print-out-paths)
   npm publish "$archive" --ignore-scripts --access public
   ```

1. When you are ready for the next release, open **Settings → Trusted publishing** for `choralym` on npmjs.com.
   Add GitHub Actions with owner `rudenkornk`, repository `choralym`, workflow filename `publish.yml` and environment `npm`.
   Allow direct `npm publish`. The first successful CI publish must occur within two days of creating the trust configuration.

1. After verifying [trusted publishing](https://docs.npmjs.com/trusted-publishers/), select **Require two-factor authentication and disallow tokens** for package publishing.

### Source map

| Responsibility                          | Files                                                                                                              |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Discovery, schema and graph checks      | [definition.ts](src/definition.ts), [types.ts](src/types.ts), [graph.ts](src/graph.ts)                             |
| Transitions, scheduling and checkpoints | [engine.ts](src/engine.ts), [runner.ts](src/runner.ts), [store.ts](src/store.ts)                                   |
| Accounting and budget suspension        | [usage.ts](src/usage.ts), [meter.ts](src/meter.ts), [budget.ts](src/budget.ts), [statistics.ts](src/statistics.ts) |
| Data, templates and scripts             | [artifacts.ts](src/artifacts.ts), [context.ts](src/context.ts), [actions.ts](src/actions.ts)                       |
| Worktree lifecycle and Git driver       | [worktrees.ts](src/worktrees.ts), [git.mjs](src/git.mjs)                                                           |
| Assignments and conversations           | [agent.ts](src/agent.ts), [sessions.ts](src/sessions.ts), [reply.ts](src/reply.ts)                                 |
| Consultation and delegation             | [consult.ts](src/consult.ts), [delegation.ts](src/delegation.ts)                                                   |
| Role and model resolution               | [roles.ts](src/roles.ts), [registry.ts](src/registry.ts)                                                           |
| Permissions and instructions            | [permissions.ts](src/permissions.ts), [instructions.ts](src/instructions.ts)                                       |
| Server and protocol                     | [index.ts](src/index.ts), [rpc.ts](src/rpc.ts)                                                                     |
| Terminal                                | [tui.ts](src/tui.ts), [view.tsx](src/view.tsx), [navigation.ts](src/navigation.ts), [approval.ts](src/approval.ts) |

### Tests

Pass Node test options after `--`, for example `nix run .#test -- --test-name-pattern worktree`.
The local integration command requires unprivileged user and network namespaces. The flake check uses the Nix sandbox instead.
Set `OPENCODE_BIN` to test a specific OpenCode executable locally.
The suite runs the plugin with an isolated home, a loopback-only network and a scripted provider.

### Session probe

The separate probe checks native session isolation and recall in OpenCode 2.4.1.
It uses your ChatGPT subscription for three short turns, with one retry for malformed result formatting per turn.
From this directory, launch a disposable project with `jq`:

```bash
project=$(mktemp -d)
jq -n --arg plugin "$PWD/probe" '{plugins: [$plugin]}' > "$project/opencode.json"
opencode "$project"
```

Run `/choralym-probe`. Astra Fast receives a random marker and returns it in a JSON block.
Cancel at the confirmation to stop, or confirm to test isolation.
Luna Fast must report no marker, then Astra must recall the original value without seeing it in the new prompt.
The probe denies tool calls and removes its sessions after completion or cancellation.
Unlike workflow decisions, its pending confirmation lives in memory. Closing the client or reloading the plugin during confirmation can leave a test session behind.

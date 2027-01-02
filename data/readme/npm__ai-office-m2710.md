<div align="center">

<img src="docs/assets/banner.svg" width="100%" alt="AI-OFFICE: done means the tests pass">

[![CI](https://img.shields.io/github/actions/workflow/status/SOCRAMbt/AI-OFFICE/ci.yml?style=for-the-badge&label=CI)](https://github.com/SOCRAMbt/AI-OFFICE/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/ai-office-cli?style=for-the-badge&color=cb3837)](https://www.npmjs.com/package/ai-office-cli)
[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f?style=for-the-badge)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D22-339933?style=for-the-badge)](https://nodejs.org)

### Make your coding agent prove it finished. One project, four hosts.

**[Claude Code](#claude-code) · [OpenCode](#opencode) · [Codex](#codex) · [Antigravity](#antigravity)** · [Español](README.es.md)

</div>

## Start in 30 seconds (Claude Code)

```bash
claude plugin marketplace add SOCRAMbt/AI-OFFICE
claude plugin install ai-office@ai-office
```

Open a new session and type `/ai-office:run fix the failing test`.

<p align="center"><img src="docs/assets/demo.gif" width="900" alt="A real session: the gate fails, Claude fixes the bug, the gate passes"><br><sub>A real Claude Code session, replayed and abridged.</sub></p>

> **Status:** Claude Code was verified in a live session (2.1.358); later fixes have automated checks only. In OpenCode (2.6.7) the plugin loads and spawns a subagent; a full card close with a real model is not verified yet. Codex and Antigravity are beta.

> **npm 5.3.0 is behind this repository.** This README describes `main`. In the published 5.3.0 packages, a run with a bound worker cannot close, a card can reach done without review, OpenCode never spawns subagents, `ai-office run` fails on every host, the Codex and Antigravity adapters are broken, and the Codex installer can overwrite an existing `marketplace.json` (back it up first). The fixes are not released yet; see the [changelog](CHANGELOG.md#unreleased). In 5.3.0 the Claude Code hooks also count a denied or unstarted subagent against `--maxtotal`, can run the gate while a background subagent works, and misread `--gate` in smart quotes. `claude plugin marketplace add SOCRAMbt/AI-OFFICE` installs from this repository; `ai-office install --platform claude-code` installs the npm 5.3.0 copy. In 5.3.0, OpenCode `--target <dir>` writes to `<dir>/.config/opencode/`.

<div align="center">

<img src="docs/assets/office.svg" width="100%" alt="Two agents work at two desks; a third is denied at the door until a desk is free">

<br>

<img src="docs/assets/receipt.svg" width="100%" alt="A receipt printing the gate result of a run">

</div>

## Asking is not enforcing

| | A rule in your prompt | AI-OFFICE in Claude Code |
|:---|:---|:---|
| "Don't finish with failing tests" | The model can forget it | A hook runs the test and blocks the finish |
| "Use at most 2 agents" | A suggestion | The third one is denied |
| "Show me it works" | A paragraph saying it does | `gate.log` with the exit code |
| When it cannot be done | It may still say "done" | The run says **NOT VERIFIED** |

## Pick your host

<img src="docs/assets/hosts.svg" width="100%" alt="Claude Code, OpenCode, Codex, Antigravity">

| Capability | Claude Code | OpenCode | Codex | Antigravity |
|:---|:---:|:---:|:---:|:---:|
| Refuses to call unverified work done | ✅ finish | ✅ card close | ➖ | ➖ |
| Limits parallel agents | ✅ | ✅ | ➖ | ➖ |
| Task cards, roles, message bus | ➖ | ✅ | ➖ | ➖ |
| Evidence saved on disk | ✅ | ✅ | ➖ | ➖ |
| Verified in a live session | ✅ | ➖ loads and spawns | ❌ | ❌ |

✅ enforced by code · ➖ instructions only or not available · ❌ not yet

---

## Claude Code

**Install**

```bash
claude plugin marketplace add SOCRAMbt/AI-OFFICE
claude plugin install ai-office@ai-office
```

**Use.** Open a new session in your project:

```text
/ai-office:run --maxagents 2 fix the failing checkout test
```

| Flag | Default | Effect |
|:---|:---:|:---|
| `--maxagents N` | `2` | Subagents at once. The next one is **denied**. `0` disables them. |
| `--maxtotal N` | — | Subagents for the whole run. |
| `--gate "cmd"` | `npm test` | Command that must exit 0 before Claude can finish. Times out after 9 minutes. |

Without `--gate`, your `package.json` needs a `test` script, or the run ends **NOT VERIFIED**. Flags go **before** the task. `--maxagents2` and `--maxagents=2` also work.

```text
/ai-office:run --maxagents 1 --maxtotal 3 --gate "pytest -q" fix the failing checkout test
```

- Nothing is enforced until you type `/ai-office:run`.
- After 3 failed gates Claude is released and the run is reported as **NOT VERIFIED**.
- Evidence: `.oficina/artifacts/cc-<session>/gate.log`.
- The gate runs your command in your shell. Use it only in projects you trust.

**Uninstall**: `claude plugin uninstall ai-office@ai-office`

---

## OpenCode

**Install**

```bash
npx ai-office-cli install --platform opencode
cd ~/.config/opencode
npm install ai-office-core ai-office-host-opencode @opencode/plugin
```

This installs for every project. Add `--target <dir>` to install into `<dir>/.opencode/` instead, and run `npm install` there.

**Use.** Restart OpenCode and ask in plain words:

```text
Use the oficina tools to plan and run: add input validation to the signup form.
Limit it to 2 parallel agents.
```

| Stage | Tools |
|:---|:---|
| Plan and staff | `oficina_plan` `oficina_dispatch` `oficina_spawn` `oficina_assign` `oficina_next` |
| Coordinate | `oficina_brief` `oficina_ficha` `oficina_bus` `oficina_bus_cleanup` `oficina_escalate` |
| Verify | `oficina_submit` `oficina_evidence` `oficina_gate` `oficina_review` |
| Watch and stop | `oficina_status` `oficina_board` `oficina_mesa` `oficina_stop` |

- A card cannot close without a passing gate, evidence for each criterion (`oficina_evidence`) and an approved review filed under a reviewer id other than the owner's: `oficina_submit`, `oficina_review`, `oficina_gate`.
- If your `test` script only runs assertions, make it print a count such as `1 passed`, or the gate does not count it as a test run.
- Parallel agents default to 2 (`maxParallelAgents`).
- State and evidence live in `.oficina/`.

**Uninstall**: delete `~/.config/opencode/plugins/oficina.js`, then run `npm uninstall ai-office-core ai-office-host-opencode @opencode/plugin` in `~/.config/opencode`.

---

## Codex

> **Beta.** Installs and passes package tests. Not yet verified in a live session, and it does not enforce gates like Claude Code or OpenCode.

**Install**

```bash
npx ai-office-cli install --platform codex --target ~
codex plugin add ai-office@local-plugins
```

`--target ~` installs for every project; without it the plugin goes into the current repo. If you already had a `marketplace.json`, use its name instead of `local-plugins`.

**Use.** Cards live in `.oficina/state.json` and are created by the OpenCode tools (`oficina_plan`). Trust the hook in `/hooks`. With a card there, ask:

```text
Use the ai-office skill to work card T-01.
```

You get the `ai-office` skill. Its session-start hook only adds context when an office already exists (`.oficina/state.json`); a hand-written card does not create one. The skill asks for real command output as evidence; Codex follows it, nothing forces it.

**Uninstall**: delete `~/.codex/plugins/ai-office` and its entry in `~/.agents/plugins/marketplace.json`.

---

## Antigravity

> **Beta.** Installs and passes package tests. Not yet verified in a live session, and it does not enforce gates like Claude Code or OpenCode.

**Install**

```bash
# this project
npx ai-office-cli install --platform antigravity

# every project
npx ai-office-cli install --platform antigravity --target ~
```

**Use.** Cards live in `.oficina/state.json` and are created by the OpenCode tools (`oficina_plan`). With a card there, ask:

```text
Use the ai-office skill to work card T-01.
```

You get a skill, rules, and a `reviewer` subagent. A stop hook ships too, but it does not take effect in this flow: it needs `.oficina/state.json`, and it is not confirmed on a real Antigravity host.

**Uninstall**: delete the `ai-office` folder in `.agents/plugins/` or `~/.gemini/config/plugins/`.

---

## Command line

| Command | What it does |
|:---|:---|
| `ai-office install --platform <name> [--target <dir>]` | Installs for one host. `codex` and `antigravity` default to the current repo, `opencode` and `claude-code` to your home. `--target ~` is global. |
| `ai-office run "<prompt>"` | Sends one prompt to the `claude`, `codex` or `agy` CLI. No gates, no agent limits. Not available for OpenCode. |
| `ai-office detect` | Reports the host from environment variables in this shell. |
| `ai-office config` | Lists install locations. |

## How it works

```mermaid
flowchart LR
    A["Your task"] --> B["Plan and limits"]
    B --> C["Agent works"]
    C --> D{"Gate"}
    D -- "FAIL" --> C
    D -- "PASS" --> E["Done + evidence"]
    D -- "3 fails (Claude Code)" --> F["NOT VERIFIED"]
```

A passing gate proves your tests pass. It does not prove they are good, or that nobody edited them. Review the diff.

## Any other agent

```bash
npx skills add SOCRAMbt/AI-OFFICE --skill proof-of-done
```

## Packages

| Package | Role |
|:---|:---|
| [`ai-office-cli`](packages/ai-office-cli) | Installer and command line |
| [`ai-office-core`](packages/ai-office-core) | Engine: state, gates, bus |
| [`ai-office-host-claudecode`](packages/ai-office-host-claudecode) | Claude Code |
| [`ai-office-host-opencode`](packages/ai-office-host-opencode) | OpenCode |
| [`ai-office-host-codex`](packages/ai-office-host-codex) | Codex |
| [`ai-office-host-antigravity`](packages/ai-office-host-antigravity) | Antigravity |

## Development

```bash
git clone https://github.com/SOCRAMbt/AI-OFFICE && cd AI-OFFICE
npm ci && npm run build && npm test
```

<div align="center">

[Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Architecture](docs/ARCHITECTURE.md) · [Changelog](CHANGELOG.md) · MIT

</div>

<details>
<summary>Project facts</summary>

The agent catalog counted below is not bundled. It is read from a separate `agency-agents` checkout in your project or home folder.

<!-- BEGIN GENERATED: facts -->
| | |
|---|---|
| **Package** | `ai-office` v5.3.0 |
| **Tools** | 18 |
| **Hooks** | 7 |
| **Plugin API** | `@opencode/plugin@2.3.2` |
| **Node** | >=22 |
| **Catalog** | 258 resolvable agents in 18 divisions |
| **Divisions** | academic, design, engineering, finance, game-development, gis, healthcare, marketing, paid-media, product, project-management, research, sales, spatial-computing, specialized, strategy, support, testing |
<!-- Catalog source: agency-agents @ 4e3ac3c -->
<!-- END GENERATED: facts -->

</details>

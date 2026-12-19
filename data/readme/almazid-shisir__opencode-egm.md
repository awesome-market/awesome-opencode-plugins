# opencode-egm — Elephant-Goldfish Model (EGM) for OpenCode

[![OpenCode V2](https://img.shields.io/badge/OpenCode-V2-1B6EF3)](https://opencode.ai)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-green.svg)](LICENSE)
[![Upstream EGM](https://img.shields.io/badge/Upstream-google%2Felephant--goldfish--model-orange)](https://github.com/google/elephant-goldfish-model)

**`opencode-egm`** is an **OpenCode V2 plugin** that brings [Google's Elephant-Goldfish
Model (EGM)](https://github.com/google/elephant-goldfish-model) to OpenCode: the
**Elephant** (your long-context main agent) drafts the specification, fresh-context
**Goldfish** reviewers — who never saw your conversation — stress-test it for missing
assumptions and blind spots, and **you** approve every decision before code is written.
Spec-driven design and adversarial design review for AI coding agents, in one
`opencode plugin add` command.

Unofficial community port. Not an officially supported Google product. Vendored
EGM content remains © Google LLC, Apache-2.0 (see [LICENSE](LICENSE)).

## Install (easy)

```sh
opencode plugin add github:almazid-shisir/opencode-egm
```

Then restart OpenCode and either select the **`egm`** agent or run a slash command,
for example:

```text
/egm-brainstorm Add webhook delivery with retries to this project
/egm-review docs/designs/webhooks.md
```

> **Requirement: OpenCode V2.** If `opencode plugin add` prints usage/help text
> mentioning `opencode plugin <module>` (V1-style, with `-g/--global`), you are
> running a **V1 binary** — this plugin is V2-only and will not load there. Put
> your V2 binary first on `PATH` (e.g. `~/.local/bin/opencode --version` should
> print `2.x`) and retry. See [Troubleshooting](#troubleshooting) below.

Alternative — add it to `opencode.jsonc` manually:

```jsonc
{ "plugins": ["github:almazid-shisir/opencode-egm"] }
```

Recommended (lets the synthesizer / bootstrap orchestrator spawn their own
reviewers and scouts; without it the primary `egm` agent dispatches directly,
which also works):

```jsonc
{ "experimental": { "subagent_depth": 2 } }
```

## What you get

The plugin registers **1 primary agent** (`egm`), **11 read-only subagent personas**
(the 10 upstream Goldfish reviewers/orchestrators plus the `egm-goldfish-explorer`
bootstrap scout), and **8 slash commands / skills**:

| Command | What it does |
| --- | --- |
| `/egm-brainstorm <idea>` | Turns a rough idea into a reviewed `concepts_brief.md` — clarifying questions, then seven fresh-context reviewer lenses |
| `/egm-draft [context]` | Drafts the design document section by section, with approval gates |
| `/egm-review <file>` | Runs the staged Goldfish review (zoom-out → comprehension → design → intermediate zoom-out → implementation readiness) |
| `/egm-review-loop <file>` | Antagonistic review loop: reviewers attack, findings are resolved, repeat until two clean rounds |
| `/egm-resolve <file>` | Classifies every finding (fix / contest / escalate / decline) and applies only the edits you approve |
| `/egm-lite` | Lightweight 5-step EGM protocol for small, rapid iterations |
| `/egm-bootstrap <dir>` | Writes README interface contracts (`Interface`, `Invariants`, `Side Effects`) across a codebase tree with read-only scouts |
| `/egm-drift-report <dir>` | Compares checked-in design docs against the current code and flags drift (`YYYY-MM-DD_DRIFT_REPORT.md`) |

A typical session:

```text
/egm-brainstorm Add an offline mode to the mobile app
/egm-draft concepts_brief.md
/egm-review design_draft.md
/egm-resolve design_draft.md
```

## How it works

| Role | Context | Job |
| --- | --- | --- |
| **Elephant** | Your project, requirements, earlier decisions | Explores the problem and drafts the specification |
| **Goldfish** | Only the document + referenced sources, **no parent conversation** | Finds missing assumptions, unclear requirements, implementation risks |
| **You** | Goals and constraints that matter | Resolves trade-offs and approves the spec before implementation |

Reviewers run as fresh child sessions in OpenCode with
`*`-deny permissions except `read`/`glob` over the project, `.env` reads denied,
and `grep` denied (search would bypass the per-file read rules and could expose
`.env` contents). Fresh context does **not** mean filesystem isolation: child
sessions share the working directory, so reviewers can read files you wrote —
they just never see your reasoning about them.

## Updating from upstream EGM

The vendored skills, personas, and standards in `bundle/` are synced from the
official [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
`main` branch. Current sync: upstream commit `91dd99f` (past `v0.2.0`), recorded
in [`upstream.lock.json`](upstream.lock.json).

**AI agents:** to update this repository from upstream, use the single sync
skill in this repo — [`skills/sync-from-upstream/SKILL.md`](skills/sync-from-upstream/SKILL.md).
It contains the full procedure (fetch, copy, OpenCode rewrites, invariants,
verification). See also [`AGENTS.md`](AGENTS.md).

## Development

Requirements: Node.js 24+ and OpenCode V2 with a configured model provider.

```sh
npm install
npm run validate   # bundle hygiene: no foreign-host wording, frontmatter, references
npx tsc -p tsconfig.json && rm -rf dist/bundle && cp -r bundle dist/bundle  # build dist/
npm test           # registration smoke harness (agents / commands / skills)
```

Note: `dist/` is committed prebuilt and `package.json` intentionally has **no
`build`/`prepare` scripts** — OpenCode's git-dependency preparation fails when
a package declares them, while the committed `dist/` makes them unnecessary.
Rebuild `dist/` with the `tsc` command above in the same commit whenever
`index.ts` or `bundle/` changes.

Expected registration: 12 agents (1 primary `egm` + 11 subagents), 8 commands,
8 skills. A full review spawns several subagents and costs real tokens — use a
capable model.

## Troubleshooting

- **`opencode plugin add ...` prints help (`opencode plugin <module>`, `-g`)**
  You invoked an OpenCode **V1** binary. V1 has no `add` subcommand, and this
  plugin is V2-only. Use your V2 binary: check `opencode --version` prints
  `2.x`, or call it by full path (e.g. `~/.local/bin/opencode plugin add ...`).
  If `which -a opencode` lists a V1 install first, reorder `PATH` or remove
  the stale V1 binary.
- **`/egm-*` commands missing after install** — restart OpenCode, then confirm
  with `opencode plugin list`. Plugins load at server startup.
- **`egm` agent cannot spawn reviewers** — subagent dispatch is a hard
  requirement for Goldfish reviews; the plugin stops instead of simulating
  reviewers in the parent context. Optionally set
  `"experimental": { "subagent_depth": 2 }` (above) for nested dispatch via
  the synthesizer/bootstrap orchestrator.
- **Artifacts land in the wrong folder** — set `EGM artifact directory: <path>`
  in your prompt or `AGENTS.md`; outputs default to the project working directory.

## Credits

- Upstream: [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)
  — "Design with an elephant. Review with a goldfish." (Apache-2.0, © Google LLC)
- This OpenCode port builds on the adapter originally published at
  [sphinxcorp/opencode-egm](https://github.com/sphinxcorp/opencode-egm), updated
  and re-synced to current upstream by [almazid-shisir](https://github.com/almazid-shisir).
- Keywords: opencode-egm, OpenCode plugin, Elephant-Goldfish Model, EGM, egm.dev,
  spec-driven development, design review, Goldfish reviewers, AI coding agents.

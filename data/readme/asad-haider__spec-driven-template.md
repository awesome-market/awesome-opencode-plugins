<div align="center">

<!-- Optional: drop a banner/logo here (recommended 600–800px wide) and a short demo GIF of an
     agent running a spec-driven slice. A visual above the fold measurably lifts stars/engagement.
     <img src="docs/assets/banner.png" alt="Spec-Driven Development Template" width="760"> -->

# Spec-Driven Development Template

**Clone-and-go template that makes AI coding agents build your project spec-first** — it interviews you,
researches a stack to industry standard, lays down enforced guardrails, scaffolds to fit, then runs a
disciplined per-slice build loop. Works with **Claude Code**, **Codex**, and **OpenCode**.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)
[![Use this template](https://img.shields.io/badge/Use%20this%20template-2ea44f?style=flat-square&logo=github)](https://github.com/asad-haider/spec-driven-template/generate)
[![GitHub stars](https://img.shields.io/github/stars/asad-haider/spec-driven-template?style=flat-square)](https://github.com/asad-haider/spec-driven-template/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/asad-haider/spec-driven-template?style=flat-square)](https://github.com/asad-haider/spec-driven-template/commits)

[Quick start](#quick-start) · [How it works](./docs/TEMPLATE_GUIDE.md) · [Doc map](./docs/README.md) · [Contributing](./.github/CONTRIBUTING.md)

</div>

---

## What it is

Spec-driven development means the **spec is the source of truth** and code is produced from it — not the
reverse. This template packages that discipline so a fresh idea can be "plugged in" and built to a
professional bar by any capable model, cheaply. You describe the idea; the template's skills interview you,
decide and record a stack, generate enforced best-practice rules, scaffold a repo sized to the project, and
then drive a focused one-slice-at-a-time loop where every slice is specified, implemented, verified, and
committed before the next begins.

It is **not** a code generator or a framework. It generates *docs, rules, scaffolding, and config* — the
machinery that keeps an AI agent honest, in-scope, and producing senior-engineer-grade output.

## Why

Agents are fast but undisciplined: they sprawl scope, over-comment, write oversized files, duplicate logic,
and spray shallow tests. This template fixes that at the source with two strict disciplines:

- **Professional code, not AI-slop** — self-documenting names, almost no comments, small files, no
  duplication, extract-to-shared at the rule of three. Enforced, not suggested.
- **Few, meaningful tests** — one test per named behaviour; extend existing tests instead of piling on;
  consolidate slow tests by user journey. A traceability gate catches shallow tests.

Everything is written to **port across models and stay cheap**: imperative, goal-first instructions with
critical constraints early, progressive disclosure (short skills, deep material in `references/`), and short
stable files that keep token cost low and prompt caching effective.

## Features

| | |
|---|---|
| **Ten workflow skills** | Gated bootstrap/adopt, researched best-practices setup, feature discovery, spec writing, slice implementation, verification, ADR authoring, and living-docs sync — each forces the agent to read and verify against your docs. |
| **Enforced standards** | An anti-slop coding standard, a test-discipline clamp, spec/ADR/docs standards, and a definition of done — all in `.claude/rules/`, as imperative `MUST`/`MUST NOT` directives. |
| **Researched per-stack rules** | After your stack is locked, `setup-best-practices` researches it and generates enforced `<stack>-standards.md` plus runnable lint/type/test config — current, not a stale curated library. |
| **A full doc stack** | Product vision → requirements → roadmap → architecture → data model → ADRs → backlog → per-slice specs, each with a template. |
| **Living memory** | A routing skill keeps `AGENTS.md` / architecture docs present-tense, so a fresh-context agent always knows what exists without re-reading everything. |
| **Harness-portable** | One canonical skill store wired into Claude Code, Codex, and OpenCode. No lock-in. |
| **Adaptive scaffold** | A small idea gets a flat `src/`; a genuine multi-service project gets `apps/<workstream>/` + shared contracts. No ceremony for tiny projects. |

## Quick start

**Option A — GitHub template (recommended).** Click **[Use this template](https://github.com/asad-haider/spec-driven-template/generate)**
→ *Create a new repository*. You get a clean repo with no upstream link and a fresh history. Then:

```bash
git clone https://github.com/<you>/<your-new-repo>
cd <your-new-repo>
bash scripts/sync-agent-skills.sh   # recreate the .claude/skills links (one time, after clone)
```

**Option B — manual clone with a fresh history:**

```bash
git clone https://github.com/asad-haider/spec-driven-template my-project
cd my-project
rm -rf .git && git init             # start your project's own history
bash scripts/sync-agent-skills.sh   # recreate the .claude/skills links (one time, after clone)
```

Then open the project in your agent and run the skills **by typing the slash command** (or asking the agent
to use the skill by name):

```
/bootstrap-project       # New idea, empty repo. Gated: interviews you, researches + decides the stack
                         # (writes ADR-0001), scaffolds to fit, seeds vision + backlog. Approve each phase.

/adopt-existing-project  # Existing codebase, no spec-driven setup. Gated: read-only surveys the code,
                         # confirms the profile, derives baseline docs + ADR-0001, seeds a thin backlog
                         # for NEW work only (no retro-specs). Approve each phase.

/setup-best-practices    # Researches your locked stack, generates enforced <stack>-standards.md rules
                         # + runnable lint/type/test config. Approve each rule file.
```

After that, build one slice at a time — each in a fresh session keeps context small and cheap:

```
discover-feature  →  start-workstream  →  write-spec (if the slice has none)  →  implement-slice
(new feature idea)                      →  verify-slice  →  sync-living-docs  →  commit
```

New here? Read [`docs/TEMPLATE_GUIDE.md`](./docs/TEMPLATE_GUIDE.md) first — it explains each step and why.

## How it works

```
clone → sync-agent-skills → /bootstrap-project (or /adopt-existing-project) → /setup-best-practices → per-slice loop
```

Skills live once in `.agents/skills/` (committed). Claude Code reads `.claude/skills/` (links recreated by the
sync script after a clone — Windows junctions cannot be committed). OpenCode reads the rules via
`opencode.jsonc`. Codex reaches both through the root `AGENTS.md` pointers. Full detail:
[`docs/TEMPLATE_GUIDE.md`](./docs/TEMPLATE_GUIDE.md).

Run `bash scripts/check-template.sh` any time to confirm the invariants hold (skill/rule sizes, no domain
leakage, all skill links resolving).

## Contributing

Issues and PRs are welcome — see [`CONTRIBUTING.md`](./.github/CONTRIBUTING.md) and the
[Code of Conduct](./.github/CODE_OF_CONDUCT.md). If something looks off or you have an idea, open an issue
first so we can agree on shape.

## License

[MIT](./LICENSE) © asad-haider

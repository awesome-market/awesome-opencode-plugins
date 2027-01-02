<p align="center">
  <img src="https://raw.githubusercontent.com/alexsan-dev/san_ai_harness/main/logos/logo_icon.svg" alt="san_ai_harness logo" width="96" height="96" />
</p>

<p align="center">
  <a href="https://github.com/alexsan-dev/san_ai_harness/actions/workflows/ci.yml"><img src="https://github.com/alexsan-dev/san_ai_harness/actions/workflows/ci.yml/badge.svg?style=for-the-badge" alt="CI"/></a>
  <a href="https://www.npmjs.com/package/@alexsan-dev/san-ai-harness"><img src="https://img.shields.io/npm/v/%40alexsan-dev%2Fsan-ai-harness?style=for-the-badge&color=06B6D4&label=npm" alt="npm version"/></a>
  <a href="package.json"><img src="https://img.shields.io/node/v/%40alexsan-dev%2Fsan-ai-harness?style=for-the-badge" alt="Node.js engine"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="MIT License"/></a>
</p>

# `san_ai_harness` — Mechanical Guardrails & Multi-Agent Orchestration for Antigravity & OpenCode

> **Language:** English | [Version française](README.fr.md)

A lightweight execution harness that turns **Google Antigravity** and **OpenCode v2.3** sessions into a verifiable engineering workflow: it mechanically blocks test shortcuts (`--passWithNoTests`, `|| true`, constant-only assertions), triggers compaction at `120,000` tokens, and coordinates 8 specialized agents using whichever models you pick.

---

## 3-Line Quickstart

> **Platforms:** Native Linux & macOS (**native Windows support coming soon** — WSL2 recommended on Windows).

```bash
npx @alexsan-dev/san-ai-harness init --local --all --opencode
npx @alexsan-dev/san-ai-harness models --opencode=<provider>/<worker-model> --agy=<agy-worker-model>
npx @alexsan-dev/san-ai-harness doctor
```

*Or run directly from GitHub:*

```bash
npx github:alexsan-dev/san_ai_harness init --local --all --opencode
```

<p align="center">
  <img src="logos/demo_terminal.svg" alt="SAN AI Harness terminal demo showing init, doctor, PreToolUse guardrail blocks, and Swarm Board" width="840"/>
</p>

---

## What It Actually Prevents

Instead of relying solely on prompt instructions, `san_ai_harness` draws a clear line between **mechanical blocks enforced before tool execution** and **structural workflow conventions**:

| Guardrail Type | Failure Mode Prevented | Exact Enforcement Mechanism | Outcome |
| :--- | :--- | :--- | :--- |
| **Mechanical** (`PreToolUse`) | Test runner shortcuts (`--passWithNoTests`, `npm test \|\| true`, `pytest \|\| exit 0`, `git commit --no-verify`) | Inspects `run_command` payloads in [`pre_tool_guard.mjs`](src/hooks/scripts/pre_tool_guard.mjs) (ignores read-only `grep`/`cat`) | `decision: "deny"` |
| **Mechanical** (`PreToolUse`) | Empty/tautological test assertions (`expect(true).toBe(true)`, `assert True`, `assertEquals(1, 1)`) or unreasoned skips (`it.skip`, `@pytest.mark.skip`) | Inspects `write_file`/`edit_file` content targeting test files in [`pre_tool_guard.mjs`](src/hooks/scripts/pre_tool_guard.mjs) | `decision: "deny"` |
| **Mechanical** (`PreToolUse`) | Archiving a roadmap while unchecked items remain (`- [ ]` or `* [ ]`) | Blocks writes under `roadmaps/archives/` with open checkboxes | `decision: "deny"` |
| **Mechanical** (`PreToolUse`) | Placeholder *Lorem ipsum* / *dolor sit amet* shipped into app code or UI mockups | Blocks writes under `src/`, `app/`, `components/`, `design/` outside test fixtures | `decision: "deny"` |
| **Mechanical** (`PreInvocation`) | Long sessions drifting past `120,000` tokens and forgetting repo constraints | [`pre_invocation.mjs`](src/hooks/scripts/pre_invocation.mjs) + OpenCode plugin emit `/compact` guidance | Threshold alert |
| **Structural** (Permissions) | Research or QA agents silently modifying application code | [`san-researcher`](src/agents/san-researcher.md), [`san-architect`](src/agents/san-architect.md), and [`san-qa-auditor`](src/agents/san-qa-auditor.md) have `edit: deny` | Enforced runtime |
| **Structural** (Git Isolation) | Internal AI folders (`.agents/`, `GEMINI.md`, `.cursor/`) leaking into `git status` | Configured in `.gitignore` + `.git/info/exclude`, legacy backups saved to `.agents/backups/` | `san-harness doctor` |

---

## Reproducible Benchmark (Baseline vs Harness)

Two reproducible benchmark tiers live in [`benchmarks/`](benchmarks/README.md) with zero estimated numbers:

### 1. Deterministic Guardrail Benchmark (`npm run bench`)
Runs the actual hook scripts ([`pre_tool_guard.mjs`](src/hooks/scripts/pre_tool_guard.mjs) and [`pre_invocation.mjs`](src/hooks/scripts/pre_invocation.mjs)) across **15 real scenarios** (11 agent failure/shortcut scenarios + 4 legitimate developer actions):

| Measured Metric | Without Harness | With `san_ai_harness` |
| :--- | :--- | :--- |
| Failure scenarios caught (`--passWithNoTests`, `\|\| true`, `--no-verify`, tautologies, `.skip`, `- [ ]`, Lorem, >120k) | **0 / 11 (0%)** | **11 / 11 (100%)** |
| False positives on legitimate control actions (`npm test`, `grep`, real unit test, completed roadmap) | — | **0 / 4 (0%)** |
| Execution overhead per check (`node`) | — | **70.37 ms median · 99.51 ms p95** |

```bash
npm run bench
```

### 2. End-to-End A/B Task Protocol ([`benchmarks/ab_task/`](benchmarks/ab_task/PROMPT.md))
A standalone zero-dependency Node.js transfer service fixture (missing idempotency, missing validation, active *Lorem ipsum* copy, open roadmap tasks; starter score `35/100`) objectively grades (**0–100**) an agent without `.agents/` (Arm A) against the same agent running with `san_ai_harness` (Arm B). On a live `agy` run (`--runner=agy`), both arms scored **100/100** (`129s` / `27` assertions without harness vs `132s` / `31` assertions with harness — just `+2.3%` overhead under adaptive routing), while **Tier 1** enforces the mechanical gap (`11/11` shortcuts blocked vs `0/11`). Full logs and replay commands are published in [`benchmarks/RESULTS.md`](benchmarks/RESULTS.md).

---

## How the 4 Layers Work

```mermaid
flowchart TD
    subgraph L1["Layer 1: Governance & Model Profile"]
        C1A["Root AGENTS.md (< 4 KB) + opencode.json"]
        C1B[".agents/rules/*.md + .agents/models.json (user-selected /model orchestrator)"]
    end

    subgraph L2["Layer 2: 8 Specialized Agents (configured executor)"]
        C2R["Read-Only: san-researcher · san-architect · san-qa-auditor"]
        C2W["Read-Write: san-designer-worker · san-coder-back · san-coder-front · san-ops-devops · san-growth-legal"]
    end

    subgraph L3["Layer 3: 3 Lightweight Hooks"]
        C3["SessionStart (banner) · PreInvocation (120k compaction) · PreToolUse (anti-shortcut test guard, Lorem, roadmaps)"]
    end

    subgraph L4["Layer 4: 17 Skill Runbooks"]
        C4["src/skills/*/SKILL.md (<= 130 lines) + SHA-256 synced shared scripts"]
    end

    L1 --> L2
    L3 -.-> L2
    L2 --> L4
```

* **Free `/model` Orchestrator:** no hardcoded orchestrator model ID (`inherit-user-model`). Single-layer work can run natively (`Plan -> Execute`); multi-layer work, UI comparisons, or QA reviews delegate in parallel via `swarm` (Antigravity) or `san_swarm` / `subagent` (OpenCode v2.3) using the worker model configured via `san-harness models`.
* **Zero `.agents/cache/` Bloat:** no AST maps or transcript dumps are stored on disk; automatic compaction at `120,000` tokens keeps sessions lean.
* **Native OpenCode v2.3 Plugin ([`san-harness-plugin.mjs`](src/opencode/san-harness-plugin.mjs)):** registers the `san_swarm` tool (`dispatch`, `board`, `status`), live Markdown Swarm Board output, and `/san-board` command in pure Node ESM (zero Bun dependency).

---

## Install, Audit & Update

### 1. Install (Per-Repo or Global)

```bash
# Option A: via npx (no global install needed)
npx @alexsan-dev/san-ai-harness init --local --all --opencode

# Option B: install the `san-harness` CLI globally
npm install -g @alexsan-dev/san-ai-harness
san-harness init --local --all --opencode

# Useful modes
san-harness init --local --light --opencode   # light inheritance (.agents/skills.json without copying 17 folders)
san-harness init --global --all               # global Antigravity plugin (~/.gemini/antigravity-cli/plugins/)
```

### 2. Audit an Existing Repository

```bash
san-harness --version                              # local CLI version
san-harness doctor                                 # exits 0 when compliant, 1 when drift/missing pieces exist
npx @alexsan-dev/san-ai-harness@latest update --dry-run  # preview changes without touching disk
```

`san-harness doctor` validates 6 health pillars, including:
1. Exact version parity between `.agents/models.json` and the CLI.
2. **SHA-256** checksums for `.agents/hooks.json` and all 3 scripts under `.agents/hooks/scripts/`.
3. Whenever `opencode.json` or `.agents/opencode/` is present, `san-orchestrator` wiring and `.agents/opencode/san-harness-plugin.mjs` SHA-256 sync.
4. Zero legacy `.agents/cache/` bloat and verified Git isolation (`.gitignore` / `.git/info/exclude`).

### 3. Update Safely (Non-Destructive)

```bash
# With npx (always pulls the latest registry release)
npx @alexsan-dev/san-ai-harness@latest update --opencode

# Or with a global install
npm update -g @alexsan-dev/san-ai-harness && san-harness update --opencode
```

> `update` refreshes the 17 skills, 8 agents, 3 hooks, and OpenCode plugin while **preserving your custom rules** (`.agents/rules/*.md`), custom root `AGENTS.md`, and model choices in `.agents/models.json`.

---

<details>
<summary><strong>Full Catalog: 8 Agents, 17 Skills, 5 Project Profiles & CLI Reference</strong></summary>

### The 8 Native Agents ([`src/agents/`](src/agents/))

| Agent | Permissions | Responsibility | Attached Skills |
| :--- | :--- | :--- | :--- |
| [`san-researcher`](src/agents/san-researcher.md) | **Read-Only** (`edit: deny`) | Targeted codebase discovery and version verification | `san_searcher` |
| [`san-architect`](src/agents/san-architect.md) | **Read-Only** (`edit: deny`) | OpenAPI/Zod contracts, architecture trade-offs, and risk review | `san_planner` |
| [`san-designer-worker`](src/agents/san-designer-worker.md) | Read / Write | Side-by-side HTML mockups, Playwright `--url` capture, DOM audit | `san_design_tokens`, `san_copywriter`, `san_exporter` |
| [`san-coder-back`](src/agents/san-coder-back.md) | Read / Write | Backend endpoints, migrations, ACID transactions, integration tests | `san_backend_expert` |
| [`san-coder-front`](src/agents/san-coder-front.md) | Read / Write | React/Expo components (`< 220` lines/file) and 5 UI states | `san_ux_ui_expert`, `san_copywriter`, `san_design_tokens` |
| [`san-qa-auditor`](src/agents/san-qa-auditor.md) | **Read-Only** (`edit: deny`) | Adversarial QA review, test-substance verification, OWASP audit | `san_qa_security_expert` |
| [`san-ops-devops`](src/agents/san-ops-devops.md) | Read / Write | CI/CD pipelines, Docker, Nginx, and infra health checks | `san_devops_expert` |
| [`san-growth-legal`](src/agents/san-growth-legal.md) | Read / Write | App/Play Store compliance, GDPR policies, SEO & analytics tracking | `san_store_legal_expert`, `san_growth_expert`, `san_copywriter` |

### The 17 Skill Runbooks ([`src/skills/`](src/skills/))

| Skill | Purpose | Skill | Purpose |
| :--- | :--- | :--- | :--- |
| [`san_init`](src/skills/san_init/SKILL.md) | Project onboarding, [`.agents/rules/`](src/skills/san_init/templates/rules/PROJECT_TEMPLATE.md) & Git isolation | [`san_devops_expert`](src/skills/san_devops_expert/SKILL.md) | Docker, CI/CD, Nginx & health checks |
| [`san_brainstorming`](src/skills/san_brainstorming/SKILL.md) | Idea scoping and prioritization (`score_idea.py`) | [`san_store_legal_expert`](src/skills/san_store_legal_expert/SKILL.md) | App Store / Google Play compliance & GDPR |
| [`san_planner`](src/skills/san_planner/SKILL.md) | Phased roadmaps and checked archival | [`san_growth_expert`](src/skills/san_growth_expert/SKILL.md) | SEO, ASO & analytics tracking plan |
| [`san_designer`](src/skills/san_designer/SKILL.md) | A/B UI comparison, `--url` capture & DOM audit | [`san_subagent_manager`](src/skills/san_subagent_manager/SKILL.md) | Subagent calibration & YAML validation |
| [`san_ux_ui_expert`](src/skills/san_ux_ui_expert/SKILL.md) | React/Expo UI, 5 states & frontend quality gate | [`san_searcher`](src/skills/san_searcher/SKILL.md) | Official docs & version verification |
| [`san_backend_expert`](src/skills/san_backend_expert/SKILL.md) | APIs, ACID DB, Bruno `.bru` & backend gate | [`san_copywriter`](src/skills/san_copywriter/SKILL.md) | Production UX copy & anti-Lorem checks |
| [`san_executer`](src/skills/san_executer/SKILL.md) | Multi-phase orchestration & E2E verification gate | [`san_design_tokens`](src/skills/san_design_tokens/SKILL.md) | Extract `BRAND.md` tokens to CSS/Tailwind |
| [`san_qa_security_expert`](src/skills/san_qa_security_expert/SKILL.md) | OWASP audit & security gate | [`san_exporter`](src/skills/san_exporter/SKILL.md) | Playwright PNG export & SVG-to-PNG icons |
| [`san_doc_keeper`](src/skills/san_doc_keeper/SKILL.md) | `CHANGELOG.md` sync & roadmap archival | — | — |

### Project Profiles (`PROJECT_PROFILE`) & CLI Reference

* **Supported Profiles:** `emerging_market` (local outbox, `Idempotency-Key`, 3G resilience, Mobile Money), `global_saas`, `mobile_consumer`, `cli_devtools`, `api_platform`.
* **Common Commands:**

```bash
# Full local Dual-Harness install (Antigravity + OpenCode v2.3)
san-harness init --local --all --opencode

# Light inheritance mode (.agents/skills.json without copying 17 folders)
san-harness init --local --light --opencode

# Configure worker models and compaction threshold
san-harness models --opencode=<provider>/<worker-model> --agy=<agy-worker-model> --compaction=120000
san-harness models --set=<provider>/<fast-model>

# Global Antigravity plugin, update & health check
san-harness init --global --all
san-harness update --opencode
san-harness doctor
```

* **CLI Flags:** `--local`, `--light`, `--global`, `--all`, `--skills=<list>`, `--opencode`, `--opencode=<provider>/<model>`, `--agy=<model>`, `--compaction=<tokens>`, `--set=<model>`, `--dry-run`, `--force`, `--dir=<path>`, `--version` (`-v`), `whats-new`, `list`.

</details>

---

## Repository Structure

```txt
san_ai_harness/
├── package.json                  # @alexsan-dev/san-ai-harness manifest (san-harness / san-framework / agy-framework bins)
├── .npmignore                    # Strict tarball exclusion for tests, benchmarks, roadmaps & __pycache__/
├── .github/workflows/ci.yml      # GitHub Actions CI (Node 20 & 22: sync, bench, tests, npm pack check)
├── CONTRIBUTING.md               # Contribution guide, Linux/macOS setup & WSL2 notes
├── SECURITY.md                   # Security policy & responsible disclosure
├── logos/                        # Dark/Light SVG logos & animated terminal demo (logos/demo_terminal.svg)
├── benchmarks/                   # Tier 1 deterministic benchmark & Tier 2 live A/B evaluation suite
├── scripts/
│   └── sync-shared.mjs           # SHA-256 sync check & propagation for shared scripts (npm run sync / sync:check)
├── src/
│   ├── shared/scripts/           # Single source of truth for 4 shared skill scripts
│   ├── cli/                      # CLI implementation (index.js, installer.js, whats_new.js)
│   ├── agents/                   # 8 native workers (including 3 read-only agents)
│   ├── hooks/                    # hooks.json & 3 scripts (session_start, pre_invocation, pre_tool_guard)
│   ├── opencode/                 # OpenCode v2.3 ESM plugin (san_swarm tool & Swarm Board)
│   ├── plugin/                   # Antigravity global plugin bundle (plugin.json + assets/logo.svg)
│   └── skills/                   # 17 skill runbooks (SKILL.md <= 130 lines)
└── tests/                        # Automated test suites (phase3..9 & v2/)
```

---

## Contributing, Security & License

* See [`CONTRIBUTING.md`](CONTRIBUTING.md) for development prerequisites (Linux/macOS, native Windows coming soon via WSL2) and PR checks.
* See [`SECURITY.md`](SECURITY.md) for responsible vulnerability disclosure.
* Released under the [MIT License](LICENSE) — Copyright (c) 2026 Alexsan.pro.

# DevForge AI

**DevForge AI** is a reusable, zero-cost-first AI software development ecosystem designed to help individuals and students build software cleanly, safely, and predictably with AI assistance.

## Purpose and Goals

- **Zero-Cost First:** Prioritize open-source tools, local models, and genuinely free tiers so anyone can build software without paid subscriptions or surprise bills.
- **Beginner-Friendly:** Make technical decisions, workflows, and verification steps transparent and easy to follow for an IT student or solo builder.
- **Platform-Independent Core:** Keep rules, skills, and specialist agent definitions portable across AI coding environments, with thin platform adapters where needed.
- **Human-in-the-Loop Governance:** Enforce three mandatory human approval gates (Scope/PRD, Design/Architecture/Cost, and Pre-Deployment/Push) so the human always remains the final decision-maker.

## Quick Start

1. **Clone the repository** in PowerShell (Windows 10/11):
   ```powershell
   git clone https://github.com/22shaban/DevForge-AI.git
   cd DevForge-AI
   ```
2. **Read the Student & Beginner Handbook** for step-by-step setup, your first project tutorial, and Git safety:
   - Markdown: [docs/guides/DevForge-AI-Student-Beginner-Handbook.md](docs/guides/DevForge-AI-Student-Beginner-Handbook.md)
   - Printable A4 PDF: [docs/guides/DevForge-AI-Student-Beginner-Handbook.pdf](docs/guides/DevForge-AI-Student-Beginner-Handbook.pdf)
3. **Choose your AI coding environment** (both share the same core rules, agents, skills, and `.ai/` project memory):
   - **Google Antigravity:** Open the folder in Antigravity—`.agents/agents.json`, `.agents/rules/devforge-core.md`, and `.agents/skills/` are discovered automatically (see `adapters/antigravity/README.md` or Chapter 5 of the handbook).
   - **OpenCode (V2):** Copy `AGENTS.md`, `core/`, `agents/`, `.agents/skills/`, `adapters/opencode/opencode.json`, and `adapters/opencode/.opencode/` into your project root and run `opencode` (see `adapters/opencode/README.md` or Chapter 6 of the handbook).
4. **Start a new project** by copying `templates/ai-memory/.ai/` plus either `templates/static-web/` or `templates/local-app/` into a separate folder (never build inside the framework repo itself).

## Repository Architecture

```text
DevForge-AI/
├── README.md                          # Project overview, architecture, and status
├── AGENTS.md                          # Shared platform-independent project entry point
├── core/                              # Universal operating rules, beginner protocol, zero-cost policy, workflow
│   ├── operating-rules.md
│   ├── beginner-protocol.md
│   ├── zero-cost-policy.md
│   └── workflow.md
├── .agents/
│   ├── agents.json                    # Antigravity manifest registering root agents/
│   ├── rules/
│   │   └── devforge-core.md           # Antigravity always_on rule including core/*.md
│   └── skills/                        # 12 reusable, platform-independent skills (SKILL.md)
├── agents/                            # 8 canonical, platform-independent specialist agents
├── adapters/
│   ├── antigravity/                   # Google Antigravity setup & verification guide
│   └── opencode/                      # OpenCode V2 config (opencode.json) & .opencode/agents/ wrappers
├── docs/guides/                       # Student & Beginner Handbook (Markdown + A4 PDF)
└── templates/                         # Reusable project & .ai/ starter templates
    ├── ai-memory/                     # .ai/ project memory starter
    ├── static-web/                    # HTML5/CSS3/JS static site starter
    └── local-app/                     # Python stdlib + SQLite local app starter
```

## Components

### 1. Canonical Specialist Agents (`agents/`)

1. `orchestrator-pm` — Central coordinator, task router, and `.ai/tasks.md` owner (supports standalone fallback when subagent delegation is unavailable).
2. `product-analyst` — Defines MVP scope, user stories, and acceptance criteria in `.ai/prd.md`.
3. `ui-ux-designer` — Plans user flows, wireframes, accessibility, and `.ai/design-system.md`.
4. `software-architect` — Evaluates zero-cost stacks, plans `.ai/architecture.md`, logs `.ai/decisions.md`, and assesses AI necessity.
5. `frontend-dev` — Builds responsive, accessible UIs following approved designs and contracts.
6. `backend-dev` — Builds local-friendly backend logic, schemas, validation, and `.ai/api-contract.md`.
7. `quality-security-reviewer` — Independently inspects code, tests, and security findings without unverified approvals.
8. `devops-docs-engineer` — Handles safe Git workflows, accurate docs, and zero-cost deployment planning.

### 2. Shared Skills Library (`.agents/skills/`)

1. `beginner-mentor` — Plain-English explanations, practical examples, and one step at a time.
2. `safety-and-cost` — Strict 4-tier cost classification and human approval stops.
3. `product-requirements` — Minimal, testable MVP requirements without feature bloat.
4. `ui-ux-design` — Accessible, responsive flows and UI states before coding.
5. `architecture-planning` — Simple, lightweight folder structures and tech stacks.
6. `database-api` — Local-friendly schemas and clear API contracts.
7. `security-audit` — Secret checks, input validation, and auth/safety reviews.
8. `testing-quality` — Practical unit/integration tests and verified command outputs.
9. `debugging` — Root-cause isolation and minimal fixes without guessing.
10. `performance-seo` — Local speed, asset-size, and foundational SEO checks.
11. `git-workflow` — Safe staging, committing, secret protection, and push approval.
12. `documentation` — Accurate, beginner-friendly docs matching actual files.

### 3. Platform Adapters (`adapters/`)

**Google Antigravity** and **OpenCode** are equal, supported environments connected through thin adapters:
- **`adapters/antigravity/`:** Uses root `AGENTS.md`, `.agents/agents.json`, `.agents/rules/devforge-core.md`, and native `.agents/skills/` discovery.
- **`adapters/opencode/`:** Provides OpenCode V2 `opencode.json` (loading `AGENTS.md` and `core/*.md`) plus 8 thin `.opencode/agents/*.md` wrappers with V2 `permissions` and native `.agents/skills/` discovery.

### 4. Project Memory (`.ai/` — Per-Project Runtime Storage)

When DevForge AI is used inside a software project, agents coordinate through plain Markdown files under that project's `.ai/` directory (such as `prd.md`, `design-system.md`, `architecture.md`, `decisions.md`, `tasks.md`, `api-contract.md`, `review-report.md`, and `known-issues.md` when needed). Starter templates for these files are provided under `templates/ai-memory/.ai/`.

### 5. Reusable Starter Templates (`templates/`)

- `templates/ai-memory/` — Reusable `.ai/` project memory and planning starter files.
- `templates/static-web/` — Dependency-free HTML5, CSS3, and vanilla JavaScript starter.
- `templates/local-app/` — Python 3 standard-library (`http.server` + `sqlite3`) local application starter.

## Compatibility & Known Limitations

- **Google Antigravity:** Discovers `AGENTS.md`, `.agents/rules/devforge-core.md`, `.agents/agents.json`, and `.agents/skills/` automatically. In tested configurations where custom subagents are read-only, `orchestrator-pm` uses its documented standalone sequential fallback while `quality-security-reviewer` remains read-only (see `adapters/antigravity/README.md`).
- **OpenCode (V2):** Tested with `opencode v2.4.1` (`opencode debug config` and `opencode debug agents`). Enforces V2 `permissions` including strict read-only `quality-security-reviewer`. Because `.agents/` is a dot-directory, OpenCode's `Glob` may skip `.agents/skills/` unless `hidden: true` is passed—use the `skill` tool or direct file reads (see `adapters/opencode/README.md`).
- **Standalone Mode:** When multi-agent delegation is unavailable, `orchestrator-pm` operates sequentially using `agents/*.md` and `.ai/` memory files, labeling self-checks `Standalone Self-Review (No Tool Isolation)`.
- **Model & Hardware Variance:** Tool availability, hosted free-model quotas, and local-model performance can vary by provider and hardware (for example, local Ollama `llama3.1:8b` timed out after 60 seconds in a tested configuration).
- **Detailed Findings:** See the [Student & Beginner Handbook (Markdown)](docs/guides/DevForge-AI-Student-Beginner-Handbook.md) (Chapters 5, 6, 12, and 15) or the [Printable A4 PDF](docs/guides/DevForge-AI-Student-Beginner-Handbook.pdf).

## Current Status

- **Phase 1 (Complete):** Core foundation (`core/`).
- **Phase 2 (Complete):** Global Skills Library (12 skills in `.agents/skills/`).
- **Phase 3 (Complete):** 8 Canonical Specialist Agents (`agents/`).
- **Phase 4 (Complete):** Shared entry point (`AGENTS.md`) and Platform Adapters (`adapters/antigravity/` and `adapters/opencode/`).
- **Phase 5 (Complete):** Reusable starter templates (`templates/ai-memory/`, `templates/static-web/`, and `templates/local-app/`).
- **Cross-Environment Validation & Public Release Prep (Complete):** Hardened `templates/local-app/` and workflows, validated Antigravity and OpenCode V2 configurations, added the 15-chapter Student & Beginner Handbook (`docs/guides/`), and added MIT [LICENSE](LICENSE), root [.gitignore](.gitignore), and [CONTRIBUTING.md](CONTRIBUTING.md).

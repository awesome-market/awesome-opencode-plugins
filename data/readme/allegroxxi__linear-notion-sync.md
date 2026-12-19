# Agentic Framework Workspace

A TypeScript agentic framework built on an onion (layered) architecture, developed with OpenCode agents and served by oMLX local LLM inference (Qwen4-35B-A3B).

## Architecture

```
src/
├── domain/                  # Core entities, interfaces, prompts (no external deps)
│   ├── interfaces/          # Task, agent contracts
│   ├── implementations/     # Concrete agents (Qwen3Agent, Qwen3CoderAgent, ...)
│   └── prompts/             # Prompt templates
├── application/services/    # Application services (e.g. agent selection)
├── application-services/    # Agent factory, orchestration, runtime implementations
├── infrastructure/          # LLM clients (fast / large / hybrid) on oMLX + shared config
└── tests/                   # Jest test suite (*.test.ts)
```

Dependency rule: `infrastructure` → `application-services` → `domain`. The domain layer has no outward dependencies.

## LLM Integration

The workspace's live agent stack is **OpenCode + oMLX**: an OpenAI-compatible API at `http://127.0.0.1:8000/v1` serving `Qwen4-35B-A3B-oQ4e-mtp` (see `opencode.jsonc`).

The framework's own routing clients target the same oMLX endpoint (`http://127.0.0.1:8000/v1`, migrated off legacy LM Studio in Dec 2026):

- **FastLLMClient** — small, fast model for deterministic tasks and routing decisions
- **LargeLLMClient** — larger model for complex generation
- **HybridLLMClient** — combines both based on task classification

## Commands

```bash
npm start          # Run src/index.ts via ts-node
npm test           # Jest suite (src/tests)
npm run lint       # ESLint with autofix
```

Ad-hoc verification scripts live in `scripts/` — run them from the workspace root (e.g. `npx tsx scripts/<name>.ts`).

## Repository Layout

| Path | Purpose |
|---|---|
| `AGENTS.md` | Agent rules, commands, and documentation routing (start here for agents) |
| `src/` | Application code (onion architecture) |
| `docs/` | Curated documentation: framework, layers, UML diagrams |
| `docs/archive/` | Historical session artifacts (plans, verification reports), grouped by theme |
| `knowledge/` | Reference knowledge base documents |
| `.agents/skills/` | Agent skills (knowledge-ops, find-skills) |
| `scripts/` | Ad-hoc test/verification scripts (not part of the Jest suite) |
| `index.md` | Allegro agent documentation hub |

Historical Qwen3/LM Studio integration notes: `docs/archive/qwen3-integration/`.
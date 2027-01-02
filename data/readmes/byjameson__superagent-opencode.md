# SuperAgent-OpenCode

**A 2027 gift to humanity by Gökhan Çava.**

[![npm](https://img.shields.io/npm/v/superagent-opencode.svg)](https://www.npmjs.com/package/superagent-opencode)
[![npm (DSH)](https://img.shields.io/npm/v/superagent-dsh.svg?label=superagent-dsh)](https://www.npmjs.com/package/superagent-dsh)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D24-brightgreen.svg)](package.json)
[![OpenCode](https://img.shields.io/badge/OpenCode-2.5.1%20%7C%202.6.7%20%7C%202.7.0-blue.svg)](docs/INSTALL.md)

![SuperAgent 10-second rejected-request recovery demo](docs/demo-rejection-recovery.svg)

Local-first memory, lossless archive, and cache-stable context compilation for coding agents.

**Two primary platforms, one engine — both first-class:**

| Platform | Package | Install |
|---|---|---|
| **OpenCode** | `superagent-opencode` | `opencode plugin add superagent-opencode` |
| **DeepSeek Harness** | `superagent-dsh` | `dsh plugin add superagent-dsh@0.1.13` |

Standalone supporting plugins: [SuperAgent-Codex](https://github.com/byjameson/SuperAgent-Codex) and [SuperAgent-Claude](https://github.com/byjameson/SuperAgent-Claude). This repository carries the shared core, the OpenCode plugin, and the Codex/Claude/DSH adapters.

**No second LLM. No embeddings. No network calls. No telemetry. Zero runtime dependencies.** The main agent decides what is worth remembering; SuperAgent archives everything losslessly and keeps the outgoing request small, bounded, and cache-friendly.

**Why SuperAgent?** No second LLM, deterministic compaction (zero summary LLM calls), and lossless recall — [read the differentiator](docs/WHY_SUPERAGENT.md).

## Why this exists

Coding agents burn most of their context on old tool outputs, repeated file reads, and stale conversation. Native compaction replaces history with a summary and calls the model again. SuperAgent takes a different route:

- **Unlock your models with SuperAgent.** Requests that a provider would normally reject as too large can still complete: old tool outputs are compressed in-flight while the originals stay in the lossless archive. **Measured on real providers** with a simulated 42,000-char limit: **OpenCode** baseline aborted at turn 2 with `400 context_length_exceeded` (1/4 checks) while SuperAgent passed **4/4 with 0 rejections**; **DeepSeek Harness 0.4** baseline passed 3/4 with **2 rejections** (peak 62,269 chars) while SuperAgent-DSH passed **4/4 with 0 rejections** (peak 32,948 chars). Both recovered the archived detail after the files were deleted ([OpenCode](docs/BENCHMARK_REJECTION_RECOVERY.md), [DSH](docs/BENCHMARK_DSH_REJECTION_RECOVERY.md), [evidence summary](docs/EVIDENCE_SUMMARY.md)).
- **Archive instead of lose.** Old messages and tool outputs are stored losslessly in local SQLite (FTS5). The model sees short archive notes and can recover exact text on demand via `history`.
- **Structured memory, curated by the main agent.** Facts, decisions, constraints, tasks, and failed attempts are stored with scope, trust/provenance, versions, pinning, and supersede/invalidate/archive operations. Retrieval is deterministic keyword/file matching - no embeddings.
- **Cache-stable context compilation.** Stable system prompt handling, fixed-order tools, monotonic compression/drop boundaries, and the memory block sent as a trailing message keep the provider prompt-cache prefix warm.
- **Deterministic compaction replacement.** When OpenCode asks to compact, the plugin reconstructs a structured summary from memory, recent prompts, archive notes, and open issues - **zero summary LLM calls**.
- **Proactive compaction guard.** While active, the plugin tracks raw archived history growth since the last compaction and asks OpenCode to compact when it crosses configurable thresholds (`compaction.proactive*`), preventing the "disable the plugin on a huge old session → provider 400" footgun.
- **Loop guard.** Repeated identical tool calls (all adapters) and repeated consecutive assistant messages (OpenCode context hook) add a non-destructive `[SuperAgent loop guard]` warning to the next request/tool result instead of letting a stuck session spin silently; configured by `loopGuard.*` and recorded in metrics as `loop_guard_warning`.
- **`/memory` TUI status screen.** The TUI part registers `/memory` (and `superagent` alias) and shows memory counts, archive size, requests, cache hit, tokens, cost, compaction events, and the last compile plan from a lightweight status snapshot (no DB access in the TUI process).
- **Two primary targets, same engine.** OpenCode and DeepSeek Harness are both first-class primary plugins; Codex and Claude Code adapters (MCP + lifecycle hooks) live separately. DSH is a native Cordis plugin with `tools/post-execute` compression and `systemPrompt.context` memory injection; OpenCode adds request-time compilation, deterministic compaction replacement, proactive compaction, and `/memory`.

```text
OpenCode request
      │
      ▼
journal + lossless archive (SQLite/FTS5)
      │
      ▼
context compiler ── budget + archive notes + drops
      │
      ▼
memory block (trailing message) + fixed-order tools + stable prefix
      │
      ▼
provider (prompt cache friendly, fewer fresh tokens)
```

## Quick start

### OpenCode 2.x (clone + local plugin directory)

```sh
git clone https://github.com/byjameson/SuperAgent-OpenCode
```

Then point `opencode.jsonc` at the cloned directory (absolute path; Windows paths work too):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/SuperAgent"]
}
```

Or install from npm (`superagent-opencode` is published) — or use a CLI build that supports Git package installs:

```sh
npx superagent-opencode                 # one-command installer (runs: opencode plugin add superagent-opencode)
# or:
opencode plugin add superagent-opencode
# or:
opencode plugin add github:byjameson/SuperAgent-OpenCode
```

The package exports its OpenCode server part at `./server`, and `npm run e2e:opencode-package` verifies the package-directory loading path. Restart OpenCode after installing. Data lives in `~/.superagent/engine` by default (`SUPERAGENT_DIR` or `ADAPTIVE_MEMORY_DIR` overrides it; an existing legacy `~/.adaptive-memory/engine` directory is reused automatically).

### From source (works without a build step for OpenCode)

Create a project-local bridge at `.opencode/plugins/superagent/index.ts`:

```ts
export { default } from "<ABSOLUTE-PATH-TO>/SuperAgent/src/adapters/opencode/index.ts";
```

Start OpenCode in that project. For a global install, place the same bridge in `~/.config/opencode/plugins/superagent/index.ts` (on Windows `C:\Users\<you>\.config\opencode\plugins\...`). Full instructions, configuration, and uninstall steps: [`docs/INSTALL.md`](docs/INSTALL.md).

### DeepSeek Harness plugin (primary)

The standalone DSH plugin lives in its own repository: [byjameson/SuperAgent-DSH](https://github.com/byjameson/SuperAgent-DSH). It exposes the same `memory`, `memory_search`, and `history` tools as a Cordis plugin (`superagent-dsh`), compresses large tool outputs in-flight via `tools/post-execute`, and injects the project memory block through `systemPrompt.context`. It is listed in the [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) catalog (`memory` category).

```sh
npx superagent-dsh                      # one-command installer
# or:
dsh plugin add superagent-dsh@0.1.13
```

### Codex plugin (OpenAI)

The standalone Codex plugin marketplace is [byjameson/SuperAgent-Codex](https://github.com/byjameson/SuperAgent-Codex):

```sh
npx superagent-codex                    # one-command installer
# or:
codex plugin marketplace add byjameson/SuperAgent-Codex
codex plugin add superagent@superagent-marketplace
```

Local generation from this repository is also available: `npm run codex:plugin -- --out <dir> --data-dir <dataDir>`.

### Claude Code plugin

The standalone Claude Code plugin marketplace is [byjameson/SuperAgent-Claude](https://github.com/byjameson/SuperAgent-Claude):

```sh
npx superagent-claude                   # one-command installer
```

Or inside Claude Code:

```text
/plugin marketplace add byjameson/SuperAgent-Claude
/plugin install superagent@superagent-marketplace
```

Local generation from this repository: `npm run claude:plugin -- --out <dir>`.

Codex and Claude Code adapters provide the shared memory/archive core + MCP tools + lifecycle hooks (partial parity: hooks can add context but do not rewrite requests or replace native compaction outside OpenCode).

### Verify and inspect

```sh
npm test             # 106 unit/integration tests
npm run typecheck
npm run build
npm run cli -- stats --data-dir "$HOME/.superagent/engine"
npm run cli -- memories --project <id>
npm run cli -- history "query"
```

The E2E suites run the real OpenCode CLI against a local mock provider (no API key, no cost):

```sh
npm run e2e:opencode              # project-local bridge
npm run e2e:opencode-package      # package.json ./server exports path
npm run e2e:opencode-proactive    # proactive compaction + TUI status snapshot
npm run e2e:opencode-global       # global XDG plugin path
npm run e2e:first-turn
npm run e2e:revert-fork
npm run e2e:late-attach
npm run e2e:late-attach-full
npm run e2e:compaction
```

Multi-repetition and real-task-pack benchmarks (paid; see [`docs/BENCHMARK_MULTI_REP.md`](docs/BENCHMARK_MULTI_REP.md)):

```sh
npm run bench:multi -- --suite local --tasks all --arms baseline,plugin,plugin-minimal --reps 3 --dry-run
```

Set `OPENCODE_BIN` to test a specific OpenCode executable.

## Configuration highlights

Configuration lives in `<dataDir>/config.json` (start from [`examples/config.json`](examples/config.json)), environment variables, or inline plugin options. Key knobs:

| Setting | Default | What it does |
|---|---|---|
| `promptOptimizer.mode` | `"audit"` | **Preserves the host system prompt** (OpenCode instructions, AGENTS.md, skills, agent personas) and only reports findings. Set `"plugin"` to opt into the compact, deterministic plugin-owned prompt for maximum prompt-cache/token savings; `"minimal"` strips all system text; `"safe"`/`"custom"` remove only explicitly blocklisted sources/lines. |
| `cacheOptimizer.preserveStablePrefix` | `true` | Cache-stable compression (quantized batches, monotonic drops). `false` = eager token-saving mode. |
| `budgets.stickyTier` | `true` | Picks one budget tier per session and keeps it, so the compress/drop set of old messages does not flip request-to-request and break the prefix cache. |
| `memoryInjection.taskSelection` | `"focused"` | Injects the current task chain, linked records, goals, guardrails, and keyword/file hits instead of every open task. `"all"` restores the full list. |
| `context.skipChildSessions` | `true` | Skips `task` subagent child sessions (forks stay active). Prevents subagent request amplification. |
| `compaction.replaceNative` | `true` | Deterministic compaction reconstruction with no summary LLM call; `fallbackEnabled` keeps native compaction as a fallback. |
| `compaction.proactive` | `true` | Requests host compaction when newly archived history since the last compaction reaches `proactiveMinArchivedMessages` (120) or `proactiveMaxChars` (400,000), keeping raw stored history bounded while the plugin is active. |
| `retention.redactSecrets` | `false` (core) / `true` in `examples/config.json` | Pattern-based redaction of common API keys, tokens, Bearer headers, private keys, and password assignments at archive/memory ingest. Keep `false` for a byte-lossless archive. |
| `tools.maxResponseChars` / `historyRetrieveMaxChars` | `8000` / `6000` | Caps memory/history tool responses; raise them if single-call retrieval matters more than tokens. |

Full configuration reference: [`docs/INSTALL.md`](docs/INSTALL.md). Architecture and safety notes: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`SECURITY.md`](SECURITY.md), [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md).

## Compaction and system prompt behavior

SuperAgent does not disable your harness's compaction.

| Harness | Compaction | System prompt |
|---|---|---|
| OpenCode | Host compaction stays active. By default (`compaction.replaceNative: true`) the summary is produced deterministically from structured memory, with no summary LLM call; `compaction.proactive: true` asks OpenCode to compact when archived history grows past thresholds. Set `compaction.replaceNative: false` to let OpenCode's native LLM summary run; set `compaction.proactive: false` to stop proactive compaction requests. | Preserved by default (`promptOptimizer.mode: "audit"`). Opt in to `mode: "plugin"` to replace it with SuperAgent's compact stable prompt, or `"minimal"` to remove system prompt text. |
| DeepSeek Harness | Native DSH compaction is unchanged; `tools/post-execute` compresses very large tool outputs into lossless archive notes (`dsh.compressToolOutputs`, threshold `dsh.compressToolOutputChars` = 20000). | Host prompt unchanged; the project memory block is added via `systemPrompt.context`. |
| OpenAI Codex | Native compaction stays active (summary not replaced); `PreCompact`/`PostCompact` lifecycle metrics; `SessionStart` (`compact`) re-injects memory; `PostToolUse` compresses very large tool outputs via hook `decision: "block"` archive note (`codex.compressToolOutputs`, threshold `codex.compressToolOutputChars` = 20000). No old-history rewrite. | Host prompt unchanged; the memory block is added as hook `additionalContext` on `UserPromptSubmit` and after compaction. |
| Claude Code | Native compaction summary stays active, steered by `PreCompact` deterministic structured-memory instructions (`claude.compactInstructions`); `SessionStart` (`source: "compact"`) re-injects memory after compaction; `PostToolUse` compresses very large Bash/MCP/string outputs into archive notes (`claude.compressToolOutputs`, threshold `claude.compressToolOutputChars` = 20000). No deterministic summary replacement and no old-history rewrite. | Host prompt unchanged; the memory block is added as hook `additionalContext` on `UserPromptSubmit` and after compaction. |

To keep OpenCode's native compaction summary and turn off proactive requests:

```json
{
  "compaction": { "replaceNative": false, "proactive": false },
  "promptOptimizer": { "mode": "audit" }
}
```

## Measured results

All numbers are from committed benchmark runs; full methodology, per-task tables, and caveats are in [`docs/BENCHMARK_REAL_API.md`](docs/BENCHMARK_REAL_API.md), [`docs/BENCHMARK.md`](docs/BENCHMARK.md), and [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md).

| Experiment | Result |
|---|---|
| **Local isolated coding suite** (10 mini-repo tasks x 3 arms, 30/30 runs passed every check; `plugin` arm used `promptOptimizer.mode: "plugin"`) | Plugin vs baseline: **fresh prompt -47.4%**, cache hit **88.9% vs 82.3%** (+6.6pp), total prompt **-16.1%**, completion **-13.2%**, estimated cost **-28.4%** (fresh $0.06/M, cached $0.003/M, output $0.24/M). Plugin vs `plugin-minimal`: fresh **-68.1%**, total prompt **-14.6%**, cache hit **+18.6pp**, completion **-15.3%**, cost **-44.5%**. |
| **Prompt A/B** (3 repetitions x 9 tasks x 2 arms, plugin prompt vs minimal; 54 arm-runs) | Correctness identical (100% both arms). Fresh prompt **-12.4%** (pair p=.10, task-cluster p=.27), completion **-19.0%** (cluster p=.035, lower in all 3 reps), cache hit **+12.3pp** (pair p=.01, cluster p=.17). Total prompt essentially flat (-2.4%, not significant). |
| **Rejected-request recovery** (real API, simulated 42,000-char request limit, 2026-12-31) | Baseline **1/4**, aborted at turn 2 with `400 context_length_exceeded (43,310 > 42,000)`; plugin **4/4**, **0 rejections**, recovered `RED-9042` from the lossless archive after files were deleted. Details: [`docs/BENCHMARK_REJECTION_RECOVERY.md`](docs/BENCHMARK_REJECTION_RECOVERY.md). |
| **Live Codex E2E on OpenAI** (2027-01-01) | Codex CLI 0.179.0 with desktop auth: MCP `memory` stored a project fact, a fresh session recalled it without tools, **0 adapter errors**. Details: [`docs/CODEX_LIVE_E2E.md`](docs/CODEX_LIVE_E2E.md). |
| **Live DeepSeek Harness E2E** (2027-01-01) | DSH 0.4.0-rc.2 headless + real `deepseek-v4.1-flash-1214` model: `memory` stored a project fact, fresh session recalled it via `systemPrompt.context` without tools, **0 adapter errors**; `dsh plugin add superagent-dsh@0.1.10` verified in isolated profile. Details: [`docs/DSH_LIVE_E2E.md`](docs/DSH_LIVE_E2E.md). |
| **DSH rejected-request recovery** (real API, simulated 42,000-char cap, 2027-01-01) | Three ~26 KB reads → delete → recover `RED-9042`: baseline (native DSH overflow recovery) **3/4** with **2 provider rejections** (peak 62,269 chars) and no lossless retrieval; SuperAgent-DSH **4/4**, **0 rejections** (peak 32,948 chars), recovered the code via `history`. Details: [`docs/BENCHMARK_DSH_REJECTION_RECOVERY.md`](docs/BENCHMARK_DSH_REJECTION_RECOVERY.md). |
| **Live Claude Code E2E** (2027-01-01) | Claude Code 2.1.358 + real `claude-haiku-5-5` model: MCP `memory` stored a project fact, fresh session recalled it without tools via hook `additionalContext`, **0 adapter errors**, total API cost under $0.01. Details: [`docs/CLAUDE_LIVE_E2E.md`](docs/CLAUDE_LIVE_E2E.md). |
| **Deterministic compaction vs OpenCode native compaction** (mock E2E 27/27; real-API `compaction-recall`, 4 fixed runs) | Zero summary LLM request in the plugin path. Plugin recovered the code **4/4 runs** (3/3 checks each); baseline native compaction (real summary LLM calls) recovered it **2/4 runs**. Clean completed pair (fresh run 2, both recover): prompt **-12.2%**, fresh **-85.0%**, peak chars **-47.1%**, completion +14.8%; large completed pair (fixed run 1): prompt **-91.2%** / completion **-94.3%**. Details: [`docs/BENCHMARK_NATIVE_COMPACTION.md`](docs/BENCHMARK_NATIVE_COMPACTION.md). |
| **Cross-session recall** (fresh session after both arms' session stores cleared; two models) | Plugin **7/7 runs passed**; baseline **0/7** (could not recall facts). |
| **Fair archive recall** (simulated 120k-char limit, both arms 4/4) | Plugin prompt **-57.4%**, completion **-51.6%**, peak request chars **-61.6%**, main requests 9 vs 14. |
| **Trivial cold-start** (3 paid smoke runs) | Plugin still costs **+5.6% prompt** vs baseline (only the `memory` tool exposed lazily). |

**Honest caveats:** these are small, mostly synthetic tasks on one provider (OpenDesign Go) and two DeepSeek models, with some single runs. Results support **conditional superiority** (long sessions, archive recall, compaction, cross-session memory, cache-friendly token efficiency), not absolute superiority on every workload. The default `promptOptimizer.mode` is now `"audit"` (host prompt preserved); the local-suite `plugin` arm explicitly opted into `"plugin"` mode. Some runs showed higher completion tokens or fresh-token share depending on the task and cache-discount regime - see the benchmark docs and `KNOWN_LIMITATIONS.md` before quoting numbers.

## How it compares

Public project data as of December 2026; this is a feature/positioning comparison, not a head-to-head benchmark. Every project below is evolving - check the links for current details.

| Project | Primary focus | Extra LLM / embeddings | Lossless archive + recall | Deterministic compaction (no summary call) | Harnesses |
|---|---|---|---|---|---|
| **SuperAgent** (this repo) | Structured memory + lossless archive + cache-stable context compiler | No second LLM, no embeddings | Yes (SQLite/FTS5 + `history`) | Yes | OpenCode, DeepSeek Harness, Codex, Claude Code |
| [opencode-dynamic-context-pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning) | Model-driven context pruning and tool-output pruning | Model-driven pruning calls | Limited | No | OpenCode |
| [opencode-mem](https://github.com/tickernelz/opencode-mem) | Persistent vector memory, auto-capture, user profile, web UI | Background LLM + local embeddings | Memory store; not a request-time lossless archive | No | OpenCode |
| [opencode-acp](https://github.com/ranxianglei/opencode-acp) / [billion-context](https://github.com/ranxianglei/billion-context) | Model-driven hierarchical context compression | Model-driven compression | Compressed context, not full lossless archive | No | OpenCode, pi, omp |
| [opencode-working-memory](https://github.com/sdwolf4103/opencode-working-memory) | Workspace memory + hot session state piggybacking compaction | No extra calls | No lossless archive | Piggybacks native compaction | OpenCode |
| [Agent-Memory-CREMATOR](https://github.com/zman406986/Agent-Memory-CREMATOR) | Tiered fold/summarize compaction with recall IDs | Uses the main agent for prune decisions | Recall IDs + saved content | Partially (tiered fold/summarize) | dsh, OpenCode |

**Where SuperAgent is different:** it combines structured memory, a lossless recall archive, deterministic compaction, cache-stable request compilation, and multiple harness adapters in one local-first engine with no second model provider. **Where it is behind:** packaging/UX polish and community size - larger projects have web UIs, TUI commands, npm one-liners, and bigger real-task benchmarks. If you need a drop-in polished memory UI today, `opencode-mem` is further along; if you need maximum token/cache control with no extra LLM calls and a lossless archive, SuperAgent targets that niche.

## Privacy and safety

- All data is local: SQLite (`memory.db`) under the data directory, no network calls, no telemetry.
- The archive is **lossless by default** (raw messages/tool outputs stay in SQLite). `examples/config.json` enables pattern-based secret redaction (`retention.redactSecrets: true`); the core default is `false` to preserve byte-lossless archives.
- The database and plain backups are **not encrypted**; use OS disk encryption or `npm run cli -- backup <dest> --encrypt` (AES-256-GCM) for encrypted backups.
- Memory/tool writes cannot self-assign user/project trust or pin records without grounding in an original user message or archived output.
- See [`SECURITY.md`](SECURITY.md) for reporting and data-at-rest details, and [`docs/SECURITY_AUDIT.md`](docs/SECURITY_AUDIT.md) for the self-audit, hardening checklist, and encryption options (AES-256-GCM encrypted backups via `ADAPTIVE_MEMORY_BACKUP_KEY`; POSIX data-dir/file permissions `0700`/`0600`).

## Disabling and uninstalling

- **Quick off switch:** set `"enabled": false` in `<dataDir>/config.json` and restart OpenCode.
- **Remove the plugin:** remove the package entry / bridge directory and restart OpenCode.
- **Important for long sessions:** the plugin keeps outgoing requests small by compiling them at request time. Proactive compaction (`compaction.proactive`, on by default) requests a deterministic host compaction once raw archived history grows past the thresholds, so stored history stays bounded while the plugin is active. On sessions that were already huge before upgrading (or if proactive compaction is disabled), run `/compact` **while the plugin is still active** before disabling/uninstalling, or start fresh sessions; otherwise native requests/compaction may exceed the provider's context limit and fail with a 400 error. Engine data itself remains in `~/.superagent/engine` until you delete it.
- **Rollback memory state:** `npm run cli -- rollback <checkpointId>` or the OpenCode revert event; details in [`docs/ROLLBACK.md`](docs/ROLLBACK.md).

## Project layout

```text
src/core/                  harness-independent engine (SQLite memory, archive, context compiler, budget, prompt optimizer, checkpoints, CLI)
src/adapters/opencode/     OpenCode adapter (plugin object, message analysis, compaction replacement, TUI /memory part, status snapshot)
src/adapters/codex/        Codex MCP server + hook CLI + local marketplace generator
src/adapters/claude/       Claude Code MCP server + hook CLI + plugin/marketplace generator
src/adapters/deepseek-harness/  DeepSeek Harness Cordis plugin + package generator
tests/                     106 node:test tests
benchmark/                 offline/task-focus/perf/real-API A/B, multi-rep/task-pack orchestrator + real OpenCode mock E2E suites
docs/                      architecture, install, benchmarks, testing, known limitations, rollback
```

## Early users & feedback

SuperAgent is early. If you try it on OpenCode or DeepSeek Harness, please share what happened — a real session, a benchmark, a bug, or a missing feature. These reports are what turn the measured tests into social proof and shape the roadmap.

- **[Share a usage report](https://github.com/byjameson/SuperAgent-OpenCode/issues/new?template=usage_report.yml)** (harness, version, what worked, what broke)
- **[Open an issue for a bug or feature](https://github.com/byjameson/SuperAgent-OpenCode/issues)** (check `docs/KNOWN_LIMITATIONS.md` first)
- If SuperAgent saved a session or a request for you, **star the repo** so other OpenCode/DSH users can find it.

## Documentation

- [`docs/DEMO.md`](docs/DEMO.md) - 10-second rejected-request recovery demo and repro commands
- [`docs/INSTALL.md`](docs/INSTALL.md) - install, configuration, CLI, disable/uninstall
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) - engine design and data model
- [`docs/BENCHMARK_REAL_API.md`](docs/BENCHMARK_REAL_API.md) - real-API methodology and full results
- [`docs/BENCHMARK.md`](docs/BENCHMARK.md) / [`docs/BENCHMARK_OFFLINE.md`](docs/BENCHMARK_OFFLINE.md) - offline A/B and cache modeling
- [`docs/KNOWN_LIMITATIONS.md`](docs/KNOWN_LIMITATIONS.md) - verified gaps and honest limits
- [`docs/WHY_SUPERAGENT.md`](docs/WHY_SUPERAGENT.md) - no second LLM, deterministic compaction, lossless recall
- [`docs/SECURITY_AUDIT.md`](docs/SECURITY_AUDIT.md) - self-audit, hardening checklist, encryption options
- [`docs/CODEX_LIVE_E2E.md`](docs/CODEX_LIVE_E2E.md) - live OpenAI Codex E2E results
- [`docs/DSH_LIVE_E2E.md`](docs/DSH_LIVE_E2E.md) - live DeepSeek Harness 0.4 E2E with a real model
- [`docs/CLAUDE_LIVE_E2E.md`](docs/CLAUDE_LIVE_E2E.md) - live Claude Code 2.1.358 E2E with a real model
- [`docs/BENCHMARK_REJECTION_RECOVERY.md`](docs/BENCHMARK_REJECTION_RECOVERY.md) - rejected-request recovery measurement
- [`docs/EVIDENCE_SUMMARY.md`](docs/EVIDENCE_SUMMARY.md) - all rejected-request runs, raw JSON links, and what is not yet proven
- [`docs/BENCHMARK_NATIVE_COMPACTION.md`](docs/BENCHMARK_NATIVE_COMPACTION.md) - fair A/B vs OpenCode built-in compaction (native summary LLM)
- [`docs/BENCHMARK_DSH_REJECTION_RECOVERY.md`](docs/BENCHMARK_DSH_REJECTION_RECOVERY.md) - DSH rejected-request recovery A/B (native overflow recovery vs SuperAgent-DSH)
- [`docs/TESTING.md`](docs/TESTING.md) - test suites and how to run them
- [`docs/BENCHMARK_MULTI_REP.md`](docs/BENCHMARK_MULTI_REP.md) - multi-repetition and real-task-pack benchmark orchestrator
- [`CONTRIBUTING.md`](CONTRIBUTING.md) - development workflow
- [`CHANGELOG.md`](CHANGELOG.md) - release history

## Connect & support

If SuperAgent helps you, you can support its development:

- **GitHub Sponsors (preferred):** https://github.com/sponsors/byjameson
- **Crypto donations** — double-check the network and full address before sending; crypto transfers are irreversible:
  - **EVM-compatible networks** (Ethereum, BNB Smart Chain, Polygon, Optimism, Arbitrum One, Base, Avalanche C-Chain): `0xa4dEc84Fe6F13c8A3b8707446D6892a6E272285c`
  - **Solana:** `EDqs8w4JkS5vAAfxmsB7fAQwoauEYufYXvMWFW9aYPdc`
  - **Bitcoin:** `bc1qsq4mdtf0dlfvppllqwdaknxrq6xkjgsrx6ctgm`

Donations fund development time, compute, and maintenance. They do not buy influence over results, reviews, or roadmap decisions.

**Connect:** [GitHub](https://github.com/byjameson) · [X](https://x.com/aigokhan) · [LinkedIn](https://www.linkedin.com/in/g%C3%B6khan-cava-874a32157/) · [dev.to](https://dev.to/mycute_97b39c4e34027570f9) · [Instagram](https://instagram.com/quantsinner) · [Medium](https://medium.com/@myredditacc9393) · gokhancava@gmail.com

## License

MIT - see [`LICENSE`](LICENSE).

**SuperAgent** — a 2027 gift to humanity by [Gökhan Çava](https://github.com/byjameson).

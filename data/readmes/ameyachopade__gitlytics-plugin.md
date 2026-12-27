<div align="center">

<img src="https://raw.githubusercontent.com/ameyachopade/gitlytics/main/assets/logo.png" alt="Gitlytics Logo" width="140" />

# Gitlytics Agent Plugin & Skills

### Official MCP Server Config, Agent Skills (`npx skills`), and Antigravity Plugin for Gitlytics

<!-- GITLYTICS:ECOSYSTEM_BADGES:START -->
[![PyPI](https://api.gitlytics.dev/api/badge/pypi/gitlytics.svg?label=PyPI&color=E25A1C&theme=gitlytics-dark&variant=clay)](https://pypi.org/project/gitlytics/)
[![npm](https://api.gitlytics.dev/api/badge/npm/@gitlytics/cli.svg?label=npm&color=E25A1C&theme=gitlytics-dark&variant=clay)](https://www.npmjs.com/package/@gitlytics/cli)
[![License](https://api.gitlytics.dev/api/badge/static.svg?label=License&message=Apache+2.0&color=334155&theme=gitlytics-dark&variant=clay)](LICENSE)
[![Agent Skills](https://api.gitlytics.dev/api/badge/skills/ameyachopade/gitlytics-plugin.svg?label=skills.sh&color=334155&theme=gitlytics-dark&variant=clay)](https://skills.sh/ameyachopade/gitlytics-plugin)
[![MCP](https://api.gitlytics.dev/api/badge/static.svg?label=MCP&message=OAuth+2.1&color=E25A1C&theme=gitlytics-dark&variant=clay)](https://docs.gitlytics.dev/mcp)

<br/>

[![Home](https://api.gitlytics.dev/api/badge/static.svg?label=Site&message=gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://gitlytics.dev)
[![Dashboard](https://api.gitlytics.dev/api/badge/static.svg?label=App&message=dashboard.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://dashboard.gitlytics.dev)
[![Portfolio](https://api.gitlytics.dev/api/badge/static.svg?label=Portfolio&message=portfolio.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://portfolio.gitlytics.dev)
[![Widgets](https://api.gitlytics.dev/api/badge/static.svg?label=Widgets&message=widgets.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://widgets.gitlytics.dev)
[![Docs](https://api.gitlytics.dev/api/badge/static.svg?label=Docs&message=docs.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://docs.gitlytics.dev)
[![Blog](https://api.gitlytics.dev/api/badge/static.svg?label=Blog&message=blog.gitlytics.dev&color=334155&theme=gitlytics-dark&variant=clay)](https://blog.gitlytics.dev)
<!-- GITLYTICS:ECOSYSTEM_BADGES:END -->

<br/>

Connect **Antigravity**, **Claude Code**, **Grok Build**, **Codex**, and **OpenCode** (plus any MCP or `npx skills` compatible agent) to Gitlytics' Git Intelligence platform with 7 cohesive skills and 3 delegate agents: **Code Guard**, **Security Deep Scan & Delta Scan**, **Triage Inbox**, Cloud AST analytics, 12 canonical Cloud MCP tools across 5 composable toolsets, 10 uniform local MCP tools, 4 interactive MCP Apps, persistent telemetry, and 50-card / 50-theme / 50-variant SVG/2x PNG README widgets.

<br/>

**[Quick Start](#-quick-start)** · **[Cloud MCP Tools](#-exposed-cloud-mcp-tools-12-canonical-tools)** · **[Local MCP Tools](#-optional-localoffline-stdio-mode-gitlytics-v0140)** · **[MCP Apps](#-interactive-mcp-apps)** · **[Skills & Agents](#included-skills-7-and-agents-3)** · **[Distribution](#distribution-per-host)** · **[Structure](#-repository-structure)** · **[Ecosystem](#-the-gitlytics-ecosystem)**

</div>

---

## Quick Start

### 1. Install Agent Skills via Vercel CLI (`skills.sh`)

Works across Claude Code, Cursor, Codex, OpenCode, and Antigravity:

```bash
npx skills add ameyachopade/gitlytics-plugin -g
```

Install an individual skill:

```bash
npx skills add ameyachopade/gitlytics-plugin@gitlytics-setup -g
npx skills add ameyachopade/gitlytics-plugin@gitlytics-security -g
npx skills add ameyachopade/gitlytics-plugin@gitlytics-guard -g
npx skills add ameyachopade/gitlytics-plugin@gitlytics-triage -g
npx skills add ameyachopade/gitlytics-plugin@gitlytics-analytics -g
npx skills add ameyachopade/gitlytics-plugin@gitlytics-automation -g
npx skills add ameyachopade/gitlytics-plugin@gitlytics-showcase -g
```

### 2. Connect the Hosted Cloud MCP Server (Zero Python / Zero Key Required)

Choose the endpoint that matches your workflow:
* **1-Click OAuth 2.1 Sign-In (All 12 canonical tools - public + private workspace + security + guard + triage + portfolio):** `https://api.gitlytics.dev/mcp-oauth`
* **Zero-Login Public Mode (4 public tools immediately: `widgets`, `gitlytics_docs`, `public_profile`, `package_telemetry`):** `https://api.gitlytics.dev/mcp`
* **Composable Toolset Endpoints (5 toolsets):** Connect to `https://api.gitlytics.dev/mcp/x/{toolset}` (`core`, `security`, `triage`, `showcase`, `docs`) or send `X-MCP-Toolsets: core,security` to keep agent context lean.
* **Headless / CI Fallback:** `https://api.gitlytics.dev/mcp` with a scoped `glt_live_...` API key from [dashboard.gitlytics.dev/integrations](https://dashboard.gitlytics.dev/integrations).
* **Optional Per-Request Security Headers:** Send `X-MCP-Readonly: true` to block writes/refreshes, and/or `X-MCP-Lockdown: true` to redact untrusted free-text prose (prompt-injection defense) while preserving measured metrics. Send `X-MCP-Exclude-Tools` to hide specific tools per request.

**Antigravity / Cursor / Windsurf / VS Code / OpenCode (`mcp_config.json` / `mcp.json` - 1-Click OAuth 2.1 Sign-In):**
```json
{
  "mcpServers": {
    "gitlytics": {
      "type": "http",
      "url": "https://api.gitlytics.dev/mcp-oauth"
    }
  }
}
```

**Public Widgets, Docs & Telemetry Only (Zero Login Required):**
```json
{
  "mcpServers": {
    "gitlytics": {
      "type": "http",
      "url": "https://api.gitlytics.dev/mcp"
    }
  }
}
```

**CLI Agents (Claude Code / Codex):**
```bash
# Claude Code - 1-click OAuth 2.1 sign-in (all 12 canonical tools)
claude mcp add --transport http gitlytics https://api.gitlytics.dev/mcp-oauth

# Claude Code - zero-login public tools only
claude mcp add --transport http gitlytics https://api.gitlytics.dev/mcp

# Claude Code - single composable toolset (core, security, triage, showcase, or docs)
claude mcp add --transport http gitlytics https://api.gitlytics.dev/mcp/x/security

# Codex - 1-click OAuth 2.1 sign-in
codex mcp add gitlytics --url https://api.gitlytics.dev/mcp-oauth
```

**Headless / CI API Key Fallback:**
Pass `Authorization: Bearer ${GITLYTICS_API_KEY}` in your client's `headers` on `https://api.gitlytics.dev/mcp` (or `--header "Authorization: Bearer ${GITLYTICS_API_KEY}"` in Claude Code).

### 3. Optional Local/Offline Stdio Mode (`gitlytics v0.14.0+`)

For privacy-first users querying local `traffic_*.csv` archives or running pure-Git pre-edit risk gates, audits, and release checks without touching Gitlytics Cloud:

```bash
pip install "gitlytics>=0.14.0"
# Optional pandas/numpy extra for dataframe workflows:
# pip install "gitlytics[dataframe]>=0.14.0"
export GITLYTICS_TOKEN="your_github_token_in_env"

# Local stdio MCP server (zero extra MCP dependencies; 10 uniform local_* tools)
gitlytics mcp --data-dir ./data

# Hardened local stdio MCP with toolset selection & prompt-injection lockdown
gitlytics mcp --data-dir ./data --readonly --lockdown --toolsets vault,git,widgets --exclude-tools local_fetch_traffic

# Pure-Git offline behavioral risk gate, audit & 4-pillar health analysis (zero token required)
gitlytics analyze . --files src/auth.py src/router.py --bucket source_code --profile auto --json
gitlytics analyze . --staged --json
gitlytics audit . --days 90 --json
```

**10 Uniform Local Stdio Tools (3 Local Toolsets):**
* **`vault`:** `local_vault_summary`, `local_query_csv_vault`, `local_fetch_traffic`, `local_sync_archive`, `local_star_history`
* **`git`:** `local_repo_analyze`, `local_gate_check`, `local_release_check`, `local_repo_audit`
* **`widgets`:** `local_widget_embed`
* **CLI flags & env vars:** `--readonly`, `--lockdown`, `--toolsets` (`GITLYTICS_MCP_TOOLSETS`), `--exclude-tools` (`GITLYTICS_MCP_EXCLUDE_TOOLS`).
* **Silent backward-compatible legacy aliases:** `local_build_widget_embed` and `local_build_widget_batch` route to `local_widget_embed`; `analyze_local_repo` and `local_analyze_repo` route to `local_repo_analyze`.

Local analysis automatically loads declarative repository rules from `.gitlytics.yml` (or `.gitlytics.yaml`). See [mcp_config.local.json](mcp_config.local.json) for the local stdio configuration template.

---

## Exposed Cloud MCP Tools (12 Canonical Tools)

All 12 hosted tools (Streamable HTTP MCP `2025-06-18` / `2025-03-26`) return compact structured JSON with a uniform top-level `meta` envelope, default to `response_format="concise"` (pass `"detailed"` for full records), and support opaque `limit`/`cursor` pagination on list-returning endpoints.

**5 Composable Toolsets (`X-MCP-Toolsets` or `/mcp/x/{toolset}`):**
* `core`: `workspace_overview`, `repo_traffic`, `repo_intelligence`, `repo_health`
* `security`: `repo_security`, `repo_guard`
* `triage`: `workspace_triage`
* `showcase`: `widgets`, `portfolio`, `public_profile`, `package_telemetry`
* `docs`: `gitlytics_docs`

*Silent backward-compatible legacy aliases:* `widget_catalog`, `widget_embed`, and `open_widget_studio` route to `widgets` (with preset `action`); `manage_portfolio` routes to `portfolio`.

### Public Tools (No API Key Needed)

| Tool | Purpose |
| :--- | :--- |
| `widgets` | Unified widget catalog, validator, and studio: browse all 50 profile cards, 50 themes, 50 visual variants (25 Studio + 25 Shader), shapes, and 200 verified tech logo slugs (`action="catalog"`, `section="logos"` + `query` or `queries=[...]` up to 25); validate/generate 1 to 30 SVG URLs, Markdown, HTML, and `<picture>` embeds (`action="embed"`); or launch the interactive Widget Studio MCP App (`action="studio"`). |
| `gitlytics_docs` | Searches curated public Gitlytics documentation offline (`.gitlytics.yml` schema, CLI commands, Cloud and Local MCP tools/toolsets, Widgets Studio, Portfolio, and GitHub Action scheduling) with zero login required. |
| `public_profile` | Fetches cached public GitHub user stats (`username`), top repositories, and optional cumulative star history & milestone projection (`owner`, `repo`, `include_star_history`, `limit`, `response_format`). |
| `package_telemetry` | Fetches cached download counts (`downloads_last_day`/`week`/`month`) and latest version metadata for `ecosystem` (`pypi`, `npm`, `crates`, `docker`) and `package` (`response_format`). |

### Authenticated Cloud Tools (OAuth 2.1 or `glt_live_...` Scoped API Key)

| Tool | Required Scope | Purpose |
| :--- | :--- | :--- |
| `workspace_overview` | `read:traffic` | Aggregates connected repos, traffic totals, and anomaly signals (`action="overview"`, `include=["repos", "summary", "anomalies"]`), checks connection status (`action="connection_status"`), or builds a single-call executive brief (`action="repo_brief"` combining traffic, health, security, and guard status). Supports optional `org` rollup filter and `include_health=true` (`read:analysis`). |
| `repo_traffic` | `read:traffic` (`write:refresh` to sync) | Queries archived views, unique visitors, clones, referrers, and top paths (up to 365 days; `daily`, `weekly`, or `summary`; `response_format` + `limit`/`cursor`), or triggers an on-demand cooldown-bounded refresh (`refresh=true`, 5m cooldown). |
| `repo_intelligence` | `read:traffic` (`read:analysis` enriches findings) | Runs the **Pre-Edit Behavioral Risk Gate** (`files=[...]` 1..50 paths or `pr_number`, plus `bucket_filter="source_code"|"tests"|"docs"|"config_manifest"|"generated_vendor"|"all"` returning `risk_level`, `file_profiles`, `missing_cochange_files`, `matched_rules`, `suggested_reviewers`, `head_ci_status`, AST cyclic dependency & God Module signals, `guardrail_checks`), **DORA delivery metrics** (`include_dora=true`), **PR review triage & CODEOWNERS drift** (`include_pr_triage=true`), **Security/SBOM posture** (`include_security=true`), **CI Observability** (`failed_step`), **CHAOSS community health**, **Issue Context Pack** (`issue_number`), **period-over-period comparison** (`compare_periods=true`), traffic anomalies, 7d pre/post release impact (`include_releases`, `release_tag`), 8-check OSS readiness (`include_readiness`), and linked package telemetry (`include_packages`). |
| `repo_health` | `read:analysis` (`write:refresh` to run) | Reads the unified **4-pillar health scorecard** (`health_score_breakdown` tailored to `solo_oss` or `team` profile modes), explicit **Measured vs AI Synthesis provenance** (`provenance.metrics="measured"`, `provenance.narrative="ai_synthesis"|"stale_ai_synthesis"|"deterministic_fallback"`), `working_agreements`, `deterministic_recommendations`, `engineering_findings`, `score_history`, and `progress_since_last` (`include_history`, `response_format`, `limit`/`cursor`), or runs a fresh audit (`refresh=true`, 6h cooldown). |
| `repo_security` | `read:security` (`write:security` to mutate) | Inspects Deep Scan findings, supply chain advisories, workspace-wide SBOM package impact (`action="supply_chain_impact"`), SARIF 2.1.0 exports (`action="sarif"`), and suppression learnings (`action="learnings"`), or triggers/cancels scans (`action="trigger_scan"`, `action="cancel_scan"`), updates findings (`action="update_finding"`), generates fixes (`action="generate_fix"`), and opens Fix PRs (`action="create_fix_pr"`). |
| `repo_guard` | `read:guard` (`write:guard` to mutate) | Reads repository guard policies (`action="policy"`), review threads (`action="threads"`), PR walkthroughs (`action="pr_walkthrough"`), and pre-merge checks (`action="pre_merge_checks"`), or runs guard checks (`action="run"`), posts review suggestions (`action="post_suggestion"`), and opens Fix PRs (`action="create_fix_pr"`). |
| `workspace_triage` | `read:triage` (`write:triage` to mutate) | Lists the triage inbox (`action="inbox"`), collaborators (`action="collaborators"`), and automations (`action="list_automations"`, `action="preview_automation"`), or assigns reviewers/issues, updates labels, sets priority, and marks items triaged (`assign_reviewer`, `mark_triaged`, `assign_issue`, `update_issue_labels`, `bulk_mark_triaged`, `set_priority`). |
| `portfolio` | `read:traffic` or `read:analysis` (`write:portfolio` to edit/brief) | Reads (`action="get"`), updates (`action="update"`), views private visit analytics, or generates an AI recruiter brief (`action="generate_brief"`) for your live portfolio at `portfolio.gitlytics.dev/<slug>` (`response_format`). |

### Request Security Policies & App-Only UI Helpers

* **Read-Only Guard (`X-MCP-Readonly: true`):** Blocks all mutating or live-refresh MCP calls (`portfolio`, `repo_traffic(refresh=true)`, `repo_health(refresh=true)`, `repo_security`, `repo_guard`, and `workspace_triage` write actions) with `code="readonly_mode"`.
* **Prompt-Injection Lockdown (`X-MCP-Lockdown: true`):** Redacts untrusted free-text prose fields (bios, commit/PR bodies, release notes, AI narratives) with `[redacted by X-MCP-Lockdown]` while preserving measured structural metrics and setting `meta.lockdown_applied: true`.
* **Hidden App-Only UI Helpers (`visibility: ["app"]`):** `app_switch_window`, `app_filter_findings`, `app_filter_security`, and `app_filter_triage` are omitted from standard LLM `tools/list` while callable directly by interactive MCP Apps for instant time-window switching and finding/triage filters.

### Interactive MCP Apps

Clients that support MCP Apps (`text/html;profile=mcp-app`, such as Antigravity) automatically render 4 interactive UI views while CLI and text-only agents continue receiving compact structured JSON:

| MCP App (`ui://` Resource) | Triggered By | Highlights |
| :--- | :--- | :--- |
| **Gitlytics Workspace** (`ui://gitlytics/workspace.html`; legacy alias `ui://gitlytics/traffic-dashboard.html`) | `workspace_overview`, `repo_traffic`, `workspace_triage` | Interactive Line/Bar charts with click-to-pin HUD, Views/Uniques/Clones/Avg toggles, clickable Referrers & Paths, Star History curve, triage inbox filters, and instant `app_switch_window` time-window switching. |
| **Gitlytics Guard & Security** (`ui://gitlytics/guard-security.html`; legacy alias `ui://gitlytics/health-scorecard.html`) | `repo_intelligence`, `repo_health`, `repo_security`, `repo_guard` | Unified 4-pillar health gauge (`solo_oss`/`team`), Measured vs AI Synthesis provenance badges, Code Guard policy & PR walkthroughs, security findings triage, score history sparkline, and instant `app_filter_findings` / `app_filter_security` filtering. |
| **Gitlytics Widget Studio** (`ui://gitlytics/badge-studio.html`) | `widgets` | Dynamic catalog loading (50 cards, 50 themes, 50 visual variants, valid shapes), searchable warm popover dropdowns, Dual Light/Dark Split View, 2x PNG export, batch reordering, and live `+ Add Tech Badge` composer. |
| **Gitlytics Portfolio Preview** (`ui://gitlytics/portfolio-preview.html`) | `portfolio` | Live preview of your `portfolio.gitlytics.dev` recruiter dossier: verified GitHub stars, 30d package downloads, 12 coding platforms, and AI recruiter brief inside chat. |

All four apps implement `inline`, `fullscreen`, and `pip` display mode negotiation automatically when advertised by the host.

### MCP Resources & Prompts

* **Catalog Resources:**
  * `gitlytics://catalog/widgets` - Complete JSON catalog of cards, variants, and shapes.
  * `gitlytics://catalog/themes` - Complete JSON catalog of all 50 unified themes.
  * `gitlytics://catalog/logos` - Complete JSON catalog of all verified technology SVG logos.
  * `gitlytics://catalog/logos/{category}` & `gitlytics://catalog/cards/{category}` - Category-filtered resource templates.
* **Authenticated Repository Resource Templates (3):**
  * `gitlytics://repo/{owner}/{repo}/issue/{number}/context-pack` - Deterministic, token-budgeted JSON context pack for a GitHub issue (fenced prose, AST blast radius, temporal coupling, matching rules, recent PRs, CI flakes).
  * `gitlytics://repo/{owner}/{repo}/architecture.mmd` - Deterministic Mermaid `flowchart LR` diagram of repository/monorepo modules and highlighted import cycles.
  * `gitlytics://repo/{owner}/{repo}/agent-readiness` - Deterministic 0-100 AI-agent readiness audit (`AGENTS.md`, Copilot/Claude instructions, setup workflows, `.gitlytics.yml`, `llms.txt`, cycle/CI hygiene).
* **Prompts:**
  * **4 `gitlytics:*` Workflow Prompts:** `gitlytics:issue-context-pack`, `gitlytics:pr-risk-brief`, `gitlytics:release-readiness`, `gitlytics:diagnose-ci`.
  * **Catalog & README Prompts:** `create_badge_row`, `upgrade_readme`, `audit_repo_traffic`.

---

## Included Skills (7) and Agents (3)

One canonical `skills/` and `agents/` folder serves every host. Nothing is duplicated per tool.

| Skill | Focus |
| :--- | :--- |
| [`gitlytics-setup`](skills/gitlytics-setup/SKILL.md) | Connection and readiness checks (`workspace_overview(action="connection_status")`, `gitlytics doctor`), OAuth 2.1 vs API key, lean toolsets, read-only and lockdown hardening. |
| [`gitlytics-security`](skills/gitlytics-security/SKILL.md) | `repo_security`: Deep Scan v2 and PR Delta Scan, 3-state SCA reachability, SBOM Supply Chain Impact, SARIF 2.1.0, Learnings, scan trigger/cancel, patch preview, Draft Fix PRs. |
| [`gitlytics-guard`](skills/gitlytics-guard/SKILL.md) | `repo_guard`: PR Walkthroughs, Pre-Merge Checks, guard policies, review threads, suggestions, and Guard Fix PRs, paired with the Pre-Edit Behavioral Risk Gate. |
| [`gitlytics-triage`](skills/gitlytics-triage/SKILL.md) | `workspace_triage`: triage inbox, collaborators, automations, reviewer and issue assignment, labels, priorities, and bulk triage with confirmation gates. |
| [`gitlytics-analytics`](skills/gitlytics-analytics/SKILL.md) | Traffic anomalies, `repo_brief`, 4-pillar AI health (`solo_oss` / `team`), Pre-Edit Risk Gate, AST cycles and God Modules, DORA, CI observability, CHAOSS, package telemetry. |
| [`gitlytics-automation`](skills/gitlytics-automation/SKILL.md) | Traffic archiving Action, `gitlytics-gate` PR Risk Gate Action, `.pre-commit-hooks.yaml`, `gitlytics audit` / `gate` / `release-check` / OIDC `coverage upload`, `.gitlytics.yml`, signed webhooks, safe self-hosted dashboard (`v0.14.0+`). |
| [`gitlytics-showcase`](skills/gitlytics-showcase/SKILL.md) | 50 profile cards, 50 themes, 50 visual variants, 200 tech logos, live and ecosystem badges (`used_by.svg`, `openssf.svg`), dual-theme `<picture>`, Widget Studio, and Developer Portfolio (`portfolio.gitlytics.dev`). |

| Delegate Agent | Permission Boundary |
| :--- | :--- |
| [`gitlytics-pr-reviewer`](agents/gitlytics-pr-reviewer.md) | Read-only. Risk gate, walkthrough, and pre-merge verdict. Never edits or posts. |
| [`gitlytics-security-auditor`](agents/gitlytics-security-auditor.md) | Read-only. Prioritizes findings by reachability and supply-chain impact. |
| [`gitlytics-autofix`](agents/gitlytics-autofix.md) | Approval-gated. Applies fixes or opens Draft Fix PRs only after explicit confirmation. |

The plugin ships no automatic hooks, so installs never run scripts on your edits. Use `.pre-commit-hooks.yaml` or the `gitlytics-gate` Action for automated gating.

---

## Distribution Per Host

| Host | Files Used | What You Get |
| :--- | :--- | :--- |
| **Antigravity** | `plugin.json`, `mcp_config.json`, `mcp_config.local.json`, `rules/AGENTS.md` | Skills, agents, guardrails, Cloud MCP (OAuth 2.1), optional local stdio MCP (`gitlytics-local`) |
| **Claude Code** | `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | `/plugin marketplace add ameyachopade/gitlytics-plugin`, skills, agents, Cloud MCP |
| **Grok Build** | `.claude-plugin/`, `.mcp.json`, `skills/`, `agents/` | Reads the Claude plugin layout: `grok plugin install` from this repo |
| **OpenAI Codex** | `.codex-plugin/plugin.json`, `.mcp.json` | Skills and Cloud MCP |
| **OpenCode** | `opencode.json` | Cloud MCP, optional local stdio MCP (disabled by default), skills source |
| **Any `npx skills` agent** | `skills/` | `npx skills add ameyachopade/gitlytics-plugin -g` |

Source availability does not guarantee marketplace listing for every host; use the commands above for direct installs.

### Lean Toolset Presets

Copy one endpoint to load only what you need:

| Goal | Endpoint |
| :--- | :--- |
| Security and PR review only | `https://api.gitlytics.dev/mcp/x/security` |
| Analytics and health only | `https://api.gitlytics.dev/mcp/x/core` |
| Triage inbox only | `https://api.gitlytics.dev/mcp/x/triage` |
| README widgets, portfolio, profile, packages | `https://api.gitlytics.dev/mcp/x/showcase` |
| Docs search only | `https://api.gitlytics.dev/mcp/x/docs` |

---

## Repository Structure

```text
gitlytics-plugin/
├── plugin.json                  # Antigravity plugin manifest
├── mcp_config.json              # Hosted Streamable HTTP MCP config (OAuth 2.1)
├── mcp_config.local.json        # Optional local stdio MCP template (gitlytics-local)
├── .mcp.json                    # Shared Cloud MCP for Claude Code, Grok Build, Codex
├── opencode.json                # OpenCode config
├── server.json                  # MCP Registry metadata
├── .claude-plugin/              # Claude Code manifest + marketplace
├── .codex-plugin/               # OpenAI Codex manifest
├── rules/AGENTS.md              # Always-on agent guardrails
├── agents/                      # 3 delegate agents (reviewer, auditor, autofix)
├── skills/                      # 7 skills: SKILL.md + references + evals
├── assets/logo.png              # Plugin icon
├── scripts/validate_plugin.py   # Offline schema and lint validator
├── SECURITY.md
├── CONTRIBUTING.md
└── LICENSE
```

## Validation

```bash
python scripts/validate_plugin.py
```

---

## 🔗 The Gitlytics Ecosystem

| Project | Role | Link |
| :--- | :--- | :--- |
| **[gitlytics](https://github.com/ameyachopade/gitlytics)** | Core Python library, CLI (`v0.14.0+`, 13 commands: `fetch`, `sync`, `doctor`, `report`, `analyze`, `audit`, `gate`, `release-check`, `coverage`, `stars`, `dashboard`, `mcp`, `setup`), optional `[dataframe]` extra, `py.typed`, reusable `gitlytics-gate` Action, `.pre-commit-hooks.yaml`, and self-hosted local dashboard | [PyPI](https://pypi.org/project/gitlytics/) |
| **[gitlytics-npm](https://github.com/ameyachopade/gitlytics-npm)** | Zero-dependency Node.js CLI, JS/TS SDK, dual-mode MCP & local dashboard | [npm (`@gitlytics/cli`)](https://www.npmjs.com/package/@gitlytics/cli) |
| **[gitlytics-plugin](https://github.com/ameyachopade/gitlytics-plugin)** *(this repo)* | Official multi-host plugin (Antigravity, Claude Code, Grok Build, Codex, OpenCode): 7 skills, 3 agents & MCP configs | [skills.sh](https://skills.sh/ameyachopade/gitlytics-plugin) |
| **[gitlytics-github-traffic-automation](https://github.com/ameyachopade/gitlytics-github-traffic-automation)** | Composite GitHub Action for automated CSV traffic backups | [GitHub Action](https://github.com/ameyachopade/gitlytics-github-traffic-automation) |
| **Gitlytics Portfolio** | One-stop verified recruiter portfolio across GitHub, 12 coding/AI platforms, packages & Visual PDF export | [portfolio.gitlytics.dev](https://portfolio.gitlytics.dev) |
| **Gitlytics Web & Docs** | Official Homepage, Docs Hub & Engineering Blog | [gitlytics.dev](https://gitlytics.dev) / [docs.gitlytics.dev](https://docs.gitlytics.dev) / [blog.gitlytics.dev](https://blog.gitlytics.dev) |
| **Gitlytics Cloud Dashboard** | Hosted Analytics Dashboard, Org Command Center, 30 Curated OSS Collections, Discord / Email / Signed Outbound Webhooks, Embed Studio & MCP OAuth Consent UI | [dashboard.gitlytics.dev](https://dashboard.gitlytics.dev) |
| **Gitlytics Hosted API & MCP** | 50-card / 200-logo SVG engine, `used_by.svg` & `openssf.svg` badges, & Streamable HTTP MCP server (`/mcp-oauth` & `/mcp`) | [api.gitlytics.dev](https://api.gitlytics.dev) |

---

## 🤝 Contributing, Security & License

- **Contributing**: See [`CONTRIBUTING.md`](CONTRIBUTING.md) for skill guidelines and validator checks.
- **Security**: See [`SECURITY.md`](SECURITY.md) for credential safety and private vulnerability reporting.
- **License**: Licensed under the [Apache License 2.0](LICENSE).

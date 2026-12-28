<div align="center">

# OpenCode · Verified

Community compatibility and capability-risk matrix for [OpenCode](https://github.com/anomalyco/opencode) plugins and MCP servers.

[Live matrix](https://opencode-verified.pages.dev/) · [Data](https://opencode-verified.pages.dev/data/compat.json) · [llms.txt](https://opencode-verified.pages.dev/llms.txt) · [Founding Team Plan ($49/mo)](https://akashpriyadarshi.is-a.dev/contact)

</div>

> [!NOTE]
> A community project, not affiliated with or endorsed by [Anomaly](https://anoma.ly).

> [!WARNING]
> Checks are **read-only static scans** of `package.json` and source imports/capability markers (v1 vs v2 SDK, OpenTUI 0.6 vs 0.7+, moved GUI paths, and shell/net/fs/env usage). Untrusted plugin code is never installed or executed.

## Status

**25 of 25 checked on OpenCode `2.6.7`** · PASS 14 · FAIL 11 · SKIP 0 · ERR 0 · PENDING 0

Last updated 2026-12-28.

## Catalog

| Repository | Category | Status | SDK | OpenTUI | Risks | Findings |
|---|---|---|---|---|---|---|
| [openchamber](https://github.com/openchamber/openchamber) | GUI | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | Open-source multi-agent workspace and web/desktop interface supporting OpenCode. |
| [opencode-manager](https://github.com/chriswritescode-dev/opencode-manager) | GUI | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | Self-hosted web command center for OpenCode sessions, git, terminal, and schedules. |
| [opencode-obsidian](https://github.com/mtymek/opencode-obsidian) | GUI | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | Embed the OpenCode AI assistant directly inside Obsidian's sidebar. |
| [opencode-studio](https://github.com/Microck/opencode-studio) | GUI | FAIL | unknown | none | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK` |
| [opencode-mcp](https://github.com/AlaeddineMessadi/opencode-mcp) | MCP | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | MCP server exposing OpenCode AI with 70 tools, 10 resources, and 5 prompts. |
| [opencode-mcp](https://github.com/alejandro-technology/opencode-mcp) | MCP | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | MCP server letting Claude, Codex, or Cursor drive an OpenCode instance. |
| [opencode-mcp-bridge](https://github.com/Cesar2926/opencode-mcp-bridge) | MCP | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | MCP plugin for async OpenCode CLI subagents in isolated git worktrees. |
| [opencode-mcp-figma](https://github.com/gberaudo/opencode-mcp-figma) | MCP | PASS | unknown | none | `FS` `NET` `SHELL` | Minimalist Figma MCP authentication integration for OpenCode. |
| [oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | Plugins | PASS | v2 | 0.7+ | `ENV` `FS` `NET` `SHELL` | Multi-agent orchestration and graph engineering plugin suite for OpenCode. |
| [oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim) | Plugins | FAIL | v1 | 0.7+ | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK` |
| [opencode-dynamic-context-pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning) | Plugins | FAIL | v1 | 0.6 | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK`, `OPENTUI_06` |
| [opencode-mem](https://github.com/tickernelz/opencode-mem) | Plugins | PASS | v2 | none | `ENV` `FS` `NET` `SHELL` | OpenCode plugin giving coding agents persistent memory via a local vector database. |
| [opencode-notifier](https://github.com/mohak34/opencode-notifier) | Plugins | FAIL | v2 | none | `ENV` `FS` `SHELL` | `LEGACY_V1_SDK` |
| [opencode-antigravity-auth](https://github.com/NoeFabris/opencode-antigravity-auth) | Providers | FAIL | v2 | none | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK` |
| [opencode-claude-auth](https://github.com/griffinmartin/opencode-claude-auth) | Providers | PASS | v2 | none | `ENV` `FS` `NET` `SHELL` | OpenCode 2 provider plugin reusing existing Claude Code credentials. |
| [opencode-gemini-auth](https://github.com/jenslys/opencode-gemini-auth) | Providers | PASS | v2 | none | `ENV` `FS` `NET` `SHELL` | Gemini OAuth authentication provider plugin for OpenCode. |
| [opencode-openai-codex-auth](https://github.com/numman-ali/opencode-openai-codex-auth) | Providers | FAIL | v1 | none | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK` |
| [awesome-opencode](https://github.com/awesome-opencode/awesome-opencode) | Tooling | PASS | unknown | none | `FS` | Curated directory of OpenCode plugins, themes, agents, and ecosystem tooling. |
| [opencode-swarm](https://github.com/ZaxbyHub/opencode-swarm) | Tooling | FAIL | v1 | none | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK` |
| [opencode-telegram-bot](https://github.com/grinev/opencode-telegram-bot) | Tooling | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | OpenCode mobile client via Telegram for running and monitoring local coding tasks. |
| [opencode-wakatime](https://github.com/angristan/opencode-wakatime) | Tooling | FAIL | v1 | none | `ENV` `FS` `NET` `SHELL` | `LEGACY_V1_SDK` |
| [opencode-quota](https://github.com/slkiser/opencode-quota) | TUI | FAIL | v2 | 0.6 | `ENV` `FS` `NET` `SHELL` | `OPENTUI_06` |
| [opencode-tree](https://github.com/ishaksebsib/opencode-tree) | TUI | FAIL | v1 | 0.6 | `FS` | `LEGACY_V1_SDK`, `OPENTUI_06` |
| [opencode-visual-cache](https://github.com/Hotakus/opencode-visual-cache) | TUI | FAIL | v2 | 0.6 | `ENV` `FS` `NET` | `LEGACY_V1_SDK`, `OPENTUI_06` |
| [opentui](https://github.com/anomalyco/opentui) | TUI | PASS | unknown | none | `ENV` `FS` `NET` `SHELL` | OpenTUI library for building terminal user interfaces used by OpenCode. |

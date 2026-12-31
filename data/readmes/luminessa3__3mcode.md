<p align="center">
  <a href="https://github.com/Luminessa3/3mcode">
    <img src="docs/logo.png" alt="3M OIcoder (3mcode)" width="360">
  </a>
</p>
<p align="center">
  <a href="https://github.com/Luminessa3/3mcode">
    <img src="docs/screenshot.png" alt="3mcode terminal UI" width="920">
  </a>
</p>

**3M OIcoder** is a fork of [OpenCode](https://github.com/anomalyco/opencode) (MIT) — an AI coding agent that lives in your terminal. The `3mcode` command ships the full OpenCode TUI, server, plugin system and provider ecosystem, rebranded and tuned as an independent distribution for Chinese developers. A GitHub Actions workflow merges upstream every day and releases to npm only when every check passes.

<p align="center">
  <a href="https://www.npmjs.com/package/@sam03/3mcode"><img alt="npm" src="https://img.shields.io/npm/v/@sam03/3mcode?style=flat-square"></a>
  <a href="https://github.com/Luminessa3/3mcode/actions/workflows/3mcode-sync.yml"><img alt="Build status" src="https://img.shields.io/github/actions/workflow/status/Luminessa3/3mcode/3mcode-sync.yml?style=flat-square&branch=main"></a>
  <a href="https://github.com/Luminessa3/3mcode/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/Luminessa3/3mcode?style=flat-square"></a>
  <a href="https://github.com/Luminessa3/3mcode/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/Luminessa3/3mcode?style=flat-square"></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.de.md">Deutsch</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.it.md">Italiano</a> |
  <a href="README.br.md">Português (Brasil)</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.uk.md">Українська</a> |
  <a href="README.pl.md">Polski</a> |
  <a href="README.tr.md">Türkçe</a> |
  <a href="README.ar.md">العربية</a> |
  <a href="README.th.md">ไทย</a> |
  <a href="README.vi.md">Tiếng Việt</a> |
  <a href="README.da.md">Dansk</a> |
  <a href="README.no.md">Norsk</a> |
  <a href="README.bs.md">Bosanski</a> |
  <a href="README.bn.md">বাংলা</a> |
  <a href="README.gr.md">Ελληνικά</a>
</p>

---

## Installation

```bash
npm install -g @sam03/3mcode
3mcode
```

Platform packages: `windows-x64`, `linux-x64`, `linux-arm64`, `macos-x64`, `macos-arm64`. The wrapper picks the one matching your machine; `pnpm add -g @sam03/3mcode`, `bun install -g @sam03/3mcode` and `yarn global add @sam03/3mcode` work too. The package is scoped because npm's name review rejected an unscoped `3mcode` as too close to `code`; the command you type is still `3mcode`. npm 11 and pnpm 10 ask before running the postinstall that links the binary — the command works either way, the link only saves a Node start.

New here? `3mcode guide start` reads the built-in manual; in the TUI, `/guide <topic>` has the agent walk you through a topic.

```bash
3mcode guide                 # list every topic
3mcode guide trae-deploy
```

| Topic | What it covers |
| --- | --- |
| `start` | Installing, choosing a model, basic navigation and common commands |
| `trae-deploy` | TRAE one-click deploy: capturing the runtime context, deploying, common errors |
| `agents` | How to use Build / Deploy / Commit / Review / Debug / Test / Docs / OI |
| `commands` | CLI commands, TUI slash commands and ready-to-paste config snippets |
| `themes` | The four built-in themes, dark/light modes and custom themes |
| `faq` | Port conflicts, updating, the npm staging window, uninstalling |

## What is different from OpenCode

| Area | OpenCode | 3mcode |
| --- | --- | --- |
| Command | `opencode` | `3mcode` |
| Global directories | `~/.config/opencode`, `~/.local/share/opencode`, … | `~/.config/3mcode`, `~/.local/share/3mcode`, … |
| Update channel | opencode.ai release API, Homebrew / WinGet / curl | the `3mcode` npm package (any registry via `OPENCODE_UPDATE_REGISTRY`) |
| Doctor | — | `3mcode doctor` checks paths, config, service, providers and network |
| Guide | — | `3mcode guide` and the TUI's `/guide` carry a built-in manual in Chinese |
| Themes | OpenCode's catalogue | Four 3mcode accent themes (amber default) on top of the catalogue |
| Provider setup | — | `3mcode setup` configures China-friendly providers (智谱、DeepSeek、Kimi、千问、MiniMax、火山方舟、SiliconFlow) in one step |
| Session export | JSON only | JSON **and** Markdown (`3mcode session export --format markdown`) |

Both tools can be installed side by side: 3mcode keeps its own database, service registration, credentials and configuration, and never talks to a running OpenCode service.

## Agents

Tab switches between the primary agents; `@name` calls any of them as a subagent.

| Agent | What it does |
| --- | --- |
| **Build** | Default. Executes tools under your permissions. |
| **Deploy** | Deploys to TRAE one-click hosting through the built-in `trae-deploy` MCP and walks a first-time user through setup. |
| **Commit** | One commit per logical change, message in the repository's own style. Never pushes. |
| **Review** | Read-only review of a diff, files or PR: ranked findings with `file:line` and a fix. |
| **Debug** | Reproduces a bug, tests hypotheses, fixes the cause, proves the fix. |
| **Test** | Writes tests in the repository's runner and conventions; repairs broken tests without hiding them. |
| **Docs** | README, JSDoc and CHANGELOG content that matches the code and the repo's language. |
| **OI** | Competitive programming: constraints, algorithm with complexity, C++ solution, 对拍 against a brute force. |

The `todowrite` task list is on by default.

## TRAE one-click deployment

The `trae-deploy` MCP server is built in (25 tools). It reuses the login of a locally installed TRAE IDE — no keys or tokens. The deployment CLI needs the `TRAE_*` runtime context that a Trae chat session provides; capture it once:

```bash
3mcode trae context          # with TRAE open and a chat that has used its tools
3mcode trae context --status
```

If nothing is found, open TRAE, tell its AI 「请确认部署功能已登录可用」 and run the command again. The agent follows the built-in `trae-deploy` skill for first-run guidance and treats pause/resume/delete/rollback as destructive.

## Themes

3mcode ships four accent themes, each in a dark and a light variant, and keeps every OpenCode theme:

| Theme | Accent | Notes |
| --- | --- | --- |
| `3mcode-amber` | Warm amber | **Default.** Warning moves to yellow so the two stay distinct |
| `3mcode-sky` | Sky blue | Also tints `info`; stays clear of success/warning/error |
| `3mcode-sakura` | Sakura pink | Shifted away from error red |
| `3mcode-spring` | Spring green | Mint rather than the success green |

```bash
3mcode theme list                 # every theme, the current one marked
3mcode theme 3mcode-sky           # switch
3mcode theme 3mcode-amber --mode dark
```

Inside the TUI the same list is under `Ctrl+P` → **Theme**. Custom themes still load from `~/.config/3mcode/themes/*.json` and `.opencode/themes/`.

## Commands

```
3mcode [directory]            Start the terminal UI
3mcode run "message"         Run with a message and exit
3mcode setup [provider]      Connect a provider and pick a default model
3mcode doctor                Check the environment: paths, config, service, providers, network
3mcode guide [topic]         Read the built-in manual
3mcode theme <name>          Switch theme; 3mcode theme list shows every theme
3mcode trae context          Capture the TRAE deployment context (Windows)
3mcode session export --format markdown <session>
3mcode auth login            Connect any of the 75+ providers OpenCode supports
3mcode mcp add …             Add MCP servers
3mcode upgrade               Upgrade to the latest 3mcode
3mcode --help                Everything else
```

Everything else works as documented in the [OpenCode docs](https://opencode.ai/docs/): `opencode.json` project and global config, agents, commands, skills, plugins, MCP servers, themes and keybindings.

## Providers

`3mcode setup` offers curated presets and writes the API key plus a sensible default model:

```
3mcode setup zhipuai          智谱 GLM (open.bigmodel.cn)
3mcode setup deepseek         DeepSeek
3mcode setup moonshot         Kimi (moonshot.ai)
3mcode setup dashscope        通义千问 (DashScope)
3mcode setup minimax          MiniMax
3mcode setup volcengine      火山方舟
3mcode setup siliconflow     SiliconFlow
```

Run `3mcode setup` without arguments to pick from a list, or `3mcode auth login` for the complete provider catalogue.

## Updating

`3mcode upgrade` installs the newest `3mcode` from npm with the package manager that installed it. Set `OPENCODE_UPDATE_REGISTRY` to use a mirror:

```bash
OPENCODE_UPDATE_REGISTRY=https://registry.npmmirror.com 3mcode upgrade
```

Automatic update checks follow the same `update` policy as OpenCode (`disable` / `notify` / `auto` in `opencode.json`) and honour `OPENCODE_DISABLE_AUTOUPDATE=1`.

## Environment variables

All `OPENCODE_*` variables keep their names so existing scripts, CI and documentation keep working. 3mcode adds:

| Variable | Purpose |
| --- | --- |
| `OPENCODE_UPDATE_REGISTRY` | npm registry used for update checks (default `https://registry.npmjs.org`) |
| `OPENCODE_BIN_PATH` | Run a specific 3mcode binary from the launcher |

## Project links

- Repository: <https://github.com/Luminessa3/3mcode>
- Releases: <https://github.com/Luminessa3/3mcode/releases>
- Changelog: [CHANGELOG.md](./CHANGELOG.md)
- npm: <https://www.npmjs.com/package/@sam03/3mcode>
- Upstream: <https://github.com/anomalyco/opencode>

## License

MIT, as OpenCode. 3M OIcoder is an independent fork and is not affiliated with Anomaly, the OpenCode team.

# opencode-hindsight

中文版：[README.zh-CN.md](README.zh-CN.md)

A minimal OpenCode v2 plugin that connects your chats to a Hindsight memory server. It recalls relevant memories before each turn and stores new turns after they finish.

## What it does

Once installed and enabled, the plugin runs in the background. You do not need to change your prompts or call any tools manually. It does two things:

- Automatic recall: before sending your message to the model, it queries Hindsight with your latest input. Any matching memories are wrapped in `<memory-context>` and temporarily appended to your user message.
- Automatic retain: after a turn finishes, it sends the new user messages, assistant replies, and optional short tool action summaries back to Hindsight for future sessions.

Your chat UI stays clean, and recalled memory text is not written into OpenCode's history database.

## How it differs from the official Hindsight integration

Hindsight offers an official package, `@vectorize-io/hindsight-coding-agents`. It and this plugin focus on different needs:

| Area | opencode-hindsight (this plugin) | @vectorize-io/hindsight-coding-agents (official 0.10.1) |
| --- | --- | --- |
| Goal | Minimal cross-session memory with passive recall and retain | Per-repo project memory system |
| Supported agents | OpenCode v2 only | One package for 20+ coding agents |
| Size and dependencies | Single ~28 KB bundled file, zero runtime dependencies | ~22 MB unpacked from npm |
| Install method | One command: `opencode plugin add @m4rsquake/opencode-hindsight` | Installer modifies each agent's config |
| Interaction style | Fully passive: no tools, no skills, no system prompt edits | MCP / native tools and companion skills |
| Core features | Recall and retain only | Git history ingestion, maintained pages, first-turn reflect, and tools like `hindsight_search_pages`, `hindsight_read_page`, `hindsight_reflect`, `hindsight_ingest_document`, and `hindsight_capture_initiative` |
| Memory bank layout | Shared `bank_id` by default, or split per directory with `{project}` | One bank per repository |
| Config | One small JSON file (`~/.config/opencode/hindsight.json`, etc.) or 3 env vars | `~/.hindsight/coding-agent.json` |

In short:

- Pick this plugin if you want a zero-dependency, drop-in cross-session memory without adding tool definitions to your context.
- Pick the official package if you use multiple coding agents, want per-repo pages and git history, or want the model to actively search and reflect on project knowledge.

## Installation

Requirements: Node.js 22+, OpenCode v2, and a running Hindsight server (defaults to `http://127.0.0.1:8888`).

Install via OpenCode's plugin CLI:

```bash
opencode plugin add @m4rsquake/opencode-hindsight
```

This adds the plugin to the `plugins` list in your global `opencode.jsonc`.

You can also add it manually to the `plugins` array in `opencode.jsonc`:

```jsonc
{
  "plugins": ["@m4rsquake/opencode-hindsight"]
}
```

To pass configuration directly through OpenCode plugin options, use the object form (`options` accepts the same fields as `hindsight.json`):

```jsonc
{
  "plugins": [
    {
      "package": "@m4rsquake/opencode-hindsight",
      "options": {
        "bank_id": "my-memory",
        "agents": {
          "include": ["build"]
        }
      }
    }
  ]
}
```

Reload or restart OpenCode after installing. The plugin itself never modifies host configuration.

## Minimal setup

The plugin is off by default. Create `~/.config/opencode/hindsight.json` with your memory bank name (`bank_id`) and the agent names you want to enable (`agents.include`):

```json
{
  "bank_id": "my-memory",
  "agents": {
    "include": ["build"]
  }
}
```

If Hindsight is not running on local port `8888`, or if it requires authentication, add `api_url` and `api_key`. `bank_id` supports the `{project}` placeholder (for example, `"opencode-{project}"`), which is replaced with the current project directory name.

Config layers are merged from lowest to highest priority:

1. Built-in defaults
2. Global file: `$XDG_CONFIG_HOME/opencode/hindsight.json` (defaults to `~/.config/opencode/hindsight.json`)
3. Project file: `<project-dir>/.opencode/hindsight.json`
4. Plugin options passed by OpenCode
5. Environment variables: `HINDSIGHT_API_URL`, `HINDSIGHT_API_KEY`, `HINDSIGHT_BANK_ID`

## Configuration reference

Every field except `agents.include` has a default and can be omitted:

| Field | Default | What it does and when to change it |
| --- | --- | --- |
| `api_url` | `"http://127.0.0.1:8888"` | Hindsight server URL; change if the server runs on another host or port |
| `api_key` | `""` | Bearer token; set when your Hindsight server requires auth |
| `bank_id` | `"hermes"` | Memory bank name; supports `{project}`, recommended to set your own |
| `agents.include` | `[]` | Allowlist of top-level agent names; empty means completely off (required) |
| `recall.budget` | `"mid"` | Recall budget: `"low"`, `"mid"`, or `"high"`; use `"low"` for faster responses |
| `recall.max_tokens` | `2000` | Max tokens returned per recall; lower this if memories take too much context |
| `recall.query_max_chars` | `800` | Max characters of user text sent in a recall query; usually fine as-is |
| `recall.timeout_ms` | `5000` | Recall request timeout in ms; raise on slow networks (timeouts are skipped cleanly) |
| `retain.enabled` | `true` | Whether to send chats back to Hindsight; set to `false` for read-only recall |
| `retain.every_n_turns` | `0` | Retain every N turns; `0` defers to idle timeout, `1` retains after every turn |
| `retain.idle_timeout_ms` | `3600000` | Idle time in ms before auto-retain (default 1 hour); `0` disables the timer (if `every_n_turns` is also `0`, retains every turn) |
| `retain.actions` | `true` | Include short tool action summaries (like `[Action] read ...`); set `false` to retain chat text only |
| `retain.observation_scopes` | `"shared"` | Observation scope for retained items: `"shared"`, `"combined"`, or `"per_tag"`; usually keep default |

## How it works

- Recall timing: uses OpenCode v2's `context` hook to append `<memory-context>` to the last user message right before sending it to the model. It does not touch the `system` prompt (preserving prompt cache) and does not persist recalled text into OpenCode's session history.
- One recall per turn: caches the recalled block by `(sessionID, turnKey)`. If the model makes multiple tool calls in one turn, it reuses the same block without querying Hindsight again.
- Incremental retain: listens for session end events (succeeded, failed, interrupted), strips any injected `<memory-context>`, and tracks what was already sent using a content fingerprint so only new messages go to Hindsight. On Hindsight 0.5.0+, it appends to the same `document_id` with `update_mode: "append"`. On older servers, it sends each batch under a separate `document_id` so earlier turns are not overwritten.
- Flush safety net: batches turns according to `every_n_turns` and `idle_timeout_ms`. When a session compacts (`session.compaction.ended`) or the plugin shuts down, unsent messages are flushed right away.
- Never blocks chat: malformed config files, unreachable servers, timeouts, or non-2xx responses only log a `[opencode-hindsight]` warning and let your conversation continue.

## Known limits

- Supports OpenCode v2 only; not compatible with other agents or older OpenCode plugin APIs.
- Does recall and retain only; no reflect, no per-repo pages, and no git history ingestion.
- `agents.include` defaults to empty; when empty, the plugin registers no hooks or event listeners.
- Subagents (sessions with `parentID`) never trigger recall or retain, keeping intermediate work out of your memory bank.
- Recall always queries the `observation` memory type.

## Credits

This plugin draws on the OpenCode integration approach and lifecycle design of the official Hindsight coding-agents package ([`@vectorize-io/hindsight-coding-agents`](https://www.npmjs.com/package/@vectorize-io/hindsight-coding-agents)), including its hook usage, recall/retain semantics, and graceful failure handling. Building on those ideas, `opencode-hindsight` is a lightweight rewrite tailored for OpenCode v2 with unit test coverage (`npm test`). It is an independent community project and is not affiliated with or endorsed by Hindsight.

## Development and testing

Clone the repo and build the single-file bundle (`dist/index.js`, ~28 KB, no external dependencies):

```bash
git clone https://github.com/m4rsquake/opencode-hindsight.git
cd opencode-hindsight
npm install && npm run build
```

For local development, symlink `dist/index.js` into OpenCode's plugins directory to load your local build directly:

```bash
mkdir -p ~/.config/opencode/plugins
ln -s "$(pwd)/dist/index.js" ~/.config/opencode/plugins/opencode-hindsight.js
```

Common scripts:

```bash
npm test        # Run Node's built-in unit tests (src/**/*.test.ts)
npm run build   # Bundle a single file to dist/index.js with esbuild
npm run check   # Run typecheck (tsc), unit tests, and build in order
```

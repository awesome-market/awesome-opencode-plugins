# opencode-skill-usage

Minimal OpenCode plugin that counts completed Skill calls and provides no-LLM TUI/CLI statistics. Server compatibility is provided by `@t4lly/opencode-version-adapter`.

The package supports OpenCode 1.18.17–1.x and the verified OpenCode 2.0.3 baseline. Server compatibility is handled by `@t4lly/opencode-version-adapter`; the TUI entrypoint exposes separate v1 (`tui`) and v2 (`setup`) integrations from one package target.

**This project is not built by the OpenCode team and is not affiliated with OpenCode.**

## Install

```text
opencode plugin @t4lly/opencode-skill-usage -g
```

Restart OpenCode after installation.

## Configuration

OpenCode 1:

```jsonc
{
  "plugin": [
    [
      "@t4lly/opencode-skill-usage",
      {
        "retentionDays": 30,
        "sessionCacheLimit": 256
      }
    ]
  ]
}
```

OpenCode 2:

```jsonc
{
  "plugins": [
    {
      "package": "@t4lly/opencode-skill-usage",
      "options": {
        "retentionDays": 30,
        "sessionCacheLimit": 256
      }
    }
  ]
}
```

Defaults are `retentionDays: 30` and `sessionCacheLimit: 256`. Invalid values fall back to the defaults.

OpenCode 2 TUI statistics currently read the local OpenCode state directory. When the TUI is connected to a remote OpenCode server, remote skill-usage logs are not fetched by this package.

## `/skill-usage`

Shows Skill usage counts, including installed Skills with zero usage and global retained history for Skills not available in the current project.

```text
Skill                  Calls
gitnexus-cli              184
processing-markdown       121
context7-cli               83
uiua                        0
old-skill [not available here]         2
```

## `/skill-usage-agent`

Shows a Skill-by-Agent matrix.

```text
Skill           orchestrator  librarian  oracle
gitnexus-cli             42          0      18
context7-cli              2         31       1
uiua                      0          0       0
```

On OpenCode 1, both views are scrollable/filterable and uppercase `P` (`Shift+P`) changes the period. On OpenCode 2, choose `Change period…` from the usage dialog. Accepted periods are `1m`, `2h`, `1d`, `7d`, `30d`, or `all`.

## Storage

Logs are stored as daily JSONL files under OpenCode's state directory:

```text
<XDG_STATE_HOME or ~/.local/state>/opencode/skill-usage/
├─ 2026-08-17.jsonl
└─ 2026-08-18.jsonl
```

Each successful Skill tool call adds one record (v1 `name`, v2 `id`). Failed calls and `session.skill.activated` events are not counted. The `skill` field and global JSONL storage remain unchanged. `agent` is omitted when unavailable.
Agent summaries use `unknown` for missing attribution unless a real agent has that name; collisions use `unknown (unattributed)`, with a numeric suffix if needed.

```json
{"ts":"2026-08-18T10:03:12.123Z","skill":"gitnexus-cli","agent":"orchestrator"}
```

Storage and retention cleanup are lazy. Logging failures never fail OpenCode or a Skill call.

## CLI

```text
opencode-skill-usage
opencode-skill-usage 2h
opencode-skill-usage 1d
opencode-skill-usage 7d
opencode-skill-usage 30d
opencode-skill-usage all
opencode-skill-usage 30d --json
opencode-skill-usage 30d --agent
opencode-skill-usage 30d --agent --json
```

The CLI defaults to 30 days. Use `--json` for JSON output. Add `--agent` to group each logged Skill by agent. The CLI continues to show only Skills present in the usage log.

## License

MIT

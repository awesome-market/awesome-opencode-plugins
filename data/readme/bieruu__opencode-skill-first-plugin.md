# @bieruu/opencode-skill-first-plugin

Skill-first behavior for [OpenCode](https://opencode.ai): matching skills are pre-selected, the skill list stays visible, matched skill content is injected, and the agent must check a skill before using other tools.

Zero configuration. No options to set.

## Table of Contents

- [Install](#install)
- [Usage](#usage)
- [How it works](#how-it-works)
- [Matching](#matching)
- [OpenCode V1](#opencode-v1)
- [Development](#development)
- [License](#license)

## Install

**Prerequisites:** [OpenCode](https://opencode.ai) V2 (or V1, see [OpenCode V1](#opencode-v1)). Nothing else to install.

Install it with the OpenCode CLI:

```sh
opencode plugin add @bieruu/opencode-skill-first-plugin
```

Or add it to your OpenCode config yourself:

```jsonc
// opencode.json
{
  "plugins": ["@bieruu/opencode-skill-first-plugin"]
}
```

## Usage

Once installed, the plugin runs on its own. There is nothing to configure or call.

Examples:

- **Pre-selection:** the prompt "Run the CodeQL scan on this repo" matches the `codeql` skill, which is added to the prompt before the model starts.
- **Skill index:** the list of available skills is always written into the session, so the agent knows what it can load.
- **Content injection:** when a skill matches, its `SKILL.md` content is added to the system context, including for subagents. Skills that are already loaded are skipped.
- **Skill check gate:** if skills matched but were not used yet, other tool calls are rejected until the `skill` tool is used for each of them.

## How it works

| Hook | Behavior |
| --- | --- |
| `prompt` | Pre-selects up to 3 matching skills and writes the skill index into the session instructions. |
| `context` | Injects the content of matched skills into the system context, skipping already-loaded ones. |
| `execute.before` | Blocks non-skill tools until every matched skill has been called. |

```mermaid
flowchart LR
  P[User prompt] --> M[Match prompt text against skills]
  M --> S[Pre-select up to 3 skills]
  M --> I[Write skill index to session]
  M --> C[Inject matched SKILL.md content]
  M --> G{Skill matched?}
  G -- yes --> B[Block other tools until every matched skill is used]
  G -- no --> T[Tools run normally]
```

Safety valves: the agent is let through after 3 blocked calls per remaining skill; in V2 nothing is blocked when the `skill` tool is not registered.

## Matching

Keyword matching with a one-edit fuzzy fallback, no dependencies.

| Constant | Value |
| --- | --- |
| Exact id token | 3 |
| Fuzzy id token | 2 |
| Exact description token | 1 |
| Fuzzy description token | 0.5 |
| Match threshold | 3 |
| Max selected skills | 3 |
| Minimum length for fuzzy match | 5 |

Skills with `autoinvoke: false` are never selected.

## OpenCode V1

V1 has no skill domain or instruction entries, so only the skill check gate is available: skills are scanned from `SKILL.md` files in `.opencode/skills`, `.claude/skills`, `~/.config/opencode/skills` and `~/.agents/skills`, and other tools are blocked the same way. Pre-selection, the skill index and content injection are V2-only.

## Dependencies

`bun audit` reports advisories in transitive dependencies of the OpenCode SDK packages (not in this plugin's own code). The `overrides` in [package.json](package.json) pin fixed versions so a fresh install audits clean: `cross-spawn` (command injection on Windows), `tar` (extraction path escapes), `zod`, `glob`, `minimatch`, `toml` and `effect`. They apply only to installs of this repository; consumers of the published package resolve their own dependency tree.

## Development

```sh
bun install
bun test
bun run typecheck
```

## License

This project is licensed under the MIT License, see the [LICENSE](LICENSE) file for details.

Third-party dependencies are listed in [package.json](package.json) with their own licenses.

---

Last updated: 2026-12-12

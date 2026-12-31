# opencode-sync

[![npm version](https://img.shields.io/npm/v/@racfor/opencode-sync?color=b8431f)](https://www.npmjs.com/package/@racfor/opencode-sync)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![OpenCode V2](https://img.shields.io/badge/OpenCode-V2-b8431f)](https://opencode.ai/docs/build/plugins/)
[![GitHub stars](https://img.shields.io/github/stars/RacFor4k/opencode-sync?style=social)](https://github.com/RacFor4k/opencode-sync/stargazers)

> **Status:** pre-1.0 (`0.1.1`) — published on npm as [`@racfor/opencode-sync`](https://www.npmjs.com/package/@racfor/opencode-sync).

Sync your [OpenCode](https://opencode.ai) setup — config, skills, agents, commands, `AGENTS.md`, MCP servers — across all your machines through **your own GitHub repository**, without leaking secrets.

- **Your repo, no backend.** The plugin creates a GitHub repository in your account (default `opencode-config`, private by default) and uses it as storage, history and review UI. No accounts, no telemetry, no server.
- **PR per device.** Every machine pushes to its own `sync/<device>` branch and opens a pull request to `main`. You review config changes like code and merge them.
- **Secrets never go to git in plaintext.** Inline API keys and tokens are replaced with native OpenCode `{file:...}` references and stored in an **end-to-end encrypted vault** in the same repo. A new device needs one passphrase (or a recovery code) to unlock it — no manual key copying.
- **MCP servers and plugins require confirmation.** On a new device, nothing is applied silently: you see a plan and explicitly confirm MCP servers and plugins before they are enabled.
- **Device-specific things stay local.** Which MCP servers are enabled on a machine is never pushed. Servers that cannot run on a device (for example, a Windows-only executable on Linux) are auto-disabled with an explanation.
- **Fail-closed secret scanner.** Before every push, the snapshot is scanned for vault values, common key patterns and unsanitized config fields. Anything suspicious blocks the push.
- **TUI inside OpenCode + CLI.** `/sync`, `/sync-setup`, `/sync-status`, a footer indicator and confirmation dialogs in OpenCode, plus `opencode-sync` CLI with the same engine.

## Install

Requirements: OpenCode V2 (the plugin uses the V2 plugin API), Node.js 20+ for the CLI, `git`, and a GitHub account.

- npm: https://www.npmjs.com/package/@racfor/opencode-sync
- landing page: https://racfor4k.github.io/opencode-sync/
- architecture write-up: [How I sync OpenCode config, skills and MCP servers across machines without leaking API keys](https://dev.to/racfor4k/how-i-sync-opencode-config-skills-and-mcp-servers-across-machines-without-leaking-api-keys-20pi)

```sh
opencode plugin add @racfor/opencode-sync
```

The npm package is scoped (`@racfor/opencode-sync`) because npm rejects the unscoped name `opencode-sync` as too similar to an existing package.

Prefer not to use npm? Clone the plugin straight into OpenCode's global plugins directory — no build step needed:

```sh
# macOS / Linux / Git Bash
git clone https://github.com/RacFor4k/opencode-sync ~/.config/opencode/plugins/opencode-sync
```

```powershell
# Windows PowerShell
git clone https://github.com/RacFor4k/opencode-sync "$env:USERPROFILE\.config\opencode\plugins\opencode-sync"
```

Reload OpenCode (or run `/reload`) — the plugin is discovered automatically and loads its TypeScript sources directly.

GitHub access is resolved in this order:

1. your connected GitHub integration inside OpenCode (when the build exposes it),
2. `GITHUB_TOKEN` or `GH_TOKEN` (classic PAT with `repo` scope, or a fine-grained token that can create repositories and manage contents/pull requests),
3. an existing `gh auth login`.

## Quick start (OpenCode TUI)

1. Install the plugin (git clone above), reload OpenCode. A `sync` line appears in the home footer.
2. Run `/sync`.
3. **First device:** choose **Create a new repository**, confirm the name (`opencode-config` by default) and visibility (`Private` recommended), and set a vault passphrase (min. 8 characters).
4. Save the **recovery code** shown once — it unlocks the vault if you forget the passphrase.
5. The plugin opens a pull request with your sanitized config. Merge it from the dialog (or on GitHub).
6. **Second device:** install the plugin, run `/sync`, choose **Connect to an existing sync repository**, pick the repo, review the plan, confirm MCP servers and plugins, and enter the vault passphrase once.

The same engine is available without OpenCode:

```sh
npm install -g @racfor/opencode-sync   # optional CLI

opencode-sync setup        # create repo + vault + first PR
opencode-sync attach       # connect this device to an existing sync repo
opencode-sync status
opencode-sync sync         # pull incoming, confirm MCP, push local changes as a PR
opencode-sync merge        # merge this device's open PR
opencode-sync unlock       # unlock the vault (--recovery for the recovery code)
opencode-sync mcp disable <server>
```

Run `opencode-sync help` for all commands and flags.

## What is synced

| Synced (shared across devices) | Notes |
| --- | --- |
| `opencode.json(c)` | providers, models, permissions, MCP definitions, plugins list, agents/commands inline, formatter, compaction, … |
| `cli.json` | TUI preferences and keybinds |
| `AGENTS.md` | global instructions |
| `skills/`, `agents/`, `commands/` | whole directories with supporting files |
| `secrets.enc` | encrypted vault (only if the repo has one) |
| `README.md`, `sync.json` | generated repository docs and marker/manifest |

**Not synced:** chat sessions, history, SQLite DB, logs, snapshots, tool output; OAuth login sessions of providers and MCP servers (sign in again on a new device via `/connect` and `/mcps`); project-level configs inside your repositories (they already live in project git); local plugin code directories; `cli.json`/config caches; anything outside OpenCode.

**Device-local (never pushed):**

- `mcp.servers.<name>.disabled` — whether a server is enabled on this machine. Toggle with `opencode-sync mcp enable|disable <name>`.
- MCP servers whose command cannot run on the machine are disabled automatically and listed under "needs attention" (e.g. `C:\...\windows-mcp.exe` on Linux).
- `vault.key`, baseline snapshots, clone cache and overlays live in the plugin data directory.

## Repository layout

```
opencode-config/
├── README.md            # generated
├── sync.json            # marker + manifest: { version, managedBy: "opencode-sync", createdAt }
├── global/
│   ├── opencode.json    # canonical JSON; inline secrets replaced with {file:...}
│   ├── cli.json
│   ├── AGENTS.md
│   ├── skills/<id>/...
│   ├── agents/<name>.md
│   └── commands/<name>.md
└── secrets.enc          # encrypted vault (when secrets exist)
```

Each device works on `sync/<hostname>-<id>`. The branch always contains one snapshot commit on top of the latest `main` and is force-pushed with `--force` (it is owned by that device). A pull request is created or updated for the branch; merging it updates `main`, and other devices pull it on their next sync.

- Changes from different devices are merged with a **semantic three-way merge**: JSON configs are merged per key; skills and other files are merged per file.
- Changes to different config keys or different files merge automatically. Editing the same key/file differently on two devices is reported as a **conflict** — nothing is overwritten silently; the engine stops and lists the conflicting paths.
- `README.md` and `sync.json` are regenerated/managed by the plugin.

## Secrets & security

### How inline secrets are handled

When a config value looks sensitive (key names like `apiKey`, `token`, `secret`, `password`, `Authorization`, env vars like `MCP_API_KEY`, or token-shaped values like `sk-…`, `ghp_…`, JWTs), the plugin:

1. replaces the value in the synced config with `{file:~/.config/opencode/secrets/<slug>}` (OpenCode's native file substitution),
2. writes the real value to `~/.config/opencode/secrets/<slug>` (mode `0600`, best-effort on Windows) and into the vault,
3. keeps existing `{env:...}`, `{file:...}` and `{identity:...}` references untouched.

The local config is normalized in place after a sync, so OpenCode keeps working with no configuration changes. Slugs are deterministic, e.g. `providers.opencr.settings.apiKey` → `opencr-api-key`.

### Encrypted vault

- A random 256-bit **vault key** encrypts every secret entry with XChaCha20-Poly1305 (entry name bound as AAD).
- The vault key is wrapped by a key derived from your passphrase with **Argon2id** (64 MiB, t=3, p=1) and separately by a **120-bit recovery code**. Only ciphertext, nonces, salts and secret names are stored in `secrets.enc` — in the repo and in PRs.
- After unlock, the vault key is kept locally in `<dataDir>/vault.key` (mode `0600`) so you are not asked for the passphrase on every sync. **OS keychain storage is planned, not implemented yet.**
- A new device gets `secrets.enc` from the repo; entering the passphrase (or recovery code) once decrypts all entries and materializes the secret files. No manual key transfer.
- Rotate a secret by pasting a new inline value over the `{file:...}` reference or by editing `~/.config/opencode/secrets/<slug>`; the next sync captures it, updates the vault, and other devices receive the new value after the PR is merged.
- `opencode-sync change-passphrase` re-wraps the vault key with a new passphrase (pushed on the next sync).
- Losing both the passphrase and the recovery code makes the vault unrecoverable. Config and skills remain intact; secrets can be re-entered on any device that still has them.

### Secret scanner (fail-closed)

Before pushing, every synced file is checked for:

- known values from your vault (exact match),
- token patterns (`ghp_…`, `github_pat_…`, `sk-…`, `AKIA…`, `xox…`, `AIza…`, PEM private keys, JWTs),
- unsanitized sensitive fields in the JSON configs.

If anything is found, the push is blocked and only masked findings are shown. `OPENCODE_SYNC_SCAN_ALLOW` accepts comma-separated repo paths (for example `global/skills/my-docs/*`) where **token-pattern** findings are allowed for documentation examples. It never allows leaked vault values or inline config secrets.

### What the threat model covers

- **Private by default.** Public repositories are opt-in with an explicit warning: config structure, personal paths, project names and instructions in `AGENTS.md` are visible even without secrets.
- Secrets are encrypted on-device before leaving it; PR descriptions and logs contain names only.
- Synced config can install plugins and start MCP servers (code execution). Applying changes on a device requires plan confirmation for new plugins and new/changed MCP servers; PR review is the gate for changes reaching `main`.
- Only GitHub.com is supported right now (not GitHub Enterprise Server).
- OAuth sessions for providers and MCP servers are never exported from OpenCode.

See [SECURITY.md](SECURITY.md) for reporting vulnerabilities.

## MCP servers on a new device

When incoming changes add or modify MCP servers, sync stops and returns a plan. The TUI shows the servers and asks for confirmation before writing them; the CLI asks on the terminal (or use `--yes`). If the vault is locked, it asks for the passphrase first. Servers that are not executable on the machine are disabled locally with a reason, and show up in `status`/`needsAttention`.

Remote MCP servers that need OAuth are configured but still need `sign in` via `/mcps` (or `opencode mcp auth <name>`) on each device. Their tokens are not synced.

## Commands

### Inside OpenCode

| Command | Action |
| --- | --- |
| `/sync` | Set up on first run, otherwise pull incoming changes and push local changes as a PR |
| `/sync-setup` | Set up or connect to a repository |
| `/sync-status` | Show repository, vault, incoming/local changes and PR state |

The home footer shows a compact `SYNC` indicator (`✓`, `locked`, `↓ incoming`, `●N` local changes, `PR #N`).

### CLI

```
opencode-sync setup [--name repo] [--public] [--owner org] [--passphrase p] [--merge]
opencode-sync attach [owner/repo] [--passphrase p] [--recovery]
opencode-sync status [--json]
opencode-sync sync [--yes] [--merge] [--json]
opencode-sync merge
opencode-sync unlock [--recovery]
opencode-sync mcp enable|disable <name>
opencode-sync change-passphrase
opencode-sync find
```

Environment variables: `GITHUB_TOKEN` / `GH_TOKEN`, `OPENCODE_SYNC_CONFIG_DIR` (default `~/.config/opencode`), `OPENCODE_SYNC_DATA_DIR` (default `~/.local/share/opencode/opencode-sync`), `OPENCODE_SYNC_SCAN_ALLOW`, `OPENCODE_SYNC_GIT_BIN`.

### Optional background sync

```jsonc
{
  "plugins": [
    {
      "package": "opencode-sync",
      "options": { "autoSync": true, "autoSyncIntervalMinutes": 15 }
    }
  ]
}
```

Background sync pushes local changes and pulls incoming ones, but never auto-merges PRs and never accepts MCP/plugin confirmations: if a plan needs confirmation it stays pending until you run `/sync`.

## Plugin data directory

`~/.local/share/opencode/opencode-sync/` (or `$OPENCODE_SYNC_DATA_DIR`):

- `state.json` — device identity, repo coordinates, branch, last baseline SHA, open PR
- `baseline/` — last applied `main` snapshot used for three-way merges
- `overlay.json` — per-device MCP enabled/disabled intent
- `vault.json`, `vault.key` — local vault copy and unwrapped vault key
- `repos/` — cached clone used for git snapshots and pushes
- `sync.lock` — cross-process lock so only one operation runs at a time

## Current limitations

- OpenCode **TUI + CLI** are implemented; a Desktop GUI part is not included yet.
- Vault key is stored in a protected local file, not in the OS keychain yet (planned).
- `opencode.json(c)` is normalized to canonical JSON on sync: JSONC comments are not carried across devices; comments disappear from the local file after the first sync.
- `README.md` and `sync.json` are generated; manual edits to them are overwritten.
- Config conflicts are surfaced rather than auto-resolved. Resolve the file locally, or pull/merge main and retry.
- Project-level `.opencode`/`opencode.json` configs are not synced (by design for now).
- Large files (> 5 MB), hidden files and symlinks inside synced directories are skipped.
- Multiple GitHub accounts are supported by choosing the repo explicitly; discovery lists only repositories visible to the current token.

## Development

```sh
npm install
npm run typecheck
npm test          # unit tests + end-to-end engine tests against a local bare-git forge
npm run build     # builds dist/cli.js
node dist/cli.js help
```

The engine is framework-free TypeScript under `src/core/`; `src/index.ts` is the OpenCode server part, `src/tui.tsx` the TUI part and `src/rpc.ts` the shared RPC contract. Tests use an in-process `LocalForge` with real bare git repositories, so multi-device flows (create, PR, merge, attach, confirmations, vault merge, conflicts, scanner) are exercised without network access.

## License

MIT

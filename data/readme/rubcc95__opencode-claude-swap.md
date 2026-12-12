# opencode-claude-swap

Manage several Claude Code accounts from inside the OpenCode TUI: see each account's usage, sign in to another account, and switch the login Claude Code uses. No Python, no separate program: everything is drawn with OpenCode's own dialogs, toasts and footer.

> Status: first version. Windows and Linux. macOS is not supported yet (Claude Code keeps its login in the Keychain there). It has been type-checked and unit-tested against a temporary home, but not yet run inside a live OpenCode session.

## Install

Published on npm as [`@rubcc95/opencode-claude-swap`](https://www.npmjs.com/package/@rubcc95/opencode-claude-swap). A TUI-only plugin goes in `cli.json` (global: `~/.config/opencode/cli.json`); OpenCode downloads it from the registry:

```json
{ "plugins": ["@rubcc95/opencode-claude-swap@0.1.0"] }
```

Pin the version so updates are deliberate. For a local checkout, use its absolute path instead of the package name.

Needs [Claude Code](https://claude.com/claude-code) installed (`claude` on `PATH`) for signing in.

## Use

Type `/claude` (or pick **Claude accounts** in the command palette).

| Key | Does |
|---|---|
| `Enter` | Switch to the highlighted account |
| `Ctrl+R` | Refresh usage now (at most once per 30 s per account) |
| `Ctrl+A` | Set or clear an alias |
| `Ctrl+E` | Turn auto-switch on or off |
| `Ctrl+L` | Edit the auto-switch lines on the usage bars (see below) |
| `Ctrl+D` | Remove the account from this plugin |

**Add account…** offers two ways:

- **Sign in to another account.** Claude Code's own `claude auth login` runs in the background in a scratch profile; the plugin shows its link in a dialog (and copies it to the clipboard). Open it in a private window, sign in, and paste the code into the dialog, which passes it on to Claude Code. The account you are using stays active, and the terminal is never handed over.
- **From the current Claude Code login.** Backs up the login Claude Code is using now.

The footer shows the account in use and its 5-hour usage.

After a switch, restart a running Claude Code session to pick up the new login.

## Auto-switch

Off until you turn it on with `Ctrl+E` in `/claude`; the list header says whether it is on. While OpenCode is open it checks about once a minute and leaves the active account when a window reaches its line, landing on the account with the most room under its own lines. It runs only while the OpenCode TUI is open.

Every account has a line on each window, 5h and 7d. Each window is judged against its own line, both for the account being left and for a landing candidate. A line you have not set is the default, 85%.

`Ctrl+L` draws each line as `┃` on its bar:

| Key | Does |
|---|---|
| `←` / `→` | Move the focused line one point (`Shift` moves five), 40–99% |
| `↑` / `↓` | Next bar: 5h → 7d → next account |
| `Delete` | Back to the default |
| `Enter` / `Esc` | Done |

Each change is saved as you make it.

- A switch only lands on an account below all of its lines, with a reading under 15 minutes old and no sign-in needed. With none available nothing changes.
- A 5-minute cooldown after each switch, shared by every open OpenCode, stops two accounts at the line from trading places.
- A running Claude Code session keeps its old login until restarted, and some versions stop an open session on an account change. The toast after each automatic switch says so.

Settings live in `autoswitch.json` next to the other data files. The defaults can be changed there: `threshold` (5h, and 7d when `weeklyThreshold` is null) and `weeklyThreshold`.

## What it does to your files

- Switching writes the target account's credential to where Claude Code reads it (`.credentials.json`) and replaces only the `oauthAccount` key of its config. It takes Claude Code's own locks while doing so.
- The login that was in place is backed up **only if it is known to belong to the account being left**. Any other login is kept in a safety copy under `safety/` and never written into a slot.
- Its own data lives in `%LOCALAPPDATA%\opencode-claude-swap` (Windows) or `$XDG_DATA_HOME/opencode-claude-swap` (Linux): `accounts.json`, `credentials/`, `configs/`, `usage.json`. Nothing is shared with any other tool.
- Tokens are never logged or shown.

## Usage numbers

Read from Anthropic's `/api/oauth/usage` at most once every 3 minutes per account, with backoff on errors; the last good reading stays visible and is dated. An idle account's token is refreshed only after the endpoint refuses it, and the new refresh token is saved before anything else.

## Development

```
bun install
bun test
bun run typecheck
```

Releases are published to npm from GitHub Actions (trusted publishing) when a `vX.Y.Z` tag is pushed; see `.github/workflows/publish.yml`.

`src/core` is plain TypeScript with no OpenCode imports. `src/flows.ts` and `src/tui.tsx` are the OpenCode side.

The design follows the behaviour documented in [claude-swap](https://github.com/realiti4/claude-swap) (MIT, Onur Cetinkol); this is an independent TypeScript implementation and does not share data with it.

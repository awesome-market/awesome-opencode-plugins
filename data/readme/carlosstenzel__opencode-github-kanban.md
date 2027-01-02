# GitHub Kanban for OpenCode Desktop

[![CI](https://github.com/carlosstenzel/opencode-github-kanban/actions/workflows/ci.yml/badge.svg)](https://github.com/carlosstenzel/opencode-github-kanban/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A Kanban board over a **GitHub Project (v2)** right in the **OpenCode Desktop** side panel — drag cards to
change Status, edit items and labels, start an agent session from a card, and let an agent team drive the
board through RPC. Synced automatically on a configurable interval.

![GitHub Kanban for OpenCode Desktop](docs/images/cover.png)

> The npm package `@carlosstenzel/opencode-github-kanban` is not on the npm registry yet (trusted publisher setup
> pending). Until then, install straight from this repository or grab the tarball from
> [Releases](https://github.com/carlosstenzel/opencode-github-kanban/releases).

## Highlights

- **Drag & drop Status** between columns built from the project's `Status` field, with optimistic UI and rollback.
- **Card editor**: title, Status, Priority, Iteration, Start/Target date, labels (tick existing, create new), assign
  to me, comments (post and read the last 10), time in Status, and one-click **Merge PR** with confirmation.
- **Agent team on the board**: copy an orchestration prompt per card or for the whole visible board; start a
  git worktree + OpenCode session from a card and send it the prompt; the card shows the live session state.
- **PR / CI and dependencies**: PR/CI pill per card (review decision, check rollup), `sub-issues` progress bar
  and `blocked by N` badges, `Ready only` and `Needs you` filters.
- **Views & navigation**: Board, List and Timeline views; responsive column width with Previous/Next paging and a
  `from–to of total columns` counter; hide columns per board; minimize cards.
- **Automation (opt-in)**: transition-only auto-move from PR signals, follow-up prompts to the linked session on CI
  failure / requested changes, desktop alerts for review/CI/blockers/session outcomes.
- **Bulk moves + undo**, saved filters per board, multi-board switcher (`projects` option), offline snapshot cache,
  English and Portuguese (`en`, `pt`) UI.

## Requirements

- [OpenCode Desktop](https://opencode.ai) with GUI plugin contract **1.21** and the `server-rpc` capability.
- A GitHub **Project (v2)** in an organization or user account.
- A GitHub token with the **`read:project`** scope, and **`project`** for writes (moving cards, editing).
  The plugin reads `GITHUB_TOKEN` / `GH_TOKEN`, or else runs `gh auth token`. To add the scopes to `gh`:

  ```sh
  gh auth refresh -h github.com -s read:project -s project
  ```

## Install

Clone the repository and point OpenCode at the folder in `~/.config/opencode/opencode.json` (or a project
`opencode.json`):

```sh
git clone https://github.com/carlosstenzel/opencode-github-kanban.git
```

```jsonc
{
  "plugins": [
    {
      "package": "/path/to/opencode-github-kanban",
      "options": {
        "org": "YourOrg",
        "project": 1,
        "syncIntervalSeconds": 60,
        "reposDir": "/home/you/code"
      }
    }
  ]
}
```

There is **no default board**: `org` and `project` are required (or `projects`). The project number is in the
project URL (`https://github.com/orgs/<org>/projects/<number>`). Without them the panel shows a setup hint.

On first run OpenCode Desktop asks you to enable the plugin — it lists the source folder and the
`server-rpc` capability. Then open the board from the session panel menu (**Open GitHub Kanban**), the
sidebar button, or the **GitHub Kanban: Open board** command.

> From a published package, the `package` value is simply
> `@carlosstenzel/opencode-github-kanban` (or a path to the downloaded `.tgz`).

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `org` | string | — (or the first `projects` entry) | GitHub organization or user login that owns the project. |
| `project` | number | — (or the first `projects` entry) | Project number from the project URL. |
| `projects` | string[] or `{org, project}[]` | `[]` | Extra boards for the header switcher, e.g. `["CodeHamper/1", "Acme/3"]` or `[{ "org": "Acme", "project": 3 }]`. The first board is the primary one. |
| `syncIntervalSeconds` | number | `60` | Sync interval in seconds, clamped to `10`–`3600`. |
| `reposDir` | string | `""` | Folder with local clones named after the repository (`<reposDir>/<repo>`). Required by `startSession`. |
| `worktreesDir` | string | `<tmpdir>/opencode-github-kanban` | Where new worktrees are created. |
| `baseBranch` | string | `origin/HEAD` | Start point for the new `kanban/<number>-<slug>` branch. |
| `autoMove` | boolean | `false` | Opt-in: move cards from PR/CI signals (Status name keywords), only when the signal changed and only for items with a linked session or assigned to you. |
| `followUp` | boolean | `false` | Opt-in: queue a prompt to the linked session when CI fails or review requests changes on a new commit. |

## Using the board

- **Drag a card** between columns to change its Status (written with `updateProjectV2ItemFieldValue`).
- **Click a card** to open the editor dialog: title, Status, Priority, Iteration, Start/Target date, labels
  (collapsible list, create new labels), assign to me, comments, merge PR, and **Start session** / **Open session**.
- **Columns**: width auto-fits the panel (180–420 pt). When the statuses do not fit, **‹ Previous columns** /
  **Next columns ›** page through them with a `1–3 of 7 columns` counter. Each column header has a **hide**
  button; hidden columns are saved per board in `prefs.json` and restored from the **Show hidden column…**
  selector in the filter bar (hiding only affects the Board view).
- **Cards**: each card can be minimized to a single-title row; **Minimize cards** toggles all cards. Cards show
  repo `#number`, priority, PR/CI pill, sub-issue progress, `blocked by N`, `needs you`, `agent working` and time
  in the current Status.
- **Filters**: free-text search, Priority/Label/Assignee, `Ready only`, `Needs you (N)`, a show-of-total counter,
  Clear filters — saved per board. A view selector switches between **Board**, **List** and **Timeline**.
- **Bulk actions**: select cards with their checkbox, then move them all to a Status from the bulk bar; the header
  undo button reverts the last move. Moving to a done-like Status is blocked while sub-issues remain open.
- **Copy prompt**: the copy button on a card (or in the editor, with live edits) copies an agent-team orchestration
  prompt for that item; the header copy button copies one for the whole visible board (rules, Status ids, RPC
  tooling). Pasted into a session, a model can pick tasks, delegate to workers and move cards.

### Keyboard shortcuts (when the panel is visible)

| Shortcut | Action |
| --- | --- |
| `alt+f` | Focus search |
| `alt+↓` / `alt+↑` | Cycle the active item |
| `alt+→` / `alt+←` | Move the active item to the next/previous Status |
| `alt+c` | Copy the active item's orchestration prompt |
| `alt+m` | Minimize / expand the active item |

## Alerts and automation (opt-in)

Set `"autoMove": true` and/or `"followUp": true` in the plugin options.

- **Auto-move** reacts only to a *changed* PR/sub-issue signal (new head commit, check state, review decision,
  merged), only for items with a linked session or assigned to the viewer, so manual moves are never fought:
  failing CI → blocked-like Status, changes requested → progress-like Status, PR opened from backlog → PR-like
  Status, merged PR with completed sub-issues → Done.
- **Follow-up** queues a prompt to the linked session on CI failure or requested changes, fencing the untrusted
  item text and truncating the title.
- **Alerts** (`alert` RPC event → desktop notification when the window is not in front + toast) fire when a card
  enters a review/waiting Status, CI fails, review requests changes, blockers appear, or a linked session finishes.
  Dedup keys are persisted in `ctx.storage` and reset when the signal recovers, so a new commit or CI run alerts
  again while a restart does not re-alert.

## RPC API (agents and scripts)

The server registers the RPC contract `github-kanban`. Every board-scoped method accepts an optional `board`
key (`"Org/number"`).

| Method | Input | Purpose |
| --- | --- | --- |
| `board` | `{ refresh?, board? }` | Board snapshot (columns, items, metrics, viewer, `canUndo`). |
| `setField` | `{ itemId, optionId, board? }` | Move item to a Status option. |
| `updateField` | `{ itemId, field, value, board? }` | Edit `priority`, `startDate`, `targetDate`, `iteration`; empty value clears. |
| `updateTitle` | `{ itemId, title, board? }` | Rename an issue/PR. |
| `setLabels` / `createLabel` / `repoLabels` | `{ itemId, labelIds }` / `{ itemId, name, color, description? }` / `{ repo }` | Labels. |
| `assignToMe` | `{ itemId, board? }` | Assign the token's viewer. |
| `startSession` | `{ itemId, prompt?, board? }` | Create worktree + session and send the prompt. |
| `search` | `{ query?, board? }` | Search items (title, repo, number, Status, priority, labels, assignees). |
| `moveItems` | `{ itemIds, optionId, board? }` | Bulk Status move. |
| `undoLast` | `{ board? }` | Undo the last move or bulk move. |
| `addComment` / `comments` | `{ itemId, body }` / `{ itemId }` | Post / fetch comments. |
| `mergePr` | `{ itemId, method?: "MERGE" \| "SQUASH" \| "REBASE" }` | Merge the linked open PR (locks the head commit). |

Events: `updated` (`syncedAt`) and `alert` (`kind`, `itemId`, `title`, `message`). From a shell:

```sh
opencode api post /api/rpc/github-kanban/board \
  -d '{"input":{"refresh":true}}' -H 'content-type: application/json'
```

## How it works

- **Server part** (`src/index.ts`, `src/github.ts`, `src/rpc.ts`, `src/options.ts`, `src/cache.ts`,
  `src/worktree.ts`, `src/automation.ts`): reads the token, queries the GitHub GraphQL API
  (`organization(login).projectV2(number)` with a user fallback, `viewer` and issue fields), paginates items 100
  at a time, persists snapshots/session maps/timestamps in `ctx.storage`, and runs the interval timer. It handles
  auto-move, alerts, follow-ups, comments and PR merge. Partial GraphQL errors on individual items are tolerated;
  the cache is versioned and normalized.
- **GUI part** (`gui/plugin.toml`, `gui/init.js`): `AddPanel` (id `main`), `AddMenuItem` in `session.panel`,
  `AddSlot` at `session.panel.end`, palette commands with shortcuts, and the `AddDialog` item editor. It renders
  columns with `ui.dragItem` / `ui.dropZone` and calls the server via `Server.RpcAsync("github-kanban", ...)`.
- **No data leaves your machine** except to `https://api.github.com/graphql`.

## Development

```sh
npm install
npm run typecheck   # tsc for src and gui
npm test            # node --test "test/*.test.ts"
npm pack --dry-run
```

Load the folder in OpenCode Desktop with `opencode-desktop --plugin-dir /path/to/opencode-github-kanban`
(`--plugin-hot` reloads on save, `--plugin-index` lists loaded plugins).

## Limitations

- Writable via RPC: `Status`, `Priority`, `Start date`, `Target date`, `Iteration`, the issue/PR title, labels,
  assignee, comments; issue-field-backed fields (e.g. `Priority` on some boards) use `setIssueFieldValue` and only
  work on issues, not on Pull Request items. Dates must use `YYYY-MM-DD`. Clearing fields is supported (blank
  select entry or Clear button). Draft issues are read-only.
- `startSession` needs `reposDir` pointing at local clones named after the repository; existing worktree folders
  are reused only when they belong to the same repository (`git rev-parse --git-common-dir`).
- "Needs you" and the automation rules are local heuristics from PR checks/review, open blockers and Status name
  keywords; alerts arrive while Desktop is running.
- Sub-issue progress and `blockedBy` come from `subIssuesSummary` / `issueDependenciesSummary` on Issue items;
  Pull Requests and drafts show neither. Comments show the last 10. Undo covers the last move or bulk move only.

## License

[MIT](LICENSE)

# opencode-openclaw-reporter (OpenCode V2 plugin)

Logs the work of every OpenCode / OpenChamber session that is linked to a TickTick task. It runs without the model, so it costs no LLM tokens. It also gives the agent a tool to notify the OpenClaw **task-manager** agent.

- **Official history:** the OpenClaw ledger (`/hooks/task-progress`, payload v2).
- **Projection:** TickTick focus records (time) and task comments (progress).

Package: `@rahulsharma0810/opencode-openclaw-reporter` (a single `index.js` with no runtime dependencies; not yet published to npm, install from git, see below). Requires an OpenCode release with the V2 plugin API (OpenCode >= 2.4).

## What it does

| Behaviour | How |
|---|---|
| **Link a session to a task** | Paste `https://ticktick.com/webapp/#p/<project>/tasks/<task>` or `ticktick:<taskId>` in a message. The latest reference wins. Sessions started before the plugin loaded are scanned once for a reference. Subagent children and grandchildren inherit the link. The agent can also call `link_task`. |
| **Track time** | Busy time is tracked per root session tree. A parent and child running at the same time count once. Busy spans less than 2 min apart merge into one interval. Idle gaps are never counted. |
| **Automatic updates** | After 10 min idle (`idleMin`), it creates one TickTick focus record per active interval (only intervals of 1 min or more, split into ≤12 h pieces). It adds one comment with the last assistant message and sends one `progress` event to the ledger with the intervals. A block under 1 min carries into the next block. |
| **Agent time tag** | Each focus note starts with `[agent]` and contains `session <id>`, `device <name>` and `event <eventId>`. Search for `[agent]` to find, filter or delete agent time. |
| **`report_progress` tool** | For milestones, blockers and finished work only. It posts a TickTick comment ("N min since last report") and a ledger event. `done` and `blocked` start a task-manager run. |
| **Delivery** | Everything goes through a durable outbox and is retried with backoff (30 s doubling, up to 30 min). Network errors and 5xx retry with the same eventId. A 200 or 204 reply means delivered. 400/413/415/422 (the body itself is refused) are not retried: the item is marked `rejected` and logged as an ERROR. 401/403/404/405 (wrong credentials or URL, cured by a config fix) are retried like any other failure, and on the next start items that were rejected for 401/403 are revived once. Periodic updates expire after 24 h, and each expiry is logged as an error. Milestones (`done`/`blocked`, and the final flush when a session is deleted, the plugin unloads, or its process died) retry until they succeed. |
| **Minutes** | `minutesSpent` covers only that report. A `report_progress` call claims the minutes so far, and the next flush reports only the remainder, so ledger minutes add up without overlap. `intervals` (at most 50) describe the focus time of the block. |
| **Ownership** | A block belongs to the process that recorded it. Another process on the same device adopts it, as a final flush, only when the owner pid is dead or the block has had no updates for 2 h 40 min. |
| **Dedupe** | Every intent has a deterministic `eventId`, which is also sent as the `Idempotency-Key` header. If an earlier attempt's outcome is unknown, the plugin first looks for the eventId in TickTick: in focus notes, and in the comment's `ref <eventId>` footer. Only then does it create the record again. |
| **Stuck sessions** | If a tree is marked busy but has had no events for 2 h, its block is closed at the last event. |
| **Several processes** | TUI and OpenChamber server processes on one device share the state and outbox through `O_EXCL` lockfiles. A lock is stale if its holder pid is dead or its heartbeat is old. The same item is never sent twice. |

## Install

1. Add the plugin to the `plugins` array in `opencode.json` (project root or `~/.config/opencode/opencode.json`). See [Building plugins](https://opencode.ai/docs/build/plugins) and the [server plugin docs](https://opencode.ai/docs/build/plugins/server).

   **From git, pinned to a tag** (every machine loads the same version; no npm needed):
   ```json
   {
     "plugins": ["github:Rahulsharma0810/opencode-openclaw-reporter#v2.3.0"]
   }
   ```
   Use `#main` to follow the branch instead (OpenCode checks for updates on start and every 24 h). To use a local checkout, point `plugins` at the directory, e.g. `"./path/to/opencode-openclaw-reporter"`. Once the package is published to npm the entry is `"@rahulsharma0810/opencode-openclaw-reporter"`.

   **Options in the entry** instead of (or on top of) a config file. The object form passes the same keys (table below) through `options`, and `{file:…}` / `{env:…}` placeholders keep secrets out of `opencode.json`:
   ```json
   {
     "plugins": [
       {
         "package": "github:Rahulsharma0810/opencode-openclaw-reporter#v2.3.0",
         "options": {
           "hooksUrl": "https://openclaw.example.com/hooks/task-progress",
           "hooksToken": "{file:~/.opencode-secrets/OPENCLAW_HOOKS_TOKEN}",
           "cfAccessClientId": "{file:~/.opencode-secrets/CF_ACCESS_CLIENT_ID}",
           "cfAccessClientSecret": "{file:~/.opencode-secrets/CF_ACCESS_CLIENT_SECRET}"
         }
       }
     ]
   }
   ```
2. Create the config file (optional if you use entry options or environment variables). **Never paste tokens into a chat or an agent session.** Start from `openclaw-reporter.example.json` and fill in your own values in your own terminal:
   ```sh
   umask 077
   mkdir -p ~/.config/opencode
   cp openclaw-reporter.example.json ~/.config/opencode/openclaw-reporter.json
   $EDITOR ~/.config/opencode/openclaw-reporter.json
   chmod 600 ~/.config/opencode/openclaw-reporter.json
   ```
   The file is plain JSON (comments and trailing commas are tolerated). Prefer placeholders for secrets, so the JSON holds no secret value:
   ```json
   {
     "hooksUrl": "https://openclaw.example.com/hooks/task-progress",
     "hooksToken": "{file:~/.opencode-secrets/OPENCLAW_HOOKS_TOKEN}",
     "cfAccessClientId": "{file:~/.opencode-secrets/CF_ACCESS_CLIENT_ID}",
     "cfAccessClientSecret": "{env:CF_ACCESS_CLIENT_SECRET}"
   }
   ```
   `{file:path}` reads the file and trims whitespace (`~/` expands to your home directory). `{env:NAME}` reads an environment variable. A placeholder that cannot be resolved counts as empty, so the next layer applies, and the log names it (never its value).

   If group or world can read the config file, the log warns `… is readable by others; run chmod 600 on it`.

### Configuration

**Precedence, highest first:** plugin entry `options` → config file (`~/.config/opencode/openclaw-reporter.json`, or the path in env `OPENCLAW_REPORTER_CONFIG`) → environment variable → default. A value that is empty or invalid falls through to the next layer. The one exception is the kill switch: `OPENCLAW_REPORTER_DISABLED=1` in the environment always disables the plugin.

| Key | Environment variable | Default | Meaning |
|---|---|---|---|
| `hooksUrl` | `OPENCLAW_HOOKS_URL` | none | Full OpenClaw webhook URL (http or https), e.g. `https://<host>/hooks/task-progress`. Without it nothing is sent and events stay queued. |
| `hooksToken` | `OPENCLAW_HOOKS_TOKEN` | none | Bearer token for the webhook (secret). On the gateway host it is read from `hooks.token` in `~/.openclaw/openclaw.json`; required elsewhere. |
| `cfAccessClientId`, `cfAccessClientSecret` | `OPENCLAW_CF_ACCESS_CLIENT_ID`, `OPENCLAW_CF_ACCESS_CLIENT_SECRET` | none | Cloudflare Access service token (secrets). Sent as `CF-Access-Client-Id` / `CF-Access-Client-Secret` on the webhook and on remote (non-localhost) MCP hub calls, only when both are set. |
| `mcpUrl` | `OPENCLAW_REPORTER_MCP_URL` | `http://localhost:37373/mcp/ticktick`, then the `hub-tunnel` origin from `opencode.json` + `/mcp/ticktick` | TickTick MCP endpoint (http or https). |
| `mcpServer` | `OPENCLAW_REPORTER_MCP_SERVER` | `ticktick` | MCP server name used in the default URLs. |
| `mcpAuth` | `OPENCLAW_REPORTER_MCP_AUTH` | none | MCP Authorization value (secret). A bare token gets a `Bearer ` prefix. When unset: the `hub-tunnel` Authorization header in `opencode.json` (placeholders resolved), then `$MCPHUB_TOKEN`, then `mcphubTokenFile`. |
| `mcphubTokenFile` | `OPENCLAW_REPORTER_MCPHUB_TOKEN_FILE` | `~/.opencode-secrets/MCPHUB_TOKEN` | File holding the MCP hub token, the last resort for `mcpAuth` (the pre-2.3 path `~/.config/opencode/secrets/mcphub-token` is still tried after it). |
| `idleMin` | `OPENCLAW_REPORTER_IDLE_MIN` | `10` | Minutes of idle before a block is flushed. |
| `minBlockMin` | `OPENCLAW_REPORTER_MIN_BLOCK_MIN` | `1` | Smaller blocks are carried into the next one. |
| `staleBusyMin` | `OPENCLAW_REPORTER_STALE_BUSY_MIN` | `120` | A "busy" tree with no events for this long is closed at its last event. |
| `focus` | `OPENCLAW_REPORTER_FOCUS` | `true` | `false` stops creating TickTick focus records; comments and the ledger continue. |
| `device` | `OPENCLAW_REPORTER_DEVICE` | short hostname | Device name sent to the ledger. |
| `stateDir` | `OPENCLAW_REPORTER_STATE_DIR` | `~/.config/opencode/state` | Where state, outbox and log live. |
| `debug` | `OPENCLAW_REPORTER_DEBUG` | `false` | Verbose logging. |
| `disabled` | `OPENCLAW_REPORTER_DISABLED` | `false` | Kill switch. |

Advanced and test knobs (environment only): `OPENCLAW_REPORTER_CONFIG`, `OPENCLAW_REPORTER_STATE`, `OPENCLAW_REPORTER_FETCH_TIMEOUT_MS` (20000), `OPENCLAW_REPORTER_TTL_MIN` (1440), `OPENCLAW_REPORTER_BACKOFF_BASE_MS` (30000), `OPENCLAW_REPORTER_TICK_MS` (30000), `OPENCLAW_REPORTER_SWEEP_MS` (60000).

A machine counts as the gateway host only if `~/.openclaw/openclaw.json` exists **and** contains `hooks.token` (the value is never logged).

**Validation.** Bad config never throws. An unreadable or malformed file, an invalid value, an unknown key or an unresolved placeholder produces one `WARN config: N problem(s) …` line at start; the affected setting falls back to the next layer or the default.

3. Restart OpenCode / OpenChamber once. Changing the config file or the entry options and reloading the plugin also takes effect: a reload with different effective settings replaces the running core (state and outbox carry over).

## Verify

```sh
tail -n 20 ~/.config/opencode/state/openclaw-task-reporter.log
```
- On load you should see one redacted line, with the layer each setting came from in brackets and secrets shown only as `set` / `not set`:
  `v2.3.0 started: device <name> [file], idle 10 min [default], focus true [default], hooksUrl <host> [file], hooksToken set [file], cfAccess set [file/file], mcpAuth from opencode.json/MCPHUB_TOKEN [default], hub <bool>, config file yes, options <yes|no>, state <dir>`.
  If a setting is wrong you also get `WARN config: N problem(s) …`.
- A webhook-only check (no TickTick needed): link a short session to a throwaway task, wait `idleMin` (default 10 min), and expect `outbox done webhook …` in the log. A `webhook HTTP 401 (login page: …)` line means Cloudflare Access refused `cfAccessClientId`/`cfAccessClientSecret`; `HTTP 401 (check hooksToken)` means the hook token is wrong; `HTTP 404` means `hooksUrl` has the wrong path; `HTTP 405` means the URL does not accept POST.
- In a session, paste a task URL. The log shows `linked ses_… → task …`.
- About 10 min after the session goes idle, the log shows `flush …` and then `outbox done focus|comment|webhook …`.
- If you see `v… started` roughly once an hour with a new pid, that is OpenCode reloading the plugin (its watcher or an update check), not a crash: state and outbox carry over, and a reload with unchanged code and settings joins the running core (`setup: joined running core` in debug logs).

## Kill switch

Use either:
- `OPENCLAW_REPORTER_DISABLED=1` in the environment of the OpenCode process
- `"disabled": true` in `openclaw-reporter.json`

Either one takes effect on the next load. You can also remove the package from `plugins`.

## Files

All files live in `~/.config/opencode/state/` (override with `stateDir`). Do not sync that folder between devices.

| File | Purpose |
|---|---|
| `openclaw-task-reporter.log` | Log (rotates at 2 MB to `.log.1`). Never contains tokens. |
| `openclaw-task-reporter.json` | Sessions, links, open blocks and the task cache |
| `openclaw-task-reporter-outbox/*.json` | One file per intent. `state` is `pending`, `done`, `expired` or `rejected`. `done` and `expired` items are pruned after 7 days. |
| `*.lock` | Lockfiles. They are deleted on release, and stale ones are broken automatically. |

## Troubleshooting

- **`webhook delivery disabled: no hooks url|token` in the log:** fill `hooksUrl` / `hooksToken` in the config file and restart OpenCode. Until then webhook items are parked (no attempt, no expiry spam). On start, webhook items that were `rejected`/`expired` only because of a missing token/url or a 401/403/404/405 are requeued once (marker `requeuedAt`), and parked ones are made due; delivered items are never resent. Items already pruned after 7 days cannot be recovered.
- **`no MCP auth` in the log:** fill `mcpAuth` in the config file.
- **`… is readable by others`:** run `chmod 600 ~/.config/opencode/openclaw-reporter.json`.
- **`outbox … failed`:** look at `lastError` in the item file. The item retries on its own. `outbox EXPIRED` means a periodic update was dropped after 24 h.
- **`outbox failed webhook … HTTP 401|403|404|405`:** wrong credentials or URL. These are retried (milestones forever, periodic items until the 24 h TTL), so fix the config and the next attempt goes through. Items an older version already `rejected` for 401/403/404/405 are revived once on the next start. Only `REJECTED … HTTP 400|413|415|422` (the body itself is refused) is final; to resend one by hand set `"state":"pending"` in its outbox file (same eventId).
- **5xx / network errors:** they are retried on their own. Milestones never expire.
- **Duplicate TickTick comment:** this is possible only if a comment reached TickTick but TickTick's comment list did not show it yet when the retry checked. Delete it by the `ref` footer.
- **Remove agent time from TickTick:** list focus records whose note starts with `[agent]` (`get_focuses_by_time`), then call `delete_focus`.
- **Debug:** set `OPENCLAW_REPORTER_DEBUG=1`. Unknown event types are logged once.

## Development

```sh
npm test   # node --test test/*.test.mjs; fake values, temp dirs, localhost only
npm run check
```

CI (`.github/workflows/ci.yml`) runs both on Node 20, 22 and 24. Tests never read the real home directory or reach the network. See [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).

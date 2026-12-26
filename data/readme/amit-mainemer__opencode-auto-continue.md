# opencode-auto-continue

An [OpenCode](https://opencode.ai) plugin that keeps long agent runs going.

When a session stops **in the middle of a task** (the provider errored, the stream stalled, the model ran out of output tokens, or it ended its turn with "Next, I'll…"), the plugin:

1. **Shows a pop-up**: a toast in the OpenCode TUI, plus a system notification if the terminal isn't focused.
2. **Sends `continue`** to that same session after a short cooldown, so the agent picks up where it stopped.

It **won't** continue when you pressed Esc, when the agent is asking you a question, or when the agent says it's done. A per-session cap keeps it from looping forever, and your own message resets the cap.

```
  ┃  Session stopped — auto-continuing                    x  ┃
  ┃  last message announces more work. Sending "continue" (  ┃
  ┃  2/5).                                                   ┃
```

> **Requires OpenCode 2.x** (built against the V2 plugin API, `@opencode/plugin` 2.4.3, and tested on OpenCode v2.4.3). It does not work with OpenCode 1.x (`@opencode-ai/plugin`).

---

## Contents

- [Install](#install)
- [Configuration](#configuration)
- [How it works](#how-it-works)
- [Stop detection](#stop-detection)
- [Loop guard](#loop-guard)
- [What was tested](#what-was-tested)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Development](#development)

---

## Install

A single entry in your config loads both parts (server and TUI).

### From GitHub (no npm needed)

```bash
opencode plugin add github:amit-mainemer/opencode-auto-continue
```

This installs the plugin and adds it to your global `~/.config/opencode/opencode.jsonc`. You can also put `"github:amit-mainemer/opencode-auto-continue"` straight into `plugins`. The server installs missing packages **in the background**, so a session started in the first few seconds after adding it may run without the plugin. To track the `main` branch and get updates automatically:

```bash
opencode plugin add 'github:amit-mainemer/opencode-auto-continue#main'
```

### From npm (once published)

```jsonc
// ~/.config/opencode/opencode.jsonc (global) or ./opencode.jsonc (one project)
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-auto-continue"]
}
```

or `opencode plugin add opencode-auto-continue@latest`.

### Local checkout

Clone it, install dev dependencies, and point OpenCode at the folder:

```bash
git clone https://github.com/amit-mainemer/opencode-auto-continue.git ~/Projects/opencode-auto-continue
```

```bash
cd ~/Projects/opencode-auto-continue && bun install
```

```jsonc
// opencode.jsonc
{
  "plugins": ["/Users/you/Projects/opencode-auto-continue"]
}
```

Or drop the folder (or a symlink to it) into a plugin discovery directory. OpenCode loads every immediate package directory inside these automatically:

| Scope | Directory |
| --- | --- |
| One project | `<project>/.opencode/plugins/` |
| All projects | `~/.config/opencode/plugins/` |

```bash
ln -s ~/Projects/opencode-auto-continue ~/.config/opencode/plugins/opencode-auto-continue
```

Note that a `plugins/` folder next to a project-root `opencode.json` is **not** scanned. It has to be under `.opencode/`.

Local plugins hot-reload when their files change. To force a reload, run `opencode service restart`.

---

## Configuration

Settings come from three layers, each overriding the one before:

1. built-in defaults
2. plugin options in `opencode.json(c)`
3. environment variables `OPENCODE_AUTO_CONTINUE_*`

### Plugin options (recommended)

Use the object form of the plugin entry:

```jsonc
{
  "plugins": [
    {
      "package": "opencode-auto-continue",   // or a local path / github: spec
      "options": {
        "message": "continue",
        "maxContinues": 5,
        "cooldownMs": 3000,
        "mode": "smart",
        "continueOnError": true,
        "notify": true,
        "osNotify": false
      }
    }
  ]
}
```

### All options

| Option | Env var | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `OPENCODE_AUTO_CONTINUE_ENABLED` | `true` | Master switch. |
| `message` | `OPENCODE_AUTO_CONTINUE_MESSAGE` | `"continue"` | Text sent to the session. |
| `maxContinues` | `OPENCODE_AUTO_CONTINUE_MAX` | `5` | Auto-continues per session before giving up. Reset by your own message. `0` disables continuing but keeps notifications for capped sessions. |
| `cooldownMs` | `OPENCODE_AUTO_CONTINUE_COOLDOWN_MS` | `3000` | Wait after a stop before sending, and the minimum gap between two auto-continues. Type something during this window to cancel. |
| `mode` | `OPENCODE_AUTO_CONTINUE_MODE` | `"smart"` | `smart`, `errors` or `always`. See [Stop detection](#stop-detection). |
| `continueOnError` | `OPENCODE_AUTO_CONTINUE_ON_ERROR` | `true` | Continue after a failed execution (network, overload, rate limit…). |
| `includeSubagents` | `OPENCODE_AUTO_CONTINUE_SUBAGENTS` | `false` | Also continue subagent (child) sessions. |
| `notify` | `OPENCODE_AUTO_CONTINUE_NOTIFY` | `true` | TUI toast + system notification when the terminal is not focused. |
| `osNotify` | `OPENCODE_AUTO_CONTINUE_OS_NOTIFY` | `false` | Also send a native notification from the **server** (`osascript` on macOS, `notify-send` on Linux). For headless use (`opencode run`, remote servers). |
| `unfinishedPatterns` | `OPENCODE_AUTO_CONTINUE_UNFINISHED_PATTERNS` | `[]` | Extra case-insensitive regexes that mean "not done yet". In env, separate them with `\|\|`. |
| `finishedPatterns` | `OPENCODE_AUTO_CONTINUE_FINISHED_PATTERNS` | `[]` | Extra regexes that mean "done". These are checked first and win. |
| `debug` | `OPENCODE_AUTO_CONTINUE_DEBUG` | `false` | Log every decision. |
| `logFile` | `OPENCODE_AUTO_CONTINUE_LOG_FILE` | `~/.local/share/opencode/log/auto-continue.log` | Where debug lines go (respects `XDG_DATA_HOME`). |

Booleans accept `true/false/1/0/yes/no/on/off`.

> **Env vars and the background service.** By default OpenCode runs a background server process, and the plugin's server part runs inside it. That process sees the environment it was **started** with, not your current shell's. If you use env vars, restart the service from a shell where they're set (`opencode service restart`), or run with `--standalone`. Plugin options in `opencode.jsonc` don't have this problem, which is why they're the recommended route.

### Tip: give the agent a "done" marker

The heuristic works best when the agent is explicit. Add something like this to your `AGENTS.md`:

```md
When the whole task is finished, end your final message with [DONE].
```

and configure:

```jsonc
"options": { "finishedPatterns": ["\\[DONE\\]"] }
```

For maximum persistence, combine it with `"mode": "always"`: then every clean stop without `[DONE]` (and that isn't a question) gets continued.

---

## How it works

The package has three parts, matching OpenCode's V2 plugin layout:

| Export | File | Runs in | Job |
| --- | --- | --- | --- |
| `.` | `src/index.ts` | OpenCode server | Watches session events, decides, sends `continue` |
| `./tui` | `src/tui.ts` | Terminal UI | Shows toasts and system notifications |
| `./rpc` | `src/rpc.ts` | both | Typed contract: a `stopped` event and a `status` method |

```
 session events                     server part                          TUI part
 ─────────────────                  ─────────────────────                ──────────────
 inbox.enqueued (user)   ──────►    reset counter, cancel pending
 step.ended / text.ended ──────►    remember finish reason + last text
 execution.succeeded     ─┐
 execution.failed        ─┼──────►  decide()  ── skip ──► (nothing)
 execution.interrupted   ─┘            │
                                       ▼ continue
                                   LoopGuard.plan()  ── capped ──► emit "stopped"(capped) ──► warning toast
                                       │
                                       ▼ ok
                                   emit "stopped"(continue) ───────────────────────────────► info toast
                                   wait cooldownMs (cancelled if you type)
                                   session.prompt({ text: "continue", metadata.autoContinue })
```

- **Server part.** It subscribes to `ctx.event.subscribe(...)` for `session.inbox.enqueued`, `session.step.ended`, `session.text.ended`, `session.execution.{started,succeeded,failed,interrupted}` and `session.deleted`. When an execution ends, it builds a *stop signal* (outcome, last step `finish` reason, last assistant text, error), runs it through `decide()` and `LoopGuard`, and if that allows it, calls `ctx.session.prompt({ sessionID, text, metadata: { autoContinue: { attempt, max, reason } } })`. The metadata tags the message as automatic. That's how the plugin tells its own `continue` apart from yours, and it's visible if you export the session.
- **TUI part.** It subscribes to the RPC event via `context.client.rpc(AutoContinueRpc).events.on("stopped", ...)`, calls `context.ui.toast.show(...)`, and calls `context.attention.notify({ notification: { when: "blurred" } })` so you get a system notification only when you're looking elsewhere.
- **Status RPC.** It reports the per-session counters for debugging (see [Troubleshooting](#troubleshooting)).

---

## Stop detection

Each time a session's execution ends, the plugin classifies the stop:

| How it ended | Decision |
| --- | --- |
| Interrupted by **you** (Esc / API interrupt), by shutdown, or superseded by a new prompt | **skip** |
| Interrupted for **inactivity** (stream stalled) | continue |
| **Failed** with a recoverable error (network, 5xx, overload, 429…) | continue (if `continueOnError`), waiting at least `retryAfterMs` if the provider sent one |
| **Failed** with a non-recoverable error: HTTP 400/401/402/403/404, or the error mentions auth, credentials, quota, billing, insufficient credit, invalid request, content filter | **skip** (a `continue` won't fix your API key) |
| Last step finished with `length` (output token limit) | continue |
| Last step finished with `tool-calls`, `error` or `unknown` | continue |
| Last step finished with `content-filter` | **skip** |
| Clean `stop` | depends on `mode`, see below |

For a clean stop, `mode` decides:

- **`errors`**: never continue a clean stop. Only errors, stalls and truncation trigger a continue.
- **`always`**: continue every clean stop, **unless** the last message is a question.
- **`smart`** (default): look at the tail (last 400 chars) of the agent's final message, checking in this order:
  1. **Finished** (built in: *all done*, *all set*, *task complete*, *everything is working/passing*, *that's it*, *nothing left to do*, plus your `finishedPatterns`) → skip
  2. **Question** (ends with `?`, or contains *would you like*, *do you want*, *should I*, *shall I*, *let me know*, *please confirm*, *which one/option*) → skip
  3. **Unfinished** (*I'll…*, *Let me…*, *Next, I'll…*, *Now I'll…*, *continuing*, *moving on*, *in progress*, *step 3 of 7*, or ends with `:`, `...` or `…`, plus your `unfinishedPatterns`) → continue
  4. **Empty** final message (the turn ended with no text) → continue
  5. Anything else → skip (treated as finished)

The default leans toward **not** continuing. A false "continue" costs you tokens, while a missed one costs you a keypress.

Subagent sessions (sessions with a `parentID`) are skipped unless `includeSubagents` is on, since their parent session gets their result and decides what to do.

## Loop guard

- **Cap:** at most `maxContinues` (default 5) auto-continues per session. When the cap is reached you get one warning toast ("auto-continue limit reached"), and nothing more is sent.
- **Reset:** any message *you* send to the session (TUI, `opencode run -s`, API) resets the counter to 0. The plugin's own `continue` messages don't reset it.
- **Cooldown:** every auto-continue waits `cooldownMs` (default 3 s) after the stop, and at least `cooldownMs` after the previous one. Sending a message or resuming the session during the cooldown cancels the pending continue.
- **One at a time:** at most one pending continue per session.

---

## What was tested

### Unit tests (`bun test`, 36 tests)

- `test/guard.test.ts`: cap and the one-time "capped" notice, reset on a user message, one pending continue per session, cancel doesn't use up an attempt, cooldown and retry-after delays, independent sessions, `maxContinues: 0`.
- `test/detect.test.ts`: every interrupt reason, recoverable vs non-recoverable errors, every `finish` reason, all three modes, unfinished / question / finished / empty text, custom patterns and their precedence, invalid user regex, tail-only matching.
- `test/config.test.ts`: defaults, options, env override, invalid values, list parsing, and building the `osascript` / `notify-send` commands (including quote escaping).

### End to end in real OpenCode (v2.4.3, macOS, model `opencode/big-pickle`)

These ran against the real OpenCode background service. The test project's `opencode.jsonc` loaded the plugin from the local checkout with `{ "debug": true, "maxContinues": 2, "cooldownMs": 1500, "osNotify": true }`. To simulate a mid-task stop, the agent was told to reply to *every* message with exactly `Next, I'll continue with step N.`, a clean stop that announces more work.

| # | Scenario | How | Result |
| --- | --- | --- | --- |
| 1 | Plugin loads | `opencode run` in the test project | Server log: `loading plugin … entrypoint=…/src/index.ts`; debug log: `loaded { config … }` with the options from `opencode.jsonc` ✅ |
| 2 | Mid-task stop → `continue` sent | Session transcript (`opencode session export`) | `step 1` → user `continue` `{autoContinue:{attempt:1,max:2}}` → `step 2` → `continue` `{attempt:2}` → `step 3` → **no more** ✅ |
| 3 | Retry cap | Debug log + `status` RPC | `announce … action:'capped'` after attempt 2; `status` returned `attempts: 2, capped: true` ✅ |
| 4 | Counter reset on user message | `opencode run -s <id> "Human here…"` on the capped session | `user message → counter reset`, then 2 new continues (`attempt 1/2`, `2/2`), then capped again ✅ |
| 5 | Agent finished | Reply `All done. The task is complete.` | `skip: agent says it is done`, no continue ✅ |
| 6 | Agent asks a question | Reply `…Which one do you prefer?` | `skip: agent is asking you something` ✅ |
| 7 | User interrupt | Long essay prompt, then `POST /api/session/<id>/interrupt` mid-stream | `interrupted (user)` → skip, no continue ✅ |
| 8 | Pop-up in the TUI | Ran the real TUI (`opencode --prompt …`) and read the screen | Toast **"Session stopped — auto-continuing … Sending "continue" (2/2)"**, then **"Session stopped — auto-continue limit reached … Already continued 2× — send a message to take over."** ✅ |
| 9 | Install from GitHub | Project config `"plugins": [{ "package": "github:amit-mainemer/opencode-auto-continue", … }]` | Service installed it into `~/.cache/opencode/npm/git-opencode-auto-continue-…` in the background and loaded it; next session: continue 1/1, then capped ✅ |
| 10 | Hot reload | Edited plugin and config while the service ran | Plugin reloaded with the new config without restarting ✅ |

**Not covered end to end:**

- **The error path** (`session.execution.failed`) and the **inactivity** path. These need a failing or stalling provider, so they're covered by unit tests only.
- **The `osascript` notification.** It fired (`osNotify: true`), but whether a banner actually appeared wasn't checked visually. It depends on macOS notification permissions for the service process; see Troubleshooting.
- **The `attention.notify` path.** It only fires when the terminal is unfocused, and the test terminal was focused.

---

## Limitations

- **OpenCode 2.x only.** It uses the V2 plugin API (`@opencode/plugin`). OpenCode 1.x plugins use a different API.
- **The "finished?" check is a heuristic.** It reads the agent's wording, so it can miss a stop or continue once too often. Use `finishedPatterns` / `unfinishedPatterns`, a `[DONE]` marker, or `mode` to tune it. The cap limits the damage either way.
- **Counters live in memory.** Restarting the server or hot-reloading the plugin resets every session's counter.
- **Background-service environment.** Env vars only reach the server part if the service was started with them (see [Configuration](#configuration)).
- **Toasts need the TUI.** With `opencode run` or the API only, there's no toast. Use `osNotify: true` for a server-side notification instead.
- **`continue` is a real user message.** It's stored in the session and costs a model turn, like typing it yourself.
- **Errors OpenCode already retries.** OpenCode retries provider errors itself first; the plugin only acts after OpenCode gives up (`session.execution.failed`).
- **Subagent sessions are skipped by default** (see `includeSubagents`).
- **Windows** gets no server-side OS notification (`osNotify` is macOS/Linux only). Toasts still work.

---

## Troubleshooting

**Is the plugin loaded?** Check the server log for `loading plugin` lines:

```bash
grep -h "auto-continue" ~/.local/share/opencode/log/opencode.log | tail
```

If you installed with `opencode plugin add`, it should also show up in `opencode plugin list`. Project-local and directory plugins don't appear there.

**See why it did or didn't continue.** Set `"debug": true`, then:

```bash
tail -f ~/.local/share/opencode/log/auto-continue.log
```

Each stop logs a line such as `stop ses_… succeeded { action: 'skip', reason: 'agent is asking you something' }`. Plugin `console` output from the background service is **not** shown anywhere, which is why debug lines go to a file.

**Inspect the counters** with the `status` RPC (replace the directory with your project path):

```bash
opencode api POST "/api/rpc/auto-continue/status?location[directory]=$PWD" -d '{"input":{}}'
```

`RPC is unavailable: auto-continue` means the plugin isn't loaded for that location.

**It continues too much.** Lower `maxContinues`, switch to `"mode": "errors"`, or add `finishedPatterns`.

**It never continues on clean stops.** In `smart` mode a plain summary counts as finished. Add `unfinishedPatterns`, or use `"mode": "always"` with a `[DONE]` marker.

**Env vars are ignored.** The background service was started before you set them. Run `opencode service restart` from that shell, or move the settings into `opencode.jsonc`.

**No macOS notification with `osNotify`.** Open System Settings → Notifications and allow notifications for *Script Editor* / `osascript` (the first notification may ask for permission). Test it with:

```bash
osascript -e 'display notification "test" with title "opencode"'
```

**No toast.** Toasts need the TUI, and `"notify"` must not be `false`. A TUI connected to a remote server only gets toasts if the plugin is loaded on that server.

**Changes to a local checkout don't apply.** Files are watched and hot-reloaded. If something seems stuck, run `opencode service restart`.

---

## Development

```bash
bun install
```

```bash
bun test
```

```bash
bun run typecheck
```

The source is plain TypeScript that OpenCode (Bun) runs directly, so there's no build step. The pure logic lives in `src/detect.ts` (stop classification), `src/guard.ts` (loop guard) and `src/config.ts`, so it's easy to unit test. `src/index.ts` and `src/tui.ts` are thin adapters over the OpenCode APIs.

APIs used, all from `@opencode/plugin` 2.4.3: `Plugin.define`, `ctx.event.subscribe`, `ctx.session.prompt`, `ctx.session.get`, `ctx.rpc.register`, `Rpc.define`, and in the TUI `context.client.rpc(...).events.on`, `context.ui.toast.show`, `context.attention.notify`.

## License

[MIT](LICENSE)

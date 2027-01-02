# Turn Time

An OpenCode Desktop (Rune) plugin that shows the local date and time under each assistant reply, next to the model / duration / tok/s line.

```
Build · DeepSeek V4.1 Flash · 1 秒 · 2026/12/27 15:55 · 112.7 tok/s
```

## Features

- Date and time in the assistant message footer (`session.message.footer` slot).
- Smart date: today shows only the time, yesterday reads “Yesterday HH:mm”, older days show `YYYY/MM/DD HH:mm`.
- Follows the system time zone by default (`System.UtcOffset`), with an optional manual UTC offset override.
- Click the time to copy the full timestamp (`YYYY-MM-DD HH:mm:ss +08:00`); the message context menu has **Copy message time** too.
- Optional seconds and optional date.
- UI-only: it never changes prompts or session history, so prompt-cache hits are unaffected.
- Read-only: no privileged capabilities or network access required.

## Requirements

- OpenCode Desktop with the Rune plugin host, plugin contract `1.14` or newer.
- The footer slot (`session.message.footer`) exists only under **assistant** turns; user message bubbles cannot be changed by this plugin.

## Install

### Manual

Copy this folder to your OpenCode plugins directory:

```
~/.config/opencode/plugins/turn-time-footer/
```

On Windows: `C:\Users\<you>\.config\opencode\plugins\turn-time-footer\`.

Restart OpenCode Desktop, then open **Settings → Extensions → Plugins**, approve **Turn Time** and switch it on (use **Reload** if it is already listed).

### From a package (after publishing)

```sh
opencode plugin add github:ALEXLZN7/opencode-turn-time-footer
# or, after `npm publish`
opencode plugin add opencode-turn-time-footer
```

## Settings

**Settings → Extensions → Plugins → Turn Time**:

| Setting | Default | Notes |
| --- | --- | --- |
| UTC offset | auto (system) | Leave empty to follow the system time zone. Accepts `+08:00`, `480`, `UTC+9`, `-05:30`. Press Enter to save. |
| Smart date | on | Today shows time only; yesterday reads “Yesterday”; older days show the date. |
| Show seconds | off | Adds `:ss`. |
| Show date | on | Year/month/day before the time; turn off for time only. |

The same values can seed a fresh install from `opencode.jsonc`:

```jsonc
{
  "plugins": [
    {
      "package": "opencode-turn-time-footer",
      "options": { "utcOffset": 480, "smartDate": true, "showSeconds": false, "showDate": true }
    }
  ]
}
```

Values changed in the app are stored per app and take precedence afterwards.

## How it works

- `ctx.AddSlot({ at: "session.message.footer" })` renders a small pressable row: `ui.row` + `ui.text`.
- The slot receives `sessionId` and `messageId`; the plugin reads the assistant message via `Server.Resource` and uses `time.completed ?? time.created`, falling back to `Timeline.Turns`.
- The time zone comes from `System.UtcOffset` (or the manual offset), and every field is read with `getUTC*`, because Rune reports UTC for `Date`'s local getters.
- Yesterday and today use `I18n.RelativeDay`, so the label follows the interface language.
- `ctx.AddMenuItem({ menu: "session.message" })` adds **Copy message time** for assistant messages; pressing the footer time copies the same full timestamp.

## Development

```sh
node --test
```

`time.js` holds the pure formatting and offset-parsing helpers covered by the tests.

## License

MIT

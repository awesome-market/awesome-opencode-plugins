# @itzfaisal/opencode-claude-auto-resume

An [OpenCode](https://opencode.ai) plugin that continues your session after Claude's 5-hour usage limit resets.

When a session stops on the limit, the plugin schedules one OpenCode automation for two minutes after the reset. It
tells the session to check what is already done, continue any subagents that failed, and carry on.

## Install

Requires OpenCode V2.

```sh
opencode plugin add @itzfaisal/opencode-claude-auto-resume
```

Or add it to `~/.config/opencode/opencode.json` yourself:

```json
{
  "plugins": ["@itzfaisal/opencode-claude-auto-resume"]
}
```

With options (these are the defaults):

```json
{
  "plugins": [
    {
      "package": "@itzfaisal/opencode-claude-auto-resume",
      "options": { "delaySeconds": 120, "maxPerDay": 4 }
    }
  ]
}
```

| Option | Meaning |
| --- | --- |
| `delaySeconds` | How long to wait after the reset |
| `maxPerDay` | The most resumes one session gets in 24 hours |

## Good to know

- Send any message to the session before the reset and the scheduled resume is cancelled.
- Only main sessions are resumed. They continue their own subagents.
- Weekly limits and other providers' limits are never resumed. For Claude's weekly limit you get a notification if your
  phone is paired with OpenCode.
- The PC must be awake and OpenCode's background service running. If the service was down at the reset time, the resume
  runs up to about a minute after it starts again.
- The resumed session keeps its normal permissions, and nobody is watching it. Set `ask` or `deny`
  [rules](https://opencode.ai/docs/permissions) for anything it shouldn't do alone.
- It uses OpenCode's experimental automation API (tested with 2.6.7), so an OpenCode update can break it.

## Development

```sh
npm install
npm test
npm run typecheck
```

The tests need [Bun](https://bun.sh). To try a local copy, put the path to its folder in `plugins` instead of the package
name.

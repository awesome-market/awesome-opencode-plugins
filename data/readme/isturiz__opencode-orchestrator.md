<div align="center">

<img src="https://raw.githubusercontent.com/isturiz/opencode-orchestrator/main/assets/icon.png" alt="A smiling box connected to three smaller ones" width="128">

# opencode-orchestrator

**Run OpenCode sessions in several projects from a single one.**

[![npm](https://img.shields.io/npm/v/@isturiz/opencode-orchestrator)](https://www.npmjs.com/package/@isturiz/opencode-orchestrator)
[![CI](https://github.com/isturiz/opencode-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/isturiz/opencode-orchestrator/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

With this [OpenCode](https://opencode.ai) plugin, the sessions you start from
another one, the orchestrator, report to it on their own:

- what they wait for: questions, permissions and forms from MCP servers
- what they answer after each turn
- when they fail or are interrupted

<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/isturiz/opencode-orchestrator/main/assets/demo-narrow.png">
  <img src="https://raw.githubusercontent.com/isturiz/opencode-orchestrator/main/assets/demo.png" alt="Two OpenCode sessions. In the first one the user asks for a session in the api project and another in the docs project, and the agent starts both. Then a question from the api session opens there: should partial refunds be allowed? The second one is the api session, with the same question open." width="720">
</picture>

</div>

## Install

It needs OpenCode 2.7.0 or a newer 2.x.

```sh
opencode plugin add @isturiz/opencode-orchestrator@latest
```

Or add it to `plugins` in `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "plugins": ["@isturiz/opencode-orchestrator@latest"]
}
```

Write the full name: `opencode-orchestrator` without `@isturiz/` is a different
package by someone else.

## Use

Ask for it in the session you want as the orchestrator:

> Start a session in ~/api to add refunds and another in ~/docs to explain them.

> Follow the session ses_… and tell me when it finishes.

> Stop following the docs session.

The agent has three tools for this:

| Tool | What it does |
| --- | --- |
| `orchestrator.delegate` | Starts a session in a directory, with a title, a prompt and optionally an agent and a model |
| `orchestrator.follow` | Makes an existing session report here, or stops it with `stop: true` |
| `orchestrator.answer` | Passes on your answer to a question or an MCP form |

A finished turn that you already had on screen doesn't wake the orchestrator: it
reads about it the next time it runs.

## Answering

If you don't answer within 30 seconds in the session that asks, a copy of the
form opens in the orchestrator. Answer in either place and the other one closes.
The first answer counts. If the one you gave to the copy came too late, the
orchestrator tells you.

| | In the copy | In words, to the orchestrator |
| --- | --- | --- |
| Question | Same options | The agent uses `orchestrator.answer` |
| Permission | Reject or allow once | The agent runs `opencode api` in the shell |
| MCP form | Same fields | The agent uses `orchestrator.answer` |

Closing the copy decides nothing: the session goes on waiting.

If the orchestrator has a `notify_phone` tool, which some plugins add, the agent
is told to use it when a copy opens.

## Options

```jsonc
{
  "plugins": [
    {
      "package": "@isturiz/opencode-orchestrator@latest",
      "options": { "requestDelayMs": 10000 }
    }
  ]
}
```

| Option | Default | What it is |
| --- | --- | --- |
| `requestDelayMs` | `30000` | How long a session waits for you before its form is copied to the orchestrator |
| `viewedDelayMs` | `5000` | How long after a turn to check whether you had it on screen |

## Limits

- **Nothing stops an agent from answering for you.** Its instructions say to ask
  you first, but if it ignores them it can answer a form with
  `orchestrator.answer`, or a permission from the shell.
- **Errors leave no trace in OpenCode's log.** They go to the server's output,
  which the background service discards. If a notice can't be delivered, you
  won't see why.
- **MCP forms need the background service.** On another server, such as a plain
  `opencode serve`, the answer to a copy doesn't reach the session. The
  orchestrator says so, and you can still answer in the session.
- **The origin of an MCP form is deduced.** OpenCode doesn't say which session
  caused it, so if several are using that server, the copy names them all.
- All the sessions have to be on the same OpenCode server, and each one reports
  to a single orchestrator.

## Development

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm typecheck
```

Tests need [Bun](https://bun.sh).

## License

[MIT](LICENSE)

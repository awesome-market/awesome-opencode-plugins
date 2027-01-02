<p align="center">
  <img src="assets/logo.png" width="120" alt="Waseet logo">
</p>

<h1 align="center">Waseet</h1>

<p align="center">A personal-agent gateway for <a href="https://opencode.ai">OpenCode</a>.<br>
The chats you already use · persistent bots with private memory · skills that grow · self-hosted.<br>
A whole household of bots — like Dots, Muse or Grok's characters — each with its own personality and memory.</p>

**Status:** early software. **Telegram — public beta.** **WhatsApp — alpha.**

---

## What it is

OpenCode is the brain: models, sessions, tools, permissions, skills, compaction.
Waseet is the body: it connects that engine to your chats, keeps each assistant's
memory and identity in a folder, routes conversations, and lets the assistant
learn new skills from the work it does.

```
      your chats                       waseet gateway                  opencode engine
  ┌──────────────┐   inbound    ┌─────────────────────────┐   API/SSE   ┌──────────────────┐
  │ Telegram     │─────────────▶│ adapters · rooms · lanes│────────────▶│ sessions         │
  │ WhatsApp     │◀─────────────│ context · rendering     │◀────────────│ tools · models   │
  │ (test ch.)   │   outbound   │ bots · skills · learning│             │ skills · MCP     │
  └──────────────┘              └─────────────────────────┘             └──────────────────┘
```

Three planes, each degrading on its own:

| Plane | Role | Owns |
|---|---|---|
| **OpenCode engine** | brain | sessions, turns, tools, permissions, compaction, skills, subagents, automations, model routing |
| **Waseet gateway** | body | channel adapters, rooms & bindings, pairing, context, chat rendering, dedupe/outbox, bot bus, learning loop |
| **MCP bridge** | tool surface | gateway tools (`channel_send`, `send_file`, `bot_message`, `remember`, `room_info`, `run_session`, …) served to each bot home |

The engine is never spawned or restarted by Waseet — it discovers a running
`opencode serve --service` instance (via `~/.local/state/opencode/service.json`)
and talks to it over HTTP + SSE.

## How it works in 60 seconds

- **A bot is a folder** (`bots/<name>/`): `SOUL.md`, `USER.md`, `MEMORY.md`,
  `THREADS.md`, `JOURNAL.md`, skills, config. The engine runs every session for
  that bot with the folder as its working directory, so the files *are* the bot.
- **Many bots, one install** — a whole household of persistent bots with their
  own homes, models and skills, that can message each other (see below).
- **Anchor vs task sessions.** Each bot has one persistent session — its
  *anchor*, one continuous life shared across private chats. `/new` starts a
  clean task session that is disposable; anything worth keeping is written to
  the home files.
- **Rooms and lanes.** A chat (or a forum topic) is a *room*; lanes bind a room
  to a session. `/anchor`, `/resume`, `/sessions` move a lane between the anchor
  and task sessions. Unpaired senders never reach a bot.
- **Context is native first.** Identity and memory files are declared as
  instruction sources in the bot's `opencode.json`; the engine loads them at
  session birth and announces edits live. Inbound prompts carry just the message.
- **Skills grow from work.** After tool-heavy turns a review agent writes skill
  drafts (default: bot-local). Fresh drafts install automatically; `/review`
  inspects them, `/curate` tidies the library, a nightly curator runs a
  maintenance pass. Nothing is ever *run* automatically.
- **Chat is the interface.** 20+ slash commands (`/new`, `/anchor`, `/sessions`,
  `/models`, `/verbose`, `/stop`, `/status`, `/review`, …) are handled by the
  gateway first; the engine's own commands follow.
- **Channels are adapters.** Telegram and WhatsApp are adapters with declared
  capabilities; a `test` adapter simulates a platform with fault knobs.

Deeper: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Bots — a household, not one assistant

If you have seen OpenAI's Dots, Meta's Muse or Grok's bot characters — several
named agents, each with its own personality, memory and jobs — this is that,
except self-hosted on your own machine and wired into your chats. One Waseet
install runs as many bots as you want, side by side, each with its own home and
its own persistent session:

- **Add one:** `waseet bot add reviewer --description "Reviews pull requests"`.
  It gets its own `SOUL`/`USER`/`MEMORY`/`THREADS`/`JOURNAL`, skills folder,
  anchor session, model overrides and learning settings.
- **Switch chats:** `/bot <name>` (alias `/use`) in a private chat moves that
  lane to another bot; bare `/bot` lists the homes. Each channel can also have
  its own `defaultBot`.
- **Bots talk to each other** — the bot bus, via `bot_message`:
  `tell` (notify, no reply owed), `ask` (a reply is owed), or `context` (a
  silent durable note injected into the other bot's session — no turn, no
  message). Send to one bot or `*` for all of them.
- **Bot rooms:** a room whose members are you and your bots — no mention sends
  to all of them, `@name` picks one, and they can mention each other.
- Hand work over (a researcher bot, a coder bot, a scheduler bot), ask one for
  a second opinion, or keep one bot quiet and one talkative — everything
  (model, verbose level, learning cadence, channel overrides) is per bot.

## Yours to change — and easy to move in

Nothing is locked down. Personality, memory and open loops are plain Markdown
files in the bot home; new abilities are skills; scripts live in a skill's
`scripts/`; channels, commands, tools and gateway behaviour are ordinary
TypeScript in `src/`. Each bot ships with three skills that explain how:

- `onboarding` — how a bot works and how to set its owner up
- `waseet-development` — add or fix anything in Waseet, run its tests, open a PR
- `migrate-to-waseet` — **coming from Hermes, OpenClaw, Claude Code, ChatGPT or
  another personal assistant?** Point your bot at where that assistant's data
  lives and ask it to migrate. It reads the old store, maps persona, profile,
  memory, skills and scheduled jobs into your home, and verifies before you
  retire the old one.

## Quick start

Requirements: **Node 22+**, and a running OpenCode engine
(`opencode serve --service`). Linux with systemd user units is the happy path;
it also runs on macOS.

```bash
git clone https://github.com/AbdelftahZowail/waseet.git && cd waseet
npm install
npm run build
node dist/core/cli.js setup
```

`setup` is guided and idempotent: it checks the host, writes
`config/waseet.json` (mode 0600), asks for a channel and its token without
echoing it, creates a bot home, and offers to install and start the systemd user
service. Rerun it any time — it only fills gaps.

Then message your bot: it replies with your numeric ID. Pair yourself on the
host and talk to it:

```bash
node dist/core/cli.js pair telegram <your id>
```

Your first private chat runs onboarding: the bot asks a few questions about you
and writes `USER.md`. Full walkthrough: **[docs/SETUP.md](docs/SETUP.md)**.

Non-interactive:

```bash
WASEET_TELEGRAM_TOKEN=… node dist/core/cli.js setup --non-interactive \
  --channel telegram --bot assistant --owner <your id> --start
```

## Channels

| Channel | Status | Notes |
|---|---|---|
| **Telegram** | **public beta** | Long polling, topic lanes, inline buttons, streaming edits, approvals, files, media |
| **WhatsApp** | **alpha** | Dedicated-number linked device (Baileys). Text, edits, media; unofficial client — read the caveats |
| **test** | dev | Simulated platform with latency/loss knobs for debugging |

Details and caveats: **[docs/CHANNELS.md](docs/CHANNELS.md)**.

## Repository layout

```
src/
  core/       gateway, router, config, store, context, render, learning,
              skills, runs, automations, MCP bridge, setup + CLI
  adapters/   channel adapters (telegram, whatsapp, test) + adapter kit
  packs/      optional modules (loaded by config, not imported)
scripts/      offline smoke tests + install helper
templates/    bot home seeds copied by `bot add` / `setup`
deploy/       systemd unit template
docs/         architecture, setup, channel notes, contracts
bots/         bot homes live here at runtime (not shipped)
config/       config/waseet.json, created by setup (never commit)
data/         SQLite store, locks, channel auth (never commit)
```

## CLI

```bash
waseet setup [--check]        # first run; reruns fill the gaps
waseet doctor                 # wiring health (engine, config, db, modules…)
waseet bot add <name>         # create a bot home + agent file
waseet pair <channel> <id>    # allow a sender
waseet restart [--build]      # rebuild + restart the service, roll back on failure
waseet config get|set <path>  # global or per-bot config values
waseet whatsapp login|status|logout
waseet skills [bot]           # which skills a bot can load, by tier
waseet send / run / runs      # drive a bot or a background run from the shell
```

With `npm link` (or `npm install -g .`) the command is `waseet`; otherwise use
`node dist/core/cli.js`. `waseet --help` lists everything.

## Docs

- **[docs/SETUP.md](docs/SETUP.md)** — install, configure, service, first bot, troubleshooting.
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** — how the gateway works.
- **[docs/CHANNELS.md](docs/CHANNELS.md)** — channel status, capabilities, caveats.
- **[docs/CONTRACTS.md](docs/CONTRACTS.md)** — the precise contracts the code is built against.
- **[docs/SKILLS.md](docs/SKILLS.md)** — skill tiers and discovery.
- **[docs/LEARNING.md](docs/LEARNING.md)** — the learning loop and draft format.
- **[docs/WHATSAPP.md](docs/WHATSAPP.md)** — WhatsApp adapter notes (alpha).
- **[docs/TELEGRAM-FEATURES.md](docs/TELEGRAM-FEATURES.md)** — Telegram Bot API notes.

## License

MIT — see [LICENSE](LICENSE).

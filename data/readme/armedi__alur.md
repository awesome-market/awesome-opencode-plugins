# Alur

*Alur* is Indonesian for "flow". This is how I do agentic development on a
limited AI budget: the skills, config, and tools I use every day, with notes on
setting up the same thing yourself.

## The idea

Frontier models are great and expensive. Most coding work doesn't need them.

- **Cheap by default.** A low-cost model (DeepSeek) does the work, both in the
  main session and in subagents.
- **Think with the best.** Brainstorming is where a weak idea costs the most,
  so I do it in a session on a frontier model, then hand the resulting tasks
  to the cheap model.
- **Escalate deliberately.** At three points (before editing, when stuck,
  before declaring done) the agent asks a cheap *decision model* whether the
  task needs a frontier model. If yes, it gets a plan, a review, or a full
  handoff to a frontier model. If not, it keeps going.
- **Entry-level subscriptions, not API tokens.** Frontier models come from the
  lowest paid tier of Claude, ChatGPT, and Google AI, one each. Their usage
  limits are tight, so every frontier call has to earn its place.
- **Take turns.** One VPS, one queue. Tasks run one after another instead of
  all at once. That fits a small machine and spreads frontier usage across
  usage windows instead of burning through one. Running agents in parallel
  gets more done, and with a bigger budget I would. Here the constraint is
  budget, not throughput.
- **Think on a canvas.** When a plan or a design is easier to see than to read,
  the agent draws it on an infinite canvas instead of writing a wall of text.

## The flow

```
idea
 │  /brainstorm with a frontier model, sketch on a SoliDraw canvas
 ▼
Gilir queue ── one task at a time ──▶ OpenCode session on its own worktree
                                        (DeepSeek)
                                          │
                     backstop_check: pre-edit / stuck / pre-done
                     ├─ proceed  → keep going on DeepSeek
                     ├─ plan     → frontier oracle writes a plan (read-only)
                     ├─ handoff  → frontier agent does the task
                     └─ review   → oracle from a different model maker
                                    reviews the diff
                                          │
                                     in-review
                                          │  I review the diff
                     ┌────────────────────┴───────────────────┐
             gilir request-changes                merge by hand + gilir approve
             (back to the queue)
```

Need something done outside the queue right now? `/launch` starts a session on
its own worktree, and `/land` merges it back.

## The pieces

| Piece | What it does |
|---|---|
| [OpenCode](https://opencode.ai) | The agent harness everything runs in |
| [opencode-backstop](https://github.com/armedi/opencode-backstop) | `backstop_check`: asks a cheap decision model whether to escalate |
| [opencode-acp-provider](https://github.com/armedi/opencode-acp-provider) | Adds ACP agents (e.g. Antigravity) as OpenCode models, for frontier models OpenCode can't reach natively |
| [Gilir](https://github.com/armedi/gilir) | Task queue that dispatches tasks to OpenCode one at a time, with a web dashboard and a review step |
| [SoliDraw](https://github.com/armedi/solidraw) | Infinite canvas where diagrams are SolidJS code, so agents can draw and you can edit |
| Skills (below) | How the agent routes models, works, tests, cleans up, and lands |

## Setup

Each step works without the ones after it. Stop wherever you like. The full
config is in [`opencode/opencode.jsonc`](opencode/opencode.jsonc); the snippets
below are pieces of it.

### 1. OpenCode with a cheap default model

Install [OpenCode](https://opencode.ai), connect a provider that serves a cheap
model (I use DeepSeek through CommandCode), and make it the default:

```jsonc
// ~/.config/opencode/opencode.jsonc
{
  "model": "commandcode/deepseek/deepseek-v4.1-flash",
  "agents": {
    "explore": { "model": "commandcode/deepseek/deepseek-v4.1-flash" },
    "general": {
      "permissions": [
        { "action": "subagent", "resource": "*", "effect": "deny" },
        { "action": "question", "resource": "*", "effect": "deny" }
      ]
    }
  }
}
```

### 2. Frontier models and the `oracle` agent

Connect whichever frontier subscriptions you have. Claude and OpenAI work
through OpenCode's built-in providers. For an agent that only speaks ACP (I use
Antigravity for Gemini), add the ACP provider:

```jsonc
"plugins": [
  {
    "package": "opencode-acp-provider",
    "options": {
      "servers": [
        {
          "id": "agy",
          "name": "Antigravity (ACP)",
          "setup": "agy update",
          "command": ["agy", "acp", "--process-per-session"]
        }
      ]
    }
  }
]
```

For brainstorming, switch the session to one of these frontier models before
running `/brainstorm`. The default stays on the cheap model.

Then define `oracle`, a read-only frontier advisor. Copy the full permission
list from [`opencode/opencode.jsonc`](opencode/opencode.jsonc):

```jsonc
"oracle": {
  "description": "Read-only frontier advisor for planning, root-cause diagnosis, diff review, and independent second opinions. Select a frontier model per routing at dispatch.",
  "mode": "subagent",
  "model": "claude-agent/opus#high",
  "permissions": [ /* deny everything, then allow read, search, web, skill, shell */ ]
}
```

### 3. Backstop

```jsonc
{
  "package": "opencode-backstop",
  "options": {
    "decision": {
      "endpoint": "https://api.commandcode.ai/provider/v1/systemone",
      "model": "typesafe/jev",
      "integration": "commandcode"
    },
    "activeModels": ["*deepseek*"]
  }
}
```

`activeModels` turns backstop on only for sessions running the cheap model.
Frontier sessions don't second-guess themselves.

### 4. Skills

```sh
npx skills add armedi/alur
npx skills add cursor/plugins      # choose all principle-* skills
npx skills add mattpocock/skills   # choose handoff, research, wait-what, writing-for-agents
```

Then edit the model table in [`skills/routing/SKILL.md`](skills/routing/SKILL.md)
to list your models. Which frontier model goes first, which is the fallback, and
which counts as a different "maker" for independent review are all up to you.
Mine are just my picks.

### 5. Gilir

```sh
curl -fsSL https://raw.githubusercontent.com/armedi/gilir/main/install.sh | sh
npx skills add armedi/gilir
gilir service start                    # dashboard at http://127.0.0.1:44547
gilir repo add ~/src/my-project
gilir create "Fix login redirect" --repo 1 --status todo
```

Gilir finds your running OpenCode service and dispatches `todo` tasks to it.
When the agent moves a task to `in-review`, review and merge the worktree
yourself, then `gilir approve`, or `gilir request-changes --message "..."` to
send it back to the queue.

Have the budget for parallel agents? `gilir service concurrency <n>` runs up to
`n` tasks at once.

### 6. SoliDraw (optional)

```sh
npx skills add armedi/solidraw
npm create solidraw@latest my-canvas -- --immediate
```

Ask the agent to draw it in SoliDraw when you want a diagram instead of
paragraphs.

## Skills

### In this repo

| Skill | What it does |
|---|---|
| `routing` | Which model runs each subagent role, the frontier fallback chain, and how to choose an independent reviewer |
| `brainstorm` | Read-only sparring mode: challenge the idea, don't implement it. I run it on a frontier model |
| `launch` | Start a task as its own session on a new worktree, outside the queue |
| `land` | Merge a finished session's worktree and clean it up |
| `cleanup` | Strip cruft (dead code, debug logs, one-off helpers) from a diff or a tree |
| `test-audit` | A gate for new tests plus a sweep for low-value ones. Adapted from [OpenClaw](https://github.com/openclaw/openclaw) |
| `principles` | Index that tells the agent which engineering principle to load when. Adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) |

Bundled with my tools: `backstop` (inside opencode-backstop), `gilir`, and
`solidraw`.

### From others

| Source | Skills |
|---|---|
| [cursor/plugins](https://github.com/cursor/plugins) (pstack) | All `principle-*` skills. `principles` routes to most of them; the rest load on their own when their description matches |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `handoff`, `research`, `wait-what`, `writing-for-agents` |

mattpocock's `handoff` (write a handoff doc for a new session) is not backstop's
`handoff` action (give the task to a frontier model).

## Make it yours

The structure is the point, not my model choices. Swap in any cheap worker, any
decision model with a System One endpoint, and any frontier models. Change
`model`, `activeModels`, the `oracle` model, and the `routing` table, and the
flow stays the same.

<p>
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img src="assets/banner-dark.png" alt="opencode-antigravity: hand Gemini a whole task, get a report back">
  </picture>
</p>

<p>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/OpenCode-2.4.3%2B.svg?variant=outline&font=geist-mono&logo=lu:Terminal&mode=dark"><source media="(prefers-color-scheme: light)" srcset="https://shieldcn.dev/badge/OpenCode-2.4.3%2B.svg?variant=outline&font=geist-mono&logo=lu:Terminal&mode=light"><img src="https://shieldcn.dev/badge/OpenCode-2.4.3%2B.svg?variant=secondary&font=geist-mono&logo=lu:Terminal&mode=dark" alt="OpenCode 2.4.3+"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/license-MIT.svg?variant=outline&font=geist-mono&logo=lu:Scale&mode=dark"><source media="(prefers-color-scheme: light)" srcset="https://shieldcn.dev/badge/license-MIT.svg?variant=outline&font=geist-mono&logo=lu:Scale&mode=light"><img src="https://shieldcn.dev/badge/license-MIT.svg?variant=secondary&font=geist-mono&logo=lu:Scale&mode=dark" alt="MIT license"></picture>
</p>

![Claude Opus in OpenCode asks three Gemini agents for a $100k MRR SaaS, gets three typed pitches back with their fatal flaws, and calls none of them a business](assets/demo.gif)

Your agent gets a `gemini` tool. It hands a whole task to Gemini in Google's own Antigravity CLI (`agy`), on the Google AI plan you already pay for, and gets back a report: Gemini's answer, typed `data` when it passes a `schema`, the files that changed and anything Gemini was blocked from. Gemini sees the brief your agent writes and nothing from your chat, so it works like a colleague who just walked in. Type `/gemini <task>` to hand one over yourself.

## Install

You need OpenCode 2.4.3 or newer and the [Antigravity CLI](https://antigravity.google/docs/cli/install). Run `agy` once to sign in, then add the plugin to `~/.config/opencode/opencode.json`:

```json
{ "plugins": ["@marcinniemczyk/opencode-antigravity@latest"] }
```

Runs use your plan's quota. If you turned on AI credits in Antigravity, a run past your quota can spend them.

On Google AI Ultra, OpenCode is adding its own Google sign-in ([anomalyco/opencode#67447](https://github.com/anomalyco/opencode/pull/67447), behind the `google_ai_plan` flag for now), which makes Gemini a regular OpenCode model. This plugin works on any plan, Pro included, and runs Antigravity's own agent with its own tools.

## Options

```json
{
  "plugins": [
    {
      "package": "@marcinniemczyk/opencode-antigravity@latest",
      "options": { "model": "gemini-4-carbon", "effort": "medium" }
    }
  ]
}
```

| Option             | Default         | Values                                                  |
| ------------------ | --------------- | ------------------------------------------------------- |
| `model`            | `gemini-4-neon` | A Gemini model from `agy models`.                       |
| `effort`           | `high`          | `low`, `medium`, `high`, `xhigh` or `max`.              |
| `allowOtherModels` | `false`         | Also offer the non-Gemini models on your plan, like Claude. |

Your agent can pick another model and effort per call. Higher effort thinks longer and uses more quota. The plugin reads `agy models` at startup, which costs no quota, so new Google models show up without an update.

Runs take minutes. Called directly, `gemini` shows live progress. In Code Mode, your agent can fan out several runs at once, but the host shows only the nested call rows. With `experimental.full_codemode`, a call that outlasts Code Mode's timeout moves to the background and wakes your agent when the report arrives.

## What Gemini can touch

Gemini works through Antigravity's own tools, and every command and file edit it wants to make goes through your OpenCode permissions, the same rules that cover your own agent's `bash` and `edit` tools.

- The plugin talks to `agy acp` and answers each of agy's permission requests by asking OpenCode. A command is checked per simple command, the way OpenCode checks its own shell tool: `git diff && git log` asks `shell` for `git diff` and `git log`, a `cd` or a redirect outside the project asks `external_directory` first, and a line with nothing else to check (`cd src`) is checked whole. A file edit asks `edit` with the path relative to the project, or `external_directory` and then `edit` with the full path outside it. A rule that denies, or a rejection with feedback, goes back to Gemini, which carries on with the rest of the task and lists it in `denied`. A plain rejection ends the run.
- By default, Gemini only reads. File edits are refused without asking, and commands run in Antigravity's [terminal sandbox](https://antigravity.google/docs/sandbox), which can't write in the project; `/tmp` stays writable. Commands still need your OpenCode shell permission, and asks to run one outside the sandbox are refused.
- `write: true` lets Gemini edit files, and commands run on your machine, each still checked against your OpenCode rules. Like OpenCode's own shell tool, an allowed command there can read any file your account can, secret files included (`grep -r` across the project, say); read-only runs keep secret files out of commands too.
- Commands must stick to a plain shell subset that bash and zsh read the same way, so nothing can hide inside another command. Gemini is told what was refused and can try a simpler command:
  - Command names are plain (`git`, `./script.sh`), not shell builtins or keywords (only `cd`, `echo`, `pwd`, `true` and `false` are allowed) and not a command that runs another one (`env`, `sudo`, `su`, `xargs`, `nohup`, `nice`, `timeout`, `time`, `script`, `flock`, `sandbox-exec` and the like), matched in any letter case or folder. Builtins match only by their exact name, so `./test` or `R` run as programs.
  - Arguments are plain words (letters, digits, `_./:@%+,=-`, `~` and `^` right after a letter, digit or `@`, as in `HEAD~1` or `@~1`), single-quoted strings, or double-quoted strings without `$`, backticks, `\` or `!`. Globs `*` and `?` only in the last path segment, never `**` or starting with a dot; quoted `*` and `?` stay literal. No variables, substitutions, braces, brackets or comments, and a word can't start with `=`.
  - Commands join with `&&`, `||`, `;`, `|` and newlines; no `&`. Redirects are `>`, `>>`, `<`, `2>`, `2>>`, `2>&1` and `>&2`, after the command name, each stream once, to a file without globs. A command can't redirect its output into a file and a pipe at once, or read a file and a pipe. Redirects can't reach existing secret files or Antigravity's config folders; `/dev/null`, `/dev/stdout` and `/dev/stderr` need no folder permission.
  - `cd` takes exactly one plain folder name, without redirects, only at the start of an `&&` chain, so every later command runs in the folder the plugin checked. `pushd` and `popd` aren't allowed. Antigravity starts without `CDPATH`.
  - An argument that names an existing secret file or the repository's `.git/config`, by any spelling, symlink, glob, attached option value or `@file` (`cat .env`, `cat .GIT/config`, `cat *.pem`, `-f.git/config`, `curl -d @.env`), is refused, and so is a secret name in a folder that doesn't exist yet; text that only looks like one (`grep -rn 'id_rsa' src`) isn't. In write runs, arguments, `cd` and the working folder can't reach Antigravity's config folders (`cp a .agents/hooks.json`). Daemon commands that outlive the run aren't allowed. These argument checks are best effort, since any program can read any file it's given: the real protections are the sandbox in read-only runs and the hooks check after every tool call in write runs.
- MCP, web and browser tools, and any kind of tool OpenCode has no permission for, are refused. Antigravity may use only commands, file edits, its own local reads, listings and searches, its step list, and status checks on its own background commands; any other tool (subagents, timers, messages to other agents, workflows, web and browser tools, and tools a later Antigravity adds) stops and fails the run as soon as it appears. So does a tool acting without OpenCode's approval, a secret file read without asking, or a switch out of Antigravity's default mode during a turn. Subagents are refused because their own file reads never reach the plugin.
- Gemini reads the project, plus any absolute directories your agent passes as `folders`, such as screenshots or a diff kept outside the project. A folder outside the project needs OpenCode's external directory permission. Antigravity reads files in the project and in `folders` without asking, so your OpenCode `read` rules don't apply there (secret files are covered below); a read anywhere else asks OpenCode's `external_directory` and `read` permissions.
- Gemini's file reads skip secret files, even gitignored ones: `.env` and `.env.*` (not `.example`, `.sample` or `.template`), keys and certificates (`.pem`, `.key`, `.p8`, `.p12`, `.pfx`, `.keystore`, `.jks`, `id_rsa*`, `id_ed25519*`), `.npmrc`, `.netrc`, `credentials*.json`, `service-account*.json` and `.tfvars`. Antigravity's deny rules match exact paths only, so before each run the plugin lists these files in the whole repo and in `folders`, nested repos, worktrees and build output included (not `node_modules`, `.git`, `Pods` or `DerivedData`), and denies each one, plus the target of any that is a symlink. When Antigravity asks to read or edit one, by any name or symlink that leads to it, the plugin refuses without asking. Antigravity's sandbox also applies these denies to read-only commands. A run fails instead of starting unchecked when there are over 100,000 folders to scan or one can't be listed. Files created during the run and, on a case-insensitive disk, the same file asked for in different case (`.ENV`) aren't covered, and a command like `cat .env` is a command: your shell rules decide it.
- Each run gives Antigravity settings of its own in a temporary folder, `~/.gemini/antigravity-cli/opencode-<random>/`, removed when the run ends (or, if OpenCode was killed, the next time the plugin starts). Your own Antigravity settings and permissions don't apply to these runs, so they can't approve anything on their own. Read-only runs also deny Antigravity's file writes. The repository's `.git/config` stays out of Gemini's file tools and command arguments, but not out of git itself, which needs it; a run refuses to start when git's effective config (includes and global config too, for the project and every `folders` repository) holds credentials: a password or token in a URL's user part, an `extraHeader`, an SMTP password, or a `.password` or `.token` key, or when git can't read that config. The message names the key, never the credential.
- Antigravity runs [hooks](https://antigravity.google/docs/hooks), plugins and MCP servers on your machine without asking anyone, sandbox or not. A run refuses to start when `hooks.json`, `plugins/`, `plugins.json` or an `mcp_config.json` with servers sits in `.agents/` (or `.agent/`, `_agents/`, `_agent/`, in any letter case) in the project or a folder above it up to the repository root, in a `folders` entry, or in your own `~/.gemini/config/`, or when the project has a `.gemini/config.json`. The check runs again before every allowed action, after every finished one, and before every follow-up, and Gemini can't edit those folders.
- At most two runs go at once, and one write run per repo. Stop ends `agy` and everything left in its process group.

The report's `access` says what Gemini was allowed to do, and `denied` lists what it was blocked from.

> [!IMPORTANT]
> On consumer Google AI plans, Google may use your Antigravity conversations to improve its products, and human reviewers may read them. Opt out in Antigravity Settings before you send Gemini work code.

Google's [Terms of Service](https://antigravity.google/terms) (section 6) and [FAQ](https://antigravity.google/docs/faq#can-i-use-antigravity-cli-headless-mode-from-another-harness-or-share-accounts) allow running the unmodified Antigravity CLI headless from another harness. The plugin runs your installed `agy` and talks to it over its Agent Client Protocol mode (`agy acp`). It never reads your login or your Antigravity settings; it only writes each run's own settings folder in `~/.gemini/antigravity-cli/` and removes it afterwards. It returns a report instead of a model completion, and never retries or switches models when your quota runs out.

## Development

```sh
bun install
bun test
bunx tsc --noEmit
```

There is no build: OpenCode loads `src/index.ts` directly. Don't add a `build`, `prepare` or `prepack` script, because installs straight from GitHub then try to build the package, and that fails. To try a change, point the `plugins` entry at your checkout's absolute path and restart OpenCode. A version bump that lands on `main` publishes to npm, and installs that follow `@latest` update on their own.

## License

MIT. Based on [carson2222/opencode-antigravity](https://github.com/carson2222/opencode-antigravity).

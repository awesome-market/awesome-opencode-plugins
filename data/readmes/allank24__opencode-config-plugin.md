# opencode-config-plugin

Switch between named OpenCode configurations from any client with `/config`.

Keep a whole setup per profile — models, agents, instructions, compaction, permissions — and
flip between them in one keystroke. Useful when you alternate between different primary
models, budgets, or instruction sets without editing `opencode.jsonc` by hand.

- `/config` opens a profile picker using OpenCode session forms, so it works in the terminal
  TUI and in remote clients (paired desktop/web/browser UIs) connected to the same server
- `/config <name>` switches directly
- Imports snapshot bundles whose files use a `.snapshot` suffix
- Saves your current global config as a new profile
- Keeps an automatic backup of your original config and can restore it
- Restarts the OpenCode service for you so startup-only keys (plugins, providers,
  compaction, …) apply too

Tested with OpenCode **v2.7.0** on Linux.

## Install

This is a server plugin. OpenCode discovers plugin package directories under the global
config directory, so clone or link it there:

```sh
git clone https://github.com/AllanK24/opencode-config-plugin.git \
  ~/.config/opencode/plugins/opencode-config-profiles
```

or link an existing checkout:

```sh
ln -s /absolute/path/to/opencode-config-plugin \
  ~/.config/opencode/plugins/opencode-config-profiles
```

Restart OpenCode (`opencode service restart`, or restart the container/app) and type
`/config` in any connected client. `$XDG_CONFIG_HOME/opencode/plugins/` is used when
`XDG_CONFIG_HOME` is set.

> The global `plugins/` directory is recommended over the `plugins` array in
> `opencode.jsonc`: switching profiles replaces `opencode.jsonc`, while the global plugins
> directory stays put. If you do list the plugin in `opencode.jsonc`, include it in every
> profile's config.

## Create profiles

A profile is a folder under `~/.config/opencode/profiles/<name>/`:

```text
~/.config/opencode/profiles/
├── research/
│   ├── opencode.jsonc        ← required (opencode.json also works)
│   ├── AGENTS.md             ← optional global instructions
│   ├── agents/               ← optional specialist/agent markdown files
│   │   ├── reviewer.md
│   │   └── writer.md
│   └── profile.jsonc         ← optional metadata: { "label": "Research", "description": "…" }
└── fast/
    └── …
```

Symlinked profile folders work too.

### Import an existing config or snapshot bundle

Folders containing `config/opencode.jsonc.snapshot`, `config/AGENTS.md.snapshot` and
`config/agents/*.md.snapshot` are detected and normalized automatically:

```text
/config import /path/to/2027-01-02-example-model research
/config import /path/to/2027-01-01-fast-model fast
```

Without a name, `/config import <path>` asks for one in a form, prefilled with a cleaned-up
suggestion (`2027-01-01-fast-model` → `fast-model`). You can also copy or symlink a snapshot
folder straight into `profiles/` — the snapshot layout is read in place.

### Save the current setup as a profile

```text
/config save my-setup
```

This captures the current global `opencode.jsonc` (or `.json`), `AGENTS.md` and
`agents/**/*.md` into `profiles/my-setup/`. Running `/config save` without a name opens a
form asking for one.

## Use

| Command | What it does |
| --- | --- |
| `/config` | Open the profile picker (↑↓ select, Enter submit, Esc dismiss) |
| `/config <name>` | Switch to `<name>` |
| `/config list` | Open the picker showing the active profile and every profile |
| `/config save [name]` | Save the current global config as a profile |
| `/config import <path> [name]` | Import a profile folder or snapshot bundle |
| `/config restore` | Restore the files saved before the first switch |
| `/config restart` | Restart OpenCode without switching |
| `/config help` | Show command help and the profiles folder |

After a save or import succeeds the picker reopens so you can switch immediately.

### What a switch does

1. Saves your original global managed files into `~/.config/opencode/.config-switcher/base/`
   on the first switch (never overwritten afterwards).
2. Replaces the managed global files with the profile's:
   - `opencode.jsonc` / `opencode.json` (one of them)
   - `AGENTS.md`
   - `agents/**/*.md`
3. Records the selection in `.config-switcher/state.json`.
4. Restarts the background OpenCode service (`opencode service restart`) so **every** key is
   applied, including startup-bound ones like `compaction`, `experimental`, plugins and
   providers. Connected clients reconnect and sessions keep their history.

A profile is a complete bundle: managed files that exist globally but not in the profile
are removed on switch (they remain safely in the base backup, and are recomputed from
profiles when switching again).

`/config restore` puts back the original base files and restarts OpenCode. To switch back to
a profile afterwards, just `/config <name>` again.

> Edits you make directly to global files while on a profile are not saved back to the
> profile. Use `/config save <name>` to update a profile you have edited, or keep the
> profile folder as the source of truth.

## Options

Use the object form in `opencode.json(c)` to point at profiles somewhere else:

```json
{
  "plugins": [
    {
      "package": "/absolute/path/to/opencode-config-plugin",
      "options": { "profilesDir": "~/opencode-profiles" }
    }
  ]
}
```

## Limitations and notes

- Applies to the global config directory only; project-local `opencode.json(c)` files are
  left alone.
- Profiles manage `opencode.json(c)`, `AGENTS.md` and `agents/**/*.md`. Extra files in a
  profile folder (`profile.jsonc`, prompts, skills, commands) are not copied into the global
  config.
- The interactive picker relies on OpenCode session forms; clients that do not render forms
  can still use `/config <name>`.
- Switching restarts the service, which interrupts a turn that is currently running.
  Sessions and history survive the restart.
- Restarting uses the `opencode` binary from the running server (or `opencode` on `PATH`);
  set `OPENCODE_BIN` if OpenCode runs through a wrapper.
- If two profiles have identical files, the one you switched to last is shown as active.
- `opencode` releases other than 2.7.0 may change plugin APIs; the plugin targets the 2.7
  line.

## Alternatives

- [`pasei-dev/opencode-profile-switcher`](https://github.com/pasei-dev/opencode-profile-switcher)
  — overlays profiles live via server transforms and `OPENCODE_CONFIG`; broader (desktop UI
  too) and more complex. This plugin stays deliberately small: it swaps the same global
  files a snapshot installer replaces, then restarts.

## Development

```sh
npm install
npm run check   # tsc --noEmit + node:test suite
```

The pure profile/FS logic lives in `src/profiles.ts` with tests in `test/profiles.test.ts`;
the server command and form flows live in `src/index.ts`.

## License

MIT

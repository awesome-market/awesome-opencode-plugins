# @pngdeity/opencode-agy

OpenCode V2 plugin exposing the Google Antigravity CLI (`agy`) as tools, plus a
local development loop that keeps a running server's loaded copy stable.

The three tools:

- `agy` — one-shot prompts to `agy`, with model-aware timeouts and quota-pool
  gating.
- `agy_usage` — the account's quota pools and the models still callable in each.
- `agy_models` — the live model inventory, derived from `agy models` at load time.

## Installation

```bash
opencode plugin add @pngdeity/opencode-agy
```

## Configuration

Configure via plugin `options` in `opencode.jsonc` or via `$XDG_CONFIG_HOME/opencode/agy.jsonc`:

```jsonc
{
  "plugins": [
    {
      "package": "@pngdeity/opencode-agy",
      "options": {
        "defaultModel": "",
        "minRemaining": 15,
        "warnAt": 25,
        "usagePools": {
          "gpt-oss": "Claude and GPT models",
          "claude": "Claude and GPT models",
          "gemini": "Gemini Models"
        }
      }
    }
  ]
}
```

Set `AGY_DISABLE=1` in the environment to disable all `agy` tools for a session.

## Development

```bash
bun install
bun test
bunx biome check .
python3 scripts/audit.py    # the file set the repository standard assumes
```

There is no build step. Bun transpiles `src/index.ts` at load time, and `npm
publish` / `bun pm pack` ship `index.ts` plus `src/` unchanged; `prepack` runs
the test suite. CI (`.github/workflows/node.yml`) runs `bunx biome check .` and
`bun test` on every push to `main` and every pull request. Releases publish
via `workflow_dispatch` on `.github/workflows/publish.yml` from `main` using
the `npm-publish` environment and npm OIDC trusted publishing.

## Local development loop (no live reload)

Editing this repository does **not** change what a running OpenCode server loads,
provided the installation pins the plugin as a packed tarball rather than a path.
Keep development in this repo and run the tests here:

```bash
bun test
```

Apply a change when you choose to, not when a file is saved:

```bash
bun pm pack --destination "$HOME/.local/share/opencode/packs"
cd ~/.config/opencode
bun add --no-progress --linker=hoisted \
  "file:$HOME/.local/share/opencode/packs/<the tarball pack printed>.tgz"
opencode service restart
```

Three rules that make this work:

- **`--linker=hoisted` is required.** The `isolated` layout nests the package
  under `node_modules/.bun/`, where a bare specifier imported from a plugin
  resolver does not resolve.
- **Re-packing over an existing tarball name needs `bun install --force`**;
  without it bun reports "no changes" and keeps the previously installed copy.
- **The tarball is a dependency record, so it lives outside `/tmp`.** It is what
  the host's `bun.lock` names; a cleanup or reboot that removes it makes the next
  `bun install` fail and the plugin silently stop loading. Use
  `~/.local/share/opencode/packs/`.

A `file:` dependency on the repository **directory** instead of a tarball
resolves through a symlink, which makes this repo the loaded code and every save
live watcher traffic — the interruption this loop exists to avoid.

Installing from a registry with `opencode plugin add <package>` or a `plugins`
array entry is the same model with the registry in place: the loaded copy is
immutable, application is an explicit version bump, and a new version needs a
restart.

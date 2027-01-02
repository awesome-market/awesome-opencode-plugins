# @pngdeity/opencode-edit-check

OpenCode V2 plugin that runs fast sub-250ms linters (`ruff`, `mypy`, `shellcheck`) synchronously on completed `edit`, `write`, and `patch` tool executions and attaches findings directly to the tool's result payload.

## Installation

```bash
opencode plugin add @pngdeity/opencode-edit-check
```

Requires at least one of `ruff`, `mypy` (Python) or `shellcheck` (shell) on
`PATH`, or in the project's `.venv/bin`. A linter that is not installed is
silently skipped; nothing else needs to be installed for the plugin to work.

## Features

- **Synchronous tool-result delivery**: Injects findings directly into the tool result via in-place mutation of `event.result.content` during `execute.after`, eliminating turn-delay and prompt mutation.
- **Strict sub-250ms latency ceiling**: Runs microsecond-to-millisecond linters (`ruff` ~8ms, `shellcheck` ~30ms, `mypy` ~135ms); whole-program type checkers (`tsc`) are deliberately declined to prevent multi-minute stalls across editing sessions.
- **Full tool coverage**: Validates completed `edit`, `write`, and multi-file `patch` operations, automatically resolving paths and filtering out deleted files.
- **Deadlock-free execution**: Concurrently drains subprocess `stdout`, `stderr`, and `exited` to eliminate OS pipe buffer deadlocks.
- **Project-aware environment**: Resolves project-local virtual environments (`<workspace>/.venv/bin`) before falling back to system `PATH`.
- **Intelligent per-file digest state**: Suppresses duplicate notifications while editing, and automatically resets when a file lints clean so that re-introducing a bug is always caught.

## Configuration

Configure via plugin options in `opencode.jsonc`:
```jsonc
{
  "plugins": [
    {
      "package": "@pngdeity/opencode-edit-check",
      "options": {
        "disabled": false,
        "timeoutMs": 5000
      }
    }
  ]
}
```

Set `EDIT_CHECK_DISABLE=1` in the environment to disable verification entirely.

## Local development loop (no live reload)

Editing this repository does **not** change what a running OpenCode server loads,
provided the installation pins the plugin as a packed tarball rather than a path.
Keep development in this repo and run the tests here:

```bash
bun test
```

Apply a change when you choose to, not when a file is saved:

```bash
bun pm pack --destination ~/.local/share/opencode/packs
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

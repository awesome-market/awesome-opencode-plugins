# opencode-huggingface

OpenCode plugin for the Hugging Face Hub: search models, read a model's page, and
download files (resumable, size-verified). Plain Hub REST API + `wget`, no dependencies.

## Requirements

- OpenCode with V2 folder plugins (auto-discovered from `.opencode/plugin/`)
- Network access to `huggingface.co` and `wget` on PATH
- Optional: `HF_TOKEN` environment variable for gated repos / higher rate limits

## Install

Copy this folder into an OpenCode plugins directory:

```sh
cp -r hf-hub ~/.config/opencode/plugins/   # global (all workspaces)
cp -r hf-hub .opencode/plugin/             # workspace only
```

It is auto-discovered and hot-reloaded automatically.

## Tools

| Tool | Purpose | Parameters |
|---|---|---|
| `hf_search` | Search Hub models | `query` (required); `author?`, `sort?` (downloads\|likes\|trending), `limit?` |
| `hf_model` | Model metadata, file list with sizes, README excerpt | `repo` = `owner/name` (required); `readme_chars?` |
| `hf_download` | Download files, resumable (`wget -c`, retried, size-verified) | `repo` (required); `file?` exact path — default: all `*.gguf`; `dir?`, `wait_seconds?` |

Interrupted downloads resume when the same call is rerun; partial progress is
reported if `wait_seconds` expires.
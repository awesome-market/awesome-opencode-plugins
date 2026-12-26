# opencode-find

Search OpenCode Desktop session history by meaning or exact phrase.

[English](README.md) | [Русский](README.ru.md)

<img src="https://raw.githubusercontent.com/alexveo/opencode-find/main/docs/images/sidebar-en.png" width="285" alt="Sidebar entry">

## Search

- **Content search:** finds sessions by meaning.
- **Exact phrase:** words in `"…"`, `'…'`, `«…»`, `“…”` or `‘…’` quotes are matched literally. Words outside quotes are searched by meaning. `"release notes"` finds `Release Notes` and `ReleaseNotes`, but not `release note`.

<img src="https://raw.githubusercontent.com/alexveo/opencode-find/main/docs/images/search-content-en.png" width="537" alt="Content search results">

## Install

Requires OpenCode Desktop **2.6.4+** on **macOS or Linux**, Node.js **22.13+**, and [Ollama](https://ollama.com/) for content search.

Content search indexes your session history through [`@josxa/opencode-recall`](https://github.com/JosXa/opencode-recall) and finds sessions by meaning with a local Ollama model.

Install the plugin, its search runtime, and the embedding model (the default is `all-minilm`; if `recall.jsonc` uses another model, pull that one):

```sh
opencode plugin add opencode-find
opencode plugin add @josxa/opencode-recall
ollama serve
ollama pull all-minilm
```

Or list both plugins in the global `opencode.json(c)`:

```json
{
  "plugins": ["opencode-find", "@josxa/opencode-recall"]
}
```

## Development

```sh
npm run helper:embed   # regenerate embedded helper sources from src/
npm test               # UI, helpers, and package tests
npm run test:real      # real search through the materialized helper
npm run pack:check     # npm pack --dry-run --json
```

## Compatibility and limits

- macOS and Linux; Windows is not supported in this release.

## License

MIT. See [LICENSE](LICENSE).

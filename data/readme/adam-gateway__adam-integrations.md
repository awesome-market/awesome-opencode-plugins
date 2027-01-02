# Adam integrations

Packages that connect coding tools, and your own programs, to an [Adam gateway](https://github.com/adam-gateway/adam-gateway). They come set up for [Another](https://another.camer.digital), and the options of each one name any other gateway.

| Package | What it does |
|---|---|
| [`@adam-gateway/setup`](packages/setup/README.md) | One command that sets up Claude Code, Codex, OpenCode and Zed |
| [`@adam-gateway/opencode`](packages/opencode/README.md) | The gateway's models in OpenCode 2 |
| [`@adam-gateway/pi`](packages/pi/README.md) | The gateway's models in Pi |
| [`@adam-gateway/kilo`](packages/kilo/README.md) | The gateway's models in Kilo Code |
| [`@adam-gateway/tasks`](packages/tasks/README.md) | Starts a scheduled task from your own program, with a signed call |

Until December 2026 their names were `@vymalo/<name>-another`.

## Work on them

You need the Node.js of `.node-version` and pnpm.

```sh
pnpm install
pnpm check                                          # what CI runs
pnpm --filter @adam-gateway/opencode test:real      # one package in the real tool, which it downloads
```

Each package has a page: [OpenCode](docs/opencode-plugin.md), [Pi](docs/pi-extension.md), [Kilo Code](docs/kilo-plugin.md), [setup](docs/setup-command.md), [tasks](docs/tasks-sdk.md). [How a release works](docs/releases.md).

## Licence

[MIT](LICENSE)

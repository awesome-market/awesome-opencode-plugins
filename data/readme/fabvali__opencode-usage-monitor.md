# OpenCode Usage Monitor

See how much of your AI plan limits you have used, right next to the window buttons in OpenCode Desktop.

![Limits in the title bar with the Claude popover open](docs/popover-claude.png)

## Features

- Limits in the title bar with a bar, percentage and reset time, or in the sidebar if you prefer
- A compact popover with every limit per provider, and a hint whether it will last until the reset
- Tokens below every answer
- Optional usage ring next to the prompt box
- A warning when less than 20% is left
- Providers without a readable limit show your OpenCode usage of the last 7 days instead
- English, German, Chinese and Japanese (English is the default, change it under **Usage → Appearance → Language**)

## Screenshots

The bar shows what you have used, the white marker shows how much of the time has passed. If the bar ends before the marker, you are on track.

![Codex popover](docs/popover-codex.png)

Tokens below every answer:

<img src="docs/answer-tokens.png" alt="Tokens below an answer" width="362">

<details>
<summary>Settings and languages</summary>

<img src="docs/settings.png" alt="Settings page" width="640">

<img src="docs/languages.png" alt="Language menu, shown in Chinese" width="640">

</details>

## Installation

> [!NOTE]
> Only tested on Windows so far. It should also work on macOS and Linux, but nobody has confirmed that yet. If something looks wrong or breaks there, please [open an issue](https://github.com/fabvali/opencode-usage-monitor/issues/new) with your system, your OpenCode version and a screenshot if possible.

```sh
opencode plugin add github:fabvali/opencode-usage-monitor#main
```

Then enable the plugin when OpenCode Desktop asks. You will find its options in the OpenCode settings under **Usage**.

### Update

OpenCode checks for updates by itself, on startup and every 24 hours. To update right away:

```sh
opencode plugin update github:fabvali/opencode-usage-monitor#main
```

### Uninstall

```sh
opencode plugin remove github:fabvali/opencode-usage-monitor#main
```

If you find it useful, a star helps other OpenCode users discover it.

## Privacy

The extension reads the sign-ins already on your computer to ask each provider for your limits. Credentials are only sent to the provider they belong to.

## Status

This is a hobby project, built with the help of [OpenCode](https://opencode.ai). It has been tested with real data on Windows with Claude, Codex, OpenRouter and OpenCode. Other providers are built in but not tested here yet. Found a problem? [Open an issue](https://github.com/fabvali/opencode-usage-monitor/issues/new).

## License

You may use, modify and share it, but not sell it: MIT with the Commons Clause, see [LICENSE](LICENSE). The source is available, but this is not "open source" by the official definition.

The code that fetches the limits comes from [OpenCode Quota](https://github.com/slkiser/opencode-quota) and keeps its own [MIT License](plugin/vendor/opencode-quota/LICENSE).

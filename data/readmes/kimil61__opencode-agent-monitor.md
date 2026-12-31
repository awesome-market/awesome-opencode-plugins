# Agent Monitor for OpenCode Desktop

[한국어](README.ko.md)

Agent Monitor is a read-only side panel for following the current session’s subagent tree in OpenCode Desktop (Rune). It shows nested parent–child relationships, execution status, and available usage. Open a child session from the panel while keeping its root tree in view.

![Agent Monitor in the installed Desktop renderer with synthetic sessions](assets/screenshots/desktop.png)

The screenshots show synthetic sessions. [View the light theme](assets/screenshots/light.png).

## Install from GitHub

If you installed a local copy, remove its entry first to avoid duplicate registrations.

~~~sh
opencode plugin add github:kimil61/opencode-agent-monitor#v0.1.0-alpha.1
~~~

Review the read-only access prompt in Desktop. Open a session, press **Ctrl+Shift+P** and search for **Agent Monitor**.

## Compatibility

`0.1.0-alpha.1` targets the experimental Rune GUI contract `1.22`. The installed Windows 2.7.0 renderer passed 13 headless scenarios. The approval prompt was checked in isolation. The development panel also displayed a real subagent running and completed. Personal profile activation is unverified. See the [verification record](docs/verification.md) and [compatibility notes](docs/compatibility.md).

## Install for one project

1. Get a trusted copy of this source tree. Copy the entire `gui` folder into your project as `.opencode/agent-monitor/gui`, so `plugin.toml` is at the root of that folder. If that destination is already in use, choose another directory and adjust the config entry accordingly. The desktop runtime loads the source directly.
2. Edit the project’s existing `opencode.json` or `opencode.jsonc`. Append `"./.opencode/agent-monitor/gui"` to its `plugins` array, or add the `plugins` key inside the existing object if needed. If the config file is inside `.opencode`, use `"./agent-monitor/gui"` instead. Paths resolve from the config file. For a project without an existing config, create `opencode.jsonc` in its root with the example below.
3. Open the project on Desktop’s own server. In the approval prompt, check the plugin’s source location and requested capabilities before enabling it. Once enabled, find the plugin under **Settings → Extensions → Plugins**. Reopen the project if the config change has yet to load.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["./.opencode/agent-monitor/gui"]
}
```

The alpha is distributed as source. See the [OpenCode plugin configuration guide](https://opencode.ai/docs/plugins/) and [Desktop GUI plugin guide](https://opencode.ai/docs/build/plugins/gui/).

## Open and use the panel

With a session open, search for **Agent Monitor** in the command palette and run **Toggle Agent Monitor**. The command ID is `agent-monitor.toggle`. Assign a shortcut in **Settings → Shortcuts** if desired. The panel updates from Desktop session events. Click a title to open its session or use the return arrow to jump to the root.

Open the sliders to search, filter by status, group session tokens by the currently selected model, or view the latest result per subagent (up to ten). Model groups include earlier turns even when the session changed models. Only **Hide completed** is saved.

Status comes from the host session and the server’s latest outcome. Approval and input waits use host status. Idle sessions with no recorded outcome remain unknown. An interrupted outcome is shown as cancelled. Duration starts at the latest busy timestamp and stops at idle. The summary shows the root session’s server-reported input and output tokens. Its cost is shown as `N/A` when absent or zero. Use **Refresh** for a deeper scan of nested sessions, bounded to 64 child-list pages per refresh.

The manifest requests no privileged capabilities. The panel reads session metadata through the Desktop host and uses read-only GET requests to `/api/session/active`, `/api/session/:id`, and `/api/session?parentID=…`.

## Disable or remove

Turn off **Agent Monitor** under **Settings → Extensions → Plugins** to disable the panel. To remove the project installation, delete only its directory entry from the project’s `plugins` array and reopen the project. You can then remove the plugin folder you copied if nothing else uses it.

## Optional development launch

From the plugin source directory, run the following with `opencode-desktop` on your `PATH`. This loads the plugin for one launch and bypasses the normal GUI plugin approval flow. Use it only with a trusted checkout for development.

```sh
opencode-desktop --plugin-dir gui
```

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)

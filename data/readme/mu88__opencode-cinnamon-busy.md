# Cinnamon Busy Indicator for OpenCode Desktop

See whether OpenCode is still working without switching back to it. The button in Cinnamon's Grouped Window List pulses while any open session in the window is working. The bar disappears when no session is working, including when a turn is cancelled or waits for input. It does not show a completion percentage.

## Install

Add the package to `plugins` in `~/.config/opencode/opencode.json` (or your existing `opencode.jsonc`). Keep any existing entries:

```jsonc
{
  "plugins": ["@mu88/opencode-cinnamon-busy@0.1.0"]
}
```

In OpenCode Desktop, enable **Cinnamon Busy Indicator** under **Settings → Extensions → Plugins** and approve its `process` permission. OpenCode downloads the package from npm; the indicator itself runs locally.

Start a turn and switch to another application. While OpenCode works, its panel button should show a pulsing bar.

## If the bar doesn't appear

- Check that the plugin is enabled and that you are using Cinnamon's **Grouped Window List** in an X11 session. Native Wayland is not supported.
- Keep one OpenCode window per Desktop process. Multiple session tabs in that window are supported.
- Make sure `/bin/bash`, `xprop`, and `flock` are available.

Tested with OpenCode Desktop `2.6.7` and Cinnamon `6.6.9`. The plugin requires OpenCode Desktop V2 with GUI plugin contract `1.22`.

## Development

Run `npm test` on Linux. The tests use a fake `xprop` and do not open windows or need a display. No `npm install` is required.

For a release, update the version in `package.json` and `gui/plugin.toml`. A `chore(release): publish` commit on the default branch triggers npm publication and the GitHub Release.

[Do No Harm License](LICENSE.md)

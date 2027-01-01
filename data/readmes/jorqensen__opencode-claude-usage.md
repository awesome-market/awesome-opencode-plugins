# Claude Usage for OpenCode Desktop

See how much of your Claude plan you've used, and when it resets, without leaving OpenCode.

![OpenCode Desktop with Claude usage at the bottom of the sidebar](https://raw.githubusercontent.com/jorqensen/opencode-claude-usage/main/screenshots/sidebar.png)

It shows your 5-hour and weekly limits while a Claude Agent model is selected. The bars turn yellow at 70% and red at 90%.

> [!NOTE]
> This is an unofficial community plugin. It isn't made, endorsed or supported by Anthropic or OpenCode.

## Install

This plugin is for the desktop app. It doesn't work in the terminal version of OpenCode (TUI) yet.

You need OpenCode Desktop 2.6.4 or later, and [Claude Code](https://code.claude.com/docs) installed and signed in with your Claude plan.

<details open>
<summary><b>npm (recommended)</b></summary>

<br>

1. Open your OpenCode config folder:
   - **Windows:** press `Win + R`, paste `%USERPROFILE%\.config\opencode` and press Enter.
   - **macOS:** in Finder, press `Cmd + Shift + G`, paste `~/.config/opencode` and press Enter.
   - **Linux:** open `~/.config/opencode`.
2. Open `opencode.json` or `opencode.jsonc`, or create `opencode.json` if you have neither.
3. Add the plugin and save. Keep any settings already in the file.

   ```json
   {
     "plugins": ["@jorqensen/opencode-claude-usage@latest"]
   }
   ```

It updates itself.

</details>

<details>
<summary><b>Let an AI agent do it</b></summary>

<br>

Paste this into OpenCode, or any AI agent that can edit files on your computer:

```text
Install the OpenCode Desktop plugin "@jorqensen/opencode-claude-usage" for me.

1. Find my global OpenCode config: opencode.json or opencode.jsonc in ~/.config/opencode (on Windows, %USERPROFILE%\.config\opencode). If neither exists, create opencode.json there.
2. Add "@jorqensen/opencode-claude-usage@latest" to the "plugins" list, and create the list if it's missing. Keep all my other settings, plugins and comments. If this plugin is already listed, don't add it again.
3. Read the file again and check that it's still valid.
4. Run "claude --version" to check that Claude Code is installed. If it isn't, tell me, but don't install it.

Don't change anything else. When you're done, show me what you changed. Then tell me to approve "Claude Usage" if OpenCode Desktop asks, open a session with a Claude Agent model, and restart OpenCode Desktop if my usage doesn't show up in the sidebar.
```

</details>

<details>
<summary><b>ZIP</b></summary>

<br>

1. [Download claude-usage.zip](https://github.com/jorqensen/opencode-claude-usage/releases/latest/download/claude-usage.zip).
2. Extract it into `~/.config/opencode/plugins` (on Windows, `%USERPROFILE%\.config\opencode\plugins`). Create the `plugins` folder if it isn't there. You should end up with `plugins/claude-usage/plugin.toml`.
3. Restart OpenCode Desktop.

It doesn't update itself. To update, replace the `claude-usage` folder with the one from the new ZIP.

</details>

<details>
<summary><b>GitHub</b></summary>

<br>

Follow the npm steps, but use this name. You need Git. It updates itself.

```json
{
  "plugins": ["github:jorqensen/opencode-claude-usage#semver:^0.1.0"]
}
```

</details>

Approve **Claude Usage** if OpenCode Desktop asks, then open a session with a Claude Agent model. If you don't see your usage in the sidebar, restart OpenCode Desktop.

## Use

Type `/claude-usage` to check your limits at any time. It doesn't send a message to Claude.

![The card that /claude-usage opens](https://raw.githubusercontent.com/jorqensen/opencode-claude-usage/main/screenshots/card.png)

In **Settings > Claude Usage**, you can change the size and color, or move your usage out of the sidebar.

<details>
<summary><b>See the other places and the settings page</b></summary>

<br>

**Pill.** Click it to see every limit.

![Usage in a pill above the message box](https://raw.githubusercontent.com/jorqensen/opencode-claude-usage/main/screenshots/pill.png)

**Composer.** Click the meters to see every limit.

![Usage beside the model name in the message box](https://raw.githubusercontent.com/jorqensen/opencode-claude-usage/main/screenshots/composer.png)

**Title bar.** Hover to see when each limit resets.

![Usage in the title bar](https://raw.githubusercontent.com/jorqensen/opencode-claude-usage/main/screenshots/titlebar.png)

**Settings.** Pick **Command only** under **Show in** to hide everything except `/claude-usage`.

![The Claude Usage settings page](https://raw.githubusercontent.com/jorqensen/opencode-claude-usage/main/screenshots/settings.png)

</details>

## Questions

<details>
<summary><b>Does checking my usage use any of it up?</b></summary>

<br>

No. The plugin reads the limits Claude Code reports with each reply. The refresh button asks Claude Code for the latest numbers without sending a prompt. Unless you've picked **Command only**, numbers over 30 minutes old also refresh when you start OpenCode or switch sessions.

</details>

<details>
<summary><b>Can it see my Claude login?</b></summary>

<br>

The plugin never reads it. It asks Claude Code, which is already signed in on your computer. That's why it needs permission to run other programs (`process`).

</details>

<details>
<summary><b>It couldn't start Claude Code</b></summary>

<br>

Check that `claude` works in a terminal. If it does, find its path with `where claude` in Command Prompt on Windows, or `which claude` on macOS and Linux. Then put the path in your config, with forward slashes on Windows too:

```json
{
  "plugins": [
    {
      "package": "@jorqensen/opencode-claude-usage@latest",
      "options": { "claudePath": "/full/path/to/claude" }
    }
  ]
}
```

If you installed from GitHub, keep that name in `package`. If you used the ZIP, move the folder out of `plugins` and use its path.

</details>

<details>
<summary><b>My numbers are wrong or missing</b></summary>

<br>

- Anthropic doesn't document these numbers or marks them as experimental, so a Claude Code update can break the plugin. If that happens, [open an issue](https://github.com/jorqensen/opencode-claude-usage/issues).
- If you use several Claude accounts on one OpenCode server, you'll see whichever one reported last.
- If OpenCode runs on another computer, the numbers only update after Claude replies.

</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

<br>

Remove the plugin from `"plugins"` in your config. If you used the ZIP, delete the `claude-usage` folder.

</details>

## Development

Clone the repository outside OpenCode's `plugins` folder and add its path to `"plugins"` in your config. There's nothing to build. After editing a file, press **Reload** on the plugin in **Settings > Extensions > Plugins**.

<details>
<summary><b>Release a version</b></summary>

<br>

1. Set the new version in `package.json` and `plugin.toml`, and commit.
2. Run `git tag -m v0.1.1 v0.1.1`, then `git push origin main v0.1.1`. This updates GitHub installs, and a GitHub Action creates the release with its ZIP.
3. Run `npm publish`. This updates npm installs.

GitHub installs on `^0.1.0` only get 0.1.x versions, so change that line under Install when you release 0.2.0.

</details>

## License

[MIT](LICENSE). The screenshots use OpenCode's demo sessions and example numbers.

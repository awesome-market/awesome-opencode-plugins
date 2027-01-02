<div align="center">

# Pit stop for OpenCode

**Pauses your agents just before a usage limit runs out, and resumes them by itself when it resets.**<br>
Claude's 5-hour and weekly limits, ChatGPT, Copilot and more. No "continue" to type at three in the morning.

[![OpenCode V2](https://img.shields.io/badge/OpenCode-V2-0D9373)](https://opencode.ai)
[![Terminal and desktop](https://img.shields.io/badge/works_in-terminal_%2B_desktop-3b5bfd)](#install)
[![npm](https://img.shields.io/npm/v/opencode-pitstop?color=cb3837)](https://www.npmjs.com/package/opencode-pitstop)
[![MIT license](https://img.shields.io/badge/license-MIT-7fd88f)](https://github.com/Athanor-Lab/opencode-pitstop/blob/master/LICENSE)

<img src="https://raw.githubusercontent.com/Athanor-Lab/opencode-pitstop/master/assets/demo.gif" alt="A session in the terminal. At 98% of the 5-hour limit it stops and says until when, then the limit resets, it goes on by itself and writes the tests" width="860">

<sub>OpenCode in a real terminal, with [opencode-gauges](https://github.com/Athanor-Lab/opencode-gauges) at the right. The percentages are simulated, and the wait is cut.</sub>

</div>

## What it does

- **Stops in time.** At 97% of a limit, each agent finishes its current step and waits. Subagents too. The files stay as the last step left them, and nothing fails.
- **Goes on by itself.** When the limit resets, every agent starts again from where it was. You don't have to be there. If the limit is back earlier, because you reset it or got more of it, they notice within 5 minutes. A restart of OpenCode doesn't lose the wait.
- **Waits also when it's too late.** If another computer used up the limit, or your provider doesn't tell how much is left, the refused request waits for the reset and is tried again. OpenCode alone would stop there with an error. It understands the time also when it's only in the message, like "Try again after 08:42".
- **Warns you first,** 7 points before the stop.
- **Asks nothing of you.** You decide once, in the settings, and when a limit comes that's what happens. Without a choice it waits and goes on by itself. Each session says why it's stopped, at what time it goes on and in how long.
- **Tries again when you say so.** In every wait longer than a minute, a click on **go on now** or `/pitstop` tries again at once, subagents included. Nothing is interrupted.
- **Stops when you say so.** `/pitstop` holds everything while you close the laptop or change network, and `/pitstop` again lets it go.

## Install

```sh
opencode plugin add opencode-pitstop
```

That's all. In the desktop app, choose **Enable** when it asks. Requires OpenCode 2.5.1 or later, and 2.6.7 or later for the desktop app.

It knows how much is left with 40 providers, Claude, ChatGPT and Copilot among them, thanks to [opencode-gauges](https://github.com/Athanor-Lab/opencode-gauges), which comes along. Add that one too to see the limits beside the chat, and when the work goes on:

```sh
opencode plugin add opencode-gauges
```

## Commands

| Command | What it does |
| --- | --- |
| `/pitstop` | Stops the agents after their current step, or lets them go on |
| `/pitstop-settings` | Opens the settings: what each limit does, and where |

In the desktop app they are in the command palette, and the settings in **Settings > Pit stop**. They hold in every window.

<img src="https://raw.githubusercontent.com/Athanor-Lab/opencode-pitstop/master/assets/desktop.png" alt="A stopped session. Above the message box: Claude's 5-hour limit is at 98%, goes on at 03:13, in 2h 10m. At the right the Activity card says Stopped, 5-hour 98%, Resumes at 03:13" width="740">

## Settings

The 5-hour limit and the weekly one have settings of their own, and so has every other limit of your plans. A limit for a single model, like the weekly one for Fable, does the same as the weekly limit until you change it.

| Setting | Choices |
| --- | --- |
| **When it's almost used up** | Wait for the reset, then go on by itself (default). End the request. Don't stop, only warn me |
| **Stop** | At 97% of a limit (default), or anywhere from 50% to 99% |
| **Wait for a reset** | Up to 5 hours, 24 hours (default), 3 days, or as long as it takes |
| **Warn me** | 7 points before (default), 15, 3, or not at all |

<img src="https://raw.githubusercontent.com/Athanor-Lab/opencode-pitstop/master/assets/settings.png" alt="The settings in the desktop app, with a row for the 5-hour limit and one for the weekly limit" width="740">

## When it stops, and when it doesn't

- It stops before a limit that has a percentage and a reset time. A balance in dollars has neither, so it never stops for one.
- A request refused because a limit is used up does what you chose for that limit, and waits if the reset is near enough. Waits of up to 15 minutes have nothing to do with your plan, so they are held whatever you chose, and the ones of up to a minute are left to OpenCode.
- It waits for a limit that resets within 24 hours. A weekly limit that resets in four days only warns you, because nobody wants an agent that sleeps until Tuesday. You can change that.
- A limit that counts one model only stops the agents that use that model.
- If you change your mind during a stop, `/pitstop` or a click on **go on now** lets them go, and Esc cancels the request as usual.
- After you let them go on, they aren't stopped again for the same limit until it resets.
- When the numbers can't be read, the agents go on.
- With `opencode run`, where nobody can answer, it waits for the reset and then finishes.

## Good to know

- **After a long stop the first step costs more.** Providers forget a conversation after a while, from minutes to an hour, and then it has to be sent again in full. It's the same when you come back to an old session.
- OpenCode has to be running, and the computer awake, when the limit resets. If it slept through the reset, the agents go on when it wakes up.
- A stop survives a restart of OpenCode, also one by hand.
- It has no telemetry. The only network requests are to your providers, to ask how much is left: opencode-gauges makes them, with the sign-in that is already saved. [SECURITY.md](https://github.com/Athanor-Lab/opencode-pitstop/blob/master/SECURITY.md) says what goes where. The settings are in `~/.local/state/opencode-pitstop`.

## Contributing

Bugs and ideas are welcome in the [issues](https://github.com/Athanor-Lab/opencode-pitstop/issues). See [CONTRIBUTING.md](https://github.com/Athanor-Lab/opencode-pitstop/blob/master/CONTRIBUTING.md) to change the code, and [CHANGELOG.md](https://github.com/Athanor-Lab/opencode-pitstop/blob/master/CHANGELOG.md) for what's new.

[MIT](https://github.com/Athanor-Lab/opencode-pitstop/blob/master/LICENSE)

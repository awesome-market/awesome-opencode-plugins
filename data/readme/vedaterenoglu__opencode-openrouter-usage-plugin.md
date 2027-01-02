# OpenRouter Usage for OpenCode

An OpenCode plugin that shows the daily usage of the OpenRouter API key already configured in OpenCode.

## What it does

- Adds one indicator to the **sidebar footer** in OpenCode Desktop.
- The indicator shows the key's daily usage in this exact format: `OpenRouter today $4.34`.
- Hovering the indicator shows a tooltip with all details returned for the key:
  - total usage
  - daily usage
  - weekly usage
  - monthly usage
  - key limit
  - remaining amount
  - reset period
- Null or unlimited fields are omitted from the tooltip.
- A small refresh icon appears to the right of the indicator; clicking it refreshes the usage immediately and shows `OpenRouter refreshing…` while the refresh runs.
- Usage is fetched when the sidebar loads, refreshed every 5 minutes while OpenCode is open, and refreshed when the tooltip opens.
- When the OpenRouter key is missing or the request fails, the indicator shows `OpenRouter unavailable` and the tooltip explains the reason.
- The indicator has no click action; it only shows the tooltip on hover.

## Credential and data

- The plugin reuses the OpenRouter API key already provided in OpenCode through the active `openrouter` integration connection.
- No separate API key input is required.
- It reads key usage from `GET https://openrouter.ai/api/v1/key`.
- Account-wide credits are not fetched or displayed.
- `OPENROUTER_MANAGEMENT_API_KEY` is not used.

## Scope

- OpenRouter only.
- Sidebar footer only.
- No titlebar indicator, detail panel, dialog, slash command, or TUI view.

## Installation

Install the plugin with OpenCode:

```sh
opencode plugin add @sp-labs/opencode-openrouter-usage-plugin
```

Reload or restart OpenCode Desktop `2.7.0` after installation. The existing OpenRouter credential in OpenCode is used automatically.

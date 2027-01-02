# Uglo for OpenCode

OpenCode skill and MCP configuration for [Uglo](https://uglohub.com) — one MCP gateway for 20 cloud storage services.

## Configure the MCP server

Add this to `opencode.json` (project or `~/.config/opencode/opencode.json`):

```json
{
  "mcp": {
    "uglo": {
      "type": "remote",
      "url": "https://api.uglohub.com/mcp",
      "enabled": true
    }
  }
}
```

Restart OpenCode and complete the OAuth flow when prompted. Connect cloud drives at https://uglohub.com/dashboard.

## Install the skill

Copy `skills/uglo/` to `~/.config/opencode/skills/uglo/` (global) or `.opencode/skills/uglo/` (project). You can also use an agent-skills installer against this repository, for example `npx skills add abcamus/uglo-opencode` if available in your environment.

## Links

- Website: https://uglohub.com
- Docs: https://uglohub.com/docs/quickstart
- CLI/source: https://github.com/abcamus/uglo-client
- Issues: https://github.com/abcamus/uglo-opencode/issues

## License

MIT

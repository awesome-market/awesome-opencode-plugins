# opencode-veo

Generate 720p 24fps MP4 videos with audio inside OpenCode using Google Veo via the reverse-engineered [`@etrnkz/gemini-api`](https://www.npmjs.com/package/@etrnkz/gemini-api) client. Typical render time: 2–4 minutes.

[Quick Start](./docs/quick-start.md) · [Auth](./docs/auth.md) · [Tools](./docs/tools.md) · [Files](./docs/files.md)

## Features

- **Google Veo Video Generation**: Outputs 720p, 24fps MP4 video with native audio.
- **Full Automation**: Submits the prompt, monitors the asynchronous generation job, and downloads the finished video.
- **OpenCode Native Plugin**: Zero-configuration discovery via [`opencode.json`](./opencode.json) and [`.opencode/plugins/`](./.opencode/plugins/).
- **MCP Server**: Compatible with Claude Desktop, Cursor, OpenCode, and any MCP client over stdio.
- **Agent Skill**: Provides the [`veo`](./.opencode/skills/veo/SKILL.md) skill with optimal video prompting conventions.
- **Multi-Account & Auto-Rotation**: Automatically rotates through backup accounts if an account hits rate limits.

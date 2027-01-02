# @makcimbx/opencode-gpt-audiogen

Generate sound effects, ambience, instrumental music and speech in [OpenCode](https://opencode.ai) with ChatGPT Sound, using your ChatGPT sign-in or OmniRoute. The sibling of [opencode-gpt-imagegen](https://github.com/makcimbx/opencode-gpt-imagegen).

## Installation

On OpenCode V2, install the plugin with the [OpenCode CLI](https://opencode.ai/v2/docs/plugins/#manage):

```sh
opencode plugin add @makcimbx/opencode-gpt-audiogen
```

On V1, add it to the `plugin` field of your [OpenCode config](https://opencode.ai/docs/plugins/):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["@makcimbx/opencode-gpt-audiogen"]
}
```

To use a local checkout, run `npm ci` and `npm run build`, then point OpenCode at the `dist` directory, not at the repository root:

```json
{
  "plugins": ["file:///D:/path/to/opencode-gpt-audiogen/dist"]
}
```

The plugin is tested on OpenCode 2.6.7. The V1 adapter is covered by unit tests only.

## Usage

Ask your agent for a sound:

> Make a 2 second sound of a heavy wooden door creaking open and shutting, no voice, no music. Save it to sfx/door.wav.

> Say "Welcome aboard. The next stop is the old harbor." in a low, calm voice and save it to welcome.wav.

### `gpt_audiogen`

| Argument     | Required          | Values                                                                         |
| ------------ | ----------------- | ------------------------------------------------------------------------------ |
| `prompt`     | yes               | What to hear, up to 4000 characters. For speech: language, delivery, room      |
| `out`        | yes               | Path ending in `.wav`. An existing file is kept, and the new one becomes `-v2` |
| `seconds`    | yes               | 0.1 to 180, rounded to 0.1                                                     |
| `transcript` | with `voice`      | Words to speak, up to 8000 characters                                          |
| `voice`      | with `transcript` | Voice ID from `gpt_audio_voices`                                               |
| `seed`       | no                | An integer, for similar takes                                                  |

The tool saves the WAV that Sound returns (48 kHz stereo in our tests) and reports its real duration. For MP3 or OGG, convert the saved file, for example with ffmpeg.

ChatGPT Sound does not make songs with lyrics, imitate named artists, clone real voices, or edit existing recordings.

### `gpt_audio_voices`

Searches Sound's shared voice catalog and returns voice IDs. It generates nothing. Your own saved voices are not listed. `voice` accepts their IDs with a ChatGPT sign-in, but not through OmniRoute.

## ChatGPT or OmniRoute

Both routes generate every kind of clip and serve the voice catalog. OmniRoute does this only if your gateway supports the model `codex/sound` on `/audio/generations`, including `voice` and `action: "list_voices"` for speech.

With `GPT_AUDIOGEN_AUTH_PROVIDER=auto` (the default), the plugin uses your ChatGPT sign-in if there is one, and OmniRoute otherwise. Set it to `codex` or `omniroute` to force one. A failed request is never repeated or sent to the other provider, because the first one may already have counted against your limits.

- **ChatGPT on V2.** Run `/connect`, select OpenAI, and choose **Codex browser (legacy)** or **Codex device code (legacy)**. The plugin uses the active OpenAI connection, and OpenCode refreshes it.
- **ChatGPT on V1.** The plugin reads OpenCode's sign-in, then the Codex CLI sign-in. It skips expired tokens and never refreshes or rewrites them.
- **OmniRoute.** The plugin reads the key and base URL from the `omniroute` connection, provider settings or wrapper plugin options in your OpenCode config.

| Variable                          | Purpose                                                                |
| --------------------------------- | ---------------------------------------------------------------------- |
| `GPT_AUDIOGEN_AUTH_PROVIDER`      | `auto`, `codex` or `omniroute`                                         |
| `GPT_AUDIOGEN_OMNIROUTE_API_KEY`  | Overrides the configured OmniRoute key                                 |
| `GPT_AUDIOGEN_OMNIROUTE_BASE_URL` | Overrides the configured endpoint; default `http://localhost:20128/v1` |

## How it works

With a ChatGPT sign-in, the plugin calls the Sound tools on the MCP endpoint that Codex uses for its hosted apps, `https://chatgpt.com/backend-api/ps/mcp`, and downloads the finished WAV. With OmniRoute, it sends `POST <baseURL>/audio/generations` with the model `codex/sound`. The gateway serves one sound request per key at a time, so the plugin sends OmniRoute requests one after another. A generation is stopped after 180 seconds.

## Development

Use npm 11.10.0 or later for dependencies and [Bun](https://bun.com/) for building and testing.

```sh
npm ci
npm run typecheck
npm run lint
npm test
npm run build
```

`npm run test:e2e` runs the installed OpenCode with your own sign-ins and generates four real clips, which count against your limits. See the notes at the top of [`tests/e2e/gpt_audiogen.test.ts`](./tests/e2e/gpt_audiogen.test.ts).

To release, run `npm version patch -m "chore: release %s"` (or `minor`, `major`) on `main`, then `git push --follow-tags`. The tag starts a GitHub Actions workflow that publishes to npm and creates a GitHub release.

## Disclaimer

This is an unofficial plugin, not affiliated with or endorsed by OpenAI or OpenCode. The ChatGPT endpoint is not a documented public API and can change without notice. Use must comply with OpenAI's [Terms of Use](https://openai.com/policies/row-terms-of-use/) and [Usage Policies](https://openai.com/policies/usage-policies/).

Authentication code is based on [opencode-gpt-imagegen](https://github.com/yuji-hatakeyama/opencode-gpt-imagegen) by Yuji Hatakeyama, MIT.

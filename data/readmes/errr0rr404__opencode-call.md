# OpenCode Call

Talk to OpenCode as if you were on the phone. Press **Call**, say what you want, and OpenCode works and answers out loud. You can interrupt it, say "stop", or keep talking while it works.

## Install

```
opencode plugin add @worldofz/opencode-call
```

Then, in the desktop app:

1. Choose **Enable** when it asks about the plugin "Call". It asks again after an update.
2. Open a project and press **Call** in the message field. The first time, it asks before it downloads the voice models.
3. macOS asks whether OpenCode may use the microphone. Choose **Allow**.

In the terminal: `/call` starts and ends a call, `/call-stop` stops the work, `/call-mute` switches the microphone, `/call-download` fetches the models.

## What you need

- A Mac with Apple silicon.
- OpenCode: the desktop app 2.7.0 or newer, or the terminal version 2.6.4 or newer.
- Space for the voice models: 681 MB to download, 860 MB on disk.

## Privacy

Your voice is turned into text on your Mac; the sound is not saved and not sent anywhere. The text goes to OpenCode like a message you typed, so it reaches the AI model you chose there and stays in the conversation. The plugin itself goes online only to download the voice models from GitHub and Hugging Face, after you agree, and it collects nothing about you.

During a call the plugin adds a short instruction for the model to the session (keep answers short, they are read aloud), and takes it back at the end.

## Permissions

Speech can't press Allow: when OpenCode asks for a permission, you decide on the screen. The call tells you when it waits for that.

But OpenCode's default settings run most commands without asking, and that is the same in a call. So a request, also one that was heard wrong, can change files or run a command right away. If you want to be asked first, set `shell` and `edit` to `ask` in `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "ask" }
  ]
}
```

In the desktop app, also leave **Auto-accept permissions** off, in Settings › General and for the project: it answers every such question with yes. Tools of MCP servers have names of their own; [OpenCode's page on permissions](https://opencode.ai/v2/docs/permissions) explains the rules.

## Update and remove

- Update: `opencode plugin update @worldofz/opencode-call`
- Remove: first press **Delete models** in Settings › Extensions › Plugins, then run `opencode plugin remove @worldofz/opencode-call`. OpenCode keeps its own copy of the package in its cache.
- Without the desktop app there is no such button: delete the folder `~/Library/Application Support/opencode-call` instead.

## Limits

This is the first version.

- Without headphones, a "stop" on its own can be missed while a loud speaker is talking. Say it again or press Stop.
- Without headphones, the call can't hear you at the start of its short greeting. Let it finish first; if you were too early, it asks you to say it again, or says nothing.
- It can't tell people apart: a TV or somebody else in the room can be taken for you. Turn the microphone off while others talk.
- It understands and speaks English only.
- One call at a time.

## Credits

Speech recognition: [Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) by NVIDIA ([CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)). Speech: [Pocket TTS](https://huggingface.co/kyutai/pocket-tts) by Kyutai ([CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)), with a CC0 voice. Speech detection: [Silero VAD](https://github.com/snakers4/silero-vad) (MIT). The idea of a voice plugin for OpenCode: [Say So](https://github.com/nxxxsooo/opencode-sayso) (MIT). Both models were converted to int8 ONNX by the sherpa-onnx project, Pocket TTS with [KevinAHM's export](https://huggingface.co/KevinAHM/pocket-tts-onnx). All libraries are in [NOTICE](NOTICE) and [ThirdPartyNotices.txt](ThirdPartyNotices.txt), how it works is in [DESIGN.md](DESIGN.md).

Version x.y.z of the package is built from the tag `vx.y.z` of https://github.com/Errr0rr404/opencode-call.

Not made by or affiliated with the OpenCode team. MIT, copyright Zan. What changed: [CHANGELOG.md](CHANGELOG.md). Want to help: [CONTRIBUTING.md](CONTRIBUTING.md). Questions: support@worldofz.info

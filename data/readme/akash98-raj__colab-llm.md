# colab-llm

Run an open LLM on a Google Colab GPU and use it from your own terminal. One command gets the GPU, loads the model, connects it to your PC and opens a coding agent ([OpenCode](https://opencode.ai)) in the folder you choose.

```
colab-llm
```

> **You need paid Colab compute units** (Colab Pro, Google AI Pro or pay-as-you-go). Colab does not allow SSH sessions like this one on free runtimes. See the [Colab FAQ](https://research.google.com/colaboratory/faq.html).

## How it works

```mermaid
flowchart LR
    A[Terminal: colab-llm] -->|1. one request| B[Google Colab API]
    B -->|2. L4, A100 or G4| C[Colab machine]
    A -->|3. SSH through the Colab CLI| C
    C --> D[llama.cpp server + model]
    E[OpenCode or browser chat] -->|127.0.0.1:18080| D
```

- **GPU:** requested once through Google's official [Colab API](https://developers.google.com/colab/api/reference/rest). There is no retry loop. If that fails, it waits for you to press Connect in Colab and carries on by itself.
- **Model:** a [llama.cpp](https://github.com/ggml-org/llama.cpp) server with a pinned version and checked SHA-256 sums. It picks a model and size that fit the GPU.
- **Access:** the server listens only on `127.0.0.1`, on both sides. The PC version opens nothing to the internet.
- **Cost control:** the GPU is released when you quit, after 20 idle minutes, after 3 hours, or when any step fails.

## Why not just `colab new --gpu L4`?

In my tests with google-colab-cli 0.8.1, all 40 requests for an L4, A100 or G4 ended in HTTP 503 after about 30 seconds, while a T4 worked in under 3 seconds and the Colab website got an L4 straight away. Others report the same in issues [#282](https://github.com/googlecolab/google-colab-cli/issues/282) and [#398](https://github.com/googlecolab/google-colab-cli/issues/398), including paid GPUs left running after the error.

The website uses a newer service. `colab_api.py` uses the public version of it, waits for the result, and removes the machine if anything goes wrong.

## Models

| Name | GPU | Context |
|---|---|---|
| Muse-Glimmer 30B (default on an L4) | L4 or larger | 64K, or 128K from 38 GB |
| Qwen4 35B | L4 or larger | 64K, or 128K from 60 GB |
| NemoChonk 95B (default on an A100 80 GB or G4) | A100 80 GB, G4 | 128K |

`colab-llm --model "Qwen4 35B"` picks one. To use your own GGUF models, add them to `models.local.json` in the same format as `models.json`. The models are downloaded from Hugging Face and have their own licences.

## Setup (Windows 11)

1. **WSL and the Colab CLI.** In Ubuntu: `uv tool install google-colab-cli`, then run `colab sessions` and sign in.
2. **SSH key**, if you have none: `ssh-keygen -t ed25519`
3. **Google Cloud project.** Create one with the same Google account and enable the [Colab API](https://console.cloud.google.com/apis/library/colaboratory.googleapis.com) in it. It worked for me with billing disabled. Google may link a billing account by itself, so check that.
4. **Settings.** Copy `settings.example.json` to `settings.json` and fill in your project ID.
5. **OpenCode.** `npm install -g opencode-ai`, then copy the contents of `opencode/` to `~/.config/opencode/`. If you already have an `opencode.json` there, merge them by hand.
6. Add this folder to your `PATH`, or run `python colab_llm.py`.

Tested with Python 3.14. The launcher needs no extra Python packages.

## Commands

| Command | What it does |
|---|---|
| `colab-llm [folder]` | Connect and open the coding agent |
| `colab-llm chat` | Connect and open the chat in the browser |
| `colab-llm status` | Show the session and remaining units |
| `colab-llm stop` | Release the GPU |

`--gpu L4`, `A100` or `G4` picks the GPU.

`notebook.ipynb` does the same inside Colab without a PC, with optional storage in Google Drive.

## Safety

- OpenCode asks before it edits a file, runs a command or searches the web. Read each request before you approve it.
- Web search in OpenCode sends the search words to Exa.
- The three skills in `opencode/skills` (research, experiment, build) are short instructions. Edit them as you like.
- In the notebook, the agent runs as a limited user on the Colab machine. That prevents accidents, but it is not a security boundary.

## Results

Measured on 2026-12-30 with Muse-Glimmer 30B (Q4) on an L4. These are single runs, not averages.

| | |
|---|---|
| Getting the GPU | 32 s |
| Model download / load | 50 s / 10 s |
| Speed | 31 tokens/s |
| GPU memory | 17.6 of 22.5 GB at 64K context |
| Cost | 2.73 compute units per hour |

From typing the command to a ready coding agent took 2 min 41 s in an earlier run with a modified version of the same model.

## Limits

- Tested on one Windows 11 PC, almost only with an L4. Linux and macOS are not supported.
- Not tested from the terminal: A100, G4, Qwen4 and NemoChonk.
- The Connect fallback is only tested with simulated sessions.
- Colab does not guarantee GPUs. Sometimes there is none.
- The server handles one request at a time.
- It uses some internals of google-colab-cli 0.8.1, so a new version of that tool can break it.

## Development

```
python build.py                              # rebuilds notebook.ipynb from steps/
python -m unittest discover -s tests -t .    # needs no GPU and no account
```

This project is not affiliated with Google. MIT licence.

<div align="center">

<img src="assets/banner.svg" alt="Cinematic Ad Forge — one scenario in, a broadcast-grade vertical ad out" width="100%">

# Cinematic Ad Forge

**An AI-agent skill that turns a one-line scenario into a broadcast-grade vertical ad — and refuses to ship until the numbers prove it.**

[![License: MIT](https://img.shields.io/badge/license-MIT-0B8F4F?style=flat-square)](LICENSE)
[![Agent skill](https://img.shields.io/badge/skill-OpenCode%20%7C%20Claude%20Code%20%7C%20any%20agent-0B8F4F?style=flat-square)](#install-as-a-skill)
[![Node](https://img.shields.io/badge/node-%E2%89%A518-339933?style=flat-square&logo=node.js&logoColor=white)](package.json)
[![HyperFrames](https://img.shields.io/badge/HyperFrames-0.10.85-FFB020?style=flat-square)](references/04-motion-engine.md)
[![QA gates](https://img.shields.io/badge/QA-19%20hard%20gates-E5484D?style=flat-square)](references/06-qa-and-delivery.md)
[![9-axis score](https://img.shields.io/badge/9--axis%20score-4.68%20%2F%205-0B8F4F?style=flat-square)](references/08-worked-example-darukade-v3.md)

[Quick start](#-quick-start) · [How it works](#-how-it-works) · [Quality gates](#-quality-gates) · [Persian README](README.fa.md)

</div>

![Starter demo — 13-second vertical ad rendered end-to-end by the pipeline](assets/preview.gif)

<p align="center"><sub>The bundled 13-second starter demo, produced end-to-end by this pipeline: <b>HyperFrames check 0 errors · 19/19 QA gates · −14.5 LUFS · 8.18 Mbps</b>.<br><a href="assets/starter-demo.mp4">Full demo MP4 (13 s)</a> · <a href="assets/contact-sheet.jpg">Contact sheet</a> · <a href="examples/starter-demo-report.md">Demo QA report</a></sub></p>

---

## Why this exists

Most "AI video" pipelines stop when a file exists. **This one starts there.**

A vertical ad that actually performs is a chain of ten disciplines: a hook that lands in 1.5 seconds, a script that says one thing per line, a voice that sounds *directed* instead of read, captions that hit each word on time, visuals that look art-directed instead of generated, sound that is mixed rather than attached, and a final file that passes codec, loudness and frame checks. Break one link and the whole thing reads as a template.

Cinematic Ad Forge encodes the full production system behind a real 41-second Persian pharmacy campaign — **Darukade v3** (9-axis score **4.68 / 5**, −14.5 LUFS, 0 check errors, 0 black spans) — and generalizes it so **any capable AI agent** can reproduce the same quality for any brand, product, language or format. It is not a prompt pack. It is the workflow, the art direction, the runnable Node scripts, the deterministic motion engine, the audio chain, the gates and the honesty rules — in one self-contained folder.

## What makes it different

- **🎬 Word-synced kinetic captions, built from data.** Captions are never hand-typed into HTML. `build-data.mjs` turns your script and real TTS durations into timed word tokens; `engine.js` renders RTL, bold, theme-aware captions with keyword markers that reveal on each spoken word — always above y = 1440.
- **🎙️ Directed neural voice, not default TTS.** Every line has an intent and per-phrase prosody (rate, pitch, volume, gaps). A formant-preserving per-line pitch shift gives the voice a warmer cinematic character, then each line is mastered individually (−15.2 LUFS, EQ, compression, true-peak safe) before mixing.
- **🔊 Broadcast audio chain.** Cue-sheet stems (BGM / VO / SFX), high-passed and ducked music, word-timed whooshes, pops, dings and clicks, section automation for dynamic range, and a two-pass loudness master to −14.5 LUFS / LRA 4–8 / TP ≤ −1 dBFS, muxed as AAC 192 kbps.
- **✨ Deterministic HyperFrames + GSAP motion.** One paused master timeline, scene clips, blob wipes, flashes, camera pushes, marker sweeps, real site screenshots scrolling inside browser frames, stamps, seals, coins, cursor clicks and confetti — with zero `Math.random()`, `Date.now()`, `gsap.from()` or infinite repeats.
- **🛡️ Verified-claims gate.** `facts.json` machine-gates every client-approved claim, every forbidden claim (free shipping, discount %, warranty, "cheapest"…), phone numbers, diacritics and Arabic ی/ک. Unverified claims can't reach the screen.
- **🎨 Anti-slop art direction.** 12 scene archetypes, disciplined palette tokens, real client assets over mock UI, a layer-cake depth model (background → atmosphere → subject → stickers → camera → overlays → captions), and dark/light energy rhythm.
- **📊 Proof, not vibes.** 19 hard QA gates, a HyperFrames check loop that must reach 0 errors and 0 runtime warnings, contact-sheet and exact-frame review, a 9-axis score with a 4.3 ship threshold, and a report that states numbers and caveats honestly.

## How it works

```mermaid
flowchart LR
  A["0 · Brief & verified facts"] --> B["1 · Script & storyboard"]
  B --> C["2 · Directed neural TTS"]
  C --> D["3 · Timing & caption data"]
  D --> E["4 · HyperFrames + GSAP scenes"]
  E --> F["5 · Per-line VO master"]
  F --> G["6 · Cue-sheet premix + master + mux"]
  G --> H["7 · hyperframes check → 0 errors"]
  H --> I["8 · Render + snapshot / contact-sheet QA"]
  I --> J["9 · final-qa 19 gates + claims + 9-axis score"]
  J --> K["10 · Honest report & delivery"]
```

Each phase produces an artifact, runs an exact command and must pass a gate before the next phase begins. When a gate fails, the loop is explicit: voice metrics → prosody / pitch / stem balance; loudness or LRA → premix section automation, never brute-force mastering; check errors → fix source, never suppress; visual issues → batch fixes and re-render once. The complete operating manual lives in [`references/01-pipeline.md`](references/01-pipeline.md), with deep-dives on [script & claims](references/02-script-and-claims.md), [visual system](references/03-visual-system.md), [motion engine](references/04-motion-engine.md), [voice & audio](references/05-voice-and-audio.md), [QA & delivery](references/06-qa-and-delivery.md) and [pitfalls](references/07-pitfalls.md).

## Measured proof

The same pipeline, two real builds — a 41-second, 11-line brand campaign and the 13-second starter demo shipped in this repo:

| Metric | Darukade v3 (41.47 s · 11 lines · 12 scenes) | Starter demo (13.0 s · 4 lines · 4 scenes) | Gate |
|---|---|---|---|
| Video | H.264 High · 1080×1920 · 30 fps · yuv420p · 8.03 Mbps | H.264 High · 1080×1920 · 30 fps · yuv420p · 8.18 Mbps | 6–10 Mbps |
| Audio | AAC 48 kHz stereo · 199 kbps | AAC 48 kHz stereo · 195 kbps | ~192 kbps |
| Integrated loudness | −14.5 LUFS | −14.5 LUFS | −15.2…−13.8 |
| Loudness range | 5.5 LU | 5.2 LU | 4–8 LU |
| True peak | −1.1 dBFS | −1.2 dBFS | ≤ −1.0 dBFS |
| Active speech / VO std | 71.7% / 5.3 dB | 67.1% / 5.1 dB | 60–75% / ≥ 3.5 dB |
| Voice F0 median · span · CV | 166.7 Hz · 21.9 st · 28.8% | 170.2 Hz · 18.9 st · 29.6% | 140–185 Hz · ≥ 12 st · ≥ 25% |
| 4 s-window F0 change | 28 Hz | 45 Hz | ≥ 25 Hz |
| Onset transients | 2.65 / s | 2.46 / s | 2.0–3.2 / s |
| Freezes / black spans | 4 calm holds ≤ 0.83 s / 0 | none / 0 | ≤ 1.4 s / 0 |
| HyperFrames check | ok=true · 0 errors · 0 runtime warnings | ok=true · 0 errors · 0 runtime warnings | 0 errors |
| `final-qa` hard gates | 19 / 19 pass | 19 / 19 pass | 19 / 19 |
| 9-axis score | **4.68 / 5** | technical template — scored per client | ≥ 4.3 |

Every number above comes from a command in this repository (`final-qa.mjs`, `voice-analyze.mjs`, `audio-extra.mjs`, `video-metrics.mjs`, `hyperframes check`). The v3 case study is written up in [`references/08-worked-example-darukade-v3.md`](references/08-worked-example-darukade-v3.md); the starter demo's raw QA evidence is in [`examples/starter-demo-report.md`](examples/starter-demo-report.md).

---

## 🚀 Quick start

### Install as a skill

**OpenCode** (auto-discovered by name):

```powershell
git clone https://github.com/ali-khodaie-work/cinematic-ad-forge "$HOME\.config\opencode\skills\cinematic-ad-forge"
```

**Claude Code / other agents with a skills folder:** clone or copy the folder to your agent's skills directory (for example `~/.claude/skills/cinematic-ad-forge`). **Any other agent or chat model:** give it `SKILL.md` as its operating manual and the repo path — every instruction is plain markdown and Node scripts, with no framework lock-in.

> Prefer a clean copy without `.git`? Use `npx degit ali-khodaie-work/cinematic-ad-forge cinematic-ad-forge`, or download the release ZIP.

### Requirements

- **Node.js ≥ 18** (tested on Node 24) and npm
- **Google Chrome** (HyperFrames capture)
- **FFmpeg / FFprobe** — installed automatically as static npm binaries inside every scaffolded project
- **Network** for Edge TTS (phase 2) and the first run of `npx hyperframes@0.10.85`. Everything else runs locally and free.

### Use it with an AI agent

Installed as a skill, you don't call scripts — you hand over a scenario. The agent loads `SKILL.md`, runs the 10 phases, loops on failing gates, and returns the MP4 plus its evidence.

**Persian prompt:**

```text
از اسکیل cinematic-ad-forge استفاده کن و این سناریو رو صفر تا صد بساز:
[سناریو، برند، مخاطب، لحن، CTA]
ادعاهای تأییدشده: [فقط همین‌ها] — هر ادعای تأییدنشده ممنوع.
خروجی: 1080×1920، 30fps، H.264 + AAC، حدود ۳۰ تا ۴۵ ثانیه.
هیچ گیتی رو رد نکن؛ در پایان گزارش صادقانه با اعداد measured، نمره‌ی ۹ محوره و محدودیت‌ها بده.
```

**English prompt:**

```text
Use the cinematic-ad-forge skill to build this vertical ad end-to-end:
[scenario, brand, audience, tone, CTA]
Verified claims: [only these] — no unverified claims.
Output: 1080×1920, 30fps, H.264 + AAC, ~30–45 s.
Do not skip any gate; finish with an honest report: measured numbers, 9-axis score, caveats.
```

More prompt patterns — fact-gate intake, reference-style replication, auditing an existing ad — are in [`examples/prompts.md`](examples/prompts.md).

### Or run it yourself

```powershell
git clone https://github.com/ali-khodaie-work/cinematic-ad-forge
cd cinematic-ad-forge

node scripts/verify-skill.mjs                 # self-check the skill package (no deps)
node scripts/new-project.mjs ../my-ad         # scaffold a clean project from the starter
cd ../my-ad
npm install                                   # ffmpeg-static, ffprobe-static, msedge-tts

# 1) rewrite assets/script.json (lines, phrases, prosody, rows, keywords, scenes)
#    and facts.json (verified claims only)
node scripts/tts.mjs                          # directed neural VO -> assets/voice/ + timing.json
# 2) update line starts / total / scenes in script.json + index.html from real durations
node scripts/build-data.mjs                   # caption + timeline data -> assets/data.json|.js
node scripts/voice-mix.mjs                    # per-line VO masters -> assets/voice-mix/
node scripts/claims-scan.mjs                  # claims + Persian typography gate

# 3) art-direct index.html, assets/timeline.js, assets/<project>.css, assets/cues.json
$env:AUTO_JSON = '[[0,-3.2],[3.3,1.2],[6.1,2.0],[8.95,2.4],[11.15,1.0],[13.0,-2.8]]'
node scripts/mix.mjs --stage=premix           # stems + premix + audio analysis

# 4) check loop until ok=true, 0 errors, 0 runtime warnings
$env:HYPERFRAMES_BROWSER_PATH = "C:\Program Files\Google\Chrome\Application\chrome.exe"
$env:HYPERFRAMES_FFMPEG_PATH  = "$PWD\node_modules\ffmpeg-static\ffmpeg.exe"
$env:HYPERFRAMES_FFPROBE_PATH = "$PWD\node_modules\ffprobe-static\bin\win32\x64\ffprobe.exe"
npx --yes hyperframes@0.10.85 check --json > ..\check.json 2> ..\check.err
node scripts/check-summary.mjs . -v

# 5) render, master + mux, QA
npx --yes hyperframes@0.10.85 render -o ..\out\raw-my-ad.mp4 -q looks --video-bitrate=8M --fps=30
node scripts/mix.mjs --stage=final            # loudness master + mux -> ../out/my-ad.mp4
node scripts/final-qa.mjs ..\out\my-ad.mp4    # 19 hard gates (exit 0 = all pass)
node scripts/contact-sheet.mjs ..\out\my-ad.mp4 --fps=2 --out=..\out\my-ad-sheet.jpg
```

The starter that `new-project.mjs` copies is a **working 13-second, 4-scene example** (hook → proof/map → emerald brand burst → CTA + endcard) using the same pipeline and passing every gate. Replace its content — don't start from a blank page.

### What's in the starter

| Scene | Time | Look | Visual recipe | Audio events |
|---|---|---|---|---|
| s1 · Hook | 0.0–3.3 s | Dark emerald | Ghost clock, amber orb, giant question headline, floating dust, camera push | impact, pop ×2, tick, whoosh |
| s2 · Proof | 3.3–6.1 s | Warm cream | Stylized map, drawn route, 3 pins with X badges, browser frame with scrolling UI, magnifier | pop ×3, tick ×3, pop-low, sparkle, ding, whoosh-big |
| s3 · Brand burst | 6.1–8.95 s | Light emerald | Rotating rays, plaque, giant display line with marker sweep, seal, sparkles | impact, pop, riser, ding, whoosh |
| s4 · CTA + endcard | 8.95–13.0 s | Cream / light | “نمونه دات‌کام!” headline with marker, URL pill, browser + cursor click, flash + confetti, logo endcard | pop ×2, click, success, sparkle, coin |

---

## 🛡️ Quality gates

`final-qa.mjs` encodes **19 hard gates** and exits 0 only when all pass. A failed gate is never "fixed" in the report — it is fixed in the source and re-measured.

| # | Gate | Threshold | Why it matters |
|---|---|---|---|
| 1 | Video codec | H.264 | Universal platform compatibility |
| 2 | Dimensions | 1080×1920 | Vertical 9:16 master |
| 3 | Frame rate | 30 ± 0.1 fps | Consistent motion cadence |
| 4 | Pixel format | yuv420p | Plays everywhere |
| 5 | Video bitrate | 6–10 Mbps | Crisp type and gradients without bloating the upload |
| 6 | Audio stream | AAC · 48 kHz · stereo · 160–230 kbps | Clean, standard stereo delivery |
| 7 | Integrated loudness | −15.2…−13.8 LUFS | Social/broadcast-safe loudness (−14.5 target) |
| 8 | True peak | ≤ −1.0 dBFS | No clipping after AAC encoding |
| 9 | Loudness range | 4–8 LU | Dynamic, not flattened |
| 10 | Active speech | 60–75% | Dense enough to hold attention, airy enough to breathe |
| 11 | VO level variation | std ≥ 3.5 dB | Phrases have energy contrast, not a flat read |
| 12 | F0 median | 140–185 Hz | Warm, natural voice character (calibrated for Dilara) |
| 13 | F0 span (p5–p95) | ≥ 12 semitones | Real melodic range |
| 14 | F0 coefficient of variation | ≥ 25% | Expressive intonation, not monotone |
| 15 | 4 s-window F0 change | ≥ 25 Hz | The performance evolves across the ad |
| 16 | Onset transients | 2.0–3.2 / s | Designed sound events, no dead air |
| 17 | Trailing silence | 0 s | The file ends on a designed beat |
| 18 | Longest freeze | ≤ 1.4 s | Always something moving on screen |
| 19 | Black spans | 0 | No accidental black frames, ever |

On top of the 19 numeric gates: **`claims-scan.mjs`** must pass (verified claims present, forbidden claims absent, no diacritics, no Arabic ی/ک, only allowed phone numbers), **HyperFrames check** must be `ok=true` with 0 errors and 0 runtime warnings, and the final MP4 must be reviewed on a **contact sheet plus exact timestamp frames**.

## 🏆 The 9-axis score

Every delivered ad is scored 1–5 on nine axes by a deliberately harsh critic. **Ship threshold: average ≥ 4.3**, with no axis below 3.5 without an explicit caveat.

| Axis | What a 5 looks like | Darukade v3 |
|---|---|---|
| Hook | First 1.5 s stops the scroll — specific tension, visual + VO, no logo-first | 5.0 |
| Script | One idea per line, natural spoken language, clear problem → empathy → proof → CTA, zero claim risk | 4.8 |
| Voice | Expressive, varied pitch/tempo/pauses, warm character, never robotic (measured + text review) | 4.3 |
| Captions / typography | Word-synced, readable on every background, correct RTL, meaningful keyword highlights | 4.7 |
| Micro-edit | SFX and visual pops land on words and cuts; wipe/flash rhythm; no accidental dead air | 4.3 |
| Visual variety | 10–12 distinct compositions, dark/light alternation, no repeated template card | 4.8 |
| Visual identity | Coherent palette/type/texture, real brand assets, logo + verified tagline endcard | 4.7 |
| Sound | Balanced VO/BGM/SFX, −14.5 LUFS, LRA 5–6, designed transitions, clean endcard | 4.7 |
| Technical | 0 check errors, 0 black/broken frames, exact specs, reproducible scripts | 4.8 |
| **Average** | **≥ 4.3 to ship** | **4.68** |

## 🗂️ Repository map

```text
cinematic-ad-forge/
├── SKILL.md                     ← entry manual: golden rules, 10 phases, data model, gates, report template
├── references/
│   ├── 01-pipeline.md           ← exact commands, artifacts, gates, iteration loops
│   ├── 02-script-and-claims.md  ← story structure, prosody table, facts.json protocol, Persian typography
│   ├── 03-visual-system.md      ← 12 scene archetypes, palette, depth model, real-asset rules, endcard
│   ├── 04-motion-engine.md      ← GSAP engine API, initial-state rule, choreography, lint codes, render
│   ├── 05-voice-and-audio.md    ← TTS settings, pitch ratios, EQ/compressor, stems, LRA arc, master, diagnosis
│   ├── 06-qa-and-delivery.md    ← 19 gates, freezedetect/blackdetect, visual QA, 9-axis rubric, report template
│   ├── 07-pitfalls.md           ← Windows/PowerShell, TTS, HyperFrames, ffmpeg and QA traps with fixes
│   └── 08-worked-example-darukade-v3.md ← full 41.47 s reference build with real numbers and lessons
├── scripts/
│   ├── new-project.mjs          ← scaffold a clean project from templates/
│   ├── verify-skill.mjs         ← self-check this package (structure, JSON, syntax, invariants)
│   ├── tts.mjs                  ← directed Edge TTS with prosody, cache, retries, timing.json
│   ├── build-data.mjs           ← validated caption rows, keywords, themes and scenes → data.json/.js
│   ├── voice-mix.mjs            ← per-line formant pitch + EQ + compression + 2-pass loudness master
│   ├── mix.mjs                  ← cue-sheet stems, premix automation, 2-pass master, mux, analysis
│   ├── claims-scan.mjs          ← verified/forbidden claims, diacritics, Arabic ی/ک, phone allowlist
│   ├── check-summary.mjs        ← summarize HyperFrames check reports and gate on errors
│   ├── final-qa.mjs             ← all 19 hard gates in one command (--json available)
│   ├── contact-sheet.mjs        ← tiled contact sheet from the final MP4
│   ├── voice-analyze.mjs        ← active ratio, F0 median/span/CV, 4 s windows, pauses
│   ├── audio-extra.mjs          ← per-second RMS, onset transients, trailing quiet
│   └── video-metrics.mjs        ← motion percentiles, cuts, event groups, luminance/RGB cadence
├── templates/                   ← the working starter (13.0 s, 4 scenes, RTL Persian demo)
│   ├── index.html               ← one 1080×1920 composition + 4 scene clips + overlays
│   ├── facts.json               ← example claim gate (replace with client-verified facts!)
│   ├── package.json / hyperframes.json
│   └── assets/
│       ├── base.css             ← tokens, captions, overlays, browser frame, plaques, seals
│       ├── demo.css             ← starter scene styles (replace with <project>.css)
│       ├── engine.js            ← deterministic GSAP core + caption builder + wipe/flash/confetti
│       ├── timeline.js          ← starter choreography (the file you art-direct)
│       ├── script.json / cues.json
│       ├── gsap.min.js · fonts/Vazirmatn.ttf
│       └── audio/               ← bgm.mp3 + 14 SFX (whoosh, impact, pop, tick, ding, click, success…)
├── examples/
│   ├── prompts.md               ← ready-to-use agent prompts (Persian + English)
│   └── starter-demo-report.md   ← measured QA report for the bundled demo
├── assets/                      ← banner, preview GIF, contact sheet, demo MP4
├── .github/workflows/verify.yml ← CI: runs verify-skill.mjs on every push
├── CHANGELOG.md · CONTRIBUTING.md · LICENSE
```

## 🎨 Make it yours

| You want to change… | Edit this | Notes |
|---|---|---|
| Story, lines, timing, caption layout | `assets/script.json` | Then `tts.mjs` → update starts/total/scenes → `build-data.mjs` |
| Verified / forbidden claims, phone allowlist | `facts.json` | Never add a claim the client hasn't confirmed; run `claims-scan.mjs` after every copy change |
| Brand colors, fonts, caption themes | `:root` tokens in `assets/base.css` | Retheme once; keep the 60-30-10 discipline and caption contrast |
| Scenes, layouts, assets | `index.html`, `assets/<project>.css`, `assets/timeline.js` | Follow the 12 archetypes and rotate composition/temperature |
| Sound design | `assets/cues.json`, `AUTO_JSON`, `BGM_GAIN`, `SFX_GAIN` | Cue starts must match tween times (`B − 0.16` for wipe whooshes) |
| Voice or language | `script.json.voice`, `--voice=`, `--lang` notes | Recalibrate F0/active gates in `final-qa.mjs` and document it |

**Other languages / LTR:** the scripts are Unicode-agnostic. Set the language and voice, adapt caption direction in `base.css`/`engine.js` (`dir="rtl"` → `"ltr"`), disable the Persian-only typography checks in `facts.json`, and verify with the check loop. **Different voice gender:** keep the delivery spec identical, but recalibrate gates 10–16 for that voice and state the calibration in the report.

## ⚠️ Honest limitations

- **No listening, no STT.** Voice quality is validated numerically (F0 range/variation, active ratio, loudness, LRA, onsets, pauses) and by text review. Reports say exactly that. For human-grade nuance, record a human VO and re-run `voice-mix` → `mix` → QA.
- **Gates 10–16 are calibrated** for the reference `fa-IR-DilaraNeural` + formant-pitch treatment. Other voices need documented recalibration.
- **TTS is synthetic.** Strong prosody, character shift and mastering take it far — it is still not a human performance.
- **Render time is real:** ~80 s for the 13 s starter, ~5–6 min for a 40 s ad on the reference machine. Audio-only fixes are remuxes, not re-renders.
- **Bundled media** (Vazirmatn font, GSAP, BGM and SFX bed) come from the reference build; confirm licenses/ownership for your commercial use and replace with client assets where needed.
- **Windows-first tested.** Scripts are plain Node and cross-platform; HyperFrames needs the three `HYPERFRAMES_*` paths set on any OS.

## ❓ FAQ

**Does the agent need vision?** For the contact-sheet and exact-frame review, yes — use an image-capable model or review the sheet yourself. Everything numeric works without vision.

**Can I use it for English or LTR ads?** Yes. The pipeline is language-agnostic; the template visual system and typography gates are Persian-first and need the adjustments above.

**Can I skip the gates?** You can edit anything in your clone — but the "same quality" promise lives in those gates. Shipping on a failed gate is explicitly an anti-pattern.

**Why "Forge"?** Because it doesn't just generate — it shapes raw material through heat and pressure (checks, gates, measurements) until it holds.

**Does it need paid APIs?** No. Node, Chrome, FFmpeg, Edge TTS, HyperFrames — all free and local.

## 🤝 Contributing & credits

Issues and PRs that make the pipeline more robust, more portable or more honest are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md) and run `node scripts/verify-skill.mjs` before opening a PR.

**Provenance:** extracted and generalized from the Darukade v3 production build (`references/08-worked-example-darukade-v3.md`). Stack: [HyperFrames](https://github.com/heygen-com/hyperframes) `0.10.85`, GSAP, FFmpeg, `msedge-tts`, [Vazirmatn](https://github.com/rastikerdar/vazirmatn) (SIL OFL 1.1). All code in this repository is MIT-licensed.


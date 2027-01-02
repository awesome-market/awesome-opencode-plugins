# Pixel Gradients

**Flat-colour, field-driven generative gradients — an AI agent skill for Claude Code, Codex and OpenCode.**

[![Works with Claude Code, Codex & OpenCode](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20%7C%20OpenCode-18181b?style=flat-square)](#install)
[![Zero runtime dependencies](https://img.shields.io/badge/runtime-zero%20dependencies-2f6f4f?style=flat-square)](#inside-the-skill)
[![54/54 checks passing](https://img.shields.io/badge/checks-54%2F54%20passing-2f6f4f?style=flat-square)](#verification)

<p align="center">
  <a href="https://alvyn16.github.io/pixel-gradients/skills/pixel-gradients/examples/watch.html">
    <img src="skills/pixel-gradients/examples/poster.png" width="820" alt="Pixel Gradients poster — five plates: Indigo Dusk, Solar Bloom, Orchard Rows, Rose Window and Low Tide, beside a dark notes panel">
  </a>
</p>

<p align="center">
  <strong>Poster</strong> ·
  <a href="https://alvyn16.github.io/pixel-gradients/skills/pixel-gradients/examples/watch.html"><strong>▶ Watch the 24 s MP4</strong></a> ·
  <a href="skills/pixel-gradients/examples/preview.gif">GIF</a> ·
  <a href="https://alvyn16.github.io/pixel-gradients/">Live gallery</a>
</p>

## Install

Pick your agent and run its command (Node 22.20+). Each command installs the skill for that agent only — no clone, no config files, no build step.

### Claude Code

```bash
npx skills add alvyn16/pixel-gradients -g -y -a claude-code
```

### Codex

```bash
npx skills add alvyn16/pixel-gradients -g -y -a codex
```

### OpenCode

```bash
npx skills add alvyn16/pixel-gradients -g -y -a opencode
```

The commands use the open-source [`skills` CLI](https://github.com/vercel-labs/skills). Claude Code installs to `~/.claude/skills/pixel-gradients`; Codex and OpenCode install to `~/.agents/skills/pixel-gradients`.

- **Prefer to choose interactively?** Run `npx skills add alvyn16/pixel-gradients` with no flags.
- **Install into one project only?** `cd` into that project and drop `-g` from your agent's command.

Open a new session in your agent, then invoke it or just ask:

| Agent | Call it explicitly | Or ask naturally |
| --- | --- | --- |
| **Claude Code** | `/pixel-gradients` | “Use the pixel-gradients skill to make a looping poster…” |
| **Codex** | `$pixel-gradients` (or `/skills` to pick it) | “Make a 5-plate pixel gradient gallery…” |
| **OpenCode** | `@pixel-gradients` | “Use pixel-gradients to design a halftone gradient…” |

## See it move

<p align="center">
  <a href="https://alvyn16.github.io/pixel-gradients/skills/pixel-gradients/examples/watch.html">
    <img src="skills/pixel-gradients/examples/preview-readme.gif" width="420" alt="Animated 24-second loop of the five Pixel Gradients plates">
  </a>
</p>

<p align="center">
  <sub>24-second seamless loop · <a href="https://alvyn16.github.io/pixel-gradients/skills/pixel-gradients/examples/watch.html">MP4, 720×870, 24 fps (~0.94 MB)</a> · <a href="skills/pixel-gradients/examples/preview.gif">full GIF, 720×870</a> · <a href="https://alvyn16.github.io/pixel-gradients/">open the live gallery</a></sub>
</p>

## What it does

A **pixel gradient** is not a smooth blend. One scalar field — drifting blobs, travelling waves and static grain — is sampled on a fixed grid and written in flat palette marks. Every plate is quantised by construction, and every loop closes by construction because every motion term is periodic.

The skill teaches an agent the whole method: field maths, palette rules, five mark grammars, motion rules, performance budget, recipes, an avoid-list and QA. It also ships a zero-dependency Canvas 2D engine and five finished plates to learn from.

| # | Plate | Form | Field → mark | Palette | Loop |
| --- | --- | --- | --- | --- | --- |
| 01 | **Indigo Dusk** | `tiles` (30 cols) | colour band per tile | lilac ground · cream → coral → periwinkle → navy (9 stops) | 12 s |
| 02 | **Solar Bloom** | `halftone` (30 cols) | dot radius + colour band | charcoal ground · ember → orange → gold (6 stops) + corner glints | 12 s |
| 03 | **Orchard Rows** | `bars` (26 cols) | capsule width + height | cream paper · orange → aubergine (8 stops) around a clearing | 8 s |
| 04 | **Rose Window** | `pinwheel` (16 cols) | four shard colours per cell | blush ground · blush → rose → aubergine (9 stops) | 12 s |
| 05 | **Low Tide** | `contour` (80 res) | contour stroke weight + band | bone ground · sage → pine (6 stops), pooling tide pools | 24 s |

The plate loops (12 / 12 / 8 / 12 / 24 s) all divide a 24 s master loop, so the live gallery, MP4 and GIF all wrap cleanly.

## Try a prompt

```text
Use the pixel-gradients skill to create a new 3-plate gallery called "Night Orchard":
- tiles / 28 cols / midnight ground / mint → cream → amber ramp
- halftone / 26 cols / charcoal ground / ember → gold, with corner glints
- contour / 72 res / bone ground / moss → pine, with tide pools

Give each plate its own loop, quote one palette, verify the loop seams, and capture a poster.
```

## Other ways to install

**Manual copy** — clone the repo and put the `skills/pixel-gradients/` folder where your agent looks for skills:

```bash
git clone https://github.com/alvyn16/pixel-gradients.git
```

| Agent | Personal folder | Project folder |
| --- | --- | --- |
| **Claude Code** | `~/.claude/skills/pixel-gradients/` | `.claude/skills/pixel-gradients/` |
| **Codex** | `~/.agents/skills/pixel-gradients/` | `.agents/skills/pixel-gradients/` |
| **OpenCode** | `~/.config/opencode/skills/pixel-gradients/` (or `~/.agents/skills/`) | `.opencode/skills/pixel-gradients/` (or `.agents/skills/`) |

Just cloning and opening this repo in any of the three agents also works: `.agents/skills/pixel-gradients`, `.claude/skills/pixel-gradients` and `.opencode/skills/pixel-gradients` are symlinks to the canonical `skills/pixel-gradients/` folder.

## Inside the skill

```text
skills/pixel-gradients/
├── SKILL.md                     what your agent loads: rules, field maths, recipes, QA
├── README.md                    human guide: API, gallery, verification, design notes
├── engine/pixel-gradients.js    zero-dependency Canvas 2D engine (UMD)
├── examples/
│   ├── index.html               live five-plate gallery (no build step)
│   ├── watch.html               standalone looping MP4 player (GitHub Pages)
│   ├── examples.js              the five plates as plain config objects
│   ├── gallery.css / gallery.js layout, shared 30 fps clock, controls
│   ├── poster.png               1440×1741 poster still
│   ├── preview.mp4              720×870 · 24 fps · 24 s seamless loop
│   ├── preview.gif              720×870 · 10 fps · 24 s loop
│   └── preview-readme.gif       420×508 lightweight loop for this page
└── scripts/
    ├── verify.mjs               54-check headless Chromium suite
    ├── capture.mjs              poster / MP4 / GIF capture
    └── lib/cdp.mjs              tiny CDP driver (Node 22+ built-ins)
```

Read the full [skill guide](skills/pixel-gradients/README.md), the agent-facing [SKILL.md](skills/pixel-gradients/SKILL.md), or jump into the [live gallery source](skills/pixel-gradients/examples/index.html).

## Verification

- **54/54 checks pass** in headless Chromium (`node skills/pixel-gradients/scripts/verify.mjs`): package/frontmatter, all five forms once each, distinct palettes with 6+ stops, live clock, pause/resume, per-plate seam checks, palette coverage, responsive 1440 / 900 / 390 layouts, reduced-motion override, engine defaults and zero console errors.
- **Seamless previews:** plate periods 12 / 12 / 8 / 12 / 24 s divide the 24 s capture loop, so the MP4 and GIF wrap like each live canvas does.
- **Zero runtime dependencies:** no libraries, no web fonts, no network calls, no build step.

Run it yourself from the repo root:

```bash
node skills/pixel-gradients/scripts/verify.mjs

# Regenerate the poster and looping previews (needs ffmpeg)
node skills/pixel-gradients/scripts/capture.mjs \
  --poster skills/pixel-gradients/examples/poster.png \
  --video skills/pixel-gradients/examples/preview.mp4 \
  --gif skills/pixel-gradients/examples/preview.gif \
  --readme-gif skills/pixel-gradients/examples/preview-readme.gif
```

---

<p align="center"><sub>Canvas 2D · no frames, no libraries, no build step.</sub></p>

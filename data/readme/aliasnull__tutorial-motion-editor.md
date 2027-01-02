# Tutorial Motion Editor — standalone skill

**Author:** AliasNull · Skill metadata only — never rendered into videos, stills or posters.

**Blog:** https://aliasnull.blogspot.com

Edit vertical mobile screen recordings (tutorials) into **1920×1080, 30 fps** videos where the untouched recording sits
inside a premium phone mockup that stays the hero and changes position between beats, surrounded by original themed
motion graphics, Hinglish captions, original BGM and synced SFX. Built for **any length** (1 minute → 20+ minutes),
single file or multiple parts, recording audio or separate voiceover.

This folder is a complete package: engine + 10 themes + animation packs + BGM moods + SFX packs + fonts + bundled
three.js + desktop/Android GPU setup + ingest/transcription + chunked resumable renderer + example project.

## Quick start
Agent instructions live in **`SKILL.md`** (read it first; it defines the 6 STOP gates and rules). User-facing flow:
1. **Setup once** — `node tools/setup.mjs` (desktop or Android/Termux; verifies real GPU/WebGL2; yt-dlp is NOT installed
   here — only on demand when YouTube references are given).
2. **Give inputs** — recording(s), optional voiceover, topic/brand, optional reference links, caption language
   (Hinglish / Hindi / English / other — matched to the voice; or **No captions** to skip).
3. **Approve style** — one of 10 theme presets or a custom brief/reference; animation pack; BGM mood; SFX pack;
   optional HUD extras (top-left eyebrow, step pills, numbered rail — off by default).
4. **Approve plan & captions** → **QA stills** → **final MP4** in your own project folder.

## Skill map
```
SKILL.md            rules + 6 STOP gates + checklists
guide/             workflow.md · plan.md · themes.md · audio.md · longform.md · kit.md
kit/               player.html · engine.js · style.css · three/ (bundled three.js 0.187) · custom/ (user additions)
themes/            10 presets (cobalt-pop … warm-retro) + index.json
audio/             presets.json (5 BGM moods, 4 SFX packs)
fonts/             OFL fonts (WOFF2): Bricolage, Inter, JetBrains Mono, Space Grotesk, Fraunces, Syne, Manrope, Space Mono, Unbounded + Noto Sans Devanagari fallback
tools/             setup.mjs · new-project.mjs · ingest.mjs · transcribe.py · audio.mjs · render.mjs · reference.mjs · kit-add.mjs
tools/lib/         platform/chrome/GPU helpers · theme resolver · CDP worker · utilities
examples/antigem-quick-setup/   read-only reference project (plan.js, project.json, theme.json)
```
Every video lives in an **external project folder** (`project.json`, `theme.json`, `plan.js`, `assets/`, `stills/`,
`cache/`, `<slug>_final.mp4`). Production files are never written inside the skill (only `kit/custom/` via
`tools/kit-add.mjs`).

## Design
- **Recording = hero.** Portrait recording uncropped & unstretched inside the device (aspect computed from `source`),
  bright continuous rim + thick matte bezel + side keys, scene scale 1.0–1.03 (≈ 868–886 px tall on 1080p).
- **Motion-graphics engine.** `plan.js` declares scenes/blocks/overlays; `engine.js` builds DOM + CSS-variable themed
  components and animates everything deterministically from time `t` (no CSS transitions), with a **three.js WebGL
  shader stage** rendering the animated gradient/glow background.
- **Components:** headline, lede, listCard, miniGrid, banner, compare, loupe (with 2× zoom styling), promptCard (typing),
  selector, checklist, stat, actionCard, chips, stickers, hotspots, wires, floating labels, confetti.
- **Themes:** tokens (colors, bg pattern, fonts, shape, phone material) → 10 presets + custom overrides, extendable and
  saveable to the kit. **Animation packs:** playful / smooth / snappy.
- **Audio:** original code-synthesized BGM (5 preset moods or custom/uploaded track) with voice-keyed sidechain ducking,
  original code-synthesized SFX packs auto-synced from plan timings, voice normalization and separate-voiceover fitting
  to recording length. Final ≈ −16 to −17 LUFS, TP ≈ −1 dBFS.
- **Renderer:** headless Chromium (desktop or Termux with Vulkan/GLES GPU selection), CDP screenshots at 1920×1080,
  60 s time-chunk encoding (`cache/chunks/`) with resume, final H.264 + AAC MP4 in the project folder.

## Environment variables
`CHROME`, `FFMPEG`, `FFPROBE` override binaries; `TME_BACKEND=vulkan|gles|metal|d3d11` forces a backend for diagnosis;
`TME_ALLOW_SOFTWARE=1` allows a software renderer for diagnostics only (never for production); `TME_WORKERS=N` sets the
render worker count (default auto: 1–3 on Termux from free RAM/cores, 1–4 on desktop).

## Example project
`examples/antigem-quick-setup/` is the reference implementation (Antigem quick setup tutorial, 1:49, COBALT POP). It is
read-only; copy `plan.js`/`theme.json` style as a starting point for new videos made in external folders.

## License
**AliasNull Non-Commercial Skill License (ANCSL) 1.0** — see [`LICENSE`](LICENSE).

- ✅ Free to use, copy, modify, publish and redistribute the skill for non-commercial purposes.
- ✅ Videos you edit/render with this skill are **your own output** — monetize them however you like (ads, sponsorships, client work, etc.). This license does not restrict your edited videos.
- ❌ The **skill itself** (or a modified copy) may NOT be monetized: no selling, no paywalls, no paid membership/subscription communities, no pay-per-download (PPD) links, no URL shorteners/ad-gateways, no paid bundles where access to the skill is a selling point.
- Free redistribution must include `LICENSE` and credit to **AliasNull**.
- Commercial licensing of the skill itself: contact via https://aliasnull.blogspot.com

© 2026 AliasNull · https://aliasnull.blogspot.com

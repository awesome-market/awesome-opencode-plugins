# BeyondSilence

BeyondSilence is a React + TypeScript web app for people communicating between Indian Sign Language (ISL) and spoken Indian languages, and for hearing people learning ISL. It offers complete everyday conversations spoken by natural voices in six languages, a speech lab, a structured ISL course, a 3D avatar that shows draft ISL glosses on every page, and a text-first emergency board.

It is a research prototype: translations are machine drafts, ISL glosses and avatar poses are unreviewed, and live sign recognition needs a model export that is not in this repository. See [Known limitations](#known-limitations).

## Features

| Route | What it does |
|---|---|
| `/` | Home, live service status, language switcher |
| `/conversations` | 12 multi-turn daily-life dialogues (café, bus, clinic, emergency, campus…) in 6 languages; whole-conversation playback with two voices, slow mode, English source toggle, per-turn ISL draft gloss |
| `/realtime` | **Sign to speech**: record one sign; the trained 400-sign GRU (server-side MediaPipe extraction, same as training) returns top-5; accepted results are translated and spoken in the chosen language; signs can be chained into a sentence |
| `/speak` | **Speech to sign**: record → Sarvam speech-to-text → editable transcript → translation → speech → draft ISL gloss |
| `/learn` | 7 modules, 13 lessons, quizzes with feedback, progress saved in the browser |
| `/emergency` | 16 large-text phrases + 112/108/100/101; works without network, camera or microphone |
| `/community` | Community hub: posts and replies in six categories, report-to-hide moderation, trusted Deaf organisations, sign of the day, sign-correction drafts |
| `/about` → `/avatar`, `/research`, `/animations` | Project background, avatar facts, model evidence, 400-class animation registry (footer links) |
| `/live-recognition`, `/demo`, `/mode1`, `/mode2`, `/text-demo`, `/learn/classic`, `/emergency/camera` | Older duplicate prototypes; now redirect to their replacements |

The **avatar widget** is present on every page (docked panel on wide screens, bottom sheet on phones). **Signs** tab: steps through the gloss of whatever is playing (brows and head for yes/no, WH-questions and negation) and shows the sentence translated into your language. **Ask me** tab: a multilingual assistant (Sarvam `sarvam-105b`, grounded in this site's real pages) that answers questions and opens the right page, plus *Translate & sign* for any typed sentence. On camera pages it only shows accepted live-model results.

**Languages:** English `en-IN`, Hindi `hi-IN`, Tamil `ta-IN`, Kannada `kn-IN`, Marathi `mr-IN`, Telugu `te-IN` — interface, conversations, curriculum and voices.

## Architecture

```
Browser (React, Vite)                 Backend (Node, server/)               Providers / services
─────────────────────                 ───────────────────────               ────────────────────
i18n catalogs, content JSON  ──/api──▶ /api/speech/tts  ─┐                  Sarvam Bulbul v3 (TTS)
shared audio player                    /api/speech/stt  ─┼─ SARVAM_API_KEY ▶ Sarvam Saaras v3 (STT)
avatar store + 3D widget               /api/translate   ─┘  (server only)   Sarvam Mayura v1 (MT)
ISL gloss planner                      /api/health
                                       /api/recognition/* ── token ───────▶ Python recognition service
                                                                            (training/recognition_service)
```

- Provider keys live only in the backend; the browser talks to `/api`. Requests are validated, rate-limited (per minute and per day), time-limited, and TTS/MT results are cached in `server/.cache/` (git-ignored). No audio is stored.
- Content: `src/content/` (conversations, ISL drafts, curriculum) and `src/i18n/messages/` (UI). See [src/content/README.md](src/content/README.md).
- Backend details: [server/README.md](server/README.md). Recognition service: [training/recognition_service/README.md](training/recognition_service/README.md). Diagrams: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Setup

Requires Node 22+.

```bash
npm install
cp .env.example .env        # set SARVAM_API_KEY (server-only; never use a VITE_ prefix for secrets)
npm run dev:full            # backend on 127.0.0.1:8787 + app on http://localhost:5173
npm run recognition         # optional: trained sign model on 127.0.0.1:8765 (needs RECOG_* paths in .env)
```

Checks:

```bash
npm test                    # Vitest (frontend, content and catalog tests)
npm run test:server         # backend contract tests (fake provider, no network)
npm run lint
npx tsc -b
npx vite build --outDir .tmp/production-build   # isolated build; do not overwrite dist/
python -m pytest -q training/tests              # Python preparation utilities
```

Production: `STATIC_DIR=.tmp/production-build ALLOWED_ORIGINS=https://your-domain node server/index.mjs` serves app and API from one origin. Translation regeneration and the speech round-trip check are described in [docs/DEMO_GUIDE.md](docs/DEMO_GUIDE.md).

## Model contract

Selected recognizer: GRU (linear projection, 2-layer bidirectional GRU, mean/max pooling, 400-class head), input `float32 [1,192,64,2]`, class map SHA-256 `13065B161C66D56213EDAEA4F77C84DF46EACB5D173E109D627191E6C212B806`. The export (`model.pt`, `class_map.csv`, `export_manifest.json`) is not in this repository; a hash-verified copy exists outside it on the development machine. Inference is still blocked: the pinned `sl-hwgat` preprocessing code and a PyTorch runtime are missing locally, and browser/Python landmark parity is unverified, so `/live-recognition` keeps capture disabled. `/realtime` has no trained model and labels its rule-based guesses as `HEURISTIC DEMO`. See [docs/RECOGNITION_DIAGNOSIS.md](docs/RECOGNITION_DIAGNOSIS.md). It is an isolated-sign classifier, not a sentence translator. See [docs/MODEL_CARD.md](docs/MODEL_CARD.md) and [docs/MODEL_INTERFACE.md](docs/MODEL_INTERFACE.md).

## Known limitations

- **Translations** (UI, conversations, curriculum) are Sarvam Mayura machine translations, not native-speaker reviewed; 2–7 UI strings per language remain in English.
- **ISL glosses** for the 86 conversation turns are developer drafts following published ISL grammar descriptions; not reviewed by a Deaf ISL signer. Free-text glosses come from a rule-based planner that shows unknown words as "not in vocabulary".
- **3D avatar** is a procedural articulated figure built in code (no licensed rigged character or Blender asset exists in the repo). It uses 21 hand-authored demo poses carried over from the 2D prototype; none is verified ISL. **0 of 400** model classes have a released animation.
- **Live recognition** runs locally (`npm run recognition`, see [training/recognition_service/README.md](training/recognition_service/README.md)) but has not yet been tried with real signers; its acceptance threshold (0.713) is borrowed from an earlier model and not recalibrated. It recognises single isolated signs only.
- **Community hub** stores posts on the server in `server/.data/` (git-ignored); moderation is report-to-hide with no assigned human moderator yet.
- **Assistant** answers are AI-generated (Sarvam) and can be wrong.
- STT has been verified with synthetic TTS audio in all six languages, not yet with real microphone recordings across languages.

## Privacy, security and assets

- Audio/text go to Sarvam only when the user presses play, record or translate; BeyondSilence stores none of it. Learning progress and community drafts stay in `localStorage`.
- `.env`, `.tmp/`, `dist/`, model weights and datasets are git-ignored. CI runs lint, tests, build, `npm audit` and a gitleaks secret scan ([.github/workflows/ci.yml](.github/workflows/ci.yml)).
- Asset and dataset rights: [docs/ASSET_LICENSE_INVENTORY.md](docs/ASSET_LICENSE_INVENTORY.md), [docs/DATA_SHEET.md](docs/DATA_SHEET.md).

## Roadmap and contributing

Open work is tracked in [GitHub issues](https://github.com/Alyssa-286/Beyond-Silence-/issues) — accessibility review (#1) and reviewed sign corrections/provenance (#2) — plus: restore model inference, a rights-cleared reviewed animation library, native-speaker review of all six languages, real-microphone STT testing, and deployment hardening. See [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md).

Not a substitute for a qualified ISL interpreter or emergency services.

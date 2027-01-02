# OpenCode Agent Monitor (OCAM)

**Live visibility for every OpenCode agent, across every project.**

[![npm version](https://img.shields.io/npm/v/@wiseprogress/opencode-agent-monitor.svg)](https://www.npmjs.com/package/@wiseprogress/opencode-agent-monitor)
[![npm downloads](https://img.shields.io/npm/dm/@wiseprogress/opencode-agent-monitor.svg)](https://www.npmjs.com/package/@wiseprogress/opencode-agent-monitor)
[![MIT license](https://img.shields.io/npm/l/@wiseprogress/opencode-agent-monitor.svg)](LICENSE)
[![Node 24+](https://img.shields.io/badge/node-%3E%3D24-339933?logo=node.js&logoColor=white)](https://nodejs.org)
[![GitHub stars](https://img.shields.io/github/stars/WProgress/opencode-agent-monitor?style=social)](https://github.com/WProgress/opencode-agent-monitor/stargazers)

![OpenCode Agent Monitor showing the clean isometric 3D studio office](docs/office3d-initial.png)

OCAM is an unofficial, local-first dashboard for **OpenCode**. It reads your
local OpenCode database and turns agent sessions into a live view of who is
working at a desk, who is outside the office, and what they are doing.

No cloud account. No telemetry. No writes to the OpenCode database.

> Unofficial community tool. Not affiliated with the OpenCode project.

## Why OCAM

- **See the whole team at once** — who is working at a desk and who is outside
  the office.
- **Know who leads** — the coordinating agent and the technical lead each get a
  private glass office; the rest work at eight open desks.
- **Switch between projects** — one dashboard for every OpenCode project in your
  local database.
- **Understand what is happening now** — current task, elapsed time, todo
  progress, and live updates over Server-Sent Events.
- **Stay local** — the database is opened read-only, and no data leaves your
  machine.
- **Edit safely when needed** — optional agent-file editing on loopback only.

## Quick start

### Requirements

- **Node.js 24 or newer**
- **OpenCode**, with the project opened at least once so its sessions exist in
  the local database

### Install

```powershell
npm install --global @wiseprogress/opencode-agent-monitor
```

Run it from the project you want to monitor:

```powershell
cd C:\path\to\your-project
ocam
```

Then open <http://127.0.0.1:4420>.

On macOS or Linux:

```bash
npm install --global @wiseprogress/opencode-agent-monitor
cd ~/code/your-project
ocam
```

Or run it without a global install:

```bash
npx @wiseprogress/opencode-agent-monitor
```

To choose the project explicitly, or use another port:

```powershell
ocam "D:\SourceCode\Personal\BillingAgent" --port=4421
```

## Views

### 3D Office — default

A clean isometric studio: warm oak floor, greige walls, one sage accent and
stylised human agents. The room is the same for 0, 1, 7, 10 or 30 agents on a
fixed 1200×1000 near-square plan: two private glass offices along the back wall,
eight open desks in one centred block, a left-hand corridor from the main door, a
daylight window, one whiteboard, a wall clock, rugs and at most two small
plants. There is no dynamic studio, team, floor or wing sizing, and no
decorative clutter beyond this lean prop set. Decor is never occupied, and
nothing but a desk ever holds an agent.

The whiteboard shows the **current project’s name** from the page data rather
than a hard-coded label, so switching projects or reloading updates it. The wall
clock shows **real local time** with hour and minute hands: a lightweight
DOM/SVG overlay mapped onto the projected clock face and refreshed at local
minute boundaries. A minute tick causes **zero WebGL renders** — it updates the
overlay only and never asks the renderer for a frame. The timer pauses while the
tab is hidden and is cleared on unload.

The room has exactly **10 reserved stations**: the **CEO office** and the **CTO
office**, each a private glass room with its own door and one desk, plus eight
open desks (`desk-1` … `desk-8`) in a single block. Station ids are reserved, so
the room, floor, walls, desks and decor stay constant whatever the roster.

Assignment is deterministic per agent identity, not arrival order. The
coordinating agent (or an agent identified as CEO, chief executive, founder or
owner) takes the CEO office; an agent identified as CTO, technical director,
tech director, head of engineering or VP engineering takes the CTO office. If
either role is absent, that office stays empty. Everyone else maps
deterministically to one of the eight open desks with stable collision probing,
so for a given roster and role state the same agent keeps the same desk across
reconnects, reloads and reordered rosters. A fresh assignment can move a
collision-probed agent when a different agent is removed, because the freed slot
changes the probe order; the live client keeps already-seated agents sticky
while it runs. Above ten agents the extras get **no desk**: they are never
seated or inside, the agent list says **No desk available**, and the outside
strip marks them **No desk**.

A new agent arrives over Server-Sent Events and walks from the main entrance to
its reserved station, passing through its own office door for a private office.
There is no page reload and no scene rebuild, and already-seated agents do not
re-walk. When the task ends the agent stands, walks back out the same way and
disappears. Idle agents are never inside the office or on any prop: the compact
**Outside** strip carries a count badge and, when expanded, a name chip per idle
agent (collapsed by default). The strip’s visible summary label is “Outside”; its
title tooltip and the legend keep the full phrase **Outside the office**. It is
docked in screen space outside the projected slab, preferring the door’s outward
normal when that is visible and otherwise taking the nearest slab edge. The chip
sits outside the floor and is never placed over a desk, while a short dashed
connector arrow is allowed to cross the room to reach the door; the strip
re-docks as the camera moves. Overflow agents appear there too, marked **No
desk**. The agent list below shows everyone with their model. Agents never walk
to another agent’s desk, nothing appears in a speech bubble, and there is no
reporting-line overlay.

An occupied desk shows the agent seated, a warm monitor, a glowing lamp and a
soft, static activity halo; an empty desk has the chair tucked in, the monitor
dark and the lamp off. Hover, keyboard-focus or tap a desk for its detail panel:
name, model, task, status and elapsed time. Nameplates are legible at a glance
and show the agent’s name only — never a model or role — and appear only on an
occupied desk. Live changes arrive over Server-Sent Events; the toolbar controls
zoom, reset, fullscreen and view style.

#### View styles

The labelled **View** selector in the toolbar switches the camera and floor. It
never reloads the page, refetches data or rebuilds the scene:

- **Isometric 45°** (default) — wood planks parallel to the walls, desks aligned
  to the room grid, symmetric framing.
- **Isometric 30°** — the same room seen from a 30° azimuth.
- **Terrazzo 45°** — a large tiled stone floor with no strong direction.
- **Cutaway** — a straight front-on view with planks running horizontally on
  screen.

The selection is stored in `localStorage` under `ocam.office.viewStyle` and
restored on the next visit; a missing, invalid or blocked value falls back to
Isometric 45°. Switching also resets azimuth, elevation, zoom and pan to that
style’s default framing. A switch draws exactly one frame, then the scene
returns to zero frames while it is idle.

Free rotation keeps the whole diorama in frame. Each refit covers the full
content with a 3 % per-side safety margin, so margins and clipping hold at every
angle and Cutaway yaw stays within ±20°. The near-square 1200×1000 plan is
centred, so the default Isometric 45° view fills about 0.89 of the width on a
1440-wide card and the room stays balanced as it turns. The 0.60 width-fill
floor is not a guarantee at every angle: it holds at low and diagonal elevations
up to roughly 50°, but side-on at azimuth 90°/270° it drops below 0.60 from about
32–45° of elevation because the room depth projects tall. At the 55° elevation
limit the full-content fit is about 0.46–0.55 at 1440/1280/1024 wide — the room
is always fitted in full and never clipped, just smaller.

#### Gestures and camera

- **Left-drag** rotates. Azimuth is free through 360° and elevation is clamped
  to 15–55°.
- **Right-drag or Shift-drag** pans; the **wheel** zooms.
- **Touch:** one finger rotates; two fingers pan and pinch-zoom.
- **Tap** a desk (a tap, not a drag) to open its detail panel; a drag never
  opens or closes the panel.
- **Arrow keys** rotate; **Home** or the toolbar Reset restores the style’s
  default azimuth, elevation, zoom and pan.
- **Cutaway** is limited to ±20° yaw because its geometry assumes a frontal
  view; the other three styles rotate freely.

A short visible gesture hint sits in the corner of the canvas (with a mobile
variant on small screens), and the canvas accessible label describes the same
drag, pan, wheel and keyboard use; the legend reminds you to hover or focus a
desk for details.

On a phone (760 px wide or less) the scene canvas is about 200 px tall at 390 px
wide, and the room fills about 0.84–0.88 of the card width and most of its
height. Office labels and desk plaques are hidden there — the agent list still
names the CEO/CTO office — the summary row wraps without a stranded separator,
and the short gesture hint switches to its touch wording.

Rendering is on demand: rotating renders only while the pointer or key is
moving, then returns to zero frames, and there is no inertia. Zero frames are
drawn while nothing moves, and a style switch draws one frame. The renderer caps
the device-pixel ratio at 1.5, uses no shadow maps, draws nothing while the tab
is hidden, and disposes fully on page unload. With `prefers-reduced-motion`
agents appear and disappear without walking. If WebGL cannot start, or
JavaScript is off, a readable fallback points to the Desks view while the static
agent list stays available.

`/demo` is a clearly labelled simulated seven-agent loop — empty, partial, all
seven working, then everyone leaves, and the loop repeats. It plays the same
enter/exit transitions and never supplies data to the live dashboard at `/`.

### Desks

The original office view. Every agent gets a desk: typing when working, asleep
when not. Each card carries its last task and how long ago it was active.

![Working and sleeping agents updating live](docs/working-sleeping.gif)

*Working agents type, sleeping agents show `zzz`, and status changes arrive
without refreshing the page.*

### All projects

One card per OpenCode project, with working and sleeping counts, a status bar,
and the agents that are active right now. The view refreshes every five seconds
and links directly into each project’s 3D office. OpenCode’s synthetic global
project is skipped.

## Project switching

The **Project** selector in the header lists every project in the OpenCode
database. The selection is carried in `?project=<project-id>`, so links, edits
and live updates stay on the same project.

Each project reads agents from its own `<worktree>/.opencode/agents` folder. The
project passed on the command line may override this with `--agents`.

## How “working” is decided

The database stores, per session, when it became busy and when it went idle.

| Condition | Desk |
|---|---|
| `time_busy > time_idle` and activity within the stale window (15 min) | Working |
| Idle marker is newer than the busy marker | Sleeping |
| Busy, but nothing has updated for more than 15 minutes | Sleeping (stale) |
| Agent’s own session is idle but a child session is working | Working — coordinating |
| Agent has no sessions in this project | Sleeping — no task yet |

The freshness check uses the latest session update, not the start of the busy
period, so a long build or test run stays marked as working.

Task text comes from the session title. For a generic title such as
`Main Session (Build Agent)`, the in-progress todo step is used instead.

## Safety and privacy

- The OpenCode database is opened **read-only**.
- The dashboard never starts, stops or messages an agent.
- Agent editing is available only on loopback (`127.0.0.1`, `localhost`, `::1`)
  and can be disabled with `--read-only`.
- Forms use a per-process CSRF token; cross-origin submissions are rejected.
- Agent edits preserve nested frontmatter, create a backup, and refuse stale
  writes.
- No analytics, telemetry or external requests are made by the dashboard.

## Compatibility and limitations

- **Node.js 24+** is required because the app uses `node:sqlite`.
- Intended for **local, single-user** use. There is no authentication layer for
  network hosting; do not expose it on a public interface.
- Agents are discovered from the project’s `.opencode/agents` directory. OpenCode’s
  built-in **Build** agent appears only when `build.md` exists or the project has
  at least one Build session; it is never invented for projects that do not use it.
- Sessions, tasks and todos come from the same user profile’s OpenCode database.
  Set `MONITOR_DB` or `--db` to use another database.
- Development and testing are primarily on Windows; macOS and Linux use the
  same commands and Node APIs.
- The view is an unofficial interpretation of OpenCode state. OpenCode schema
  changes are handled defensively, but future versions may need updates.

## CLI options

```text
ocam [project-path] [--port=4420] [--stale-minutes=15] [--refresh-ms=2000] [--read-only]
```

| Flag | Environment variable | Default |
|---|---|---|
| project path (positional) | `MONITOR_PROJECT` | current folder |
| `--project=<path>` | `MONITOR_PROJECT` | same as above |
| `--db=<path>` | `MONITOR_DB` | `~/.local/share/opencode/opencode.db` |
| `--port=<number>` | `MONITOR_PORT` | `4420` |
| `--host=<address>` | `MONITOR_HOST` | `127.0.0.1` |
| `--stale-minutes=<n>` | `MONITOR_STALE_MINUTES` | `15` |
| `--refresh-ms=<n>` | `MONITOR_REFRESH_MS` | `2000` |
| `--agents=<dir>` | `MONITOR_AGENTS_DIR` | `<project>/.opencode/agents` |
| `--read-only` | `MONITOR_READ_ONLY` | off |

Paths may start with `~` to mean your home directory.

## Development

```bash
git clone https://github.com/WProgress/opencode-agent-monitor.git
cd opencode-agent-monitor
npm install
npm test
```

Run from source:

```bash
npm start
```

Build the published CLI bundle:

```bash
npm run build
```

The server bundle and the content-hashed Three.js client are written to
`dist/`; both are what npm installs. `npm start` rebuilds the client bundle via
`prestart`, and the source runs directly on Node 24 without a build step for the
server.

### Endpoints

- `GET /` — the default 3D Office view. Add `?view=desks` or `?view=projects`;
  add `?project=<id>` to open another project. Legacy `?view=org`, `?view=mindmap`
  and `?view=interactive` all open the 3D office.
- `GET /api/state` — the current project snapshot as JSON (`?project=<id>` for
  another project).
- `GET /api/projects` — totals and per-project summaries for All projects.
- `GET /events` — Server-Sent Events stream for the selected project
  (`?project=<id>`).
- `GET /health` — database, desk and editing status for scripts.
- `GET /agents/new` and `GET /agents/<id>/edit` — agent editor pages.
- `POST /agents` and `POST /agents/<id>` — create and save agents.

## Testing

```bash
npm test
```

The suite (135 tests) covers project resolution, project switching, the
all-projects overview, busy/idle/stale transitions, archived sessions and
projects, parent roll-up, todo progress, visitor desks, roster parsing,
configuration precedence, agent-file parsing and patching, editing routes, CSRF
and loopback write gating, the fixed 10-station office room on its 1200×1000
near-square plan (constant for every roster) and its lean prop set (one
whiteboard, one clock, one daylight window, two plants, two rugs), the
clean-room prop inventory that keeps removed decor variants out of the client,
the whiteboard’s live project name (renamed from page data without geometry
rebuild), the DOM-only wall clock on real local time (minute-aligned ticks,
including the next-boundary delay, with zero WebGL renders per tick),
deterministic role-aware station assignment and overflow, live add and remove
walks, walk routes and walk scheduling, the outside-office strip, its
screen-space dock and desk states, desk anchors, overlay nameplates, the mobile
clamp, scene/card fill, hidden room labels and desk plaques with the wrapping
summary row that drops its separators, free orbit with fit and clamps (including
Cutaway’s ±20° yaw) and the maximal-fit rotation audit with its honest
steep-angle side-on shortfalls, the four view styles (config, framing and
margins, stored persistence and one-render switching), the cutaway architecture,
the demo loop, the hashed client asset and CSP, duration formatting, HTML
escaping, schema degradation, the no-JavaScript fallback, and the CLI.

## Contributing

Issues and pull requests are welcome. If OCAM is useful to you, a star helps
other OpenCode users find it.

Before opening a PR:

1. Run `npm test`.
2. Keep changes consistent with the existing server-rendered style.
3. Update the README or tests when behavior changes.

Please avoid posting tokens, database contents or other sensitive information in
public issues.

## License

[MIT](LICENSE) © wiseprogress

OpenCode Agent Monitor is an unofficial community project and is not affiliated
with or endorsed by the OpenCode project.

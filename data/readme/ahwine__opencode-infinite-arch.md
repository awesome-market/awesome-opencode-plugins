# OpenCode Infinite — Arch Linux

A tested, Linux-only setup for running the [OpenCode Infinite](https://gitlab.com/jekooo/opencode-infinite)
recovery engine on Arch-based distributions: **Arch, CachyOS, and EndeavourOS**.

This repository ships:

- the working **Arch Linux method** (Cloudflare WARP → sidecar → OpenCode plugin);
- **`oc`**, a terminal control panel and troubleshooter for the stack;
- the plugin source with a Linux `warp-cli` PATH fix;
- a full setup and troubleshooting guide in [`docs/arch-linux.md`](docs/arch-linux.md).

> **Scope: Arch-based Linux only.** This README replaces the upstream Windows/desktop
> instructions for this repository. Upstream files such as `plugin/install.ps1`,
> `plugin/README.md`, the Electron/Rune app sources and the Windows launchers remain in the
> tree as source/reference only; none of them are part of the supported method below.

## Preview

```text
  ____    ____
 / __ \  / ___|     oc — control panel for the OpenCode Infinite stack
/ / / / | |        warp-svc · warp · infinite
| |_| | | |___
 \____/  \____|

+------------------------------------------------------------------------+
|   OC CONTROL PANEL      warp-svc ON · warp ON · infinite ON            |
|   > ON/OFF all          whole stack in safe order                      |
|     Doctor              read-only health check                         |
|     Lane WARP           force mode=WARP                                |
|     WARP conn           reconnect proxy :40000                         |
|     WARP reg            guarded re-register + reconnect                |
|     Sidecar             respawn :18130/:18131                          |
|     Rotate IP           guarded rotation                               |
|     Session             stop opencode serve --service                  |
|     Quit                                                               |
+------------------------------------------------------------------------+
```

The panel is interactive on a TTY and falls back to a numeric menu otherwise; `oc status`
prints the same stack state non-interactively. Colors are stripped in the preview.

## How the stack works

```text
OpenCode CLI / TUI / server
  └─ plugin: ~/.config/opencode/plugins/opencode-infinite
       └─ infinite-sidecar
            ├─ control API   http://127.0.0.1:18130
            ├─ gate proxy    http://127.0.0.1:18131
            └─ WARP lane     warp-cli → http://127.0.0.1:40000
```

- **OpenCode** loads the plugin from `~/.config/opencode/plugins/opencode-infinite`
  automatically. No `opencode.jsonc` edits are needed.
- **`infinite-sidecar`** is the recovery engine. The plugin reports free-tier limits to it,
  and the sidecar rotates the exit IP through the WARP proxy.
- **Cloudflare WARP** is the exit tunnel. The repo's method uses the WARP app (`warp-svc` +
  `warp-cli`) in MASQUE proxy mode on port `40000`.
- **`oc`** starts/stops the components, runs read-only health checks, and performs guarded
  repairs.

## Tested environment

| Component | Version |
|---|---|
| OS | CachyOS x86_64 (Arch-based) |
| OpenCode CLI | `v2.6.7` |
| Plugin | `0.3.0` |
| Rust | `1.100.1` |
| `cloudflare-warp-bin` | `2026.9.3927-1` |
| Node.js / npm | `26.15.0` / `12.2.3` |
| `jq` | `1.8.2` |
| `iproute2` (`ss`) | `7.3.0` |

## Quick start

OpenCode CLI must already be installed and available as `opencode` on `PATH`.

### 1. Install packages

```bash
sudo pacman -S --needed base-devel git curl jq iproute2 nodejs npm rustup
rustup default stable
```

Install the Cloudflare WARP client:

```bash
# CachyOS repository
sudo pacman -S --needed cloudflare-warp-bin

# Arch / EndeavourOS (AUR helper)
paru -S cloudflare-warp-bin
```

Do not install `cloudflare-warp` next to `cloudflare-warp-bin`; they conflict.

Do **not** install `wireproxy` for this method. When `wireproxy` is on `PATH`, the sidecar
prefers its `WARP_DIRECT` tunnel on port `40001` instead of the WARP app on port `40000`.
Check:

```bash
command -v warp-cli   # /usr/bin/warp-cli
command -v wireproxy  # must be empty
```

### 2. Clone this repository

```bash
git clone https://github.com/ahwine/opencode-infinite-arch.git
cd opencode-infinite-arch
```

### 3. Configure WARP

```bash
sudo systemctl enable --now warp-svc

# only registers when no device is present
warp-cli registration show 2>/dev/null | grep -q 'Device ID:' || warp-cli --accept-tos registration new

warp-cli --accept-tos tunnel protocol set MASQUE
warp-cli --accept-tos mode proxy
warp-cli --accept-tos proxy port 40000
warp-cli --accept-tos connect
```

Wait until `warp-cli status` reports `Connected`, then verify the tunnel:

```bash
warp-cli status
warp-cli settings | grep -E 'Mode:|tunnel protocol:'
curl --proxy http://127.0.0.1:40000 -fsS https://www.cloudflare.com/cdn-cgi/trace \
  | grep -E '^(warp|ip|colo)='
```

Expected values: `Connected`, `Mode: WarpProxy on port 40000`, `WARP tunnel protocol: MASQUE`,
and `warp=on`. If registration returns HTTP `429`, wait 15 minutes before retrying.

### 4. Install the plugin, build the sidecar, install `oc`

Run from the repository root:

```bash
PLUGIN_DIR="$HOME/.config/opencode/plugins/opencode-infinite"

mkdir -p "$PLUGIN_DIR"
git archive HEAD plugin | tar -x --strip-components=1 -C "$PLUGIN_DIR"

(cd "$PLUGIN_DIR" && npm install --omit=dev --no-audit --no-fund)
(cd "$PLUGIN_DIR/sidecar" && cargo build --release --locked)

install -Dm755 plugin/linux/oc "$HOME/.local/bin/oc"
command -v oc
```

The sidecar binary is now at
`~/.config/opencode/plugins/opencode-infinite/sidecar/target/release/infinite-sidecar`.

### 5. Start the stack

```bash
oc on all
oc repair lane
oc doctor
opencode
```

- `oc on all` starts `warp-svc` (via `sudo`), configures and connects the WARP proxy on `:40000`,
  and spawns the sidecar with `mode=AUTO`.
- `oc repair lane` pins the lane to `WARP`. Without it, `AUTO` can fall back to public proxies,
  which are unreliable.
- `oc doctor` is read-only. Exit `0` = healthy, `1` = warning, `2` = critical, `3` = usage/unknown.
  Quit any already-running OpenCode server before relaunching `opencode` so the updated plugin and
  sidecar load.
- If `command -v oc` prints nothing, add `$HOME/.local/bin` to `PATH`.

Inside OpenCode, use `/infinite status` or `/infinite new-ip` to check or rotate the exit.

## `oc` control panel

```text
oc                       interactive panel (↑/↓, Enter, q, y, Esc, Ctrl+C)
oc status                full ON/OFF card with WARP and sidecar details
oc doctor [--json]       read-only health check
oc list                  list components: warp-svc, warp, infinite
oc on  <component|all>   start one component or the whole stack
oc off <component|all>   stop one component or the whole stack
oc toggle <component>    flip one component
oc repair lane           force mode=WARP
oc repair warp-conn      reconnect WARP proxy on :40000
oc repair warp-reg       guarded WARP re-register + reconnect
oc repair sidecar        restart the sidecar; refuses if 18130/18131 stay bound
oc repair rotate         one guarded rotation (rotating=false, lane=WARP, live trace warp=on)
oc repair session        stop `opencode serve --service` so the UI can restart cleanly
```

`oc` runs `sudo` directly for `systemctl` actions and never reads or stores the password.
Environment overrides: `OC_SIDECAR_BIN`, `OC_CONTROL_BASE`, `OC_PROXY_PORT`,
`OC_WARP_SVC_UNIT`, `OC_DOCTOR_BURNED_WARN`, `OC_DOCTOR_LOG_WINDOW_MIN`.

## Troubleshooting at a glance

Run `oc doctor` first; it checks `warp-svc`, registration, proxy port `40000`, a live trace
through the proxy, sidecar API/process/ports, lane, rotation state, burned exits, and recent
OpenCode log errors.

| Symptom | Action |
|---|---|
| `warp-svc` inactive | `oc on warp-svc` or `oc on all` |
| Registration missing / invalid | `oc repair warp-reg` (wait 15 min after HTTP `429`) |
| WARP proxy `:40000` down / trace fails | `oc repair warp-conn` |
| Lane `AUTO` + `PROXY`, or frequent 502s | `oc repair lane` |
| Sidecar API down or duplicate process | Check `ss -ltnp \| grep -E ':(18130\|18131)\b'`, then `oc repair sidecar` |
| `rotating=true` stuck | Wait; do not rotate. If WARP trace is healthy and it stays stuck >90 s, `oc repair sidecar` |
| OpenCode retry loop / stuck service | Press `Esc` twice in the TUI, then `oc repair session` if still stuck |
| `burned >= 40` | Stop manual rotations (2–3 max); wait for UTC 00:00 reset or switch free model |

Full explanations, guarded rules, and raw checks are in [`docs/arch-linux.md`](docs/arch-linux.md).

## Why this method

- **System WARP instead of `wireproxy`**: once enabled, `warp-svc` is a normal systemd service
  that survives reboots, and the sidecar already drives `warp-cli` on port `40000`.
- **MASQUE + proxy mode**: matches the sidecar's `warp.rs` fixed port and avoids the legacy
  protocol.
- **Plugin auto-discovery**: the plugin lives in `~/.config/opencode/plugins/`; OpenCode updates
  do not overwrite it and `opencode.jsonc` stays clean.
- **Single sidecar on `18130`/`18131`**: control API and gate proxy stay predictable; `oc`
  refuses to spawn a duplicate.
- **Linux PATH fix**: `warp-cli` is resolved through `PATH`, so `/usr/bin/warp-cli` works
  regardless of working directory.

## Repository layout

```text
docs/arch-linux.md             full Arch setup, command reference, troubleshooting
plugin/linux/oc                Linux control panel and troubleshooter
plugin/sidecar/src/warp.rs     warp-cli PATH resolution fix
plugin/                        OpenCode plugin source
```

## Upstream, changes, and license

This repository is based on [`jekooo/opencode-infinite`](https://gitlab.com/jekooo/opencode-infinite)
(GitLab). It is a standalone GitHub repository, not a GitHub fork, and is not endorsed by the
upstream author.

Changes made here:

- Arch Linux setup and troubleshooting guide (`docs/arch-linux.md`);
- `oc` Linux control panel (`plugin/linux/oc`);
- `warp-cli` PATH lookup fix in the sidecar;
- Arch-only README.

Upstream copyright and license remain in place. The root [`LICENSE`](LICENSE) is GNU GPL v3;
the plugin is GPL-3.0-only. See the upstream repository for the original project and credits.

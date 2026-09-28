# Architecture

## Overview

```text
Windows PC                                   Raspberry Pi
──────────                                   ────────────
simulator shared memory                      rapid-pi (rapid.service)
        │                                      ├─ UDP 9001  v4 telemetry receiver
rapid-telemetry-daemon.exe ──UDP 9001──▶      ├─ HTTP 8000 live API + WebSocket (loopback)
        │                  ──HTTPS 8003──▶    ├─ HTTPS 8003 pairing listener
        └─ optional local .ld                 ├─ recorder → /var/lib/rapid/telemetry
                                              └─ SQLite state (replay watermarks, peers)
                                             rapid-qt-display ◀── reads 127.0.0.1:8000
                                             rapid-setup-server (HTTPS 8002, setup AP only)
```

Everything is C++. The Pi runs Debian 13 (trixie) ARM64; all Pi programs ship in one `.deb`, `rapid`.

## Pi programs and services

Programs are installed in `/usr/lib/rapid/`.

| Service | Program | Runs as | Role |
| --- | --- | --- | --- |
| `rapid` | `rapid-pi` | rapid | Telemetry receiver, live state/API, recorder, pairing listener, optional uploads. |
| `rapid-display` | `rapid-panel` → `rapid-qt-display` | rapid | Qt touchscreen on Xorg `:0`, the framebuffer. Reads the local API only. |
| `rapid-log-status` | `rapid-log-status` | rapid | Watches the journal and serves an activity notice on port 8001. |
| `rapid-firstboot` | `rapid-firstboot` | rapid | Creates the device identity, TLS certificate and activation token on first boot. Owns `/run/rapid`. |
| `rapid-provision` | `rapid-provision` | root | Creates and starts the open `rapid` setup access point in NetworkManager. |
| `rapid-network-mode` | `rapid-network-mode` | root | Switches between Home, Access Point and Off, and falls back from Home to AP. |
| `rapid-setup` | `rapid-setup-server` | rapid | The setup page: owner account, settings, pairing controls, companion download. |
| `rapid-apply` (path-activated) | `rapid-apply` | root | Applies the hostname and orientation, with preview and rollback. |
| `rapid-wifi` (path-activated) | `rapid-wifi` | root | Joins the home Wi-Fi saved on the setup page; lists/edits/removes the saved networks and sets the optional setup-AP password. |
| `rapid-account` (path-activated) | `rapid-account` | root | Sets the `rapid` user's password and SSH keys, then enables SSH. |
| `rapid-owner-reset` (path-activated) | `rapid-owner-reset` | root | The physical panel reset: clears the owner password and reissues the enrollment token (#44). |
| `rapid-display-recovery` | `rapid-display-recovery` | root | Rolls back an orientation preview that was interrupted. Also owns the touch calibration. |

Root helpers never take HTTP input: the setup page drops a request file in `/run/rapid-apply/`, a systemd path unit starts the helper, and the helper writes a result file back.

`rapid-archive` (optional upload server) isn't part of the Pi package.

## Ports

| Port | Protocol | Where | Purpose |
| --- | --- | --- | --- |
| 9001 | UDP | all interfaces | Authenticated v4 telemetry from the companion. |
| 8003 | HTTPS | all interfaces | Pairing (TLS with the device certificate). |
| 8002 | HTTPS | `192.168.1.64` only | Setup page, available in access-point mode. |
| 8000 | HTTP | loopback | Live API (`/api/live`, `/api/v1/status`, `/api/v1/live` WebSocket), `/healthz`, engineering view `/telemetry`. |
| 8001 | HTTP | all interfaces | Journal activity notice for the touchscreen (no raw log text). |

The `/api/v1/live` WebSocket pushes the coalesced display state (`?mode=state`)
at 50 Hz. Each frame carries only the fields that changed since the previous
tick plus a sequence number, so a slow client skips missed ticks without a
backlog and live traffic stays bounded; the Qt panel merges these frames and
falls back to a 200 ms `/api/live` poll when the socket is down. The
engineering view (`?history=`) still receives raw per-sample events.

## Files on the Pi

| Path | Contents |
| --- | --- |
| `/etc/rapid/config.toml` | Runtime configuration (a Debian conffile, kept across upgrades). See [Pi administration](Pi-Administration#configuration). |
| `/etc/rapid/runtime.env` | Optional `RAPID_*` environment overrides. |
| `/var/lib/rapid/` | Runtime database (`rapid.db`), recordings (`telemetry/`), display rotation state. |
| `/var/lib/rapid-setup/` | Device identity, TLS certificate and key, owner account, paired PCs, touch calibration. Mode 0700. |
| `/run/rapid/` | First-boot status, pairing handoffs, network SSID. |
| `/run/rapid-apply/` | Setup request and result files for the privileged helpers. |
| `/run/rapid-network/` | Wi-Fi mode requests from the touchscreen. |
| `/usr/share/rapid/` | Web assets, the bundled Windows companion (`companion/`). |

## Security model

- **Telemetry:** authenticated (HMAC-SHA256, one 256-bit key per paired PC), not encrypted. Replay protection survives restarts. See [Telemetry protocol](Telemetry-Protocol).
- **Pairing:** needs someone at the Pi to open the window and approve a matching code. The companion pins the Pi's certificate. Up to 16 PCs.
- **Setup page:** only on the Pi's own network. Owner password (Argon2id), CSRF tokens, exact `Host`/`Origin` checks; creating the owner also needs the on-screen activation token.
- **SSH:** off in the image (no host keys, no password) until the owner enables device access.
- **Identity:** generated per device on first boot. Nothing secret is baked into the image or package.

## Source layout

| Path | Contents |
| --- | --- |
| `cpp/runtime/` | `rapid-pi`: receiver, recorder, HTTP/WebSocket, v4 decoding. `include/rapid/channels.md` lists the channels. |
| `cpp/pairing/` | Pairing coordinator and crypto (X25519, HKDF, AES-GCM). |
| `cpp/setup/` | Setup server, first-boot, provisioning, apply/wifi/account helpers, display recovery. |
| `cpp/display/` | Qt Quick touchscreen (`Main.qml`) and its model. |
| `cpp/log-status/` | Journal activity monitor. |
| `cpp/archive/` | Optional upload server. |
| `cpp/assets/` | `setup.html`, `telemetry.html`, schemas, images. |
| `companion/` | Windows companion source (`native/`) and build/packaging scripts. |
| `installer/` | WiX source for the MSI. |
| `packaging/` | Debian package recipe, systemd units, default config, package checks. |
| `image/` | Raspberry Pi image profile for `rpi-image-gen`. |
| `display/` | Xorg framebuffer configuration installed by the image. |

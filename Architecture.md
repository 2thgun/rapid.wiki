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

All Pi programs and the Windows companion are C++. The Pi runs Debian 13
(trixie) on ARM64, and everything ships in one Debian package, `rapid`.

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
| `rapid-wifi` (path-activated) | `rapid-wifi` | root | Joins the home Wi-Fi saved on the setup page. |
| `rapid-account` (path-activated) | `rapid-account` | root | Sets the `rapid` user's password and SSH keys, then enables SSH. |
| `rapid-display-recovery` | `rapid-display-recovery` | root | Rolls back an orientation preview that was interrupted. Also owns the touch calibration. |

The privileged helpers never take HTTP input. The setup page writes a request
file to `/run/rapid-apply/`, and a systemd path unit starts the matching
helper. Each helper accepts only its fixed request format and writes a result
file that the setup page reads.

`rapid-archive` is a separate optional server that receives uploaded recordings.
It isn't part of the Pi package.

## Ports

| Port | Protocol | Where | Purpose |
| --- | --- | --- | --- |
| 9001 | UDP | all interfaces | Authenticated v4 telemetry from the companion. |
| 8003 | HTTPS | all interfaces | Pairing (TLS with the device certificate). |
| 8002 | HTTPS | `192.168.1.64` only | Setup page, available in access-point mode. |
| 8000 | HTTP | loopback | Live API (`/api/live`, `/api/v1/status`, `/api/v1/live` WebSocket), `/healthz`, engineering view `/telemetry`. |
| 8001 | HTTP | all interfaces | Journal activity notice for the touchscreen (no raw log text). |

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

- **Telemetry** is authenticated, not encrypted. Each paired PC has its own
  256-bit key, and every packet carries an HMAC-SHA256 tag. Replay protection
  survives restarts. See [Telemetry protocol](Telemetry-Protocol).
- **Pairing** needs the owner's physical presence. Someone has to open the
  pairing window and approve a matching code on the Pi, and the companion pins
  the Pi's certificate fingerprint. Up to 16 PCs can be paired.
- **The setup page** is available only on the Pi's own network. It needs the
  owner password (Argon2id-hashed). Writes need CSRF tokens and an exact
  `Host`/`Origin` match. Creating the first owner also needs the activation
  token shown on the Pi's screen.
- **SSH** is off in the image, with no host keys and no password, until the
  owner sets device access on the setup page.
- Each device generates its own identity on first boot. Nothing secret is baked
  into the image or the package.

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

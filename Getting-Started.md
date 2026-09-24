# Getting started

```text
Simulator ──▶ Windows companion ──Wi-Fi (UDP 9001)──▶ Raspberry Pi
                                                      ├─ touchscreen dashboard
                                                      └─ session recorder (.ld)
```

- **Companion:** one `.exe` in the system tray. When a simulator runs, it sends that simulator's telemetry to the Pi.
- **Pi:** shows live data and records every session for MoTeC i2.
- **Pairing:** you pair each PC once, and the Pi accepts telemetry only from paired PCs.

## What you need

| Item | Notes |
| --- | --- |
| Raspberry Pi 4 Model B | The only board tested so far. |
| 480×320 GPIO touchscreen | PiScreen-compatible (`fb_ili9486`, `piscreen` overlay). |
| Power supply | An official or tested 5 V / 3 A supply. |
| microSD card | Flashing erases it. |
| Windows PC | Runs the simulator and the companion. No admin rights needed. |
| A phone or laptop with Wi-Fi | For setup. |
| MoTeC i2 (optional, free) | Opens the recordings. |

No internet is needed. The PC and the Pi must share a network: your Wi-Fi, or the Pi's own `rapid` network.

## Install

**From a release image (once one is published):**

1. Verify `rapid-pi4.img.xz` against its `.sha256`.
2. In Raspberry Pi Imager: **Use custom**, pick the image, and write it to the card.
3. Insert the card, connect the screen, and power on.
4. Continue with [First-time setup](First-Time-Setup).

Don't clone a configured card for a second Pi. Each Pi creates its own identity on first boot.

**Before the first release:** build the ARM64 package ([Building](Building)) and install it on a Pi already running Debian 13 (trixie) with the touchscreen working ([Pi administration](Pi-Administration#installing-or-upgrading-the-package)).

## Next

[First-time setup](First-Time-Setup) → [Windows companion](Windows-Companion) → [Driving and recording](Driving-and-Recording)

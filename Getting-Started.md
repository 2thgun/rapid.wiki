# Getting started

## How it fits together

```text
Simulator ──shared memory──▶ Windows companion ──Wi-Fi, UDP 9001──▶ Raspberry Pi
                              (rapid-telemetry-daemon.exe)          ├─ touchscreen dashboard
                                                                     └─ session recorder (.ld)
```

- The **Windows companion** is a single `.exe`. It waits in the system tray
  until a supported simulator is running, then reads the simulator's telemetry
  and sends it to the Pi.
- The **Pi** shows the live data on its touchscreen and records every driving
  session. Recordings are MoTeC i2 compatible.
- The Pi and the PC are **paired** once. After that, the Pi accepts telemetry
  only from paired PCs.

## What you need

| Item | Notes |
| --- | --- |
| Raspberry Pi 4 Model B | The only board tested so far. |
| 480×320 GPIO touchscreen | A PiScreen-compatible panel (`fb_ili9486`, `piscreen` overlay). |
| Power supply | An official or otherwise tested 5 V / 3 A Pi supply. |
| microSD card | Flashing erases it. |
| Windows PC | Runs the simulator and the companion. The companion does not need admin rights. |
| A phone or computer with Wi-Fi and a browser | Used once to set up the Pi. |
| MoTeC i2 (optional) | Opens the recordings. It is free from MoTeC. |

The Pi does not need internet access. The PC and the Pi have to be on the same
network. That can be your home Wi-Fi, or the Pi's own access point, which the
PC joins directly.

## Install

### From a release image (planned)

When a release is published, it includes a Raspberry Pi disk image
(`rapid-pi4.img.xz`) and its `.sha256` checksum.

1. Check the image against its checksum.
2. In Raspberry Pi Imager, choose **Use custom**, select the image, and write it
   to the microSD card.
3. Put the card in the Pi, connect the touchscreen, and power it on.
4. Continue with [First-time setup](First-Time-Setup).

Do not copy a configured card to make a second unit. Each Pi creates its own
identity, certificate and keys on first boot.

### Before the first release

No image has been published yet. To run raPId now, build the ARM64 package
yourself and install it on a Pi that already runs Debian 13 (trixie) with the
touchscreen working. See [Building](Building) and
[Pi administration](Pi-Administration#installing-or-upgrading-the-package).

## Next steps

1. [First-time setup](First-Time-Setup): claim the Pi, connect it to Wi-Fi, and
   calibrate the touchscreen.
2. [Windows companion](Windows-Companion): download the companion and pair it with the Pi.
3. [Driving and recording](Driving-and-Recording): drive a session and open the recording.

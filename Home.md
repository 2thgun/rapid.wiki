# raPId

raPId turns a Raspberry Pi with a small touchscreen into a sim-racing
dashboard. A companion program on the Windows PC reads the simulator, sends
live telemetry to the Pi over Wi-Fi, and the Pi shows it on the dashboard and
records every session as MoTeC-compatible `.ld` files.

Supported simulators: Assetto Corsa Competizione (ACC), Assetto Corsa (AC1),
Assetto Corsa EVO (ACE) and iRacing.

> **Status: engineering preview.** No release image has been published yet.
> Version 0.9.9 is the first release planned for the public. Until then these
> pages describe how the software works, and building from source is the only
> way to install it.

## Use raPId

1. [Getting started](Getting-Started): what you need and how the pieces fit.
2. [First-time setup](First-Time-Setup): the setup network and the setup page.
3. [Windows companion](Windows-Companion): download, pair and run it.
4. [Touchscreen](Touchscreen): dashboard pages and the settings menu.
5. [Driving and recording](Driving-and-Recording): each simulator, sessions and MoTeC.
6. [Troubleshooting](Troubleshooting)

## Reference

- [Architecture](Architecture): programs, services, ports and files on the Pi.
- [Telemetry protocol](Telemetry-Protocol): the authenticated v4 wire format and pairing.
- [Pi administration](Pi-Administration): SSH, services, logs, upgrades and backups.

## Develop

- [Building](Building): Linux, Windows companion, ARM64 package and image.
- [Testing](Testing): test suites, the local gate and CI.
- [Releasing](Releasing): versioning, the release workflow and the acceptance checklist.

The source code is at [2thgun/rapid](https://github.com/2thgun/rapid). Its
[changelog](https://github.com/2thgun/rapid/blob/main/CHANGELOG.md) lists user-visible changes, and open work is
tracked in [issues](https://github.com/2thgun/rapid/issues).

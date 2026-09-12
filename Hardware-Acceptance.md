# Packaged Pi and simulator acceptance

This is the sign-off runbook for [#6](https://github.com/2thgun/rapid/issues/6).
It applies to the installed ARM64 preview package built from `7b5e910`, the
configured development Pi, and a paired Windows companion. It is not evidence
for a fresh SD-card image or customer first-boot flow.

Run every section with the exact Pi, power supply, display, Windows account,
companion package and simulator content intended for a presentation. Record the
date, package version, simulator/car/track, result and any failure. A row only
passes after its observable result has been seen; screenshots and synthetic
fixtures do not substitute for a physical run.

## Before starting

- Preserve the Pi's current private keys, configuration and recordings. Do not
  rotate the v4 key or change display/network configuration on a demo day.
- Confirm the Pi is idle before restarting or powering it down. Connect using
  `ssh rapid@rapid`; the packaged binaries live in `/usr/lib/rapid` and data in
  `/var/lib/rapid`.
- Prepare a complete paired companion folder on the target Windows account.
  It must include `rapid-telemetry-daemon.exe`, `START-RAPID.cmd`, `daemon.conf`
  and its matching `telemetry.key`. See [AC1 demo](AC1-Demo-Guide) for its
  validated configuration and recovery steps.
- Close every other supported simulator and companion before each run. The
  companion must run in the same interactive Windows session as the simulator.
- Have MoTeC i2 installed and able to open a known-good `.ld` before attempting
  the simulator passes.

## A. Package reboot and panel

1. While idle, reboot the Pi from its normal remote shell. Do not remove power
   during a recording.
2. Observe the physical display through to the Qt dashboard. It must not remain
   at a login prompt, console overlay, keyring prompt or blank X screen.
3. On the panel, visit Drive, Timing, Vehicle, Tyres and Graphs. Confirm the
   tabs and Wi-Fi menu respond to a finger. Confirm Drive shows the wheel asset.
4. Select Home, then Access Point, then Wi-Fi Off; return to Home or AP through
   the panel so there is a known recovery connection. Check the displayed mode
   after each selection. This check does not prove the future bounded AP fallback.
5. With the machine reachable, record this diagnostic output:

   ```sh
   systemctl is-active rapid rapid-display rapid-log-status rapid-setup rapid-network-mode
   systemctl show rapid rapid-display rapid-log-status rapid-setup \
     -p ActiveState -p NRestarts -p ExecMainStartTimestamp
   curl -fsS http://127.0.0.1:8000/healthz
   curl -fsS http://127.0.0.1:8000/api/live
   ```

Pass only when the four packaged services are `active`, the retained network
worker is active, restart counts are stable, `/healthz` says `runtime: cpp`,
and the panel remains usable after the reboot. If the physical calibration is
wrong, record the screen orientation and the exact missed touch targets; do not
claim it passed based on injected X input.

## B. AC1 / Content Manager drive and export

Follow the complete [AC1 demo guide](AC1-Demo-Guide), including its two-session
rehearsal. The sign-off evidence is:

| Check | Pass condition |
| --- | --- |
| Live transport | During driving, `/api/live` reports `simulator: "AC"`, `schema_version: 4`, `telemetry_fresh: true`, `recording: true` and advancing `samples_received`/`recorded_samples`. Authentication, invalid and replay counters do not increase. |
| Panel correctness | Pedals, steering, RPM, speed and gear respond plausibly to the physical controls and game. Graphs show distinct, vertically stacked pedal/G-force traces; pause/menu makes a gap, and resumed driving adds fresh samples. |
| Session lifecycle | Ending the drive returns the panel to `IDLE` and creates a new finalized bundle. A second AC session produces a separate bundle without changing the key or rebooting. |
| MoTeC | `full-session.ld` and `full-session.ldx` from the finalized bundle open together in MoTeC i2. Controls, steering and lap markers agree with the driven session. |

Do not use wheel-speed display values as a physical correctness criterion until
[#7](https://github.com/2thgun/rapid/issues/7) resolves the rad/s versus km/h
unit mismatch.

## C. ACC drive and export

ACC uses the same native companion and v4 path. It reads ACC's local shared
memory; do not configure Content Manager or ACC's unrelated UDP broadcasting
API for this test.

1. Start the paired companion under the target Windows login.
2. Launch ACC normally under that same login and enter a driving session. The
   companion detects `AC2-Win64-Shipping.exe` or `acc.exe`.
3. Drive long enough to make controls, RPM, speed, steering and G-force change;
   then finish the session normally.
4. Repeat the live transport, panel correctness, session lifecycle and MoTeC
   checks from the AC1 table, with `simulator: "ACC"` as the live-state value.
5. Record the ACC version, car, track, session type and whether the finalized
   bundle opened in MoTeC. Do not generalize one verified combination into an
   assertion about every ACC mode.

## Evidence and outcome

Store screenshots, brief video and non-secret diagnostic excerpts in an ignored
session directory such as `.local/sessions/YYYY-MM-DD-hardware-acceptance/`.
Never commit keys, private configuration, raw recordings or full machine logs.

If any row fails, preserve its relevant PC log and Pi journal while idle, state
which row failed in [#6](https://github.com/2thgun/rapid/issues/6), and leave it
open. Close the issue only after A, B and C pass on physical hardware. Fresh
image provisioning remains separately tracked in [#1](https://github.com/2thgun/rapid/issues/1).

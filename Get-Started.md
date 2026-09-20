# Get started: flash, configure and demo raPId

This guide covers demos on an already configured Pi. The first-time flow (setup
AP, browser enrollment, Wi-Fi/orientation/calibration, companion download and
pairing) and a repeatable image build now exist, but no release image has been
published and the flow has not passed clean-device acceptance, so there is still
no released image to flash. Track the blocker in
[issue #1](https://github.com/2thgun/rapid/issues/1); the full gate is
[v1.0 release acceptance](Release-Acceptance). Sections 1–3 describe the release
flow, not executable setup instructions for the current preview. For a prepared kit, use [Portable Setup](Portable-Setup)
and the simulator instructions below. It covers the current Pi 4 touchscreen kit and two supported
simulator paths: original Assetto Corsa (AC1) through Content Manager and Assetto
Corsa Competizione (ACC).

> **Image placeholder**
>
> ![Replace with a photo of the Pi, screen and power supply](https://placecats.com/900/360)
>
> Replace cat placeholders in this guide with photos of the final hardware,
> setup page and dashboard when those photos are available.

## What is compatible today

The development hardware checked so far is listed below. Fresh-card boot,
physical touch and live demo acceptance remain pending in
[#6](https://github.com/2thgun/rapid/issues/6):

- Raspberry Pi 4 Model B Rev 1.4, ARM64.
- Debian 13 (trixie) with the raPId ARM64 package.
- 480×320 GPIO framebuffer touchscreen using `fb_ili9486` and the PiScreen
  overlay. The current hardware has a 90° base rotation and supports landscape
  display operation.
- A tested 5 V Raspberry Pi power supply and the attached touchscreen.
- A Windows PC running the simulator, the native C++ companion, and a writable
  recording folder.

Do not clone a configured personal SD card for another unit. A new device must
generate its own identity, AP credentials, owner state and telemetry keys.

## Bring these items

1. Raspberry Pi 4, touchscreen, tested power supply and a spare microSD card.
2. A computer that can flash the card. Raspberry Pi Imager is recommended.
3. A Windows simulator PC, wheel and pedals, and the exact AC1 or ACC content
   you will demonstrate.
4. The matching C++ companion package and private telemetry key. Keep the key
   outside Git and carry a second private backup.
5. Optional: a second computer or phone for the setup browser, and MoTeC i2 if
   the recording inspection is part of the presentation.

The Pi does not need a compiler or Python installation for normal operation.
Internet is not required during a local demo once the image and companion are
available.

## 1. Flash the Pi

When the release image is published, download the checksum beside the image and
verify it before writing the card. The image is a compressed Raspberry Pi disk
image (`.img.xz`), not an ISO.

1. Open Raspberry Pi Imager and choose **Use custom**.
2. Select `rapid-pi4.img.xz` and the spare microSD card.
3. Confirm the target card carefully. Imaging erases that card.
4. Write and verify the card. Eject it cleanly, insert it into the Pi, connect
   the display and power, and wait for the dashboard or setup screen.

The repository contains a pinned Pi 4 image profile and a release workflow that
assembles a flashable image from the ARM64 package on a `v*` tag, but no image
has been published and none has passed clean-device acceptance. Do not treat a
package or source checkout as a finished image.

> **Flashing placeholder**
>
> ![Replace with a screenshot of Raspberry Pi Imager showing the custom image](https://placecats.com/900/360)

## 2. First boot and browser setup

The finished image boots into an open setup access point named `rapid` (or
`rapid-####` when a `rapid` network is in range). The Pi screen shows the SSID
and setup address.

1. Connect a phone or PC to that SSID (no password).
2. Open the displayed setup address and sign in or create the owner password.
3. Set a hostname and choose the saved Home Wi-Fi profile. The Pi tries Home
   Wi-Fi on later boots and falls back to its AP when Home is unavailable.
4. Keep the physical screen in landscape. Choose normal or upside-down
   landscape if needed.
5. Start touchscreen calibration. Tap each target on the **Pi screen**, then
   complete the accuracy check. The browser starts and saves the process; the
   phone or PC screen is not the calibration surface.
6. Download the Windows companion from the setup page. The authenticated
   `Telemetry\Setup` share is an offline mirror when available.
7. Keep the setup page open until it reports that the device is ready.

If setup is interrupted, power-cycle only after the Pi is idle. It must return
to the AP without replacing its identity or erasing recordings.

> **Setup-page placeholder**
>
> ![Replace with a screenshot of the first-boot setup page](https://placecats.com/900/360)

## 3. Pair the Windows companion

Pairing is the planned customer flow. Until it is enabled in the released image,
use the private v4 key instructions in [Telemetry v4](Telemetry-v4).

1. Join the Windows PC to the Pi's AP, or place both on the same reachable Home
   network. Avoid guest Wi-Fi with client isolation.
2. Start the companion pairing screen and discover the Pi. Use the displayed IP
   address if hostname discovery fails.
3. Open pairing on the Pi. Compare the short verification code shown on the Pi
   and Windows screens, then approve on the Pi.
4. Name the PC and save it. Each trusted PC receives a separate key; do not
   copy one PC's key into another folder.
5. Confirm the Pi accepts v4 packets and fresh telemetry while driving. The
   current companion's sent-packet count is not receiver acknowledgment;
   waiting/ready heartbeats can show a connection before driving starts.

The current production transport is authenticated v4. Do not use v3 with a
configured production Pi.

## 4. Run the AC1 demo through Content Manager

Use [AC1 Demo Guide](AC1-Demo-Guide) for the complete rehearsal. The short path:

1. Start the companion from the prepared folder and confirm its tray status.
2. Open Content Manager using the same Windows login that will run AC1 and the
   companion. Do not run one of them as another user or an untested service.
3. Choose a stock car, stock track and solo Practice session first.
4. Enter the car. `acs.exe` or `acs_x86.exe` must be running; leaving Content
   Manager at its menu does not produce telemetry.
5. Wait for the Pi to show AC connected, then drive. Check throttle, brake,
   steering, RPM, speed and gear while stationary before presenting laps.
6. Open Graphs and show the vertically stacked throttle/brake and G-force traces.
7. End the session deliberately. Wait for `IDLE` and copy the finalized bundle
   from `\\rapid\Telemetry` or the companion's local recording folder.
8. Open `full-session.ld` with its matching `.ldx` in MoTeC if required.

Acceptance requires changing telemetry during driving, a finalized recording,
and a second clean launch. A successful health check alone does not prove UDP
telemetry.

## 5. Run the ACC demo

ACC support uses the same Pi, companion, v4 key and dashboard. The native
companion automatically opens ACC's local shared-memory mappings; no separate
telemetry setting or broadcasting API configuration is required for this path.
Content Manager is an AC1 launcher, not part of the ACC instructions. Rehearse
the exact ACC version, car, track and session type before travel; live ACC
acceptance remains separate from AC1 acceptance and has not been recorded here.

1. Start the companion and confirm the Pi is reachable over HTTP.
2. Launch ACC normally under the same Windows login as the companion and enter
   a driving session. The companion detects `AC2-Win64-Shipping.exe` or `acc.exe`.
3. Confirm the companion identifies ACC and that the Pi counters advance while
   driving. Check pedals, steering, RPM, speed, gear and G-force.
4. Check Graphs for changing traces, then complete a short lap.
5. End the session normally, wait for `IDLE`, and copy the finalized recording.
6. Inspect the recording in MoTeC only after the session has finalized.

If ACC is waiting, check the game process, Windows login and that the game has
entered live driving. The companion reads `Local\acpmf_physics`,
`Local\acpmf_graphics` and `Local\acpmf_static`; a menu or replay is not a live
telemetry acceptance test. If HTTP works but live data does not, follow the UDP
and authentication checks below.

## Demo-day checklist

| Check | Pass condition |
| --- | --- |
| Power | Pi boots from the tested supply without a power warning. |
| Display | Dashboard appears; touch, all five tabs and Wi-Fi controls respond. |
| Network | PC and Pi share the intended AP/Home network; HTTP health responds. |
| Companion | Exactly one companion runs; Pi reports schema 4 and advancing accepted samples while driving. |
| Simulator | AC1 `acs.exe` or tested ACC process is actively driving. |
| Live data | Pedals, wheel, RPM, speed, gear and G-force change plausibly. |
| Graphs | Throttle/brake and G-force traces are stacked vertically and update. |
| Recording | Session ends as `IDLE`; `.ld` and `.ldx` are present together. |
| Recovery | A second session starts cleanly without rebooting or changing keys. |

## Quick recovery

- If the Pi is unreachable, check its screen network mode first. In AP mode,
  reconnect the PC to the displayed AP and use the displayed IP address.
- If HTTP works but telemetry does not, check UDP port 9001, the companion host,
  the v4 key/pairing and the Pi authentication counters.
- If the companion disappears, check the Windows tray and exit any older
  instance before starting the prepared folder.
- If graphs stop while the car is paused or in a menu, that gap is expected.
  Resume driving and confirm new samples arrive.
- If a service fails after an upgrade, stop driving and use the timestamped Pi
  `.old` deployment backup. Do not erase the database or recordings.
- For a recording issue, keep the companion's local fallback and the Pi spool;
  retrieve files only after the session has ended.

For deeper recovery and service commands, see [Operations](Operations). For
portable Windows deployment, see [Portable Setup](Portable-Setup).

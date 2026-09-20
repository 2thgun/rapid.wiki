# v1.0 clean-device release acceptance

This is the release gate for [#12](https://github.com/2thgun/rapid/issues/12).
It defines the only test that can establish the promised customer flow:
**flash, configure, pair and record a session without a terminal or outside
assistance**. A development Pi, package installation, unit test, screenshot or
successful API response cannot substitute for this run.

Run it on a new or securely erased microSD card and a clean Windows account.
The person executing the run must use only the published image, public release
instructions, supplied hardware and the normal setup interfaces. They may not
use SSH, a keyboard attached to the Pi, a serial console, manually copied keys,
hand-edited configuration, a developer build tree, or a pre-configured Wi-Fi
profile. Internet may be unavailable after the release artifacts have been
downloaded.

The release candidate is rejected if any required action needs those tools,
even when an engineer can repair it afterwards. Record `not run` rather than
passing a row by inference.

## Candidate record

Create a dated, ignored evidence directory before starting. The release owner
records the exact values below and attaches redacted excerpts to the release or
[#12](https://github.com/2thgun/rapid/issues/12):

| Field | Required value |
| --- | --- |
| Candidate | Git commit/tag, Pi package version and image filename |
| Integrity | Image SHA-256, Pi package SHA-256, companion MSI/portable SHA-256 and image-builder revision |
| Hardware | Pi model/revision, display/touch model, microSD model/size and power supply |
| Windows | Windows version/account type, companion variant and simulator version |
| Demo | AC1 or ACC version, car, track and session type |
| Operator | Tester and date; identify an independent tester when available |

Never attach owner passwords, AP passwords, telemetry keys, cookies, full
recordings, private Wi-Fi names or raw system logs. Keep those in the private
evidence directory only.

## Blocking gate matrix

Every row is required. The linked issues may be closed only with evidence from
the rows they own; closing a prerequisite does not pass the final release gate.

| Gate | Required observable result | Issues |
| --- | --- | --- |
| Image integrity | A published image verifies before flashing, contains no identity, owner, telemetry key, recording or runtime environment file, and boots the supported Pi/display. | [#1](https://github.com/2thgun/rapid/issues/1) |
| First boot | The untouched card reaches the visible open setup AP (`rapid`, or `rapid-####`) and shows the setup address on the physical display. The first setup screen is usable within 30 seconds; record AP availability time and require it within 60 seconds. | [#8](https://github.com/2thgun/rapid/issues/8) |
| Owner and device setup | A phone or PC joins the displayed AP, creates the owner, joins Home Wi-Fi, sets the two landscape choices, and completes physical touch calibration. Settings survive a clean reboot. | [#9](https://github.com/2thgun/rapid/issues/9) |
| PC onboarding | A clean Windows account obtains the companion through the documented browser/download flow, installs either MSI or portable form, pairs by matching code and drives without a manually handled telemetry key. | [#10](https://github.com/2thgun/rapid/issues/10) |
| Recovery | Failed/absent Wi-Fi, interrupted onboarding, wrong rotation and failed calibration all recover through the panel or setup AP. The tester can return to a usable dashboard without a keyboard, SSH or erasing the card. | [#11](https://github.com/2thgun/rapid/issues/11) |
| Driving and output | A real AC1/Content Manager and a real ACC session each show fresh live telemetry and graphs, then finalize a MoTeC-readable recording. Wheel values are correctly labelled as angular speed, not km/h. | [#6](https://github.com/2thgun/rapid/issues/6), [#7](https://github.com/2thgun/rapid/issues/7) |

## Execution script

### 1. Flash and first boot

1. Verify the published image checksum, flash it with Raspberry Pi Imager
   (`Use custom`, the `.img.xz` and its `.sha256`), and insert it into the
   supported Pi with the specified display and power supply.
2. Start a timer at power-on. Photograph/video the first visible screen and
   record when the setup AP becomes joinable and when the setup address works.
3. Confirm the setup network is the open `rapid` network (or `rapid-####` when a
   `rapid` network is already in range) and that the displayed setup address
   works. Do not use a known network, an Ethernet workaround or an existing
   credential.
4. Reboot once before owner enrollment and confirm the device remains safely
   accessible through setup AP. Confirm it did not replace its device identity.

Pass only when the tester can reach setup using information on the Pi screen.
Seeing a dashboard alone, joining an AP whose credentials were supplied out of
band, or a successful boot on the development SD card fails this gate.

### 2. Browser setup and persistence

1. Join the setup AP from a phone/PC and create the owner in the browser.
2. Join a test Home network, set a hostname, select normal landscape, then use
   the Pi-screen tap targets to calibrate touch and complete its accuracy check.
3. Change to upside-down landscape; verify both display and touch coordinates.
   Confirm the change. Restore normal landscape if it is the intended demo
   position.
4. Reboot with Home Wi-Fi available. Confirm the saved profile connects and the
   dashboard starts without delaying for network.
5. Disconnect or turn off Home Wi-Fi, reboot and time the return to setup AP.
   Rejoin it and confirm the owner, hostname, identity and recordings remain.

Pass only when state persists across these reboots and every physical tap lands
on its intended target. Browser simulation and injected pointer events are not
calibration evidence.

### 3. Companion acquisition and pairing

1. From the authenticated setup experience, download the release companion.
   Verify its checksum when the release provides one. Repeat with the documented
   authenticated `Telemetry\\Setup` share if it is advertised as an offline
   mirror; browser download must work even if SMB does not.
2. On a clean Windows account install the MSI, or run the portable distribution
   from a writable user folder without administrator rights where policy permits.
3. Discover the Pi or enter its displayed address. Record the device ID and
   SHA-256 certificate fingerprint from the HTTPS setup status, run the
   companion pin probe, and confirm the exact fingerprint is retained.
4. Start a pairing window, compare the verification code on both displays and
   approve on the Pi.
5. Reboot both devices, start the companion once and confirm it reconnects.
   Attempt a second companion instance and confirm it cannot take over the live
   sender.
6. Pair a second Windows account/PC when hardware is available, revoke it from
   the owner controls, and verify it cannot reconnect. A mismatch or expired
   code must be rejected without creating a trusted device.

The local `rapid-setup-auth-tests` integration now exercises the Pi-side form
of this flow with two independent X25519 keys: both envelopes are decrypted,
one peer is revoked, and the other remains stored. This is automated protocol
evidence only; the clean Windows-account, reconnect and physical-hardware run
above is still required for release acceptance.

Pass only when no telemetry key is displayed, copied or manually configured by
the tester. A packet counter on the PC is not proof that the Pi accepted it.

### 4. Recovery drills

Perform each drill while no recording is active, then return the device to a
usable ready state:

| Drill | Required recovery |
| --- | --- |
| Home Wi-Fi unavailable | Reboot or use panel controls; setup AP returns within 60 seconds with owner/device state retained. |
| Setup closed or power interrupted before completion | Next boot resumes a safe setup/recovery state; it does not strand the device or generate a new identity. |
| Wrong orientation | Browser or panel recovery remains usable; unconfirmed preview automatically restores the prior usable orientation. |
| Bad touch calibration | A browser-accessible reset/recalibration path restores usable physical input. |
| Companion pairing fails | Expired/mismatched request is harmless; retry is possible without resetting Wi-Fi, owner or recordings. |

Document the action, timer and observed recovery for every drill. Do not
replace the card, log in remotely or edit a file to obtain a pass.

### 5. Simulator, dashboard and recording

Run the complete [Hardware Acceptance](Hardware-Acceptance) runbook after setup
and pairing. It is mandatory for **both** AC1 through Content Manager and ACC:

1. Enter real driving under the same Windows login as the companion.
2. Confirm fresh accepted v4 telemetry, plausible controls and live stacked
   graph traces. Menus/pauses must create gaps rather than fresh repeated data.
3. End the session normally. Confirm `IDLE`, a finalized distinct bundle, and
   matching `full-session.ld`/`.ldx` opening in MoTeC i2.
4. Run a second session without rebooting or changing credentials.
5. Confirm wheel channels are labelled angular velocity in rad/s; ground speed
   remains separately labelled in km/h.

HTTP health, simulator process detection, synthetic fixtures and a file being
present on a share are insufficient. The receiver counters, panel behavior and
MoTeC result must agree with the driven session.

## Sign-off and regression rules

Release v1.0 only when every gate is passed on the same candidate version and
the hosted Windows/Linux Debug/Release checks are green. A rebuild, image
change, package change, companion change, setup-flow change or display-driver
change invalidates affected rows; rerun first boot through driving whenever it
can affect customer installation or telemetry.

Keep [#12](https://github.com/2thgun/rapid/issues/12) open with the candidate
record and failed rows until all gates pass. Link individual evidence to the
owning issue. If a regression prevents completion, open a focused issue with
the candidate ID, failed gate, exact observable behavior and private evidence
location; do not downgrade the test or mark the release accepted.

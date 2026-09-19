# Resume work

## Current checkpoint

Checkpoint (2026-09-18): source `main` at `76c5ff0` (PR #34). The source
`HANDOFF.md` carries the short form of this section. Hosted CI passed on the
merge commit (cpp-native Debug/Release, Windows companion, pairing fixtures); the
combined local gate at `e9c47a6` passed Debug and Release 26/26.

Implemented in source but not verified on hardware: first-boot TLS identity,
setup AP, physical setup card and owner enrollment; constrained hostname, Home
Wi-Fi and display-rotation application with rollback; touch calibration capture
from the panel or setup page (see [Qt display](Qt-Display#touch-calibration));
and the full pairing flow. That flow is the `rapid-pi` TLS listener, panel or
browser approval, the encrypted envelope, and the Windows `--pairing-url`
client with DPAPI storage and a pinned-identity check on reconnect.

Waves 1-3 and the 2026-09-18 task wave are merged to `main` (`76c5ff0`): the
runtime accepts authenticated v4 only (the v3 JSON transport is removed), display
rotation is rendered by the Qt scene, the setup page serves the companion and
supports `--pair`, setup SSH keys are generated in the browser, setup request
files are private from creation, ACE/iRacing have official-layout self-tests, and
a recorder fix keeps the durable checkpoint within its bound under slow sync.
Open issues retain their full acceptance gates; #7 still needs real AC1/ACC
sample evidence despite its source fix.

The deployed package was built from `7b5e910` (2026-09-10); the Qt repair
originated in `bd92a46` (2026-09-09). The source repository's `HANDOFF.md`
identifies the current handoff; Git history records subsequent changes.

- Pi runtime, recorder, journal monitor and archive service are C++.
- The Windows companion is C++, supporting ACC, original AC, ACE and iRacing.
- Production companion telemetry uses authenticated v4.
- Qt is the active touchscreen process under `rapid-display.service`, through
  the existing Xorg framebuffer session with software rendering.
- All five pages are implemented. Navigation is 48 px high, Wi-Fi menu targets
  are 62 px high, and graphs are stacked with a 30-second history.
- Home Wi-Fi is the startup choice. The touchscreen provides Home, AP and Off.
- The browser dashboard remains available for remote use. No Chromium fallback
  launcher is shipped in the current repository or Pi application package.

## What was verified

Source `6d3ee81` passed nine isolated Pi Release CTests and hosted Windows/Linux
verification in run `34716119927`. This includes HTTP browser owner enrollment;
it does not establish automatic AP provisioning or hardware acceptance.

During the earlier Qt deployment, all five Qt pages and the Wi-Fi selector were checked with
screenshots and X input events. An isolated C++ HTTP fixture produced changing
graph traces and menu gaps without writing production recordings.

The active runtime, display, network controller and journal monitor were checked.
A fresh cold boot, finger calibration and a real AC1/Content Manager/MoTeC driving
rehearsal were not performed as part of that Qt check.

## Next work

Active product work: [flash/setup/pairing](Provisioning). The first C++
configuration foundation is implemented, opt-in and read-only over the runtime
HTTP API. The packaged first-boot AP provisioner, AP-bound browser enrollment,
physical setup card and constrained hostname application are implemented but
not device-verified. A CPack recipe assembles the Pi applications into one
preview Debian package. Read [Pi package](Pi-Package).
Continue with Wi-Fi joining, orientation preview/rollback, calibration and
pairing; preserve the demo installation meanwhile. First boot now provisions a
persistent device TLS identity for the packaged setup service; companion
certificate pinning and the Windows DPAPI handshake are still required.
See Development-Log for verification status.
Source `7b5e910` passed eight Pi CTests, extracted ARM64 package integration and
hosted Windows/Linux Debug/Release (run `34473689994`). The ARM64 preview is
installed on the live Pi, with data under `/var/lib/rapid` and a timestamped
`/var/backups/rapid/package-*.old` recovery copy. All four package services and
the retained network worker were active at the last recorded check. Post-migration reboot acceptance remains
pending in [#6](https://github.com/2thgun/rapid/issues/6). The image profile
validates. Its build guard requires the first-boot unit and a deliberately
absent `rapid-image-ready-v1` marker, so the current package returns exit 2,
but it is not yet a flashable image; see
[the fresh-install blocker](https://github.com/2thgun/rapid/issues/1).

1. Run hardware acceptance for touch calibration
   ([#9](https://github.com/2thgun/rapid/issues/9)) and owner-confirmed
   orientation changes ([#11](https://github.com/2thgun/rapid/issues/11)).
   Both are implemented and locally tested. #11 still needs its Wi-Fi-failure
   and interrupted-onboarding drills on a clean device.
2. Companion acquisition and pairing without a command line
   ([#10](https://github.com/2thgun/rapid/issues/10)) is implemented: the setup
   page serves the companion and a bare `--pair` covers manual address entry. The
   v3 JSON transport is retired (ACC's separate broadcast API stays). What
   remains is a clean-Windows-account hardware check.
3. Build the release image and run [clean-device release acceptance](Release-Acceptance),
   including [hardware acceptance](Hardware-Acceptance) for reboot, physical touch,
   AC1, ACC and MoTeC. The existing MSI and synthetic tests do not complete these gates.

## Device work

The deployment host is normally reached as `ssh rapid@rapid`; use current
hostname resolution rather than an old DHCP address. The old source tree remains
under `/home/rapid/raPId` for recovery; active package binaries are under
`/usr/lib/rapid` and data under `/var/lib/rapid`. Inspect service paths before deploying.

Keep the existing private paired keys, Wi-Fi configuration, state database and
recordings. Credentials come from the owner's private setup, not this wiki.
Source-only development and automated tests do not require those credentials.

A previous NoCloud boot payload rebuilt the application every boot, delaying the
dashboard by minutes. It was archived and disabled using
`/etc/cloud/cloud-init.disabled`. Do not restore it as an ordinary boot task.
See [Operations](Operations) for service setup and rollback.

## Local workspace

No old developer folder is required to resume engineering work. Clone source and
wiki, read the handoff, inspect Git status and verify the current device state.
Use `.local/sessions/YYYY-MM-DD-topic/` for temporary logs/screenshots and
`.local/private/` for machine-specific material; both are ignored.

Historical paired demo kits and local installed companion paths may still point
into an older developer folder. Preserve or relocate those deliberately before
deleting it. Its notes are superseded by this wiki; its private keys and binaries
are not reconstructed from Git.

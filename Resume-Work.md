# Resume work

## Current checkpoint

Active first-boot work adds opt-in, token-authorized browser owner enrollment
to the loopback C++ setup server. Next connect AP provisioning and physical
token display; default packaged enrollment remains disabled. See Provisioning
and Development-Log for the exact boundary and verification.

The latest source fixes false AP/Off success reports after NetworkManager errors.
Mocked worker regressions pass and are registered with CTest. This correction
has not been deployed; see Development-Log for scope and verification.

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

The Pi Release build passed all five native CTest targets. The Qt model test
passed separately. All five Qt pages and the Wi-Fi selector were checked with
screenshots and X input events. An isolated C++ HTTP fixture produced changing
graph traces and menu gaps without writing production recordings.

The active runtime, display, network controller and journal monitor were checked.
A fresh cold boot, finger calibration and a real AC1/Content Manager/MoTeC driving
rehearsal were not performed as part of that Qt check.

## Next work

Active product work: [flash/setup/pairing](Provisioning). The first C++
configuration foundation is implemented, opt-in and read-only over the runtime
HTTP API. It does not provision the Pi yet. A separate loopback setup server now
adds owner authentication and a browser profile that can save only desired
hostname/orientation with CSRF protection and revision conflict detection. It
does not apply settings. A CPack recipe assembles the Pi applications into one
preview Debian package. Read [Pi package](Pi-Package).
Continue with HTTPS/AP bootstrap and the privileged C++ service boundary;
preserve the demo installation meanwhile.
See Development-Log for verification status.
Source `7b5e910` passed eight Pi CTests, extracted ARM64 package integration and
hosted Windows/Linux Debug/Release (run `34473689994`). The ARM64 preview is
installed on the live Pi, with data under `/var/lib/rapid` and a timestamped
`/var/backups/rapid/package-*.old` recovery copy. All four package services and
the retained network worker are active. Post-migration reboot acceptance remains
pending in [#6](https://github.com/2thgun/rapid/issues/6). The image profile
validates. Its build guard requires the first-boot unit and a deliberately
absent `rapid-image-ready-v1` marker, so the current package returns exit 2,
but it is not yet a flashable image; see
[the fresh-install blocker](https://github.com/2thgun/rapid/issues/1).

1. Run the packaged Pi and physical simulator sign-off, including reboot, touch,
   AC1, ACC and MoTeC. Use the [hardware acceptance runbook](Hardware-Acceptance)
   and retain non-secret evidence for [#6](https://github.com/2thgun/rapid/issues/6).
2. Complete removal of the remaining active v3 companion transport, its config
   switches and tests as one migration. The unused prototype parser was removed,
   but active compatibility paths remain. Preserve ACC's separate broadcast API.
3. Build a reproducible Pi installation/image path and release artifacts.
   The Windows MSI exists; live acceptance and signing are separate tasks.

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

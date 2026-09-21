# Resume work

## Current checkpoint

Checkpoint (2026-09-21): source `main` is at `dbbf562` (PR #39 merged from
`810132f`). Hosted CI passed 6/6, including both ARM64 package jobs. The
`/run/rapid-apply` `226/NAMESPACE` startup defect is fixed (systemd, not
tmpfiles, owns the queue) and **deployed** on the development Pi as
`0.9.9~dev+dbbf562`; it is verified across a live upgrade, a soft reboot and a
cold boot.

A follow-up defect was then found and reproduced: the four queue consumers
share `RuntimeDirectory=rapid-apply`, and a consumer stopping removes the
directory while `rapid-setup` is still running (it likely broke the owner's
browser SSH-key enrollment). See
`developer/tasks/shared-runtime-directory-queue.md`.

ARM64 packages can now be built off the driving Pi on an ARM64 Linux host in a
`debian:trixie` container; see [ARM64 build host](ARM64-Build-Host). First host
build `dbbf562` passed CTest 26/26 and `CheckPackage.cmake`.

The 2026-09-20 hardware session verified the `33aaddf` candidate on the Pi:
three recordings finalized, reboot/dashboard checks passed, and new latency
measurements were substantially below the old baseline. Evidence is in
`repository/.local/sessions/2026-09-20-hardware-session/`.

Implemented in source but not verified on hardware: first-boot TLS identity,
setup AP, physical setup card and owner enrollment; constrained hostname, Home
Wi-Fi and display-rotation application with rollback; touch calibration capture
from the panel or setup page (see [Qt display](Qt-Display#touch-calibration));
and the full pairing flow. That flow is the `rapid-pi` TLS listener, panel or
browser approval, the encrypted envelope, and the Windows `--pairing-url`
client with DPAPI storage and a pinned-identity check on reconnect.

Waves 1-3 and the 2026-09-18 task wave are merged to `main`: the runtime accepts
authenticated v4 only (the v3 JSON transport is removed), display rotation is
rendered by the Qt scene, the setup page serves the companion and supports
`--pair`, setup SSH keys are generated in the browser, setup request files are
private from creation, ACE/iRacing have official-layout self-tests, and a
recorder fix keeps the durable checkpoint within its bound under slow sync.

Also on `main` now:

- `cpp/` is split into per-component folders (`runtime/`, `pairing/`, `setup/`,
  `archive/`, `log-status/`, `display/`), each with its own `CMakeLists.txt`.
- The 0.9.9 release pipeline exists: the package version derives from a git tag,
  ARM64 CI builds and verifies the `.deb` with `-Werror`, and a `v*` tag makes
  GitHub assemble a flashable `.img.xz` (with checksum) and attach it, the ARM64
  `.deb` and the Windows companion to a **draft** release. No release has been
  tagged or published.

Open issues retain their full acceptance gates; #7 still needs real AC1/ACC
sample evidence despite its source fix.

The Pi was most recently updated to `0.9.9~dev+dbbf562` during the 2026-09-21
hardware session. The source repository's `HANDOFF.md` identifies the current
handoff; Git history records subsequent changes.

- Pi runtime, recorder, journal monitor and archive service are C++.
- The Windows companion is C++, supporting ACC, original AC, ACE and iRacing.
- Production companion telemetry uses authenticated v4.
- Qt is the active touchscreen process under `rapid-display.service`, through
  the existing Xorg framebuffer session with software rendering.
- All five pages are implemented. Navigation is 48 px high, Wi-Fi menu targets
  are 62 px high, and graphs are stacked with a 30-second history.
- Home Wi-Fi is the startup choice. The touchscreen provides Home, AP and Off.
- The remote browser dashboard was removed
  ([#24](https://github.com/2thgun/rapid/issues/24)); `/` redirects to the
  engineering `/telemetry` view, and the Qt panel is the only live dashboard. No
  Chromium fallback launcher is shipped in the current repository or Pi
  application package.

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

Active product work: [flash/setup/pairing](Provisioning). The fresh-device flow
is implemented — first-boot setup AP, browser owner enrollment, Wi-Fi/hostname/
rotation application with rollback, panel touch calibration, browser SSH-key
enrollment and companion pairing — but not device-verified. A CPack recipe
assembles the Pi applications into one Debian package, and the 0.9.9 pipeline
builds it for ARM64 and can assemble a flashable image. Read
[Pi package](Pi-Package).

The development Pi runs `0.9.9~dev+dbbf562`; no clean image has been flashed.

1. Fix the shared-queue defect (`shared-runtime-directory-queue.md`), then
   re-verify sequential setup requests and SSH-key enrollment on the Pi. Remove
   the temporary Pi overrides and the temporary SSH key at session close.
2. Resolve the remaining MoTeC i2 issue: the ACC-generated `.ld` works, while
   the raPId-generated sample does not. Manually plot `THROTTLE`, `BRAKE`,
   `SPEED` and `RPMS` in a time graph and compare raw headers/scaling with the
   working ACC reference.
3. Run the clean-device [release acceptance](Release-Acceptance)
   ([#12](https://github.com/2thgun/rapid/issues/12)) from a blank SD card and a
   clean Windows account: flash the image, first-boot AP, browser setup,
   companion download and pairing, AC1 and ACC driving, and a MoTeC-readable
   recording. Not run.
4. When that passes, the owner tags `v0.9.9`; `release.yml` then creates a draft
   release to review and publish. The package version comes from that tag
   (`0.9.9~dev+<sha>` for untagged builds).
5. Real ACE/iRacing driving acceptance ([#4](https://github.com/2thgun/rapid/issues/4))
   is still needed; only synthetic official-layout self-tests exist.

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

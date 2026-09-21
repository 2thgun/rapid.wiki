# Validation status

The native C++ runtime and Windows companion are implemented. The Qt touchscreen
provides Drive, Timing, Vehicle, Tyres and stacked Graphs pages. The remote
browser dashboard has been removed; `/` redirects to the engineering
`/telemetry` view.

## Automated checks

On 2026-09-20 source `main` at `78be1e2` passed
[hosted verification](https://github.com/2thgun/rapid/actions/runs/35504332822):
`cpp-native` Debug and Release, `cpp-native-arm64` Debug and Release on
`ubuntu-24.04-arm` with `-Werror`, the Windows companion and the pairing
fixtures. The local gate at the same tree passed Debug and Release 26/26. The
0.9.9 release workflow ran as a dry run
([`35504339636`](https://github.com/2thgun/rapid/actions/runs/35504339636)) and
produced the ARM64 `.deb` and a flashable `rapid-pi4.img.xz` without creating a
release. No image has been flashed, and nothing from waves 1–3 or later is
installed on the development Pi.

### Earlier checkpoints

On 2026-09-15 source `3f1c69a` (formerly `358f26f`) passed
[hosted Windows and Linux Debug/Release verification](https://github.com/2thgun/rapid/actions/runs/35023662989).
It is the first hosted run covering the 2026-09-14 first-boot, settings and
pairing work. The touch calibration change that followed passed the local WSL
x86-64 Release suite (11/11) and the amd64 package verifier. Owner-confirmed
orientation changes (`9910615`, #11) followed.

On 2026-09-14, the current ARM64 staging tree rebuilt
`rapid_0.1.0~preview1_arm64.deb` after the pairing coordinator changes. Its
package verifier passed and explicitly found the `rapid-apply` and `rapid-wifi`
binaries plus their service/path units. This candidate was not installed. The
development Pi still has an older package instance whose read-only service and
filesystem audit found those units absent, so live application and recovery
behavior remain unverified.

Earlier code checkpoint [`6d3ee81`](https://github.com/2thgun/rapid/commit/6d3ee81)
passed [hosted Windows and Linux Debug/Release verification](https://github.com/2thgun/rapid/actions/runs/34716119927).
Its isolated Pi Release build passed all nine CTests in 14.57 seconds, including
token-file browser enrollment, login and settings over real HTTP. Browser
JavaScript syntax and graph regressions also passed. This source was not
deployed, and no new ARM64 package was built for the enrollment checkpoint.

The following package results describe older artifacts, not the latest source.

Source checkpoint [`194e8a1`](https://github.com/2thgun/rapid/commit/194e8a1)
passed [hosted verification](https://github.com/2thgun/rapid/actions/runs/34714482247),
the local Windows Zig companion self-test, browser graph regression, all eight
Pi Release CTests, ARM64 package inspection and image guard checks. Its package SHA-256 is
`5100f3412cb410d6402ec963dccb5cfd2664568973a9c63e2bcd46c10925cb26`.
The Pi checks were isolated candidate checks; the package was not deployed.

Source checkpoint `9d9ef98` passed [hosted verification](https://github.com/2thgun/rapid/actions/runs/34528290581)
on 2026-09-10. This includes Windows companion/MSI, browser graph checks and Linux
Debug/Release CTests with Qt; Release also checks the amd64 package. The deployed
ARM64 package was built from `7b5e910`, which passed eight Pi CTests and extracted
package integration. Subsequent documentation changes do not change that binary.

- Runtime, authenticated v4, recording, archive, io-durability and network tests
  run under CTest (26 targets with the optional Qt and log-status builds).
- Qt model checks cover source-sample deduplication, missing channels, menu gaps,
  HTTP failures and session changes; `node cpp/display/tests/qt_display_tests.js`
  checks `Main.qml` wheel units, steering-lock degrees and scene rotation.
- The setup suite adds OpenSSH key-format, device-access and package-verifier
  negative checks; the Windows companion self-test prints AC1/ACE/iRacing adapter
  lines plus the pairing and v4-rejection checks.
- CI builds the Qt target with the native runtime in Debug and Release on x86-64
  and ARM64; the package verifier runs on both `.deb` architectures.

## Hardware acceptance

The Qt repair was built on the Raspberry Pi and all five pages plus the Wi-Fi
selector were checked using screenshots and X input events. The Wi-Fi selector
offers Home, AP and Off; the network worker selects Home at startup.

A real AC1/Content Manager driving rehearsal, physical finger calibration check,
ACC driving, post-package reboot and MoTeC inspection remain pending in
[#6](https://github.com/2thgun/rapid/issues/6). ACE/iRacing acceptance is tracked
in [#4](https://github.com/2thgun/rapid/issues/4). Synthetic telemetry and
screenshots do not establish simulator or physical-wheel correctness.

Use the [packaged Pi and simulator acceptance runbook](Hardware-Acceptance) to
perform and record the outstanding reboot, touch, AC1, ACC and MoTeC checks.

The [v1.0 clean-device release acceptance](Release-Acceptance) gate combines
those simulator checks with fresh image, setup, pairing and keyboardless
recovery evidence. It is the required sign-off for [#12](https://github.com/2thgun/rapid/issues/12), not a statement that the current preview is release-ready.

## Installation and image

The older ARM64 package built from `7b5e910` is still installed on the
development Pi; nothing since is installed there, so the current source is not on
the device. The 0.9.9 pipeline can now build the ARM64 `.deb` and assemble a
flashable `.img.xz`, and the hosted dry run proved the image step end to end, but
no image has been flashed and no clean-device run has been performed. The
fresh-device flow remains to be accepted in
[#1](https://github.com/2thgun/rapid/issues/1) and
[#12](https://github.com/2thgun/rapid/issues/12).

PR #39 (`810132f`) merged as `dbbf562` after passing hosted CI 6/6 and the
setup-runtime local gate (Debug and Release 26/26). It is deployed on the
development Pi and verified across a live upgrade, a soft reboot and a cold
boot: `rapid-setup` has no `226/NAMESPACE`. A separate shared-queue-lifetime
defect was found afterward and is not yet fixed
(`developer/tasks/shared-runtime-directory-queue.md`).

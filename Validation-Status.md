# Validation status

The native C++ runtime and Windows companion are implemented. The Qt touchscreen
provides Drive, Timing, Vehicle, Tyres and stacked Graphs pages.

## Automated checks

On 2026-09-15 source `3f1c69a` (formerly `358f26f`) passed
[hosted Windows and Linux Debug/Release verification](https://github.com/2thgun/rapid/actions/runs/35023662989).
It is the first hosted run covering the 2026-09-14 first-boot, settings and
pairing work. The touch calibration change that followed passed the local WSL
x86-64 Release suite (11/11) and the amd64 package verifier. Owner-confirmed
orientation changes (`9910615`, #11) followed. On 2026-09-16 a clean local gate
passed Debug and Release (11/11 each) with the browser regression and companion
self-test; both commits were then pushed and their hosted run is pending. Nothing from this work is installed on the development Pi.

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

- Runtime, v4 authentication, recording, archive and network tests run under CTest.
- Qt model checks cover source-sample deduplication, missing channels, menu gaps,
  HTTP failures and session changes.
- Browser graph tests cover freshness, history aging and duplicate polling.
- CI builds the Qt target together with the native runtime in Debug and Release.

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

The older ARM64 package is installed on the development Pi. All four package
services and its retained network worker were active at the latest recorded check.
That installation reused existing network/display configuration; it does not
validate a fresh device. Image metadata resolves and the build guard returns 2
for missing first-boot provisioning. No image was assembled or flashed; see
[#1](https://github.com/2thgun/rapid/issues/1).

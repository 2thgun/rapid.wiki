# Wiki information audits

## 2026-09-20: post-wave status reconciliation

Reconciled the guides with `main` at `0d6d5cf` after waves 1–3 and the 0.9.9
release pipeline. Corrected the removed remote browser dashboard (Architecture,
Operations, Qt-Display, AC1-Demo-Guide, Resume-Work), the open setup AP
(Release-Acceptance, Provisioning, Get-Started, AC1-Demo-Guide), the retired
`systemd/` unit tree and `rapid-demo` profile name (Operations), the v4-only
transport and `require_v4` no-op (Telemetry-v4, Operations), the package version
and image-ready marker (Pi-Package), and the automated-check description
(Validation-Status, Testing). Added Development-Log entries for the `cpp/`
per-component split and the release pipeline, and refreshed Resume-Work and
HANDOFF to `0d6d5cf`. Live-hardware behavior is outside this audit's scope.

## 2026-09-12: source and release status reconciliation

Checked current README/handoff and wiki status, architecture, testing, onboarding
and package guidance against source `6d3ee81`, its CMake tests, packaged service
arguments and recorded deployment evidence. Corrected stale test counts,
conflicting current-source labels and pending-CI claims. Confirmed hosted
verification in [run 34716119927](https://github.com/2thgun/rapid/actions/runs/34716119927).

Current code passes nine Pi CTests. The last recorded deployment is `7b5e910`;
the ARM64 candidate hash in older entries belongs to `194e8a1`. Neither contains
the latest browser enrollment. Enrollment is opt-in and loopback-only. Automatic
AP setup, settings application, physical calibration, pairing, image assembly
and clean-device/live-simulator acceptance remain incomplete.

Historical measurements below are retained as dated evidence, not current
implementation claims. Internal links and whitespace are checked for this audit;
external third-party guides and live hardware behavior are outside its scope.

## 2026-09-10 audit

Audited the 18 existing wiki pages against source checkpoint `9d9ef98`, the
packaging and systemd files, companion installers, CI workflow and recorded
deployment evidence. Current operational instructions were checked against
their implementations. Historical logs were checked for clear dating and
separation from current instructions; their old hardware measurements and
private artifacts were not independently reproduced.

## Corrections made

| Finding | Correction and evidence |
| --- | --- |
| Operations/Qt installation commands could override the package with old binaries. | Marked `systemd/` units as source-tree-only; documented active `packaging/` units and `/usr/lib/rapid` paths. |
| Fresh-Pi setup was implied to be available in Portable Setup. | Linked the missing installation flow to issue #1; clarified Get Started's future sections. |
| Home failure was described as guaranteed AP recovery. | `systemd/rapid-network-mode` attempts Home and reports state after failure; it does not explicitly activate AP. Documented dependence on NetworkManager and the planned replacement. |
| Emptying the key was suggested without the package's v4 requirement. | `native_common.cpp` rejects missing keys with `require_v4=true`; documented environment precedence and removed legacy demo advice. |
| Windows installer behavior was conflated. | Distinguished the login-startup script, private demo setup EXE and file-only per-machine MSI against their source definitions. |
| Resume-Work called an older Qt revision the latest runtime and claimed a shipped Chromium fallback. | Identified deployed package source `7b5e910`; retained browser access without claiming a current Chromium launcher. |
| Testing's complete-suite commands omitted Qt. | Enabled Qt explicitly, matching the eight-target CTest configuration. |
| Validation status omitted package/image state and recent CI. | Added verified checkpoint, metadata-only image result and hardware acceptance issues. |
| Rollback instructions ignored data written after migration. | Required preserving/reconciling current `/var/lib/rapid` data before restoring old paths. |
| Demo guidance used the old disk path and described all graph history as browser-owned. | Updated the data path and distinguished Qt restart from browser reload. |
| Sent packets were treated as proof of authentication/connection only while driving. | Required receiver counters; clarified that ready/waiting heartbeats can indicate a connection. |

## Remaining issues

- [#1: fresh installation](https://github.com/2thgun/rapid/issues/1): first-boot
  provisioning, image assembly and tested end-to-end setup remain incomplete.
- [#6: hardware and demo acceptance](https://github.com/2thgun/rapid/issues/6):
  post-package reboot, physical touch, AC1/ACC and MoTeC checks remain pending.
- [#4: ACE/iRacing acceptance](https://github.com/2thgun/rapid/issues/4).
- [#7: wheel-speed units](https://github.com/2thgun/rapid/issues/7): resolved in
  source by consistently labelling the shared-memory angular-speed channels
  `rad/s`; physical simulator acceptance remains part of #6.

## Verification and limits

Internal wiki page links resolved and documentation whitespace checks passed.
Hosted [verification for 9d9ef98](https://github.com/2thgun/rapid/actions/runs/34528290581)
was confirmed successful through the GitHub API. These edits change documentation
only; no runtime tests, service changes, reboot or simulator drive were performed
as part of this audit. External third-party pages were not exhaustively checked
for availability or changes. See [Validation status](Validation-Status) for the
scope of earlier tests and [Development log](Development-Log) for dated evidence.

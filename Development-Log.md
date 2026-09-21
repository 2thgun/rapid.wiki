# Development log

## 2026-09-21 — ARM64 builds moved off the driving Pi to an ARM64 host

**Changed.** Added a reproducible off-Pi ARM64 package route: an ARM64 Linux host
running rootless Podman with a `debian:trixie` container, mirroring the
`release.yml` `arm64-package` job. The reusable script is
`developer/tools/oracle-arm64-build.sh` (local, not committed) and the procedure
is documented at [ARM64 build host](ARM64-Build-Host). The build passes
`-DRAPID_PACKAGE_VERSION=0.9.9~dev+<sha>` explicitly so a source checkout without
`.git` cannot produce `0.9.9~dev+unknown`, and it takes the same-revision
`rapid-windows-msi`, `windows-v4-fixtures` and `windows-pairing-fixtures` from
the revision's green `Verify` run.

**Why.** Every prior ARM64 package was compiled on the driving Pi, loading its
CPU for the length of the build. Debian trixie userland is required because an
Ubuntu-built `.deb` names `libqt6gui6t64`/`qt6-websockets-abi (= 6.4.2)`, which
cannot resolve on the Pi's trixie/Qt 6.8.

**Verification.** First server build, `dbbf562`, 2026-09-21: CTest 26/26 (88.6 s
on 1 OCPU), `CheckPackage.cmake` passed, `Architecture: arm64`, trixie-resolvable
`Depends`, package `rapid_0.9.9~dev+dbbf562_arm64.deb`, SHA-256
`720546e0178b0bbc28345235c0bd6f0337e3c5f39aa63c4741d71ad4425cda3c`. The SHA-256
differs from the Pi-native build of the same revision because the host build
embeds the companion MSI.

**Deployment.** Not deployed; the host never installs to the Pi. Package
validation on the Pi is a separate, scheduled step.

**Outstanding.** Validate a host-built package on the Pi; record the resource
profile on more cores; decide manual-only versus runner registration; keep
Windows CNG/MSVC and pairing-interop evidence on Windows or hosted CI.

## 2026-09-21 — setup runtime-directory fix deployed and verified; queue-lifetime defect found

**Changed.** PR [#39](https://github.com/2thgun/rapid/pull/39) merged as
`dbbf562` on owner authorisation, built natively on the Pi and installed over
`0.9.9~dev+33aaddf`.

**Verification.** `rapid-setup` has **0** `226/NAMESPACE` across a live upgrade,
a soft reboot and a cold boot; it now reaches `ExecStart` and, on Home Wi-Fi
without the AP address, fails only at `bind`. A namespace probe with the real
unit directives created `/run/rapid-apply` `770 rapid:rapid`, writable by
`rapid` inside the sandbox. During the setup-AP segment `rapid-setup` bound and
logged `Native HTTPS listening on port 8002`, the setup page served, and the
certificate fingerprint matched the panel.

**New defect.** The four queue consumers share `RuntimeDirectory=rapid-apply`,
and systemd removes a unit's `RuntimeDirectory` when that unit stops. Reproduced
on the Pi: with `rapid-setup` running, starting and stopping `rapid-apply.service`
deleted `/run/rapid-apply` while `rapid-setup` stayed active. This likely caused
the owner's browser SSH-key enrollment not to persist. Brief:
`developer/tasks/shared-runtime-directory-queue.md`.

**Also found.** The setup AP came up secured with a legacy passphrase rather than
the open network #22 specifies; the activation token was not shown on the panel;
the Qt-scene rotation does not rotate the X cursor; and the owner raised
setup-page UX and credential-policy changes. Briefs:
`setup-ap-open-network-token.md`, `setup-page-ux-rework.md`,
`ssh-key-management-setup-page.md`, `system-level-display-rotation.md`.

**Deployment.** `dbbf562` is installed on the development Pi. Rollback is
`/var/backups/rapid/hw3-20260921T144714Z.old` plus the tested `0.1.0~preview1`
package. Temporary dev-Pi overrides and the temporary SSH key remain pending
session close.

## 2026-09-20 — setup runtime-directory fix ready in PR #39

**Changed.** PR [#39](https://github.com/2thgun/rapid/pull/39), revision
`810132f`, gives `rapid-setup`, `rapid-apply`, `rapid-wifi` and `rapid-account`
`RuntimeDirectory=rapid-apply`, mode `0770` and group `rapid`. The queue is no
longer declared by `tmpfiles.d`; systemd owns it before sandbox namespace setup.

**Why.** `ReadWritePaths=/run/rapid-apply` could fail service startup with
`226/NAMESPACE` when tmpfiles had not yet created the directory during an
upgrade or restart.

**Verification.** Real-systemd reproduction, package verifier, Debug and
Release 26/26, and hosted CI 6/6 passed, including both ARM64 package-build
and `CheckPackage` jobs. Evidence is in
`developer/worktrees/ds-setup-runtime/.local/sessions/2026-09-20-setup-runtime/`.

**Deployment.** Merged as `dbbf562`; deployed and verified on 2026-09-21 (see
the entry above).

## 2026-09-20 — 0.9.9 release pipeline: versioned ARM64 package and flashable image in CI

**Changed.**

- The Debian package version has one source, `packaging/RapidVersion.cmake`:
  a `vX.Y.Z` tag builds as `X.Y.Z`, any other commit as `0.9.9~dev+<shortsha>`.
  `verify.yml` globs the resulting `.deb`; the hardcoded `0.1.0~preview1`
  filename is gone.
- `RAPID_IMAGE_READY` (CMake option, off by default) installs
  `/usr/share/rapid/rapid-image-ready-v1`. `CheckPackage.cmake` rejects an
  ordinary package that carries the marker and a release package
  (`-DEXPECT_IMAGE_READY=ON`) that omits it; the package verifier tests both.
- `verify.yml`: runners pinned to `ubuntu-24.04`; `checkout`,
  `upload-artifact` and `download-artifact` moved to Node-24 SHAs; a new
  `cpp-native-arm64` job on `ubuntu-24.04-arm` runs the full suite with
  `-Werror` and `CheckPackage` on the ARM64 `.deb`.
- New `.github/workflows/release.yml`, triggered by `workflow_dispatch` or a
  `v*` tag. It builds the ARM64 release package (image-ready marker; the
  same-revision MSI bundled for the setup-page download, #10) inside a
  `debian:trixie` container, runs `image/prepare.sh` validation then `--build`
  against the pinned `rpi-image-gen`, compresses the disk image to
  `rapid-pi4.img.xz` with a `.sha256`, and — on a tag only — attaches the
  `.deb`, image, MSI and portable companion to a **draft** GitHub release.
  Draft, not published: the owner publishes after the #12 acceptance run.
- `image/prepare.sh --build` now creates the `-B` work root before `exec`;
  `rpi-image-gen`'s `site/env_init.py` requires `-B` to exist.

**Why.** [#1](https://github.com/2thgun/rapid/issues/1), milestone 0.9.9;
feeds [#12](https://github.com/2thgun/rapid/issues/12). Nothing produced a
flashable card before: every ARM64 build had been made by hand on the Pi.

**Verification.** The dry run surfaced three real defects, each only reachable
once the marker existed, all fixed: the missing work root; an Ubuntu-built
`.deb` whose `libqt6gui6t64`/`qt6-websockets-abi (= 6.4.2)` deps cannot resolve
in the trixie image (Qt 6.8) — now built in a `debian:trixie` container on the
same ARM runner; and an image step that compressed the chroot's
`/boot/initrd.img` instead of the disk image. Hosted dry run `35503601354` and
the `main` dry run `35504339636` are fully green; artifacts `rapid-pi4-image`
257,140,283 B, `rapid-linux-arm64` 2,497,223 B, `rapid-windows-msi` 247,244 B,
`rapid-windows-companion` 296,574 B. `verify.yml` on `main` (`35504332822`)
passes 6/6, including both `cpp-native-arm64` jobs with `-Werror`. Local gate
26/26 Debug and Release. No `-Werror` warning surfaced on ARM64 that WSL's
GCC 13 missed.

**Deployment.** Not deployed. No real `v0.9.9` tag was pushed; the owner tags
after hardware acceptance. Pi lock stayed `free`.

**Outstanding.** The #12 clean-device acceptance run. Guide text for the open
setup AP and the retired browser dashboard was corrected in this pass.

## 2026-09-19 — split the flat cpp/ tree into per-component folders

**Changed.** `cpp/` moved to per-component folders — `runtime/`, `pairing/`,
`setup/`, `archive/`, `log-status/`, `display/`, each with their own `include/`,
`src/`, `tests/` and `CMakeLists.txt`; `cpp/include/rapid` keeps only
`native.hpp` and `lap_boundary.hpp`; `cpp/assets/` and the two whole-package
shell tests are unchanged. 86 files moved with `git mv` (all reported as
renames, moves and content edits in separate commits); no `#include` string
changed spelling, only which include root resolves it. The dependency edge runs
`pairing -> runtime` (not the reverse the task file suggested) to avoid a cycle,
because `pairing.hpp` includes `native.hpp` and `setup.hpp`. Qt resource aliases
(`display/Main.qml`, `assets/steering-wheel-cartoon.png`) were preserved with
`BASE "${CMAKE_SOURCE_DIR}"` and verified by reading the generated `.qrc`.

**Why.** `developer/tasks/retire-cpp-flat-layout.md`; the flat `cpp/src` tree
had grown to dozens of files from several components.

**Verification.** Clean local gate at `36de9a8`: Debug and Release 24/24, the
same 24 target names as `6266a18` (diffed, not counted), Qt-display regression,
launcher recovery, companion build and self-test. The Pi package path was also
run: the `.deb` had the same 45 entries and the same `Depends` as one built from
`6266a18` (only `Installed-Size` 6095 vs 6091, from embedded source paths).
Hosted CI on `main` later passed. Not run: ARM64 before merge, the Pi.

**Deployment.** Not deployed.

**Outstanding.** The one part no automated check covers is the panel's QML load
from `qrc:/display/Main.qml`; a look at the real panel in hardware session 2
closes it. `wiki/Testing.md` had a stale dashboard-test path, corrected here.

## 2026-09-18 — parallel task wave: v3 retirement, Qt rotation, companion download/pairing, setup SSH keys, ACE/iRacing tests, io durability

**Changed.**

- Retired the unauthenticated v3 JSON companion transport on both ends. The
  companion no longer has `--protocol v3`/`legacy_v3`; selecting it (flag or
  config) fails non-zero with a pairing hint. The Pi accepts authenticated v4
  only: the `version == 3` branches, `recording_legacy_` and the v3
  session-ID/timestamp synthesis are gone, and any non-v4 datagram is rejected
  and counted `packets_invalid`. `require_v4` is accepted-and-ignored with a
  one-line deprecation log; `companion_key` remains the valid v4 static-key
  path. ACC's separate UDP broadcast API is unchanged.
- Replaced `xrandr` display rotation with Qt scene rotation:
  `rapid-display-recovery` persists rotation state and keeps the owner
  confirm/rollback machine, and the Qt panel rotates the whole scene (overlays
  included) from that state. The X input matrix is now calibration x the X
  server baseline, identical at 0/180, with 180-degree taps mapped to the
  unrotated screen frame before calibration.
- Added companion acquisition and command-line-free pairing:
  `rapid-setup-server` serves the companion from `/companion/download`
  (unauthenticated static file, SHA-256 shown, same-revision artifact via
  `RAPID_COMPANION_ARTIFACT`), and the companion gained an interactive `--pair`
  manual address/fingerprint entry that reaches the existing pairing client.
  Discovery stays manual; certificate pinning and on-device approval are
  unchanged.
- Added browser-generated SSH key enrollment to the setup page: an Ed25519
  keypair (ECDSA P-256 fallback) generated in the browser; only the public
  `authorized_keys` line is posted to the existing authenticated account
  endpoint and applied through the existing `rapid-account` helper.
- Made privileged request/status files private from creation
  (0644 -> 0600/0640) and fixed `CheckPackage.cmake`'s
  `assert_writable_path()` to read every
  `ReadWritePaths=`/`RuntimeDirectory=`/`StateDirectory=` line.
- Added synthetic ACE and iRacing adapter self-tests built from the official
  shared-memory layouts (iRacing `irsdk_defines.h` var-buffer/session YAML; ACE
  SharedFileOut documentation) at the AC1 self-test's depth, including
  iRacing's three-step steering-lock fallback. Two real ACE adapter bugs were
  found and fixed: the session-type enum used AC1's table, and `tc`/`abs` read
  the action booleans instead of the documented intensity fields.
- Fixed a recorder durability defect that the io crash guard exposed on slower
  CI: channel fsyncs now run concurrently (joined before `spool.json` is
  written) and checkpoint jobs coalesce, so the durable prefix stays within its
  2-second bound under slow sync. Storage stays off the receive path and the
  run-start replay-floor commit is unchanged.

**Why.** Task files `developer/tasks/retire-v3-transport.md`,
`fix-display-rotation.md` (#13), `companion-download-and-pairing-ui.md` (#10),
`auto-ssh-key-enrollment.md` (#28),
`setup-file-permissions-and-verifier.md` (#31/#32) and
`ace-iracing-adapter-coverage.md` (#4 partial); plus the
`rapid-io-recording-crash` failure in hosted PR CI (#17).

**Verification.** Combined head `e9c47a6` passed the clean local gate in Debug
and Release, 26/26 each, with the Qt-display regression, launcher recovery and
the Windows companion build and self-test; the self-test now prints AC1, ACE and
iRacing adapter lines plus the manual-pairing and v3-rejection checks. The
recorder fix was stress-run (`recording-crash` and `recording-slow-sync` 8/8
under a loaded, CPU-pinned condition). Hosted CI passed on the PR head and again
on the `main` merge commit `76c5ff0` (cpp-native Debug/Release, Windows
companion, pairing fixtures). Not run: ARM64, the Pi.

**Deployment.** Not deployed. The development Pi still runs the `7b5e910`
package; its companion kit is already on v4, but the Pi package and companion
must be installed as a matched pair. Pi lock stayed `free`.

**Outstanding.** Hardware session 2/3 acceptance: rotation/touch on the real
panel (#13), setup-page download and clean-account pairing (#10), a real
browser-key SSH login (#28), and real ACE/iRacing driving (#4).

## 2026-09-16 — working rules, coordination board, clean gate, history rewrite

**Changed.**

- `PROJECT.md` gains rules from the 5–15 Sep retrospective: clean builds and
  exit-code logs as the only gate evidence, push the same day, ARM64 before any
  deploy claim, a "Hardware contact" section, tests written from acceptance
  criteria, Windows-generated fixtures for every Windows↔Pi protocol, one
  documentation update per session, and no credentials in notes. `AGENTS.md`
  and `PROJECT.md` make the local board `developer/COWORK.md` (claims, Pi lock,
  messages, current parallel plan) mandatory.
- `developer/Test-LocalCandidate.ps1` (local, untracked) wipes the build
  directories, builds Debug and Release, and logs every command, exit code and
  CTest summary.
- The next-ten-steps plan from the 2026-09-13 demo lives on the board. Findings:
  sessions split because the companion ends a run after 2 s paused (not the
  silence split fixed on 2026-09-13); laps are dropped unless the lap number
  increments; displays poll at 5 Hz with per-packet disk sync under the runtime
  lock; AC/ACC steering is normalised but drawn as radians; recorded LD data is
  intact, but channel names don't bind to MoTeC i2 worksheets; AC1 sends no delta.
- History rewrite, at the owner's request: the 2026-09-15 commits had their
  co-author trailers removed and were force-pushed. Trees are unchanged except
  that source commits now point at the rewritten wiki commits. Old → new:
  source `b86d061`→`561e2d4`, `5784f21`→`baefc10`, `358f26f`→`3f1c69a`,
  `a9aed86`→`55ce378`, `e89ce63`→`9910615`; wiki `d0f194e`→`d584168`,
  `fc12d32`→`3ac9a07`, `4eb14c4`→`c04f32e`, `6cce03e`→`1448794`. Earlier log
  entries keep the old hashes. Bundles of both repositories from before the
  rewrite are in `developer/backups/pre-trailer-rewrite-20260916/`.

**Why.** The demo's latency, session and MoTeC problems, and the
retrospective's finding that hardware contact stopped on 2026-09-10 while
evidence quality slipped.

**Verification.** The clean local gate at the #11 tree passed Debug 11/11
(34.93 s) and Release 11/11 (34.83 s), the browser graph regression, launcher
recovery, and the Windows companion build and self-test
(`.local/sessions/2026-09-16-gate/gate-122546.log`). Rewrite check: each
rewritten wiki commit's tree matched the original; each source commit differed
only in the `wiki` pointer. Not run: ARM64. Hosted CI at the pushed head is
pending.

**Deployment.** Not deployed. The Pi still runs `7b5e910`.

**Outstanding.** Nine drafted issues in `developer/issues/` still need filing
(needs `gh auth login`). Plan steps 1–10 are unclaimed.

## 2026-09-15 - owner-confirmed orientation changes

**Changed.** `rapid-apply`:

- Consumes its request before applying, so a save made during the wait is kept
  and applied next.
- Skips the preview when the saved orientation is unchanged.
- For a changed orientation, previews and writes an `awaiting_confirmation`
  result. It then waits up to 30 seconds (configurable 1 to 120) for a
  confirmation file naming the same settings revision.
- Confirms or rolls back, and reports `confirmed`, `rolled_back`, `unchanged`
  or `failed`.

The setup server adds a CSRF-protected `POST /api/v1/settings/confirm-display`.
Onboarding completion now waits until a changed orientation has been kept. The
Qt panel shows a KEEP card, and the setup page shows a keep button and reports
each outcome. `rapid-apply.service` passes the confirmation file with
`TimeoutStartSec=120`, and `rapid-setup.service` passes the same file; the
package verifier checks both. `calibration` is no longer listed as a pending
settings application, because the panel owns it.

**Why.** [#11](https://github.com/2thgun/rapid/issues/11): the applicator
previewed and confirmed in one step, so the 30-second rollback never protected a
wrong orientation.

**Verification.** WSL x86-64 Release, based on the local calibration commit
`a9aed86` (not pushed): 11/11 CTests passed in 35.28 seconds. New coverage:

- `rapid-setup-tests`: confirmed, timed out with a stale confirmation, and
  unchanged; each checks request consumption.
- `rapid-setup-auth-tests`: CSRF, revision mismatch, completion gating and a
  rejected second confirmation.
- `rapid-qt-tests`: one-shot panel confirmation and prompt clearing.

The inline setup-page script parses, the dashboard graph regression passed, and
`rapid-qt-display` ran offscreen with an awaiting-confirmation fixture and no
QML errors. The rebuilt amd64 package passed `CheckPackage.cmake`. Not run:
local Debug, ARM64, hosted CI.

**Deployment.** Not deployed.

**Outstanding.** Hardware: rollback timing on the real framebuffer and touch,
and the path unit re-triggering after a save made during the wait. #11's other
drills (failed Home Wi-Fi, interrupted onboarding and bad calibration on a clean
device) remain open.

## 2026-09-15 - touchscreen calibration capture

**Changed.** `rapid-display-recovery` now owns the X input
`Coordinate Transformation Matrix`.

- `--calibrate` fits a least-squares affine correction from 4 to 16 normalized
  taps. It rejects collinear taps, residuals over 5%, and implausible scale.
- The result is stored without rotation as a pending change. It is completed
  with `--confirm-calibration` or `--rollback-calibration`.
- Rotation preview and rollback now apply rotation × calibration × the X
  server's own matrix. `--record-input-baseline` captures that matrix at panel
  start.

The Qt panel adds **CALIBRATE TOUCH** to the Wi-Fi menu. It shows five targets,
then a verification tap that must land within 6%, with a 30-second rollback.
The authenticated setup page can start calibration through a key-free
`/run/rapid/calibration-request.json`. `rapid-apply` passes the calibration file
to rotation previews. The package depends on `xinput`, and `rapid-panel` rolls
back unconfirmed calibration at start; the package verifier checks this wiring.

**Why.** [#9](https://github.com/2thgun/rapid/issues/9): only a calibration reset
existed, and nothing wrote or applied the calibration file. xrandr's inverted
rotation turned the picture but not touch input. Replacing the X matrix outright
would also have discarded an established vendor touch configuration.

**Verification.** WSL x86-64 Release on the calibration tree, based on source
`358f26f`: 11/11 CTests passed in 32.68 seconds. New coverage:

- `rapid-display-recovery-tests`: fit recovery under 180°, recomposition,
  confirm/rollback, rejection, vendor baseline, and failing closed without a
  touchscreen.
- `rapid-qt-tests`: capture, verification, confirm, rollback, helper failure,
  external change and the setup-page request.
- `rapid-setup-auth-tests`: CSRF-protected start.
- `rapid-setup-tests`: rotation passthrough.

The dashboard graph regression passed, and `rapid-qt-display` loaded `Main.qml`
offscreen without QML errors. The rebuilt amd64 package passed
`CheckPackage.cmake`. Hosted CI passed at `358f26f` (run `35023662989`) before
this change. Not run: local Debug, ARM64, Windows companion (unchanged). All
`xinput` behavior is exercised through fake programs.

**Deployment.** Not deployed.

**Outstanding.** Real evdev device naming, physical tap accuracy in both
orientations, and persistence across reboot need hardware (Release-Acceptance
§2); #9 stays open. `rapid-apply` still previews and confirms rotation in one
step, so its rollback does not protect a wrong orientation; that belongs to #11.

## 2026-09-15 - repository and documentation cleanup

**Changed.** Source: grouped and extended `.gitignore` (no tracked file becomes
ignored); added `PROJECT.md` and linked it from `AGENTS.md`; rewrote
`HANDOFF.md` as a short current checkpoint; added missing `CHANGELOG.md` entries
for pairing, first boot, settings application and recorder continuity. Wiki:
committed the pending Provisioning note about the fresh-device pairing listener;
restored newest-first order in this log; refreshed the Resume-Work checkpoint
and next-work list. The log reorder moved the entries appended after the
Earlier work footer and fixed mojibake dashes and heading levels. No entry text
changed.

**Why.** A start-of-session audit found `HANDOFF.md` had grown into a dated
history. It had conflicting checkpoints and a corrupted heading. `HANDOFF.md` and
Resume-Work still listed completed work (Windows pairing client, Wi-Fi join,
orientation rollback) as next.

**Verification.** Before editing, at `5bdfc6c`, the WSL x86-64 Release build
passed 11/11 CTests in 26.31 seconds, plus the dashboard graph regression. The
changes are documentation and ignore rules only; nothing was rebuilt afterwards.
Not run: Debug, Windows companion self-test, package verifier, ARM64, hosted CI.

**Deployment.** Not deployed.

**Outstanding.** At the start of this session, source `main` was 220 commits and
wiki `master` 98 commits ahead of their remotes. A separate local worktree on
branch `2thgun-companion-ui-dpapi-rotation` holds uncommitted edits, copied to
an ignored session patch. The wiki remote also has a stray `main` branch, one
commit past an older `master`.

## 2026-09-14 - persisted onboarding completion

- The setup store now records completion only when matching, successfully
  applied device settings and a Home Wi-Fi result are both present. This is an
  acknowledgement of the current revision and cannot let a stale worker result
  complete newer settings.
- Focused setup-auth and first-boot setup regressions pass. Physical
  calibration remains an explicit release-acceptance requirement.

## 2026-09-14 - pinned companion reconnect

- A fresh pairing record now includes the Pi pairing URL, device ID and TLS
  certificate fingerprint. Before a DPAPI-backed companion starts telemetry,
  it re-reads the pinned setup identity over HTTPS and rejects a changed Pi.
- Imported legacy DPAPI credentials remain compatible when they have no paired
  identity record. The Windows native build and CNG self-test pass.

## 2026-09-14 - pairing handshake correction

- The `rapid-pi` TLS pairing listener now also serves the public pinned setup
  identity needed by the companion before it requests a pairing transaction.
- Corrected the Windows envelope client to decrypt with the envelope's
  base64-encoded AES-GCM nonce. The transaction nonce remains bound into the
  HKDF salt and authenticated data; it is not an AES nonce.
- Focused Pi pairing/setup/v4 tests and the Windows native CNG self-test pass.

## 2026-09-14 - calibration recovery endpoint

- Added an authenticated setup action to reset the package-owned touchscreen
  calibration file, with CSRF protection and a regression covering removal of a
  stale file. The setup systemd unit now passes the owned path explicitly, and
  the package verifier checks that wiring.
- The physical calibration procedure and live evdev path still require the
  hardware acceptance run.

## 2026-09-14 - Windows pairing client

- The native Windows companion now connects to the `rapid-pi` HTTPS pairing
  listener, pins the device certificate, submits an ephemeral X25519 public
  key, displays the Pi-compatible verification code, and polls the one-use
  result.
- It decrypts the X25519/HKDF/AES-256-GCM envelope with Windows CNG, stores the
  256-bit telemetry credential through DPAPI, and persists the paired device
  ID and certificate fingerprint beside the protected credential.
- The pinned Zig build and native CNG self-test pass. Clean Windows-account,
  reconnect, revocation and physical first-boot acceptance still require the
  release-hardware run.

## 2026-09-14 - pairing ownership extraction

- Extracted the companion request/result protocol from `SetupAuth` into the
  reusable `PairingTransport` core component. It preserves validation, one-use
  envelope delivery, and no-telemetry-key response behavior while making the
  transport available to `rapid-pi`.
- Focused `rapid-setup-auth-tests` and `rapid-pairing-tests` pass in 1.99
  seconds. The current setup service still hosts that component during the
  transition; the next source step is a dedicated TLS listener in `rapid-pi`
  and removal of pairing credential issuance from onboarding.

`rapid-pairing-tests` now also invokes `PairingTransport` directly: it creates
a key-free request, accepts local approval through the coordinator, and returns
only the encrypted envelope. The isolated test passes in 0.10 seconds.

The coordinator now supports private setup control/state handoffs. A main
program consumes `open`/`cancel` commands, publishes active/pending state and
continues to keep panel metadata secret-free. The regression covers both
commands; the TLS listener and setup-server removal remain the next step.

`rapid-pi` now contains an opt-in TLS host for `PairingTransport` on the
configured pairing port (default 8003), using the persisted setup certificate
and key. It stays disabled by default until setup-server control routes are
migrated, preventing two independent coordinators from being active on a
release image. The Pi runtime and pairing regressions pass after this wiring.

Setup-server pairing transport is now disabled while its authenticated
window/state/panel routes remain available through the private control, state
and approval handoffs. `rapid-pi` is enabled for the packaged configuration and
is the sole credential-issuing endpoint. Setup-auth, network and pairing tests
pass after the split; Windows client and hardware verification remain open.

The rebuilt amd64 package and complete local candidate gate pass with this
configuration: all eleven WSL CTests, browser graph checks, launcher recovery,
the pinned Zig companion self-test and package verifier completed in 27.61
seconds. This remains source/package evidence; ARM64 and physical acceptance
are still required.

## 2026-09-14 - constrained display settings application

- `rapid-apply` now optionally invokes the packaged display recovery utility
  with a preview followed by confirmation when applying an authenticated
  settings revision. The packaged root service supplies the recovery binary,
  persistent state path and display environment; an interrupted preview still
  rolls back at graphical boot.
- The setup regression covers the invocation order and reports rotation as
  applied while retaining only Wi-Fi and calibration in the pending list.
  Focused setup tests pass in 0.63 seconds; the full local candidate gate is
  still required after packaging changes. Physical framebuffer output and
  touchscreen calibration remain hardware acceptance work.

The rebuilt amd64 preview package includes the updated root apply unit and
passes the complete local candidate gate: all eleven WSL CTests, browser graph
checks, launcher recovery, pinned Zig companion self-test and package verifier
passed in 26.62 seconds. ARM64 installation and physical display/touch
acceptance remain open.

## 2026-09-14 — Windows envelope crypto primitives

- The companion now has CNG HKDF-SHA-256 and AES-256-GCM helpers matching the
  Pi envelope contract's salt, info and authenticated-data model.
- The native self-test derives an envelope key, authenticates associated data,
  decrypts the ciphertext and rejects authentication failures through the same
  code path the HTTPS pairing client will use.
- The same gate exports and re-imports a Curve25519 private CNG blob before
  deriving the shared secret, proving the ephemeral key can safely survive the
  request/result boundary in protected process memory.
- Independent RFC 5869 and NIST AES-256-GCM known-answer vectors now guard the
  HKDF and authenticated-encryption implementations against matching bugs in
  a self-generated round trip.
- CNG SHA-256 now derives the exact eight-digit pairing verification code from
  the device identity, certificate fingerprint, transaction, nonce and wire
  public key; a fixed Pi-compatible vector protects the delimiter and endian
  details.
- The packaged Windows launchers now prefer the per-user DPAPI pairing blob at
  `%LOCALAPPDATA%\\raPId\\pairing.key.dpapi`, allowing settings recovery to
  restart without requiring a plaintext `telemetry.key`; legacy demo bundles
  still fall back to their existing key file.
- `developer/Test-LauncherRecovery.ps1` is now part of the local candidate
  gate, checking both launchers preserve that DPAPI-first ordering.
- The companion config example now makes the DPAPI launcher handoff explicit
  and avoids suggesting an environment-variable path that the config parser
  cannot expand.
- The full local candidate gate was rerun after the launcher recovery changes:
  all eleven WSL CTests passed in 26.83 seconds, browser graph freshness passed,
  the DPAPI-first launcher check passed, the pinned Zig companion self-test
  passed, and the amd64 package verifier passed.
- The release handoff was reconciled with the current Qt display: physical
  pairing-code rendering and touch approval are already implemented and tested;
  remaining pairing blockers are the Windows request/envelope/reconnect client
  and hardware acceptance.
- DPAPI credential writes now use a flushed temporary file followed by an
  atomic `MoveFileEx` replacement, preventing an interrupted recovery write
  from leaving a truncated final blob. The sandboxed native self-test covers
  the surrounding crypto path; DPAPI itself requires a real Windows user
  profile for runtime verification.
- DPAPI reads now clear the protected blob on both successful unprotect and
  error paths, including malformed trailing-data rejection.
- The DPAPI writer now enforces the pairing contract's exact 32-byte telemetry
  key size before invoking Windows protection.
- That width guard is now independently exercised by the native self-test with
  a rejected 31-byte input, so the invariant remains covered even in sandboxed
  environments without a Windows DPAPI profile.
- The native fixture self-test now also writes a malformed DPAPI record and
  confirms recovery rejects it before invoking platform unprotect.
- The complete local candidate gate was rerun from this recovery checkpoint:
  all eleven WSL CTests passed in 27.46 seconds, graph freshness and launcher
  checks passed, the pinned Zig companion self-test passed, and package
  verification passed.
- The Debian package verifier now rejects DPAPI, PEM, certificate, PKCS#12 and
  pairing handoff artifacts in addition to keys, databases and runtime state.
  The current amd64 candidate passes the expanded check.
- The candidate gate was rerun after the package rule expansion; the existing
  amd64 package still passes the verifier, and the native companion recovery
  checks remain green.
- Package secret-artifact matching is now case-insensitive, closing a naming
  case loophole while preserving the current candidate's passing result.
- HTTPS pairing integration coverage now generates a real X25519 companion key,
  runs the request/physical-approval/result flow, decrypts the one-use envelope
  and compares it with the Pi's private stored telemetry key. This closes the
  server-side protocol gap; Windows transport orchestration remains pending.
- The full candidate gate passed after this integration change: 11/11 WSL CTests
  in 27.62 seconds, graph and launcher checks, pinned Zig companion self-test,
  and amd64 package verification all passed.
- The HTTPS pairing test now also mutates the transaction identifier before
  decryption and confirms the envelope is rejected, covering transaction-bound
  HKDF salt and authenticated data.
- The complete local candidate gate was rerun after that test change: all eleven
  WSL CTests passed in 28.05 seconds, graph and launcher checks passed, the
  pinned Zig companion self-test passed, and package verification passed.
- Pairing acceptance coverage now provisions two real X25519 PCs through the
  HTTPS and panel flows, decrypts both independent envelopes, revokes the
  second peer and confirms the first remains stored. Windows client and
  hardware reconnect acceptance are still pending.
- The full candidate gate passed after the multi-PC extension: all eleven WSL
  CTests passed in 27.50 seconds, graph and launcher checks passed, the pinned
  Zig companion self-test passed, and package verification passed.
- The release-acceptance runbook now labels that two-PC test as automated
  Pi-side protocol evidence and keeps clean Windows-account, reconnect and
  hardware execution as a separate mandatory gate.
- The same integration now asserts that both HTTPS pairing responses contain no
  serialized `telemetry_key` field while provisioning two peers.
- The complete candidate gate passed after the secrecy assertions: all eleven
  WSL CTests passed in 27.59 seconds, graph and launcher checks passed, the
  pinned Zig companion self-test passed, and package verification passed.
- The multi-PC test now fetches the authenticated peer list after revocation
  and asserts it remains free of telemetry-key fields.
- The complete candidate gate passed after this privacy assertion: all eleven
  WSL CTests passed in 27.82 seconds, graph and launcher checks passed, the
  pinned Zig companion self-test passed, and package verification passed.
- Setup-auth coverage now directly asserts a cleartext companion pairing POST
  fails with HTTP 403 before the pairing route can dispatch; HTTPS remains the
  only transport accepted for customer requests.

## 2026-09-14 — Reusable CNG wire-key export check

- The Curve25519 self-test now routes both generated keys through one reusable
  export helper. It enforces the 72-byte `BCRYPT_ECCPUBLIC_BLOB` shape, checks
  the 32-byte key width, returns only the 32-byte wire segment, and clears the
  temporary CNG blob immediately.
- The pinned local Zig build and native self-test pass with this path, including
  the existing AC1/Content Manager adapter and fixture checks.

## 2026-09-14 — Pairing panel metadata handoff

- The pairing coordinator now writes a private `/run/rapid/pairing.json` handoff
  for a physical panel. It contains only the pending transaction ID, display
  label, verification code and expiry timestamp; companion public keys and
  telemetry keys never enter the panel file.
- The handoff is atomically refreshed when the owner opens, requests, approves
  or polls pairing, and is removed when the request expires, is cancelled or is
  consumed. Native pairing tests cover publication, secret exclusion and
  cleanup. The Qt dashboard now renders the pending label and code; its approval
  target writes the displayed transaction/code to a private local handoff. The
  setup coordinator consumes it before companion result polling, so the panel
  can approve without browser credentials.
- Coordinator operations are serialized so owner polling, companion result
  polling and panel approval cannot race the pending request or peer store.
- Setup authentication coverage now exercises the complete panel handoff over
  HTTPS, including local approval, envelope delivery and one-use consumption.
- One-use consumption now clears the panel handoff before envelope generation
  or peer persistence, so failed completion cannot leave a false request on
  the display.
- Opening or cancelling a pairing window also removes any queued panel approval,
  preventing a stale touch action from applying to a later request.
- Coordinator startup clears both runtime handoff files, so a setup-service
  restart cannot resurrect a pending request or approval action.
- Pairing result queries now validate an exact 32-character lowercase transaction
  ID and reject extra query parameters instead of treating malformed requests as
  pending. The accepted target is now the exact `?transaction_id=` form, which
  also rejects parameters smuggled before the transaction ID.
- Qt dashboard regression coverage now exercises panel metadata rendering and
  creation of the local approval handoff, including the exact transaction/code
  values.
- The dashboard now fails closed if it cannot apply owner/group-only
  permissions to the approval handoff; Qt coverage checks the resulting mode.
- Panel approval is one-shot in the dashboard UI: the control changes to
  `SENT` and disables until the pending transaction changes or disappears.
- The dashboard now validates lowercase hexadecimal transaction IDs before
  showing or approving panel metadata; malformed local state is ignored.
- Coordinator tests also cover malformed approval handoffs being discarded
  without changing the pending request.
- The coordinator requires the approval handoff to contain exactly its two
  contract fields, rejecting injected metadata before approval.
- The pinned Zig Windows build and native companion self-test were rerun after
  the pairing changes; AC1/Content Manager adapter and recorder checks pass.
- The amd64 Debian candidate was rebuilt from the strict pairing endpoint
  checkpoint and passed the package contents, dependency and conffile verifier.
- The complete local candidate gate was rerun from the current tree: all eleven
  CTests, dashboard graph checks, pinned Zig companion self-test and Debian
  package verification passed.
- The Windows companion self-test now performs an actual CNG Curve25519
  key-agreement round trip, establishing the platform primitive for envelope
  decryption before the full pairing client is wired.
- That self-test also exports and validates distinct public-key blobs, covering
  the material that will cross the HTTPS pairing request.
- The export check records the platform's 72-byte Curve25519 public blob shape,
  which will be converted to the 32-byte protocol representation by the client.
- The self-test now validates the CNG header width and extracts the 32-byte wire
  public-key segment, failing if the platform blob layout changes.
- That gate also includes both first-boot missing-half identity failures and
  passed in 26.52 seconds on the current WSL candidate.
- The gate was rerun after strict panel approval-field validation; all eleven
  CTests, graph checks, Windows self-test and package verification passed in
  26.14 seconds.
- First-boot regression coverage now compares the persisted certificate bytes
  and published fingerprint across an interrupted rerun, proving device
  identity is retained with the AP credentials and activation token.
- Fresh-device tests verify that either a missing certificate or private-key
  half fails closed without regenerating identity material.

## 2026-09-14 - first-boot device TLS identity

- `rapid-firstboot` now creates a persistent RSA-2048 private key and
  self-signed certificate in the service-owned setup directory, with an IP SAN
  for the configured AP address. Existing matching files are preserved across
  reruns; a missing half is rejected rather than silently replaced.
- The packaged first-boot and setup units pass those paths, publish an HTTPS
  bootstrap URL, and let the setup server derive the pairing device identity and
  SHA-256 certificate fingerprint from its durable state and certificate.
- The setup regression verifies persistence and private key permissions. Local
  WSL Release CTest (11/11) and browser graph checks pass. ARM64 package rebuild,
  certificate pinning in the companion, and clean-device acceptance remain open.

The authenticated setup page now exposes pairing-window controls: an owner can
open or cancel the window, see the requesting label and comparison code, and
approve the displayed request. This covers browser control-plane behavior;
physical panel presentation and the Windows HTTPS client remain required.

The packaged `rapid-display-recovery.service` now invokes the recovery action at
graphical boot. If a display preview was interrupted before confirmation, it
restores the previous orientation and clears the pending marker before normal
panel use. The isolated regression covers preview, rollback, recovery and stale
calibration reset; physical framebuffer/touch confirmation remains open.

The owner setup page now queries an authenticated pairing-state endpoint, so it
distinguishes a closed window from an open window waiting for a companion and
from a request awaiting code approval. The setup-auth regression covers the
state response and the page passes JavaScript syntax validation.

Firstboot bootstrap status now includes the 64-character SHA-256 fingerprint of
the generated device certificate. The AP provisioner validates that field, and
the setup regression covers its format, giving the companion a local source for
the explicit pin before the HTTPS pairing client is complete.

The native HTTPS network regression now validates that the secure setup status
response itself contains a lowercase 64-character certificate fingerprint;
this guards the discovery handoff used by the companion pin probe.

The latest amd64 CPack artifact was rebuilt from the same source and passed the
Debian package contents, dependency, service and conffile verifier after the
fingerprint and recovery changes.

The owner setup page polls the pairing-state endpoint once per second while the
window is open, discovering a new request without a page refresh and stopping
the timer when the window closes or the owner signs out.

## 2026-09-14 — Companion HTTPS request boundary

- Pairing POST requests now use HTTPS and the physical pairing window as their
  trust boundary; they no longer require a browser-only `Origin` header.
- The setup-auth regression covers this native-client shape and the complete
  owner approval/envelope replay path. The full local WSL CTest gate remained
  green at eleven of eleven tests.

## 2026-09-14 — Pairing API state transitions

- Connected `PairingCoordinator` to `SetupAuth` with HTTPS-only companion
  request/result routes and authenticated owner window, pending-code and
  approval routes. The result endpoint consumes an approved envelope only once.
- Added CLI identity arguments and rejected pairing configuration without both
  a device ID, certificate fingerprint and TLS key pair.
- The setup-auth regression now exercises request, code approval, encrypted
  result retrieval and replay rejection. The full local WSL Release gate passed
  all eleven CTests and the graph regression.
- This is transport and state integration. Physical panel approval,
  certificate provisioning/pinning and the Windows DPAPI client connection are
  still required for the customer pairing acceptance.

## 2026-09-14 — Current ARM64 package audit

- Rebuilt the preview Debian package from the exact staging source after the
  pairing coordinator changes. The package verifier passed its content,
  dependency, service-policy and conffile checks.
- The verifier explicitly requires `rapid-apply`, `rapid-wifi` and both of
  their systemd service/path units. This establishes that those files are in
  the newly built candidate; it does not establish that they are installed on
  the development Pi.
- Read-only inspection of the live Pi found the applicator and Wi-Fi worker
  units absent from its older `0.1.0~preview1` installation. The new package
  was not installed, and no live configuration or service was changed.
- This closes an artifact-content uncertainty only. Fresh-device installation,
  reboot, AP recovery, Home Wi-Fi recovery and physical acceptance remain open.

## 2026-09-14 — Local build and setup HTTPS transport

- Installed Ubuntu 24.04 under WSL2 and mirrored the repository CI dependency
  set. The full Linux/Qt build now runs locally against the mounted source tree;
  x86-64 binaries remain development checks and are not Pi artifacts.
- Added an optional TLS listener to the setup server. Supplying both certificate
  and private-key paths enables TLS 1.2+ with certificate/key matching and the
  existing bounded request handling; omitting both preserves loopback HTTP for
  first-boot compatibility. A real generated-certificate HTTPS request passed
  in the local network regression.
- The local CTest gate passed all eleven tests after the transport regression
  was isolated and corrected. Pi ARM64 and fresh-device acceptance remain
  required before release claims.

## 2026-09-14 - live display path and package discrepancy

- Read-only inspection of the development Pi found Xorg running the GPIO panel
  through `/dev/fb0` and `fbdev` at a fixed 480×320 mode. `xrandr` exposes no
  usable rotation transform. Touch is the `ADS7846 Touchscreen` on
  `/dev/input/event0`, with the current evdev calibration retained by Xorg.
  Orientation recovery therefore needs coordinated framebuffer and input
  transforms plus a rollback path; an `xrandr --rotate` shortcut is not valid
  for this hardware.
- The installed live package reports version `0.1.0~preview1` and has the
  runtime, setup, display and network units enabled, but the inspected system
  has no `rapid-apply` unit or applicator binary. This is deployment evidence,
  not a live repair; the Pi was not modified.

## 2026-09-14 - pairing approval to private peer storage

- Added a transport-agnostic pairing coordinator that consumes one approved
  pairing-window request, derives a stable peer ID from the companion public
  key, stores the generated telemetry key in the private setup database and
  returns only the encrypted X25519 envelope. A second consume cannot reuse
  the approved transaction.
- The coordinator regression proves approval, private peer creation, envelope
  decryption and single-use consumption. The exact ARM64 Release gate passed
  all ten CTests in 16.80 seconds in isolated staging. HTTPS/TLS, the panel,
  Windows DPAPI and the HTTP transport remain required integration work.

## 2026-09-14 - pairing key envelope primitive

- Added the Pi-side cryptographic primitive required by the pairing contract:
  an ephemeral X25519 exchange derives a 256-bit key through HKDF-SHA-256,
  then encrypts a fresh 256-bit telemetry key with AES-256-GCM. The transaction,
  nonce, device ID and both public keys are bound as authenticated data.
- Envelope binary fields are base64 encoded (`nonce`, `ciphertext`, `tag`) and
  the ephemeral public key is lowercase hexadecimal. The matching decryptor is
  covered by a round-trip test and rejects tampered ciphertext or tags.
- This is protocol groundwork only. No HTTP endpoint, TLS certificate flow,
  panel approval, Windows DPAPI storage or peer-store integration is claimed.
  The exact ARM64 Release gate passed all ten CTests in 16.72 seconds; the live
  Pi was untouched.

## 2026-09-14 - authenticated settings application retry

- The setup page now exposes a retry action when the constrained hostname
  applicator reports a terminal failure. `POST /api/v1/settings/retry` requires
  the owner session, CSRF token and current revision, then queues the persisted
  settings without creating a new revision or asking the owner to retype them.
- The route rejects missing CSRF, stale revisions and unavailable queues. The
  setup UI and regression cover the failed-result, retry and queue transitions.
  The exact ARM64 Release gate passed all ten CTests in 17.03 seconds in
  isolated staging. Orientation and touch recovery remain separate work.

## 2026-09-14 - accurate settings queue recovery state

- Authenticated settings status now reports `apply_queued` only while the
  protected request file actually exists as a regular file. It no longer tells
  the browser that work is queued merely because the applicator is configured.
- The setup-auth regression covers the empty queue, a newly queued revision
  and the consumed-request state. The exact ARM64 Release rebuild passed all
  ten CTests in 16.97 seconds in isolated staging. This reports queue state;
  orientation, calibration and setup completion still require their own
  recovery flows.

## 2026-09-14 - prevent v3 fallback after paired-key revocation

- Paired-key mode now rejects legacy v3 packets even when its live key set is
  empty. Revoking the last remembered PC therefore cannot reopen an
  unauthenticated telemetry path.
- The v4 regression signs the same revoked-mode scenario with a v3 status
  packet and requires rejection. The exact ARM64 Release rebuild passed all
  ten CTests in 16.92 seconds in isolated staging. The live Pi was untouched.

## 2026-09-13 - pairing approval comparison hardening

- Pairing-window approval now compares the eight-digit verification code with
  a constant-time comparison. A wrong-prefix attempt keeps the same pending
  request available until the existing bounded-failure limit is reached.
- The exact pairing source and test paths were rebuilt in the isolated ARM64
  staging tree; all ten Release CTests passed in 16.74 seconds. The live Pi
  and its paired keys were not modified.

## 2026-09-13 - paired-PC store change audit correction

- The idempotent remembered-PC update and non-finite timestamp validation are
  published in source `171171d` and are now verified by an exact-path ARM64
  Release rebuild. All ten CTests passed in 16.83 seconds. An earlier
  17.65-second result was invalid because
  those files had been copied outside the CMake source paths; it is not used as
  evidence for that change.

## 2026-09-13 - ARM64 Release gate after demo fix

- The complete ARM64 Pi Release build now passes all ten CTests, including Qt,
  setup authentication, fresh-state initialization, v4 authentication, pairing,
  network delivery, archive recovery, native recorder continuity and log status.
  Total CTest time was 17.04 seconds in the isolated staging tree.
- Generated `rapid_0.1.0~preview1_arm64.deb` passed the package verifier for
  contents, dependencies, conffile preservation and service ownership/listener
  boundaries. The package remains a preview artifact and was not installed on
  the live Pi.
- The full gate exposed and corrected two source issues: the authenticated
  settings GET response now reports whether its root application request is
  queued, and idle recorder status no longer overwrites a valid v4 wire session
  ID in the runtime snapshot. Setup constructor initialization was also made
  warning-clean under the Pi's `-Werror` build.

## 2026-09-13 - recorder continuity across brief companion dropouts

- The recorded ACC demo exposed a mismatch between the companion and Pi
  recordings. One continuous 12-and-a-half-minute companion recording was
  finalized as five Pi bundles when the receiver saw packet silences of only
  1.5 seconds. The Pi did preserve and publish the received samples, but the
  resulting fragments made the completed-lap view and network folder appear to
  omit the later driving.
- The runtime now marks the dashboard disconnected after 1.5 seconds without a
  packet while retaining the recorder's spool and session identity for ten
  seconds. A normal `ready`/`waiting` status still finalizes immediately; an
  actual ten-second silence finalizes with the `disconnected` reason.
- The native regression exercises the 1.6-second disconnect/resume path and
  requires the resumed sample to remain in the same un-published recording. It
  passed in an isolated ARM64 Pi Release build. No live service, package or
  recording was modified during that validation.
- The demo's final ACC bundle is present on the Pi with all received samples.
  The Codex sandbox account was denied access to `\\rapid\Telemetry`, whose
  Samba share requires the `rapid` user. Validate the user's Explorer
  credentials and refresh behavior separately before release acceptance.

## 2026-09-13 - physical pairing-window core

- Added a private C++ state machine for the future physical pairing window. It
  uses CSPRNG transaction/nonce values and deterministically derives the
  eight-digit comparison code from the device identity, certificate fingerprint
  and companion public key.
- The registered native regression covers one pending request, cancellation,
  two-minute expiry, the five-failure limit and one-time approval consumption.
  The core has no HTTP route, panel integration, credential envelope or Windows
  storage yet; those remain required before customer pairing can be claimed.
- A failed code retains its one pending transaction until the fifth attempt,
  preventing retry from silently replacing the code the user compares on the
  panel. The fifth failure erases that request and closes the window.
- Cancellation, expiry, replacement and terminal failure explicitly cleanse
  pending comparison material before releasing it; consuming approval also
  removes the comparison code from the returned transaction state.
- The pairing-window object also cleans pending state during ordinary
  destruction and cannot be copied, avoiding duplicated transaction material.

## 2026-09-13 - fresh-image service-boundary package gate

- The Debian package verifier now extracts and checks the installed first-boot,
  AP provisioner and setup-server units. It requires the private state/token to
  be created as `rapid`, retains root only for NetworkManager provisioning, and
  checks the exact bootstrap listener and token paths.
- A disposable tar-backed package fixture executed the full verifier, including
  service extraction, dependency and conffile checks; its injectable package
  tool remains `dpkg-deb` by default for real Linux builds. The browser graph
  regression also passed. A generated package check remains pending the
  unavailable native C++ compiler and Pi package build environment.
- The same fixture was intentionally changed to run setup management as root;
  the verifier rejected it at the required ownership/listener assertion.

## 2026-09-13 - live paired-key revocation

- When startup adopts paired-PC records from private setup state, the Pi now
  refreshes that key set at most once per second. An owner revocation therefore
  takes effect without restarting telemetry or publishing a key/control file.
- If the final paired PC is removed, the receiver rejects all v4 packets rather
  than silently returning to a legacy configured shared key. The v4 regression
  exercises that no-fallback boundary. This supplies live revocation for
  existing records; the physical approval and Windows pairing handshake remain
  unimplemented.

## 2026-09-13 - paired replay storage boundary

- Paired-PC key namespaces now apply only to the receiver's private replay
  watermark rows. The dashboard, recording pipeline and exported session ID
  retain the raw 32-character v4 wire run identifier, so pairing does not leak
  a derived key fingerprint or alter the public session identity.
- Extended the Windows v4 fixture regression to assert that a packet accepted
  through the paired-key set exposes exactly that raw identifier. Native C++
  execution remains pending a usable compiler on this workstation.

## 2026-09-13 — Paired-key receiver foundation

- The v4 receiver now accepts a bounded set of up to 16 configured telemetry
  keys as well as the legacy single key. This is only a migration foundation:
  persistent PC identity, per-PC replay state, approval, revocation and the
  Windows encrypted handshake are not implemented yet.
- Persisted v4 run watermarks are namespaced by the authenticated paired key,
  preventing separate trusted PCs from colliding on the same random run ID.
- Windows-produced v4 fixtures now cover selection of one correct key from a
  paired-key set while the legacy shared key is deliberately incorrect.

- Setup schema v3 adds private bounded remembered-PC records. Tests cover
  secret-free listing, individual revocation and the 16-PC limit. The handshake
  has not been connected to these records yet.
- When setup state is enabled, the Pi runtime now imports its paired telemetry
  keys directly from that private store at startup rather than exposing them in
  browser responses or a public configuration file.
- Authenticated owner APIs now list remembered PCs without key material and
  revoke one record with CSRF protection; HTTP regression coverage verifies both.
- The setup page renders that key-free list and provides individual owner
  revocation controls without requiring a terminal.

## 2026-09-13 — Protected Home Wi-Fi handoff

- Added an authenticated CSRF-protected Home Wi-Fi request route and setup-page
  form. Passwords are accepted once, cleared in the browser and never returned
  by setup APIs or the controller state.
- Added `rapid-wifi`, a constrained root service that validates a one-time
  request, recreates only the fixed `rapid-home` profile through `nmcli`, bounds
  the connection attempt and restores `rapid-setup` if it fails.
- Added mocked native coverage for the fixed profile command sequence. Native
  compilation and actual AP/Home recovery remain unverified on this workstation.
- The browser now polls only the revision-matched, secret-free Wi-Fi result and
  reports either connection or AP-restored failure to the owner.
- The validator accepts WPA passphrases and the valid 64-character hexadecimal
  pre-shared-key form; mocked coverage exercises the latter.

## 2026-09-13 — First-boot AP and constrained hostname application

- Added protected, device-specific first-boot setup details: a random AP SSID
  and password, setup URL and one-time owner-enrollment token. The Qt panel
  reads this local status record and shows it as a physical setup card; runtime
  HTTP APIs do not expose the secrets.
- Added the root-owned `rapid-provision` service, which validates the bootstrap
  record and configures only the fixed `rapid-setup` NetworkManager profile on
  wlan0 through fixed argument lists. The AP-bound setup server uses an exact
  configured Host/Origin and requires the private enrollment token.
- Owner enrollment immediately clears bootstrap details from the card. The AP
  recovery profile and private setup-state secrets are retained.
- Added a root `rapid-apply` path/service boundary. Authenticated profile saves
  queue an exact validated request; the applicator currently invokes only
  `hostnamectl set-hostname` with the validated hostname. It returns a
  revision-matched, secret-free completion or terminal-failure record. A failed
  request is consumed, preventing an endless systemd path retry; saving again
  is the explicit retry.
- Verification in this workspace: diff checks, dashboard graph regression and
  shell syntax passed. Native C++/Qt tests and real Pi AP, display, reboot and
  Wi-Fi behavior remain unverified because this workstation has no usable C++
  toolchain and the development Pi is not reachable with its configured key.

## 2026-09-13 - bootstrap-card lifecycle

- A successful token-authorized owner claim now removes bootstrap details from
  the protected local status file immediately. This clears the physical setup
  card without a reboot while retaining device identity and AP recovery state.
- Auth tests cover status transition and confirm that the token data is removed.

## 2026-09-13 - constrained hostname application

- Authenticated profile saves now queue the exact validated settings document
  for a root systemd path unit. The new C++ applicator rejects other shapes and
  only invokes hostnamectl with the validated hostname; it cannot run a
  browser-supplied command.
- Rotation, Wi-Fi join and setup completion remain deliberately unapplied until
  preview/rollback and recovery behavior exists. The setup page now labels this
  distinction and reports when hostname application was queued. Native coverage
  for this new path still needs a Linux compiler.

## 2026-09-13 - first-boot activation token state

- The C++ first-boot initializer now generates a private 256-bit activation
  token plus device-specific AP credentials for an unclaimed device, writes
  setup address/credential information only to the protected local first-boot
  status file, and preserves those values when the initializer runs again.
- Added a first-boot subprocess integration path to the setup persistence test.
  It checks the configured local URL, token format and interrupted-onboarding
  preservation. It has not run locally because this workstation has no C++
  compiler or usable Pi SSH authentication.
- AP creation, token display, package wiring and browser exposure remain
  pending; this change does not alter the installed Pi.

## 2026-09-13 - constrained setup AP provisioner

- Added the root C++ rapid-provision service. It accepts only the generated
  rapid-setup profile inputs, configures the NetworkManager WPA2 shared AP with
  bounded activation, and has no browser command path or shell interpolation.
  It becomes a no-op after owner enrollment, retaining the AP profile for
  Home-to-AP recovery.
- Package and image wiring order first-boot state, AP provisioning, the
  AP-bound setup server and the network mode worker. The packaged setup server
  now receives its private token file and fixed AP listener address.
- The isolated setup test launches the provisioner against a fake executable
  and checks profile creation, credentials, address and activation arguments.
  This new native coverage has not run locally because no Linux compiler or Pi
  authentication is available. Physical display and hardware AP acceptance
  remain pending.

## 2026-09-13 - first-boot physical setup card

- The Qt dashboard model now reads only the protected local first-boot status
  file and displays a full-panel setup card while bootstrap details exist. The
  card includes the generated SSID, AP password, local setup URL and grouped
  activation token; runtime HTTP responses remain secret-free.
- Added isolated Qt coverage using a temporary first-boot status file. It checks
  rendered AP identity and grouped token text without touching a real panel.
  The build/test remains pending Linux Qt availability and physical touchscreen
  acceptance.

## 2026-09-13 - AP setup-server boundary

- Added an explicit numeric IPv4 listener option to the C++ setup server for the
  future setup AP. Loopback remains its default. A non-loopback listener refuses
  to start unless an unclaimed device has a valid private activation-token file.
- Host and Origin checks now derive from the configured listener address rather
  than browser input, preserving the DNS-rebinding boundary for the AP flow.
  Direct authentication tests cover successful token-authorized AP enrollment
  and rejection of the loopback authority.
- This does not create an AP, generate/display a token, expose the packaged
  service, apply settings or establish first-boot acceptance. Native CTests still
  need a Linux build environment; local browser graph regression and diff
  whitespace checks passed.

## 2026-09-13 - session close and resume checkpoint

- Confirmed source/wiki working trees were clean and no child agents were active.
- Hosted verification for documentation checkpoint `b5a199e` passed in
  [run 34716780316](https://github.com/2thgun/rapid/actions/runs/34716780316).
- Reviewed open issue acceptance criteria: no issue qualifies for full closure.
  Wheel-unit source correction is complete, but #7 still requires real AC1/ACC
  evidence. Other release blockers remain as listed in Release-Acceptance.
- No new implementation or deployment. Resume with AP creation and physical
  activation-token display; the tested enrollment source is `6d3ee81`, and
  last recorded production package remains `7b5e910`.

Entries describe completed work and verification. Historical deployment states
are snapshots; [Resume-Work](Resume-Work) is the current checkpoint.

## 2026-09-12 - documentation and wiki reconciliation

- Reconciled README, handoff, resume guide, architecture and testing with source
  `6d3ee81`. The current suite contains nine CTests. Separated current enrollment
  code from the older ARM64 candidate and last recorded installed package.
- Confirmed hosted verification for `6d3ee81` succeeded in run `34716119927`;
  Wi-Fi correction `f69f2b8` also passed in run `34715344509`.
- Preserved dated historical measurements. Clarified that browser enrollment
  remains opt-in/loopback-only and does not complete the fresh-Pi setup flow.
- Corrected image build instructions to require a new empty output directory
  after validation; aligned next-work ordering with the remaining release gates.
- This audit changes documentation only; no device deployment or hardware
  acceptance was performed. See Wiki-Audit for scope and remaining blockers.

## 2026-09-12 - browser owner enrollment implementation

- Added an opt-in C++ browser enrollment route and owner-creation form. Exact
  Host/Origin checks, JSON-only requests, a private 256-bit activation token,
  bounded attempts and Argon2id password storage protect initial owner creation.
- The token file must be a private, regular, unlinked service-owned file. Token
  material is excluded from API responses; the owner claim persists across
  restart and cannot be replaced by replaying a token. Once owned, the bootstrap
  file may be removed without blocking normal sign-in.
- Added auth regression coverage and real HTTP enrollment/login/settings
  integration coverage. Browser script syntax and graph regression passed.
  The isolated Pi Release build passed all nine CTests in 14.57 seconds,
  including real HTTP token-file enrollment followed by owner login/settings.
  Build/test evidence is under `/home/rapid/.local/enrollment-work`. Hosted CI
  subsequently passed for `6d3ee81` in run `34716119927`.
- The server remains loopback-only and packaged browser enrollment stays
  disabled. AP creation, physical token display, privileged setting application,
  pairing, calibration and clean-image acceptance remain outstanding. No live
  services, Wi-Fi profiles or production owner state were changed.

## 2026-09-12 - Wi-Fi failure reporting correction

- AP and Off requests now propagate NetworkManager failures before reporting
  success. Radio activation and status-file preparation also propagate errors
  explicitly because conditional shell function calls disable `set -e`.
- Added a CTest shell regression using mocked NetworkManager calls. Success,
  AP/Off failure, Home-to-AP recovery, complete connection failure, radio failure
  and status-file failures passed locally. The original worker fails the AP
  rejection test, confirming the test detects the reported defect.
- Re-audited the changed control flow and package wiring. No further findings
  in that scope. No deployment or live Wi-Fi change was performed. Hosted CI
  subsequently passed for `f69f2b8` in run `34715344509`.

## 2026-09-12 - issue-fix audit corrections

- Fixed the ACE/iRacing Windows self-test namespace error found by an actual Zig
  build. Corrected setup capability reporting and pairing key-storage design.
- Kept image assembly blocked behind an explicit absent release marker; the
  state-only first-boot executable cannot unlock a customer image. Image output
  directories must now be empty to prevent stale evidence reuse.
- Added the bounded Home-to-AP worker and vendor unit to the Pi package/image
  inputs. This supplies network recovery but does not implement AP creation,
  owner enrollment or the remaining first-boot flow.
- The Windows Zig companion self-test and browser graph regression passed.
- Hosted Windows companion and Linux Debug/Release verification passed in
  Actions run `34714482247` for source `194e8a1`.
- An isolated Pi Release build passed all eight CTests. ARM64 CPack generation
  and package-content checks passed; the package SHA-256 is
  `5100f3412cb410d6402ec963dccb5cfd2664568973a9c63e2bcd46c10925cb26`.
- The image guard returned exit 2 with
  `blocker=firstboot_customer_flow_incomplete`, and reuse of its nonempty output
  directory returned exit 1. No image was assembled and nothing was deployed.

## 2026-09-12 - saved setup profile editing

- Added an authenticated `POST /api/v1/settings` route to the loopback C++
  setup server. It accepts the exact validated desired-profile document plus a
  revision, requires the existing same-origin JSON, session and CSRF protections,
  and returns a conflict rather than overwriting a newer change.
- The local `/setup` page now edits only hostname and 0/180-degree orientation.
  It clearly labels those values as saved preferences: no Wi-Fi, display or
  other privileged system change is applied.
- Added unit coverage for CSRF, persistence, stale revisions and invalid shape;
  extended the native HTTP integration test for the live server route. Native
  CTest execution remains unavailable on this Windows workstation because it
  has neither an available C++ compiler nor the Linux runtime dependencies.

## 2026-09-12 - wheel angular-speed units

- Verified the Assetto shared-memory field at offset 104 is per-wheel angular
  speed. raPId already preserves it as `rad/s` in companion metadata and MoTeC
  channel definitions; no tyre-radius conversion is valid across cars.
- Corrected the browser and Qt Vehicle pages from `km/h` to `rad/s`, and added
  the CI dashboard check that rejects either display reverting to km/h.
- Static label verification passed locally. The Node-based dashboard test runs
  in hosted CI; Node is not installed on this Windows workstation.

## 2026-09-12 — Hardware acceptance runbook

Source checkpoint: documentation-only pending commit.

- Added one physical sign-off runbook for the packaged Pi reboot, panel/touch,
  AC1/Content Manager, ACC and MoTeC checks required by [#6](https://github.com/2thgun/rapid/issues/6).
- The runbook distinguishes observed hardware outcomes from prior synthetic,
  screenshot and package checks. It includes the live-state values required to
  prove v4 acceptance and recording while driving.
- No Pi connection, reboot, deployment, simulator session or physical test was
  performed for this documentation update. Issue #6 remains open.

## 2026-09-10 - wiki information audit

- Checked current wiki guidance against runtime/configuration, package units,
  network worker, companion/installer source and CI. Corrected source-tree
  deployment instructions, AP fallback guarantees, v4 requirements, installer
  distinctions, test commands, data paths and validation claims.
- Recorded scope, corrections and verification limits in [Wiki audit](Wiki-Audit).
  Internal page links and whitespace checks passed. Hosted verification for
  `9d9ef98` was confirmed successful; no runtime or device changes were made.
- Opened [#7](https://github.com/2thgun/rapid/issues/7) for the concrete rad/s
  versus km/h wheel-speed inconsistency. Existing installation and hardware
  acceptance issues remain open. Historical measurements remain dated evidence.

## 2026-09-10 - review closeout

- Corrected stale deployment statements in the handoff, Resume-Work and
  Provisioning. Distinguished the four packaged services from the retained
  network worker. Corrected ACC instructions against the native adapter: shared
  memory is opened automatically; Content Manager belongs to the AC1 path.
- Marked Get Started's image/setup/pairing steps as future functionality.
  Fresh installation remains tracked in [#1](https://github.com/2thgun/rapid/issues/1).
- Rechecked the live Pi: all four package services and the retained network
  worker were active; runtime used its vendor unit with zero restarts. Uptime
  confirmed there had been no reboot since migration. Boot, physical touch and
  live simulator acceptance are tracked in [#6](https://github.com/2thgun/rapid/issues/6).
- Re-ran image metadata resolution and the `--build` guard on the Pi. Resolution
  passed; build refused the package without first-boot provisioning and returned
  the expected exit code 2. No image was built and no card was written.
- Documentation diffs passed whitespace checks. Runtime source was unchanged;
  earlier CTest results remain scoped to source `7b5e910`.

## 2026-09-10 - packaged Pi deployment and image profile

- Installed the tested ARM64 package on the live Pi while recording was idle.
  Preserved the v4 key, existing database and telemetry recordings under a
  timestamped `/var/backups/rapid/package-*.old` rollback directory, and moved
  runtime data to `/var/lib/rapid` without deleting the old tree.
- Packaged `rapid`, `rapid-display`, `rapid-log-status` and `rapid-setup`
  were active with zero restarts. The existing `rapid-network-mode` worker was
  retained and active; it is not supplied by the package. Health, setup status,
  Home network mode and the dashboard screenshot passed checks at 480x320.
  The rollback timer was stopped after confirmation; backup remains available.
  Reboot recovery is pending because the attempted reboot was interrupted.
- Added `image/` profile for Pi 4 ARM64 Debian 13, PiScreen/fb_ili9486 at the
  observed 90-degree base rotation, NetworkManager and the tested package.
  Pinned rpi-image-gen revision `d1021e82dd578b588cc3b4d45cd7b4b86e57b796` and
  validated the layer/config dependency graph on the Pi. No image was generated.
- Image build remains gated: `rapid-firstboot.service` and AP/owner provisioning
  are not packaged yet. Do not run `--build` until that service exists;
  `image/prepare.sh` validation is the current safe check.

## 2026-09-10 - owner management and single-package preview

- Added a separate loopback-only C++ management server and browser sign-in/profile
  page. Argon2id owner credentials migrate into schema 2; identity/revision stay
  intact. Sessions expire/revoke on restart, with login throttling, origin/host
  validation and CSRF protection. Settings remain read-only and unapplied.
- Added a CPack Debian recipe for runtime, Qt panel, log monitor, management,
  assets and installed-path service/config files. No credentials are bundled and
  services are not automatically enabled. Packaged runtime requires a v4 key.
  See [Pi package](Pi-Package) for commands and remaining image/onboarding gaps.
- Confirmed Pi 4 Model B Rev 1.4, ARM64 Debian 13, 480x320 display; this boot took
  23.976 seconds. Existing runtime/display/network services were active.
- Built in an isolated Pi directory, leaving the installed dashboard untouched.
  Corrected stale objects after timestamp-preserving transfer, a Boost CSP
  header lookup unavailable on the Pi, and the ignored package-default config.
- Final source `7b5e910`: all eight CTests passed on the Pi (13.43 seconds).
  ARM64 Debian assembly and package contents/dependencies/conffile checks passed.
  Extracted-package binaries/assets also passed the HTTP/UDP/recording/archive
  and owner-login integration smoke test. This was extraction, not installation.
- [Hosted verification](https://github.com/2thgun/rapid/actions/runs/34473689994)
  passed Windows and Linux Debug/Release; Release also built/checked the amd64
  preview package. No source behavior changed in the subsequent docs checkpoint.
- Saved the ARM64 package under ignored source `dist/` and raw evidence under
  `.local/sessions/2026-09-10-setup-auth/`. Package checksum and limitations are
  recorded in [Pi package](Pi-Package). Existing Pi services stayed active and
  the production runtime was idle. No live service replacement was performed.
- Next: physical/AP-authorized browser enrollment, HTTPS and the privileged C++
  setting-application service, then image assembly and spare-card acceptance.

## 2026-09-10 - provisioning foundation

- Saved the agreed image, browser setup, landscape calibration, multi-PC
  pairing and companion distribution plan in [Provisioning](Provisioning).
- Added opt-in C++ setup persistence with unique identity, schema validation,
  transactional updates, revision conflict detection and private state storage.
- Added read-only `/api/v1/setup`; settings and credentials are not exposed.
  Disabled by default. No network/display configuration is applied.
- Added dedicated recovery/validation tests and HTTP integration assertions.
- Source and wiki refs were current before editing. `git diff --check` passed.
  This Windows host has no Linux/WSL toolchain. Source `f55bf82` passed
  [hosted verification](https://github.com/2thgun/rapid/actions/runs/34456072961):
  Windows companion/MSI and Linux Debug/Release, including the new setup tests.
- No Pi deployment, secret migration or existing configuration changes.
  Next: authenticated management and the privileged C++ service boundary.

## 2026-09-10 — hosted CI failure investigation

- User reported repeated failed workflows. Confirmed the latest ten runs failed;
  the latest Windows build/MSI passed while both Linux CTest jobs failed.
- Logs identified "network setting queues AP mode". The temporary control path
  was set in the archive child process, not the Pi child process. The Pi test
  therefore addressed the default production control directory.
- Source fix `973dbee` moves the override into the Pi test process and checks
  Home, AP and Off requests against the isolated request file.
- [Hosted verification](https://github.com/2thgun/rapid/actions/runs/34420549719)
  is the source of truth for this fix. Prior local/Pi passes did not establish
  hosted success. No production runtime or Wi-Fi settings changed.

## 2026-09-10 — wiki and resumable repository

- Moved guides from source docs/ and the detailed companion README into the wiki.
- Linked the wiki as a Git submodule so recursive clones include documentation.
- Added a short source HANDOFF and AGENTS conventions. Future temporary session
  artifacts use ignored .local/sessions; durable progress belongs in this log.
- Imported sanitized historical work records and reconciled current next steps.
  Private credentials, paired demo kits and raw machine logs were not published.
- Updated offline demo packaging to read the pinned wiki checkout.
- Verification: wiki returned HTTP 200; internal wiki links and private-data
  scan passed. A fresh recursive GitHub clone included HANDOFF and Resume-Work.
  Packaging from that clone exported all nine offline guides using an inert
  executable fixture and a public test key; local guide links resolved.

## 2026-09-09 — Qt repair, verification and source cleanup

Source checkpoint: [bd92a46](https://github.com/2thgun/rapid/commit/bd92a46).

- Restored missing dashboard fields across Drive, Timing, Vehicle and Tyres.
  Added larger navigation buttons and a bordered Wi-Fi menu.
- Fixed graphs calling a function on the wrong QML object by introducing
  HistoryPlot.qml. The graphs are vertically stacked with grids, fresh-source
  deduplication and gaps for menu states, invalid channels and HTTP failures.
- Added HTTP transfer timeouts and isolated Qt model regression checks.
- Pi Release build and five native CTests passed; Qt model test passed separately.
  Checked screenshots of all five pages and the Wi-Fi selector after X input.
  A loopback-only C++ fixture demonstrated changing lines and idle gaps.
- Deployed Qt through rapid-display with software rendering. Runtime, display,
  network controller and log monitor were active with no display restart loop.
- Removed unused prototype parser/state/UDP code, obsolete PowerShell telemetry
  implementations, desktop autostart and stale protocol/migration documents.
  Recovery copies remain outside the public source tree.
- Real AC driving, physical finger checks and a new cold boot remain unverified.

## 2026-09-09 — initial Qt deployment and corrective rollback

- Added optional Qt scaffolding, installed Qt dependencies and compiled on the Pi.
- Fixed undeclared QML delegate indexes and replaced the invisible root Item
  with an explicit Window during the first smoke tests.
- Initial promotion was premature: user reported reduced data, poor layout and
  missing graphs. Restored the Chromium service while repairing Qt.
- Added Home/AP/Off API and controller support. Home is the worker's startup mode.
- Later Qt repair and promotion are recorded above. Early claims of full Qt
  completion were superseded by the visual regression report and repair.

## 2026-09-09 — boot delay and Home Wi-Fi default

- Traced the multi-minute login console to a leftover NoCloud provisioning task
  rebuilding the runtime and restarting services on ordinary boots.
- Archived the old seed, replaced it with inert configuration and disabled
  cloud-init after provisioning. Preserved installed services and private state.
- Verified a subsequent boot completed in approximately 22.3 seconds, with the
  graphical target around 18.3 seconds. This measurement preceded final Qt repair.
- Pinned the intended Home profile through a private environment file and gave
  Home higher autoconnect priority than AP. Added explicit panel mode selection.
- Home/AP deployment details identify profile names only in private configuration.

## 2026-09-08 — AC1 demo and Windows packaging

Source demo checkpoint: [441f5fd](https://github.com/2thgun/rapid/commit/441f5fd).

- Native Windows build and isolated AC shared-memory/LD tests passed, covering
  AC1/Content Manager process selection, controls, timing, metadata, pause/replay,
  fresh physics packet gating and counter resets.
- Created a private paired demo kit with adjacent config, key and local fallback
  recording. The generic public installer does not include its private key.
- Pi staging matched tracked source, passed six then-current CTests and was
  deployed while idle. Runtime, display, log monitor, health endpoint and
  steering PNG HTTP route were verified.
- Created a self-extracting demo installer, removed startup/policy-bypass behavior
  after a Defender finding, then introduced the WiX MSI and CI artifact builds.
  A local clean scan is historical evidence, not a guarantee for other machines.
- Real AC1/Content Manager driving and MoTeC acceptance remain outstanding.
- Earlier morning deployment plans and staged binary hashes were superseded.

## Earlier work

[Development-History](Development-History) preserves the sanitized September 5–7
work log: repository restructuring, C++ migration, graph freshness fixes,
journal notices, boot investigation and manual shared-key v4 validation.
This historical use of paired keys does not establish the planned pairing UI.

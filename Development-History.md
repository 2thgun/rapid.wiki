> Historical September 5–7 records, imported from the private work log.
> “Current”, “pending”, revision identifiers, test counts and local evidence
> paths refer to their original entry, not the latest deployment.
> Local artifacts and backups mentioned here are not wiki attachments.
> Use [Resume-Work](Resume-Work) and [Development-Log](Development-Log) for current work.
> Private LAN addresses were replaced with placeholders.
# Historical development log

## 2026-09-07 - cartoon steering-wheel dashboard asset

- User supplied `steering wheel example.jpeg` and asked for an accurate cartoon
  version. Generated two non-destructive drafts; selected the flatter second
  draft, preserved the reference, and added a transparent 256px 57 KB asset at
  cpp/assets/steering-wheel-cartoon.png.
- Replaced the generic inline SVG in dashboard.html. The image retains the
  circular rim, perforated grips, three spokes, horn hub, six bolts and yellow
  lower-spoke wordmark. It remains rotated by existing steering telemetry CSS.
- Public asset commit ff66129. Morning source archive and handoff updated; no Pi
  deployment occurred.

## 2026-09-07 - quiet duplicate companion startup

- Fixed the actual deployment nuisance: duplicate launches left a blocking
  already-running dialog and an extra process. Now they close the mutex handle
  and exit 0 quietly, preserving the running instance.
- Build/LD self-test passed. Tested a second GUI launch against the running
  companion: exit 0, original PID unchanged, exactly one remaining process.
- Installed while idle after preserving executable under
  backups/companion-before-quiet-duplicate-20260907.old. Pi deployment unchanged.

## 2026-09-07 - production v4 pairing and deployment

- User authorized production pairing, both deployments and live acceptance.
- Installed tested Pi source/binaries 7388eb6, preserving previous cpp/config at
  .backup/v4-7388eb6.old. Installed root-only /etc/rapid-v4.env and v4 service
  drop-in. Existing SQLite state and recording directories retained.
- Built/retested Windows executable, backed up previous installed binary/launcher
  to backups/companion-before-v4-7388eb6.old, replaced idle process and started v4.
  Local launcher now passes adjacent daemon.conf; existing login entry retained.
- Production key pairing verified by a signed idle heartbeat: schema 4, zero
  auth/invalid failures, no generated telemetry/recordings. Evidence saved locally.
- Pi rapid, rapid-display, rapid-log-status active with zero restarts. Display
  explicitly restarted after its PartOf dependency stopped it during cutover.
- No supported simulator running. User notified deployment ready and asked to
  enter a driving session. Live simulator/MoTeC validation remains unperformed.

## 2026-09-07 - v4 implementation and isolated acceptance

- Implemented and pushed 7388eb6: actual Windows binary sender, Pi HMAC decoder,
  64-hex-key config, persistent SQLite replay checks, metadata/heartbeat lifecycle,
  validity-mask handling and existing dashboard/recorder integration.
- All six Pi Release CTests pass in .staging/native-v4. An incremental build
  initially reused native_runtime.cpp.o after archive extraction; forced rebuild
  fixed that mismatch. Removed temporary diagnostic logging before final tests.
- Actual Windows BCrypt fixtures crossed Windows-to-Pi UDP, reached live state,
  recorded two samples, rejected one replay and finalized on ended. Result saved
  in evidence/v4-network-result.json. Fresh test DBs/ports only; test receiver stopped.
- Test harness initially used the former PC IP and then slow hostname HTTP lookup;
  corrected current source pin (<local-address>) and IPv4 polling. No production change.
- Public setup/protocol/architecture/testing/companion docs updated. CI transfers
  fresh Windows-generated fixtures to both Linux configurations. Windows, Linux
  Debug and Release all passed: https://github.com/2thgun/rapid/actions/runs/34157505987.
- Production remains v3; all three services active. Private key pairing and live
  simulator/MoTeC acceptance remain ahead. Preserve .old backups at deployment.

## 2026-09-07 — keyboardless keyring prompt fix

- Screenshot showed Chromium blocked by new-keyring dialog after X11 activation
  environment fix. Added --password-store=basic to the dedicated local kiosk.
- Pushed/deployed 9c4a5c9; preserved launcher as rapid-kiosk.before-9c4a5c9.old.
  Shell syntax passed; restarted only rapid-display, leaving recording service up.
- Chromium command line verified with new flag; after screenshot saved to
  evidence/pi-keyring-fixed.png. Before image is evidence/pi-current-screen.png.

## 2026-09-07 — deployment resumed, boot cleanup applied

- Pi reachable via hostname; recording false. Started full Release build and
  all five CTests for exact source 3c6aa8b in .staging/native-runtime-3c6aa8b.
  Persistent logs: validation.log and validation-result.txt in that directory.
- Removed only sleep 7 and fbcp launch from /etc/rc.local after sh -n validation.
  Preserved ownership/mode and con2fbmap 1 0; backup at
  /etc/rc.local.before-rapid-boot-20260907.old. No reboot yet.
- Boot before cleanup measured 25.904s; no speedup measured yet.
- Inspection: zero service restarts, 104 GB available disk, about 3.2 GB available
  memory. Desktop portal GTK backend activation times out, and fb_ili9486 reports
  occasional invalid damage ranges causing full framebuffer updates. These are
  investigation leads, not proven application regressions; display stack unchanged.
- Exact 3c6aa8b Pi Release build passed all five tests (3.49 seconds total).
  Rechecked recording false, preserved cpp tree and launcher in
  /home/rapid/raPId/.backup/optimization-3c6aa8b-20260907.old, then deployed.
- Binary and dashboard SHA-256 hashes match staging; healthz reports cpp and
  runtime/kiosk/log services are active with zero automatic restarts.
- GTK portal journal proved missing DISPLAY. Launcher fix 7686e12 imports X11
  environment into D-Bus/systemd activation. Shell syntax passed, deployed with
  prior launcher preserved; user DISPLAY=:0 and both portal services now active.
- rc.local cleanup applied; cold-boot speedup remains unmeasured. No reboot.

## 2026-09-07 — telemetry stream optimization

- Verified 044fd73 hosted CI succeeded, including the new Debug/Release matrix:
  https://github.com/2thgun/rapid/actions/runs/34131107990.
- Pi hostname remains unavailable through host-network SSH; deployment pending.
- Runtime::events now locates the first unseen event by binary search and caps
  the selected range before copying JSON. Previously it copied up to 12,256
  retained events then erased all but 250 while holding the runtime mutex.
- Computes the initial-history cutoff once per request rather than per event.
- Added burst-history, drop-count, cursor-order, duplicate prevention and
  incremental catch-up regression checks. Native execution awaits hosted CI.
- Published as 592b064. Follow-up 3c6aa8b avoids generating unused random session
  IDs per v3 packet and skips graph rendering while inactive/hidden. Existing
  v3 identity regressions cover session stability/reset. Visibility checks on
  the actual redraw function passed locally. Both changes await Pi deployment.
- Both optimization CI runs succeeded. Latest 3c6aa8b passed native Debug,
  native Release and Windows companion validation:
  https://github.com/2thgun/rapid/actions/runs/34132243838.

## 2026-09-07 — autonomous maintenance checkpoint

- Confirmed latest five hosted CI runs succeeded, including 47860ec. Reconciled
  roadmap and replaced contradictory migration handoff; original preserved as
  backups/NEXT_SESSION-before-reconciliation-20260907.old.
- Read-only Pi boot investigation: 25.941s total, NetworkManager wait-online
  6.035s then rc-local 7.073s on graphical target critical path. fbcp fails on
  missing libbcm_host.so; Xorg uses fbdev /dev/fb0 (fb_ili9486) directly.
- Connection vanished before boot edit; subsequent host-network hostname lookup
  failed and <local-address> timed out. No rc.local change or reboot occurred.
- Dashboard failed fetches now append null gaps and expire old history. Polling
  is sequential, preventing overlapping requests and out-of-order responses.
- Executed the actual addGraphSample function with a controlled clock: driving
  values, ready/waiting gaps, failed-fetch gap/cleared labels, 30-second expiry
  and resumed driving passed. This is a function check, not physical UI acceptance.
- Dashboard follow-up deployment remains pending Pi connectivity.
- Committed and pushed this checkpoint as 6f4b4f5. Device asset remains 47860ec;
  no binary rebuild is needed for the dashboard-only change.
- Follow-up replaces protocol assert checks with explicit failures, preserving
  execution under NDEBUG. CI now includes Debug and Release matrix builds.
  Historical Pi results stay documented as five Debug/four Release tests.
- Optimized Windows protocol build (-O2 -DNDEBUG) passed using the existing Zig
  toolchain. A private negative fixture expecting RPM 6501 instead of 6500 failed
  as intended, proving Release checks execute. Full Linux matrix awaits hosted CI.

## 2026-09-07 — native dashboard graphs and cutover validation

- Added the fifth native-dashboard touch page, **Graphs**, in
  `repository/cpp/assets/dashboard.html`.
- It retains the latest 30 seconds of received dashboard samples in browser
  memory and renders throttle/brake plus lateral/longitudinal G-force traces.
  It consumes the existing native `/api/live` state; no Python service or new
  server endpoint was introduced.
- Committed and pushed as `85ff71391783108edced572dddf00c3a3ba985ef`
  (`feat(dashboard): add live telemetry graphs`).
- Pi staging of that exact commit passed all five Debug CTest targets and four
  release-safe CTest targets. The assertion-dependent protocol target is not run
  in Release.
- Created Pi rollback snapshot
  `/home/rapid/raPId/.backup/native-cutover-85ff713-20260907.old/` before
  changing runtime files.
- Completed the Pi cutover: preserved the old `cpp/` tree as
  `cpp.pre-native-85ff713.old`, installed the tested C++ assets/binaries, and
  switched `rapid.service` to `cpp/build/rapid-pi`.
- Verified `rapid`, `rapid-display`, and `rapid-log-status` active with zero
  restarts. Native `/api/live`, the Graphs dashboard asset and native port-8001
  log-status endpoint all responded locally.
- Pushed the completed cutover record as `b8e3c8c`.

## 2026-09-07 — graph history freshness fix

- Graph sampling now accepts controls and G-force only while the native companion
  reports `driving`. Ready, waiting and disconnected polls append null samples,
  so the 30-second window continues to age but renders inactive time as a gap
  instead of repeating retained telemetry values.
- Pushed `5676227` and deployed its dashboard asset to the Pi. Restarted
  `rapid.service`; the native service, kiosk and log monitor remained active,
  and the served dashboard contained both the Graphs page and driving-state gate.
- Changed the two graph cards to a vertical stack and deployed `47860ec`.
  `rapid-pi` and the kiosk restarted together; all service restart counts remain
  zero.

## 2026-09-06 — retired deprecated Python repository sources

- Moved all deprecated Python sources out of `repository/` into
  `backups/deprecated-python-runtime-20260906.old/`: Pi application, archive
  service, test suite and dependency manifests. They are preserved privately
  and excluded from GitHub.
- Removed the Python GitHub Actions job and dependency-specific ignore rules.
  Updated public documentation to describe the native implementation only.
- Fixed CI findings discovered on the initial published revision: added the
  Windows User32 link library and made the native UDP integration assertion
  wait for delivery instead of racing the receiver.
- Pushed commit `ba4f8784bf9f3d573f03a998fa95f0580361822b` to
  https://github.com/2thgun/rapid.git. Verified remote main points to it.
- Pi was unavailable during this cleanup. Cutover remains pending a fresh native
  build/test run and the previously captured rollback backup.

## 2026-09-06 — GitHub published, Pi reconnected

- Pushed main to https://github.com/2thgun/rapid.git and verified remote commit
  9491bc0d74ca6cf514b32b4bac51829f35fa3c62. Private developer files stayed local.
- Used a per-command safe.directory setting for the sandbox-owned repository;
  no global Git trust exception was added. GitHub Actions started for the commit.
- Reconnected to Pi; all three production services active. Prior /tmp build logs
  were gone and no compiler/test process remained. Started a fresh Release build
  from the published source in the existing staging directory, with persistent
  evidence logs and nohup. Native service cutover is still pending these checks.

## 2026-09-06 — GitHub publication prepared

- User explicitly authorized pushing to 2thgun/rapid. Verified it is an empty public
  repository owned by the connected 2thgun account; account metadata reports push access.
- Removed remaining assistant-specific handoff details from public migration/status
  docs and preserved originals under backups/pre-github-docs-20260906.old/.
- Reviewed 92 staged text files; private workspace, runtime config, backups and
  binaries are excluded. Token/private-key pattern scan found no matches.
- Added line-ending attributes, marked kiosk launcher executable, and corrected
  trailing blank lines. Staged whitespace check passed.
- Created local commit 9491bc0d74ca6cf514b32b4bac51829f35fa3c62 and configured origin.
  Working tree is clean. This is a migration snapshot, not a claim of Pi deployment.
- Connected GitHub app rejected initial README creation with HTTP 403; nothing was
  published through it. Git Credential Manager device sign-in is pending user action.
  No credentials or device codes are stored in documentation.

## 2026-09-06 — public README cleanup

- User requested internal notes stay in developer/, since they are the sole developer.
- Moved README implementation/deployment checkpoints and assistant reminders into
  PROJECT_NOTES.md; preserved the previous README as a private `.old` backup.
- README now covers project features, component purpose, build commands and usage
  documentation. Kept session-finalization timing explicit as user-facing behavior.
- Documentation only; no runtime change or deployment. The earlier source checkpoint
  predates this README cleanup.

## 2026-09-06 — resumed migration, Pi connectivity unavailable

- Saved and verified `backups/source-checkpoints/raPId-native-source-20260906-170515.tar.gz`:
  91 files, 128,119 bytes; SHA-256
  `1FF6F7AFC6650F6C89AC0F185F627F497BC970BFE29BC3925FFBAE71911F25FF`.
  File hashes and archive manifest are alongside it. Updated Markdown links pass.
  Final SSH retry to the recorded Pi address still timed out.

- Previous SSH session no longer exists. Hostname lookup failed for rapid,
  rapid.local and rapid.lan; SSH to <local-address> timed out. PC remains on the
  expected <local-address>/24 LAN. WSL is not installed as a local Linux test fallback.
- Before interruption: five Debug CTest suites passed, including native network
  reception/streaming/finalization. A Release build with extended authenticated
  recorder-to-archive integration was launched; its result is not yet known.
- Reviewed the actual Windows v3 serializer: it omits session IDs/timestamps.
  Added receiver-generated session identity/time, stable identity during driving,
  reset after waiting/disconnect, ABS mapping, allowed-channel state writes and
  optional-channel validation. Added regressions; these changes remain unbuilt.
- README, architecture, status, backlog, changelog and handoff now distinguish
  implemented native services from the still-pending production cutover.
- No production service switch, source retirement, commit or publication occurred.
  All original `.old` backups and Python rollback sources remain intact.

## 2026-09-06 — full native migration underway

- User authorized full C++ migration and continued autonomous work while away.
- Verified Pi is online, three services active, recorder idle; main service still
  Python at start. Installed native development libraries and clang-format.
- Added native TOML/configuration, recorder/recovery, telemetry state, HTTP and
  WebSocket serving, ACC decoder/client, firmware power status, durable upload
  worker and authenticated archive ingest. Extracted unchanged HTML assets.
- Initial Pi build passed; four CTest targets passed including recorder crash
  recovery and archive upload-tail/commit recovery. Network integration test added.
- Source staging: `/home/rapid/raPId/.staging/native-runtime-20260906/`.
- Production switch is pending the network test and fresh rollback backup.
- Python sources are preserved as migration references. No new Python runtime
  implementation or scripts were used for this migration.

## 2026-09-06 — repository documentation refresh

- Added repository CHANGELOG.md with delivered changes and verification limits.
- Updated STATUS.md date and TESTING.md with reproducible native Debug/Release
  commands, distinguishing assertion-based protocol tests from explicit log checks.
- Clarified README with component-level C++ implementation and deployment status:
  native Windows companion and Pi log monitor exist; the production Pi dashboard
  and recorder still use Python. Initial Pi/archive targets do not establish parity.
- Documentation-only update; no deployment, commit or GitHub publication.
- The earlier 75-file source archive predates this documentation refresh and remains
  an intact historical checkpoint. Current documentation is in repository/.

## 2026-09-06 — final verification and source checkpoint

- PC-to-Pi native status request returned HTTP 200 with the expected JSON and CORS
  header. The endpoint is reachable beyond the Pi's loopback interface.
- Compared the saved Pi SHA-256 inventory with local source: all 20 comparable
  deployed files match. The inactive historical Python log-handler file is excluded.
  Results are saved in `evidence/deployment-comparison.csv`.
- Added C++ tests for stream severity normalization, invalid journal priorities,
  and duplicate-window expiry. The expanded suite compiled with `-O2 -DNDEBUG`
  and passed on Windows, proving checks remain active in Release builds.
  Only tests changed; the already verified Pi runtime was not redeployed.
- Checked relative links in the primary repository/developer Markdown files.
- Saved and verified `backups/source-checkpoints/raPId-source-20260906-103623.tar.gz`:
  75 maintained files, 86,825 bytes. Matching per-file and archive SHA-256 CSV
  manifests are alongside it. Original `.old` snapshots remain untouched.
- No commits, GitHub remotes, migrations or additional live-service changes were made.

## Current checkpoint — native logging follow-up

- User preference: implement new functionality in C++ wherever possible.
- The experimental Python journal follower was archived under
  `backups/python-log-monitor.old/` and removed from maintained source.
- The replacement C++ target is `rapid-log-status`, using libsystemd and a
  metadata-only HTTP endpoint on port 8001. Both native CTest targets passed
  on the Pi in Debug. It is deployed and a real journal warning was verified through
  the native API and a visible amber “Log updated” badge in the captured display.
- Pi source hashes confirm the untouched Python modules match the local copies.
- The latest boot measured 24.942 seconds overall; dashboard services began at
  8.500/8.503 seconds into userspace. Removing network-online helped dashboard
  scheduling; it did not materially change the total graphical-target boot time.
- Native deployment backup: `/home/rapid/raPId/.backup/native-log-YNq21OXo.old/`.
  This preserves the prior C++ tree, web/main/log-handler modules and both old units.
- All three services are active with zero automatic restarts. The native service
  is enabled at boot. The journal is persistent, bounded to 100 MB/14 days, and
  had 16 MB of retained logs at verification.
- The deployment installed `libsystemd-dev` and its `libcap-dev` dependency.
- Native tests: 2/2 CTest targets pass on the Pi in Debug. The updated Windows
  build wrapper and synthetic LD self-test pass; existing Python regression tests
  still pass 19/19. No new Python runtime component was added.
- Build artifacts now live under `developer/build/`; the preserved older Windows
  runtime lives under `developer/runtime/companion/`. A root `companion` junction
  preserves old startup paths. Original `.old` snapshots remain intact.
- Existing new user edits in repository/README.md were preserved while updating
  the native-monitor status. Current source/default caveats are in companion docs.
- Raw deployment/boot/hash evidence and notice/idle screenshots are in `evidence/`.
- Remaining boot work: `/etc/rc.local` contains `sleep 7`, `fbcp &`, and `con2fbmap`.
  These display-specific commands were left unchanged pending a physical boot test.
- Hosted CI has not executed, no remote exists, and there is no initial commit.

Read [Resume-Work](Resume-Work) before resuming; earlier entries below describe the
superseded five-second Python-handler implementation, not the current native one.

## 2026-09-05 — GitHub preparation and dashboard logging

- Preserved the pre-restructure local layout under
  `legacy-local-layout-2026-09-05/`; each original item has an `.old` suffix.
- Created `repository/` as the maintained copy and initialized Git on `main`
  without a commit or remote.
- Added root README, contribution guide, architecture, status, operations,
  testing, and backlog documentation plus GitHub issue/PR/CI scaffolding.
- Added `developer/tools/` and `developer/handoffs/` for local-only material.
- Changed `rapid-display.service` output from `journal+console` to `journal`.
- Suppressed kiosk startup curl stderr and Uvicorn access-log noise.
- Added a five-second dashboard `LOG` activity indicator. It reports severity
  only; complete messages remain in the system journal.
- Ran `python -B -m unittest discover -s tests -v`: **19 passed**.

## Pi deployment

- Backed up changed Pi files under
  `/home/rapid/raPId/.backup/logging-fix-2026-09-05/` before installation.
- Installed the changed Python package files, kiosk launcher, and display unit.
- Reloaded systemd and restarted `rapid.service` and `rapid-display.service`.
- Verified both services report `active` and `/api/live` returns successfully.
- The display service journal contains historical restart failures from the
  installation window; the final service state is active. Capture a physical
  screenshot and inspect the panel during the next drive before closing the
  display acceptance task.

## Boot timing investigation

- `systemd-analyze time` measured 25.020 seconds to boot, with userspace taking
  22.134 seconds.
- `NetworkManager-wait-online.service` added 5.990 seconds. Both raPId services
  waited for it despite the dashboard using only local HTTP at startup.
- The maintained unit files now wait for `network.target` (Pi service) and
  `rapid.service` (display) instead. This should remove the unnecessary online
  wait on the next real boot; it has not yet been benchmarked after reboot.

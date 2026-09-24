# Releasing

## Versions

`packaging/RapidVersion.cmake` works out the version:

- a `vX.Y.Z` tag on the commit gives `X.Y.Z`;
- any other commit gives `0.9.9~dev.<commit-count>+<short-sha>`. The commit
  count makes each newer commit an upgrade for `apt`.

A build with neither git metadata nor an explicit `-DRAPID_PACKAGE_VERSION` is
an error. Planned releases are tracked as
[milestones](https://github.com/2thgun/rapid/milestones).

## Release workflow

Pushing a `v*` tag runs `.github/workflows/release.yml`:

1. **windows-companion**: builds and self-tests the companion, then builds the MSI.
2. **arm64-package**: builds the `.deb` in Debian trixie on ARM64 with
   `-Werror` and `RAPID_IMAGE_READY=ON`, bundling that same MSI. It runs the
   full CTest suite and `CheckPackage.cmake`.
3. **image**: validates the image profile, then assembles `rapid-pi4.img.xz`
   and its `.sha256` with the pinned `rpi-image-gen`.
4. **draft-release**: creates a **draft** GitHub release with the `.deb`, the
   image and checksum, the MSI and the portable companion.

Running the workflow by hand (`workflow_dispatch`) builds every artifact but
creates no release. Use that as a dry run.

A draft is published only after the acceptance run below passes on exactly
those artifacts.

## Release acceptance

Run this on the release candidate's own artifacts, on a **new or erased microSD
card** and a **clean Windows user account**. The tester may use only the
published image, these instructions and the normal interfaces. That rules out
SSH, a keyboard on the Pi, hand-edited files or copied keys. If any row needs
one of those, the candidate fails.

Record the candidate's tag, the SHA-256 of the image, `.deb` and companion, the
hardware used, the simulator versions, the tester and the date. Keep passwords,
keys and raw logs out of anything you publish.

| # | Check | Pass when |
| --- | --- | --- |
| 1 | Image | The checksum verifies, and the card boots the Pi and touchscreen. |
| 2 | First boot | The open `rapid` setup network and the setup card appear. Setup screen within 30 s, network joinable within 60 s. A reboot before setup keeps the same identity. |
| 3 | Owner and settings | Create the owner from a phone. Join home Wi-Fi, set the hostname, try both orientations (display **and** touch) and calibrate with a finger. Everything survives a reboot. |
| 4 | Home Wi-Fi fallback | With home Wi-Fi unavailable, the setup network is back within 60 s, and the owner, identity and recordings are intact. |
| 5 | Companion | Download it from the setup page onto the clean Windows account. Pair it by comparing codes. No key is ever shown or copied. After rebooting both, it reconnects without pairing again. |
| 6 | Recovery | A wrong orientation left unconfirmed rolls back. A bad calibration can be reset from the browser. An expired or mismatched pairing is harmless. Interrupted setup resumes without a new identity. |
| 7 | Drive, AC1 | A real AC1 session (through Content Manager): live data and graphs on the Pi, receiver counters advancing, pause shows a gap. The session ends as `IDLE` with a finalized bundle that opens in MoTeC i2. A second session is separate. |
| 8 | Drive, ACC | The same as 7 with ACC. |
| 9 | Device access | Set a device password on the setup page. SSH and `sudo` work with it. |
| 10 | CI | Verify and Release workflows are green for the tagged commit. |

Changing any artifact (image, package, companion) invalidates the rows it could
affect. Rerun them.

When every row passes, publish the draft release, then close the release's
tracking issue with the record. If a row fails, keep the draft unpublished and
open an issue that names the candidate, the row and what was observed.

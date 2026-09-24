# Releasing

## Versions

`packaging/RapidVersion.cmake` sets the version:

- a commit tagged `vX.Y.Z` builds as `X.Y.Z`;
- any other commit builds as `0.9.9~dev.<commit-count>+<short-sha>`. The commit count keeps `apt` upgrades in order.

With neither git history nor `-DRAPID_PACKAGE_VERSION`, the build fails. Planned releases are tracked in [milestones](https://github.com/2thgun/rapid/milestones).

## Release workflow

Pushing a `v*` tag runs `release.yml`:

1. **windows-companion:** builds and self-tests the companion, then builds the MSI.
2. **arm64-package:** builds the `.deb` in Debian trixie on ARM64 (`-Werror`, `RAPID_IMAGE_READY=ON`) with that MSI bundled, then runs the full CTest suite and `CheckPackage.cmake`.
3. **image:** builds `rapid-pi4.img.xz` and its `.sha256` with the pinned `rpi-image-gen`.
4. **draft-release:** creates a **draft** release with the `.deb`, image, checksum, MSI and portable `.exe`.

Running the workflow by hand (`workflow_dispatch`) builds everything but creates no release, so use it as a dry run. Publish a draft only after the acceptance run below passes on those exact artifacts.

## Release acceptance

Test the candidate's own artifacts on a **fresh microSD card** and a **clean Windows user**. The tester may use only the published image, these docs and the normal UI. SSH, a keyboard on the Pi, hand-edited files and copied keys are all off-limits. If any row needs one of them, the candidate fails.

Record:

- the tag;
- the SHA-256 of the image, the `.deb` and the companion;
- the hardware and simulator versions;
- the tester and the date.

Keep passwords, keys and raw logs out of anything you publish.

| # | Check | Pass when |
| --- | --- | --- |
| 1 | Image | The checksum verifies, and the Pi and its screen boot. |
| 2 | First boot | The open `rapid` network and the setup card appear. The setup screen shows within 30 s, and the network can be joined within 60 s. Rebooting before setup keeps the same identity. |
| 3 | Owner and settings | From a phone: create the owner, join home Wi-Fi, set the hostname, try both orientations (screen **and** touch) and calibrate with a finger. All settings survive a reboot. |
| 4 | Wi-Fi fallback | With home Wi-Fi gone, `rapid` returns within 60 s. The owner, identity and recordings are intact. |
| 5 | Companion | Download it from the setup page on the clean Windows user, then pair it by comparing codes. No key is ever shown or copied. After both devices reboot, it reconnects without pairing again. |
| 6 | Recovery | An unconfirmed wrong orientation rolls back. A bad calibration can be reset from the browser. An expired or mismatched pairing does no harm. Interrupted setup resumes with the same identity. |
| 7 | Drive: AC1 | Drive a real AC1 session through Content Manager. Live data and graphs show, the receiver counters rise, and pausing leaves a gap. At the end the Pi shows `IDLE`, and the finished recording opens in MoTeC i2. A second session is recorded separately. |
| 8 | Drive: ACC | Same as row 7, in ACC. |
| 9 | Device access | Set a device password on the setup page. SSH and `sudo` both work with it. |
| 10 | CI | Verify and Release are green for the tagged commit. |

If any artifact changes, rerun every row it could affect.

- **All rows pass:** publish the draft and close the release issue with the record.
- **A row fails:** keep the draft unpublished and open an issue that names the candidate, the row and what you saw.

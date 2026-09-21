# Single Pi application package

The application has a CPack/Debian package recipe. It assembles the native
runtime, Qt panel, journal monitor, setup helpers, web assets, configuration and
systemd units into **one `.deb`**. The 0.9.9 pipeline builds it for ARM64 in CI
and assembles a flashable image from it (see [get started](Get-Started)); it is
still an engineering preview, not a completed customer release.

The first hardware target was inspected on 2026-09-10: Raspberry Pi 4 Model B
Rev 1.4, ARM64 Debian 13 (trixie), 480x320 GPIO framebuffer display. The observed
boot took 23.976 seconds; runtime, display and existing network services were
active. That measures this installed system, not a future image acceptance run.
The framebuffer reports `fb_ili9486`; the current display overlay is `piscreen`
at 16 MHz with base rotation 90. Future 0/180 landscape controls must be relative
to this hardware profile, with the matching input transform.

## Verified preview checkpoint

Source `7b5e910` passed all eight Pi CTests, package inspection and an integration
smoke test using binaries/assets extracted from the ARM64 package. Hosted
[Windows and Linux Debug/Release verification](https://github.com/2thgun/rapid/actions/runs/34473689994)
also passed, including amd64 package generation/checks.

Local artifact: `dist/rapid_0.1.0~preview1_arm64.deb` (ignored build output).
SHA-256:

```text
1fd0281a8786d2c123c7bd0cf34d7589f8d5372218f2f225136c6161e168357e
```

The ARM64 preview is now installed on the Pi through a reversible migration.
The existing v4 key, replay database and telemetry data were preserved and
compared after startup. The packaged runtime, Qt display, log monitor, setup
server all became active with zero restarts. That installed preview retained its
existing network controller. The next package source includes the bounded
Home-to-AP controller and vendor unit; it has not been deployed. The
dashboard rendered at 480x320. The old unit files, configuration and data remain
in `/var/backups/rapid/package-*.old` on the Pi. The image has not been written
to an SD card yet. A post-reboot check is pending because the first reboot
attempt was interrupted before completion.

## Build and inspect

On the target Debian architecture with the native, Qt and journal development
dependencies installed:

```sh
cmake -S cpp -B build/pi-package -DCMAKE_BUILD_TYPE=Release \
  -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON \
  -DRAPID_BUILD_PI_PACKAGE=ON
cmake --build build/pi-package -j2
ctest --test-dir build/pi-package --output-on-failure
cpack --config build/pi-package/CPackConfig.cmake -B build/packages
cmake -DPACKAGE="$PWD"/build/packages/rapid_*_arm64.deb \
  -P packaging/CheckPackage.cmake
```

The version comes from the git tag via `packaging/RapidVersion.cmake` (`0.9.9`, or
`0.9.9~dev+<sha>` when untagged). A release build adds `-DRAPID_IMAGE_READY=ON`,
which installs `/usr/share/rapid/rapid-image-ready-v1`; ordinary builds must not
contain it, and `CheckPackage.cmake` asserts both directions.

An amd64 build creates an amd64 package, not a Pi package. Hosted Release CI
builds and checks that package as a packaging regression test; Pi builds provide
the ARM64 artifact. Routine ARM64 packages can be built off the driving Pi on an
ARM64 Linux host in a `debian:trixie` container — see
[ARM64 build host](ARM64-Build-Host). Library dependencies come from `dpkg-shlibdeps`; additional
Qt QML/Xorg dependencies are declared explicitly. See the
[CPack DEB reference](https://cmake.org/cmake/help/latest/cpack_gen/deb.html).

## Installation layout and boundaries

- Programs: `/usr/lib/rapid`; assets: `/usr/share/rapid`.
- Configuration: `/etc/rapid/config.toml`, registered as a Debian conffile so
  upgrades preserve local edits. No telemetry key or owner password is bundled.
- Runtime data: `/var/lib/rapid`; setup identity/owner state:
  `/var/lib/rapid-setup`. systemd creates private state directories.
- Display preview recovery state is `/var/lib/rapid/display-recovery.json`;
  `rapid-display-recovery.service` runs the rollback action at graphical boot
  before normal panel use when an earlier preview was interrupted.
- Package service files use installed paths, not `/home/rapid/raPId`. The
  runtime requires `/etc/rapid/runtime.env` and a valid v4 key before activation.
  `require_v4=true` rejects startup with a missing key.
- The package supplies sysusers/tmpfiles definitions but has no automatic
  activation scripts. Existing installations require deliberate migration of
  `/etc/systemd/system` overrides, configuration and data. That migration was
  completed on the development Pi; fresh-device installation remains unverified.
  Test new installation procedures on a disposable root filesystem/spare card.

The package now includes first-boot provisioning, the setup AP, owner enrollment,
touch calibration, browser SSH-key enrollment and the Windows companion
download. It does not install the display driver/overlay or set up Samba. Image
generation requires the first-boot service plus the `rapid-image-ready-v1`
marker, which is installed only on release builds because its meaning is "the
complete first-time flow is in this package". Package generation and content
checks do not prove clean installation, service activation or real simulator
acceptance.

## Local management development

The source setup server supports browser owner enrollment over the packaged
device TLS identity. First boot creates `device.key` (0600) and `device.crt`
(0644) in `/var/lib/rapid-setup`; reruns preserve both files and reject a
missing half. The setup unit passes both paths and derives the pairing
fingerprint from the certificate. Firstboot status publishes that fingerprint
to the local AP/panel handoff. The certificate is self-signed, so a browser
or companion must explicitly trust/pin the displayed device identity during
onboarding.

The server also supports browser owner enrollment via
`--enrollment-token-file PATH`. The private service-owned file supplies a
one-time activation token; see [Provisioning](Provisioning) for its format and
authorization rules. The packaged first-boot flow enables this on the setup AP
and shows the setup address on the panel.

`rapid-setup-server` binds only `127.0.0.1:8002`; there is no LAN binding option.
It serves `/setup`, owner login, session/logout and authenticated saved desired
settings. An owner may change only the validated hostname and 0/180-degree
orientation through a same-origin JSON request with CSRF protection and a
revision compare-and-swap. Settings are explicitly not applied; the privileged
application services consume queued requests after authorization.

For an isolated development instance, create a private state directory through
the executable, then enroll the owner once using standard input. Passwords are
12 to 256 bytes; never put one in command-line arguments or committed files:

```sh
read -r -s -p 'New owner password: ' rapid_owner_password
printf '\n'
printf '%s\n' "$rapid_owner_password" | build/pi-package/rapid-setup-server \
  --state-directory /path/to/private-state --set-owner
unset rapid_owner_password
build/pi-package/rapid-setup-server --state-directory /path/to/private-state \
  --assets cpp/assets
```

The parent directory must exist. Enrollment cannot replace an existing owner.
Schema 2 adds a separate owner table, migrating schema 1 transactionally without
changing device identity, settings or revision. Owner enrollment does not mark
onboarding complete. Hashing uses Argon2id (64 MiB, three iterations).

For a development browser on another computer, use
`ssh -L 8002:127.0.0.1:8002 rapid@rapid`, then open
`http://127.0.0.1:8002/setup`. Exact Host/Origin checks intentionally reject other
hostnames/ports. Cookies are HttpOnly and SameSite=Strict, with 30-minute absolute
expiry; sessions exist only in memory and disappear on server restart. The
The packaged listener uses HTTPS and Secure cookies; the isolated development
command above remains HTTP on loopback unless TLS paths are supplied. CSRF
tokens are required for logout and settings writes.
Five login attempts per minute and 16 sessions bound resource use.

Do not treat this temporary local enrollment command or SSH tunnel as the final
customer flow. The image will provide physical/AP-authorized browser enrollment.

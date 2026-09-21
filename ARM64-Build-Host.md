# ARM64 build host

Routine Pi packages are built on an ARM64 Linux host in a `debian:trixie`
container instead of compiling on the driving Raspberry Pi. This matches the
`release.yml` `arm64-package` job: an Ubuntu-built `.deb` names
`libqt6gui6t64`/`qt6-websockets-abi (= 6.4.2)` and cannot resolve on trixie, so
the package must be built in a trixie userland. The host supplies native aarch64
hardware; rootless Podman supplies the trixie userland.

## Host requirements

- ARM64 (aarch64) Linux, any distribution; Debian trixie container for the build.
- Rootless Podman plus `uidmap`, `slirp4netns` and `fuse-overlayfs`.
- Outbound network for the container image and apt packages.
- Recommended 2+ CPU cores; one core builds the full suite and package in about
  15-20 minutes.

## Build

```sh
podman run --rm \
  -v "$PWD:/source:ro" -v "$ARTIFACTS:/artifacts:ro" -v "$OUT:/out" \
  -e RAPID_PACKAGE_VERSION=0.9.9~dev+<sha> \
  docker.io/library/debian:trixie bash -ceu '
    export DEBIAN_FRONTEND=noninteractive
    apt-get update
    apt-get install -y --no-install-recommends \
      cmake ninja-build g++ git pkg-config ca-certificates dpkg-dev fakeroot file nodejs \
      libsystemd-dev libsqlite3-dev libcurl4-openssl-dev libssl-dev \
      nlohmann-json3-dev libboost-system-dev libtomlplusplus-dev libargon2-dev libcrypt-dev \
      qt6-base-dev qt6-declarative-dev qt6-websockets-dev \
      qml6-module-qtquick qml6-module-qtquick-window qml6-module-qtqml-workerscript
    cmake -S /source/cpp -B /work-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_CXX_FLAGS=-Werror -DNODE_EXECUTABLE="$(command -v node || command -v nodejs)" \
      -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON -DRAPID_BUILD_PI_PACKAGE=ON \
      -DRAPID_COMPANION_ARTIFACT=/artifacts/raPId-Companion.msi \
      -DRAPID_V4_FIXTURES=/artifacts/windows-v4-fixtures \
      -DRAPID_PAIRING_FIXTURES=/artifacts/windows-pairing-fixtures \
      -DRAPID_PACKAGE_VERSION="$RAPID_PACKAGE_VERSION"
    cmake --build /work-build
    ctest --test-dir /work-build --output-on-failure
    cpack --config /work-build/CPackConfig.cmake -B /out/packages
    cmake -DPACKAGE="$(ls /out/packages/rapid_*_arm64.deb)" -P /source/packaging/CheckPackage.cmake
  '
```

Pass `RAPID_PACKAGE_VERSION` explicitly for a source checkout without `.git`,
otherwise `packaging/RapidVersion.cmake` falls back to `0.9.9~dev+unknown`. The
package embeds the same-revision Windows companion, so download the matching
`rapid-windows-msi`, `windows-v4-fixtures` and `windows-pairing-fixtures`
artifacts from the revision's green `Verify` run first.

## Provenance

Record the revision, package version, `Architecture`, `Depends`, CTest count and
the `.deb` SHA-256 with every artifact. The host build embeds the MSI, so its
SHA-256 differs from a Pi-native build of the same revision, which has no
companion artifact.

Windows CNG/MSVC and pairing-interop evidence still comes from Windows or hosted
CI; Linux crypto tests are not a substitute. Build and Pi installation remain
separate steps — the host never deploys to the Pi.

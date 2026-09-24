# Building

The Pi side builds with CMake on Linux. The companion builds with MSVC or Zig on Windows.

## Pi components (Linux)

Dependencies (Debian 13 / Ubuntu 24.04):

```sh
sudo apt-get install -y cmake ninja-build g++ pkg-config nodejs \
  libsystemd-dev libsqlite3-dev libcurl4-openssl-dev libssl-dev \
  nlohmann-json3-dev libboost-system-dev libtomlplusplus-dev libargon2-dev \
  qt6-base-dev qt6-declarative-dev qt6-websockets-dev \
  qml6-module-qtquick qml6-module-qtquick-window qml6-module-qtqml-workerscript
```

Build and test:

```sh
cmake -S cpp -B build/debug -DCMAKE_BUILD_TYPE=Debug \
  -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON
cmake --build build/debug
ctest --test-dir build/debug --output-on-failure
```

### CMake options

| Option | Default | Effect |
| --- | --- | --- |
| `RAPID_BUILD_QT_DISPLAY` | `OFF` | Builds the Qt touchscreen and its tests |
| `RAPID_BUILD_LOG_STATUS` | `OFF` | Builds the journal monitor |
| `RAPID_BUILD_PI_PACKAGE` | `OFF` | Adds the Debian package target |
| `RAPID_COMPANION_ARTIFACT` | empty | Companion file bundled into the package for the setup-page download |
| `RAPID_PACKAGE_VERSION` | from git | Overrides the version; required when there's no `.git` |
| `RAPID_IMAGE_READY` | `OFF` | Adds the image-ready marker (release builds only) |
| `RAPID_V4_FIXTURES`, `RAPID_PAIRING_FIXTURES` | checked-in | Use freshly generated Windows fixtures instead |

### Running it locally

- `rapid-pi --config path/to/config.toml` starts the runtime. With no config it uses `./data/` and serves `cpp/assets`.
- `rapid-qt-display --endpoint http://127.0.0.1:8000` points the display at that runtime.
- `build/debug/rapid-qt-tests --serve` serves moving fake data on port 18080 for two minutes, so you can check the graphs without a simulator.

## Windows companion

From `companion/` in PowerShell:

```powershell
./build-native-daemon.ps1 -Compiler MSVC          # or: -Compiler Zig -ZigPath C:\path\to\zig.exe
./rapid-telemetry-daemon.exe --self-test --output-directory "$env:TEMP\rapid-test"
```

- `-OutputDirectory` and `-CacheDirectory` keep build output out of the source tree.
- `-BuildVersion` (or the `RAPID_BUILD_VERSION` variable) sets the version shown in **Show status**. By default it comes from git.

To build the MSI you need WiX 4 (`dotnet tool install --global wix --version 4.0.6`):

```powershell
./build-msi.ps1 -ExecutablePath ./rapid-telemetry-daemon.exe -OutputPath ../dist/raPId-Companion.msi
```

## ARM64 package

Build it **in Debian trixie on ARM64**. A package built on Ubuntu won't install on the Pi. Any ARM64 host with Podman or Docker works, and so does the Pi itself.

First put the matching revision's `rapid-windows-msi`, `windows-v4-fixtures` and `windows-pairing-fixtures` artifacts in `$ARTIFACTS`. Take them from that revision's green **Verify** run. Then:

```sh
podman run --rm \
  -v "$PWD:/source:ro" -v "$ARTIFACTS:/artifacts:ro" -v "$OUT:/out" \
  -e RAPID_PACKAGE_VERSION="<version>" \
  docker.io/library/debian:trixie bash -ceu '
    apt-get update
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      cmake ninja-build g++ git pkg-config ca-certificates dpkg-dev fakeroot file nodejs \
      libsystemd-dev libsqlite3-dev libcurl4-openssl-dev libssl-dev \
      nlohmann-json3-dev libboost-system-dev libtomlplusplus-dev libargon2-dev libcrypt-dev \
      qt6-base-dev qt6-declarative-dev qt6-websockets-dev \
      qml6-module-qtquick qml6-module-qtquick-window qml6-module-qtqml-workerscript
    cmake -S /source/cpp -B /build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-Werror \
      -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON -DRAPID_BUILD_PI_PACKAGE=ON \
      -DRAPID_COMPANION_ARTIFACT=/artifacts/raPId-Companion.msi \
      -DRAPID_V4_FIXTURES=/artifacts/windows-v4-fixtures \
      -DRAPID_PAIRING_FIXTURES=/artifacts/windows-pairing-fixtures \
      -DRAPID_PACKAGE_VERSION="$RAPID_PACKAGE_VERSION"
    cmake --build /build
    ctest --test-dir /build --output-on-failure
    cpack --config /build/CPackConfig.cmake -B /out
    cmake -DPACKAGE="$(ls /out/rapid_*_arm64.deb)" -P /source/packaging/CheckPackage.cmake'
```

- `<version>` is `0.9.9` for a tagged commit and `0.9.9~dev.<commit-count>+<sha>` otherwise.
- Always pass the version. The container usually can't read git history, and a build without a version fails on purpose.
- `CheckPackage.cmake` verifies the package's contents, permissions, systemd units and sandbox paths.

## Pi image

`image/prepare.sh` wraps [rpi-image-gen](https://github.com/raspberrypi/rpi-image-gen), pinned in `image/builder-revision`:

```sh
bash image/prepare.sh /path/to/rpi-image-gen /path/to/rapid_arm64.deb /path/to/empty-output             # validate only
bash image/prepare.sh /path/to/rpi-image-gen /path/to/rapid_arm64.deb /path/to/new-empty-output --build # assemble
```

`--build` only accepts a release package, meaning one built with `RAPID_IMAGE_READY=ON`. The image layer then:

- installs the package;
- sets up the PiScreen overlay and Xorg;
- locks every account password;
- removes the SSH host keys and masks SSH until the owner enables it.

The [release workflow](Releasing) normally does all of this.

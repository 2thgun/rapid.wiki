# Testing

## Running the tests

On Linux, build with both optional targets on, then run CTest in **Debug and
Release**, each from a clean build directory:

```sh
for type in Debug Release; do
  rm -rf build/$type
  cmake -S cpp -B build/$type -DCMAKE_BUILD_TYPE=$type \
    -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON -DRAPID_BUILD_PI_PACKAGE=ON
  cmake --build build/$type
  ctest --test-dir build/$type --output-on-failure
done
node cpp/display/tests/qt_display_tests.js
```

On Windows:

```powershell
./companion/build-native-daemon.ps1 -Compiler MSVC
./companion/rapid-telemetry-daemon.exe --self-test --output-directory "$env:TEMP\rapid-test"
```

Every registered test must pass. Tests use temporary directories and loopback
ports. They never touch the real network configuration, recordings or display.

## What the suites cover

| Target | Covers |
| --- | --- |
| `rapid-v4-tests` | v4 decoding, HMAC, malformed input, replay across restarts, lap validity and delta fixtures. |
| `rapid-native-tests`, `rapid-network-tests` | Runtime state, HTTP/WebSocket, live UDP to a real `rapid-pi` on loopback, disconnect finalization. |
| `rapid-recorder-tests`, `rapid-lap-boundary-tests` | LD/LDX structure and scaling, lap extraction, manifests, crash recovery, publication retry. |
| `rapid-io-*` | Crash recovery, finalize race, write failure, receive-path latency, slow-sync durability bound. |
| `rapid-latency-tests` | Receive-to-state latency. |
| `rapid-pairing-tests`, `rapid-pairing-interop-tests`, `rapid-pairing-pi-seals-fixture-tests` | Pairing state machine, the envelope crypto, and interop with fixtures produced by the Windows code. |
| `rapid-setup-tests`, `rapid-setup-auth-tests` | Setup store, first-boot identity, owner enrollment, sessions, CSRF, Host/Origin checks, settings, two-PC pairing and revocation over real HTTPS. |
| `rapid-setup-page-tests`, `rapid-openssh-key-tests` | Setup page JavaScript, browser SSH key generation and format. |
| `rapid-account-tests`, `rapid-wifi-secret-tests`, `rapid-display-recovery-tests` | Privileged helpers against fake system tools: preview/confirm/rollback, calibration fit. |
| `rapid-network-mode-tests` | Home/AP/Off controller against a fake NetworkManager. |
| `rapid-qt-tests` | Qt model: polling, deduplication, missing channels, gaps, setup card. |
| `rapid-log-status-tests`, `rapid-archive-tests` | Journal monitor, archive upload server. |
| `rapid-package-verifier-tests`, `rapid-version-tests` | Package checker and version derivation. |
| `qt_display_tests.js` | `Main.qml` checks: units, steering lock, rotation binding. |
| companion `--self-test` | Adapters (official shared-memory layouts), LD output, v4 encoder, CNG crypto known-answer vectors, DPAPI, pairing client, and generation of the cross-platform fixtures. |

## Cross-platform fixtures

The companion (Windows) and the Pi (Linux) must agree byte for byte, so each
side's tests consume the other side's real output:

- The companion self-test writes signed v4 packets and pairing fixtures.
  `rapid-v4-tests` and `rapid-pairing-interop-tests` read them.
- `rapid-pi` seals a pairing envelope. The companion self-test decrypts it
  (`--pairing-pi-seals-fixtures`).

Local runs use the fixtures checked in under `cpp/*/tests/`. CI regenerates
them on every run and passes them between jobs. After changing the wire format,
regenerate the checked-in set from the companion self-test and commit it with
the change.

## Continuous integration

`.github/workflows/verify.yml` runs on every pull request and on every push to
`main`:

1. **pairing-pi-seals-fixture**: the Pi seals a pairing envelope.
2. **windows-companion**: MSVC build, the Qt QML check, self-test (including
   the Pi-sealed fixture), MSI build. Uploads the MSI, the executable and fresh
   fixtures.
3. **cpp-native** (x86-64) and **cpp-native-arm64** (with `-Werror`): Debug
   and Release, full CTest using the fresh fixtures, then in Release a
   `.deb` checked by `CheckPackage.cmake`.

A green CI run is required before merging.

## What tests don't prove

Automated tests use synthetic data and fake system tools. They don't prove that
the touchscreen, touch input, Wi-Fi, boot timing, a real simulator or MoTeC i2
behave correctly. Anything that faces the device has to be checked on a real
Pi. The checklist for a release is in [Releasing](Releasing#release-acceptance).

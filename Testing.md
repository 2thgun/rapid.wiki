# Testing

## Run

Linux, clean Debug **and** Release:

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

Windows:

```powershell
./companion/build-native-daemon.ps1 -Compiler MSVC
./companion/rapid-telemetry-daemon.exe --self-test --output-directory "$env:TEMP\rapid-test"
```

Every test must pass. The tests use only temporary directories and loopback ports. They never touch real network settings, recordings or the display.

## Coverage

| Target | Covers |
| --- | --- |
| `rapid-v4-tests` | v4 decoding, HMAC, malformed input, replay across restarts, lap validity and delta |
| `rapid-native-tests`, `rapid-network-tests` | Runtime state, HTTP/WebSocket, real UDP to `rapid-pi` over loopback, disconnect handling |
| `rapid-recorder-tests`, `rapid-lap-boundary-tests` | LD/LDX structure and scaling, laps, manifests, crash recovery, publish retry |
| `rapid-io-*` | Crash recovery, finalize race, write failure, receive latency, slow-sync durability |
| `rapid-latency-tests` | Latency from receive to state update |
| `rapid-pairing-tests`, `-interop-tests`, `-pi-seals-fixture-tests` | Pairing state machine and envelope crypto, checked against Windows-made fixtures |
| `rapid-setup-tests`, `rapid-setup-auth-tests` | Identity, owner enrollment, sessions, CSRF, Host/Origin checks, settings, two-PC pairing and revocation over HTTPS |
| `rapid-setup-page-tests`, `rapid-openssh-key-tests` | Setup page JavaScript, browser SSH key generation |
| `rapid-account-tests`, `rapid-wifi-secret-tests`, `rapid-display-recovery-tests` | Root helpers against fake system tools: preview, confirm, rollback, calibration fit |
| `rapid-network-mode-tests` | Home/AP/Off controller against a fake NetworkManager |
| `rapid-qt-tests` | Qt model: polling, deduplication, missing channels, gaps, setup card |
| `rapid-log-status-tests`, `rapid-archive-tests` | Journal monitor, upload server |
| `rapid-package-verifier-tests`, `rapid-version-tests` | Package checker, version numbering |
| `qt_display_tests.js` | `Main.qml` units, steering lock, rotation |
| companion `--self-test` | Adapters, LD output, v4 encoder, CNG crypto test vectors, DPAPI, pairing client, fixture generation |

## Cross-platform fixtures

Windows and Linux must agree byte for byte, so each side is tested against the other side's real output:

- The companion self-test writes signed v4 packets and pairing fixtures. `rapid-v4-tests` and `rapid-pairing-interop-tests` read them.
- `rapid-pi` seals a pairing envelope, and the companion self-test decrypts it (`--pairing-pi-seals-fixtures`).

Local runs use the fixtures checked in under `cpp/*/tests/`. CI regenerates them on every run. If you change the wire format, regenerate the checked-in fixtures and commit them with the change.

## CI

`verify.yml` runs on every PR and every push to `main`:

1. **pairing-pi-seals-fixture:** the Pi seals a pairing envelope.
2. **windows-companion:** MSVC build, QML check, self-test and MSI. It uploads the MSI, the `.exe` and fresh fixtures.
3. **cpp-native** (x86-64) and **cpp-native-arm64** (`-Werror`): Debug and Release CTest on the fresh fixtures. The Release build also builds and checks a `.deb`.

A PR can only merge with green CI.

## Limits

The tests use fake data and fake system tools. They can't show that the screen, touch, Wi-Fi, boot time, a real simulator or MoTeC i2 work correctly. Check device-facing changes on a real Pi. The release checklist is under [Releasing](Releasing#release-acceptance).

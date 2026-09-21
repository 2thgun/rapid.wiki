# Testing

Run C++ tests on Linux in Debug and Release modes. V4 and log-status tests
use explicit failures and remain effective with `NDEBUG` enabled. Hosted CI runs
the full native suite in both configurations.

`rapid-setup-tests` uses private temporary directories to verify persistent
identity, transactional recovery after abrupt exit, revision conflicts,
configuration validation and rejection of incompatible/corrupt state. The
first-boot integration path verifies a private random activation token, its
fixed setup URL and preservation across a repeated initializer run. It launches
the root AP provisioner against an isolated fake NetworkManager executable and
the constrained Wi-Fi applicator against a fake NetworkManager executable;
checks the resulting fixed profile, WPA password, shared address and activation
arguments. The network
integration test enables setup only in its temporary fixture and checks
the read-only status API. These tests never apply Wi-Fi or display settings.

The Qt dashboard test provides an isolated local first-boot status fixture and
checks that the setup card renders the SSID and grouped activation token without
using a network API.

`rapid-setup-auth-tests` covers schema-1 migration, one-time owner enrollment,
password hashing, session expiry/restart/logout, login throttling, Host/Origin
and CSRF checks, desired-settings writes, stale revision rejection and strict
settings validation. The network test launches the separate loopback setup server
and checks real HTTP token-file enrollment, login/cookie authorization and
settings saves. Enrollment tests cover disabled activation, wrong-token
throttling, exact AP Host/Origin handling, cross-origin rejection and persistent
owner-claim protection.
All credentials are fixtures.

`rapid-network-mode-tests` mocks NetworkManager to check successful mode changes,
failed AP/Off requests, Home-to-AP fallback, radio and status-file failures.
It does not change the host network.

Release CI also assembles and inspects an amd64 Debian preview package. Build
on ARM64 for the Pi artifact; see [Pi package](Pi-Package) and
[ARM64 build host](ARM64-Build-Host). Package inspection
does not establish clean installation or hardware acceptance.

Install the native dependencies listed in [operations](https://github.com/2thgun/rapid/wiki/Operations) on Linux,
and Qt dependencies from [Qt display](Qt-Display), then enable both optional
targets as below. All registered CTest targets must
pass (the count grows as suites are added):

```sh
cmake -S cpp -B build/cpp -DCMAKE_BUILD_TYPE=Debug -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON
cmake --build build/cpp
ctest --test-dir build/cpp --output-on-failure
```

Run the complete suite again in Release on Linux:

```sh
cmake -S cpp -B build/release -DCMAKE_BUILD_TYPE=Release -DRAPID_BUILD_LOG_STATUS=ON -DRAPID_BUILD_QT_DISPLAY=ON
cmake --build build/release
ctest --test-dir build/release --output-on-failure
```

Build the Windows companion using `companion/build-native-daemon.ps1` with
`-Compiler MSVC` or `-Compiler Zig -ZigPath <path>`.
Run its executable with
`--self-test --output-directory <temporary-directory>` without installing it.

The Windows companion self-test validates synthetic LD structure and exports
binary v4 fixtures signed by the actual BCrypt encoder. Native `rapid-v4-tests`
uses them to check decoding, authentication, malformed input, replay across
restarts, channel validity and recording. CI transfers freshly generated Windows
fixtures to both Linux builds using GitHub's
[artifact actions](https://github.com/actions/upload-artifact). Local CTest uses
checked-in fixtures; override with `-DRAPID_V4_FIXTURES=/absolute/fixture/path`.
Their fixed public key is strictly for testing. These checks do not validate
simulator adapters or live MoTeC interpretation. See [status](https://github.com/2thgun/rapid/wiki/Validation-Status) for the
latest completed checks; hosted CI and physical acceptance are tracked separately.

Native runtime tests check malformed input, source pinning, sequence replay,
recorder state, live history, LD structure and scaling, lap extraction, artifact
hashes, abrupt-process recovery and publication retry. Isolated io cases cover
crash recovery, a finalize race, write failure, receive-path latency, and a slow
sync that must keep the durable checkpoint within its bound. The setup suite adds
OpenSSH key-format and package-verifier negative checks. Archive tests check Argon2id
authentication, upload offsets, crash-tail truncation, commit recovery and limits.
The network test launches `rapid-pi` on temporary loopback ports and tests UDP,
HTTP, WebSocket history and disconnect finalization. Its temporary recordings
never use the production telemetry directory. Tests retain temporary evidence.

`node cpp/display/tests/qt_display_tests.js` checks the Qt panel's `Main.qml`:
wheel-speed units, steering-lock degrees and the scene-rotation binding. CI runs
this alongside the Windows job. The Windows companion self-test also prints an
adapter line for AC1, ACE and iRacing.
Native tests separately verify that heartbeats do not refresh sample age and that
an invalid new-session sequence cannot finalize the current recording.

Build with `-DRAPID_BUILD_QT_DISPLAY=ON` to include the Qt display and
`rapid-qt-tests`. The Qt test uses an isolated loopback HTTP server to exercise
polling, deduplication, missing channels, idle gaps, failed requests and session
changes. See [Qt display](https://github.com/2thgun/rapid/wiki/Qt-Display) for the isolated visual graph fixture.

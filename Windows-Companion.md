# Windows telemetry companion

Native C++20/Win32 telemetry collection for ACC, AC, ACE, and iRacing. The daemon
waits in the tray, detects simulator processes, forwards normalized telemetry and
writes 48-channel MoTeC logs. Live acceptance in all four simulators is outstanding.

## Build and verify

```powershell
Set-Location companion # from the repository root
./build-native-daemon.ps1 -Compiler MSVC
./rapid-telemetry-daemon.exe --self-test --output-directory "$env:TEMP/rapid-test"
```

Before a pairing client connects to a freshly provisioned Pi, verify its
self-signed setup certificate with the native probe and the fingerprint
returned by the HTTPS `/api/v1/setup` status (or shown by the device setup
surface):

```powershell
./rapid-telemetry-daemon.exe --verify-setup-url https://<pi-address>:8002/setup `
  --certificate-fingerprint <64 lowercase hex characters>
```

The probe requires HTTPS and an exact SHA-256 fingerprint. It allows the
self-signed certificate only for this explicitly pinned check and fails closed
on a mismatch. To pair and store a per-user DPAPI credential, run:

```powershell
./rapid-telemetry-daemon.exe --pairing-url https://<pi-address>:8003 `
  --pairing-label "Sim PC" --certificate-fingerprint <64 lowercase hex characters>
```

Approve the displayed verification code on the Pi. First-time setup remains a
separate component; the main `rapid-pi` and companion programs own pairing.
Each normal DPAPI-backed launch then reads the paired device record and checks
the Pi's pinned certificate fingerprint and device ID before it sends telemetry.
A changed identity requires pairing that Windows account again.

The target Pi endpoints for that client are owned by `rapid-pi`, not the
onboarding service:

| Endpoint | Boundary | Purpose |
| --- | --- | --- |
| `GET /api/v1/setup` | HTTPS, public | Device ID and certificate fingerprint |
| `POST /api/v1/pairing/request` | HTTPS, pairing window | Submit label and 64-hex public key |
| `GET /api/v1/pairing/result?transaction_id=...` | HTTPS, one-use | Retrieve the approved envelope |
| `GET /api/v1/pairing/state` | HTTPS, owner session | Distinguish closed, waiting and pending states |
| `POST /api/v1/pairing/window` | HTTPS, owner session + CSRF | Open or cancel the window |
| `GET /api/v1/pairing/pending` / `POST /api/v1/pairing/approve` | HTTPS, owner session + CSRF | Display and approve the comparison code |

Alternatively use `-Compiler Zig -ZigPath C:/tools/zig/zig.exe`.
`-OutputDirectory` and `-CacheDirectory` keep build artifacts outside the source
tree. Binaries are excluded from Git.

## Current source versus older installed binaries

The current source defaults to `rapid:9001`, 50 Hz and authenticated binary v4.
New installations use main-program pairing rather than manually configuring a
key; see the [v4 guide](https://github.com/2thgun/rapid/wiki/Telemetry-v4).
The unauthenticated v3 JSON transport has been removed: `--protocol v3` (or
`protocol = v3`) fails with a pairing hint, and a plaintext `telemetry.key`
remains only an upgrade fallback for migrated demo kits. The companion can be
downloaded from the Pi's setup page, and a bare `--pair` asks for the Pi address
and pinned certificate fingerprint and then runs the same pairing client as
`--pairing-url`. Local recording is currently unconditional despite the parsed
opt-in flag.

Without a supported simulator process, the native daemon only checks the process
table every five seconds. It does not open shared memory, send heartbeats, or
record.

## Launch and installation

For venue requirements and one-off use, see [portable setup](https://github.com/2thgun/rapid/wiki/Portable-Setup).
For original Assetto Corsa and Content Manager, use the complete
[demo guide](https://github.com/2thgun/rapid/wiki/AC1-Demo-Guide). Prepare a paired portable folder from an
already built native executable:

```powershell
./package-demo.ps1 -ExecutablePath ./rapid-telemetry-daemon.exe -AuthKeyPath C:/private/telemetry.key -Destination C:/Demos/raPId
```

The destination's parent must exist outside the repository. The package contains
the private paired key, local recording folder and `START-RAPID.cmd`; copy the
whole folder to the demo PC. Existing packages are preserved as `.old` folders.

For the paired AC1 demo package, the setup EXE copies the bundle into
`%LOCALAPPDATA%\raPId\AC1 Demo` and opens that folder. Double-click
`START-RAPID.cmd` there after connecting the PC to the Pi. It does not install
anything into AC, Content Manager, CSP, wheel drivers, or Windows login startup.

To distribute a single setup executable, build it from a prepared private demo
folder on Windows:

```powershell
./build-demo-installer.ps1 -BundlePath C:/Demos/raPId -OutputPath C:/Demos/raPId-AC1-Demo-Setup.exe
```

The resulting EXE contains the private paired key, so keep it out of Git and
share it only with the intended demo PC.

For a one-off run with a paired Pi:

```powershell
./rapid-telemetry-daemon.exe --protocol v4 --pi-host rapid --sample-rate 50 --auth-key-file ./telemetry.key
```

`install-rapid-daemon.ps1` registers an absolute launcher path for the current
Windows user's login startup and starts the companion. It is distinct from the
private demo setup EXE and the MSI. The MSI installs files under Program Files
for the machine; it currently provides no pairing wizard, key, startup entry or
automatic launch. Configure `protocol=v4` and an absolute `auth_key_file` path
in `%LOCALAPPDATA%/raPId/daemon.conf` before using an unpaired installation.
The native VBS launcher uses adjacent
`daemon.conf` and `telemetry.key` when present; otherwise the normal per-user
configuration applies.

Offline LD checks do not validate simulator units, game detection or MoTeC i2
lap interpretation. Drive multiple laps and inspect one log per simulator.

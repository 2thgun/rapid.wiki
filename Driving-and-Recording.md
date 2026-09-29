# Driving and recording

1. Start the companion, or leave it running.
2. Start the simulator **as the same Windows user** and get into the car. Menus and replays send nothing.
3. The Pi switches to live data and starts recording.
4. Finish the session. The Pi closes the recording and writes the files.

## Simulators

| Simulator | Detected process | Lap validity | Delta | Notes |
| --- | --- | --- | --- | --- |
| **ACC** | `AC2-Win64-Shipping.exe`, `acc.exe` | ✓ | ✓ | Reads shared memory; no broadcasting setup needed. |
| **Assetto Corsa** | `acs.exe`, `acs_x86.exe` | – | – | Steam or Content Manager. Data starts once you're in the car. |
| **Assetto Corsa EVO** | `AssettoCorsaEVO.exe`, `AssettoCorsaEVO-Win64-Shipping.exe`, `ACE-Win64-Shipping.exe` | ✓ | ✓ | Tested against recorded data only, not a live drive. |
| **iRacing** | `iRacingSim64DX11.exe`, `iRacingSim.exe` | – | ✓ (when iRacing marks it valid) | Tested against recorded data only, not a live drive. |

A value the simulator doesn't provide is recorded as *unknown*, never as a made-up `0` or `false`.

## Sessions

- **Starts** when driving telemetry arrives.
- **Stays open** through pauses, menus and alt-tab; these become gaps.
- **Ends** when the simulator ends the session, the lap counter goes backwards (a restart), or the companion goes quiet for too long.

Every session gets its own folder, so sessions never merge.

## Files

On the Pi, in `/var/lib/rapid/telemetry/`:

```text
session-<id>/
├── manifest.json          laps, validity, file hashes
├── full-session.ld        whole session
├── full-session.ldx       lap markers
└── laps/
    ├── lap-001-valid.ld
    ├── lap-002-invalid.ld
    └── lap-003-unknown.ld  (sim doesn't report validity)
```

Files appear when the session ends. Open `full-session.ld` together with its `.ldx` in MoTeC i2.

Every simulator uses the same channel names, units and order, modelled on ACC's MoTeC export. A channel the simulator doesn't have stays empty; it is never renamed. The full list is in [`channels.md`](https://github.com/2thgun/rapid/blob/main/cpp/runtime/include/rapid/channels.md).

### Getting files off the Pi

- **SCP** (needs [device access](First-Time-Setup#device-access-ssh)): `scp -r rapid@rapid:/var/lib/rapid/telemetry/session-<id> .`
- **Network share:** `\\rapid\Telemetry`, read-only. Sign in as `rapid` with the device password. It turns on when you set that password on the setup page.
- **On the PC:** run the companion with `--local-recording` to also save a copy in `Documents\raPId Telemetry`.

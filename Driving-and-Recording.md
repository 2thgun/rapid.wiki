# Driving and recording

Once the Pi and the companion are paired, a normal drive goes like this:

1. Start the companion (or leave it running in the tray).
2. Start the simulator **under the same Windows user** and get into the car.
   Menus and replays do not produce live telemetry.
3. The touchscreen switches from waiting to live data, and recording starts.
4. Finish the session. The Pi closes the recording and writes the files.

## Simulators

| Simulator | Detected process | Notes |
| --- | --- | --- |
| **ACC** | `AC2-Win64-Shipping.exe`, `acc.exe` | Uses ACC's shared memory. You don't need to set up ACC's broadcasting UDP. Lap validity and delta are reported. |
| **Assetto Corsa (AC1)** | `acs.exe`, `acs_x86.exe` | Launch from Steam or Content Manager. Telemetry starts once you are in the car; Content Manager's menu doesn't count. AC1 reports neither lap validity nor delta. |
| **Assetto Corsa EVO** | `AssettoCorsaEVO.exe`, `AssettoCorsaEVO-Win64-Shipping.exe`, `ACE-Win64-Shipping.exe` | Lap validity and delta are reported. So far only tested against recorded data, not a live drive. |
| **iRacing** | `iRacingSim64DX11.exe`, `iRacingSim.exe` | Delta is shown when iRacing marks it valid. Lap validity isn't available. So far only tested against recorded data, not a live drive. |

When a simulator doesn't provide a value, raPId shows and records it as
unknown. It never records a made-up `0` or `false`.

## Sessions

A recording session:

- **starts** when driving telemetry arrives;
- **stays open** through pauses, menus and alt-tab. Those appear as gaps;
- **ends** when the simulator ends the session, when the companion reports that
  the session ended, when the lap counter goes backwards (a restarted session),
  or when the companion has been silent for too long.

Every session becomes its own folder, so two sessions of the same type are
never merged.

## Recording files

Recordings are stored on the Pi under `/var/lib/rapid/telemetry/`:

```text
session-<id>/
├── manifest.json            session metadata, laps, validity, file hashes
├── full-session.ld          the whole session (MoTeC)
├── full-session.ldx         lap markers for the .ld
└── laps/
    ├── lap-001-valid.ld
    ├── lap-002-invalid.ld
    └── lap-003-unknown.ld   a simulator that doesn't report lap validity
```

Files appear only after the session is finished. Open `full-session.ld`
together with `full-session.ldx` in MoTeC i2.

All simulators use the same channel names, units and order, which follow
ACC's own MoTeC export. A simulator that lacks a channel leaves it empty; the
channel is never renamed. The full list is in
[`channels.md`](https://github.com/2thgun/rapid/blob/main/cpp/runtime/include/rapid/channels.md).

### Getting the files off the Pi

- **SSH / SCP:** once device access is set up (see
  [First-time setup](First-Time-Setup#device-access-ssh)), copy them with, for example,
  `scp -r rapid@rapid:/var/lib/rapid/telemetry/session-<id> .`
- **Network share:** a Pi set up with Samba can expose the folder as a
  read-only share such as `\\rapid\Telemetry`. The release image includes Samba,
  but raPId doesn't set up a share yet.
- **On the PC:** start the companion with `--local-recording`, and it also
  writes a copy on the PC under `Documents\raPId Telemetry`.

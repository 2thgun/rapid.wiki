# Telemetry protocol (v4, schema 2)

The companion sends binary v4 datagrams to the Pi on **UDP 9001**. v4 is the
only transport. The older unauthenticated JSON protocol (v3) has been removed
from both ends. The authoritative implementation is
`cpp/runtime/src/native_v4.cpp` (decoder) and
`companion/native/rapid-telemetry-daemon.cpp` (encoder).

## Authentication

- Every datagram ends with a 32-byte **HMAC-SHA256** over the header and the
  payload, keyed with a 256-bit key. The Pi checks the MAC before it parses
  anything or changes any state.
- Each paired PC has its **own key**, issued during pairing. The Pi accepts up
  to 16.
- Packets are **not encrypted**. Anyone on the network can read the telemetry;
  without a key, nobody can forge it.
- **Replay protection:** the Pi stores the highest sequence and timestamp of
  each stream, plus the IDs of retired streams, in SQLite. It keeps them per
  paired PC, with fully synchronous writes, so they survive restarts. Deleting
  the database deletes that history.

## Datagram layout

All integers and `float32` values are little-endian. A datagram is a 52-byte
header, then the payload, then the 32-byte HMAC. The Pi drops anything larger
than 4096 bytes.

### Header

| Offset | Size | Field |
| --- | --- | --- |
| 0 | 4 | ASCII `RPD4` |
| 4 | 1 | Version: `4` |
| 5 | 1 | Type: `1` telemetry, `2` metadata, `3` status |
| 6 | 1 | Simulator: `1` ACC, `2` AC, `3` ACE, `4` iRacing |
| 7 | 1 | Flags (below) |
| 8 | 2 | Header length: `52` |
| 10 | 2 | Payload length, excluding the HMAC |
| 12 | 2 | Channel schema: `2` |
| 14 | 2 | Channel count: `48` |
| 16 | 2 | Sample rate, 1–100 Hz |
| 18 | 2 | Reserved, `0` |
| 20 | 16 | Random, non-zero stream ID |
| 36 | 8 | Sequence number, shared by all packet types in the stream |
| 44 | 8 | Microseconds since the stream started, monotonic |

Sequence and timestamp are limited to 2⁵³−1.

### Flags

| Bit | Meaning |
| --- | --- |
| 0 | The stream is an active run (driving). |
| 1 | The run has ended. |
| 2 | Telemetry only: the completed lap's validity is a real simulator value. |
| 3 | Telemetry only: that validity. Set means the lap was valid. |
| 4 | Telemetry only: the delta field holds a real value. |

If bit 2 is clear, lap validity is `null` (unknown). If bit 4 is clear, the
delta is `null`, so a real delta of `0` can be told apart from "no delta".

### Telemetry payload (type 1, 208 bytes)

| Offset | Size | Field |
| --- | --- | --- |
| 52 | 8 | Validity mask (`uint64`). Bit *n* set means channel *n* is present. |
| 60 | 4 | Completed lap time, `int32` ms |
| 64 | 4 | Delta, `int32` ms (meaningful only when flag bit 4 is set) |
| 68 | 192 | 48 × `float32` channels |

The whole datagram is 292 bytes. The channel order is:

```text
 0 elapsed          1 throttle        2 brake           3 fuel
 4 gear             5 rpm             6 steering_angle  7 speed_kmh
 8 velocity_x       9 velocity_y     10 velocity_z     11 g_x
12 g_y             13 g_z            14 wheel_slip_fl  15 wheel_slip_fr
16 wheel_slip_rl   17 wheel_slip_rr  18 pressure_fl    19 pressure_fr
20 pressure_rl     21 pressure_rr    22 wheel_speed_fl 23 wheel_speed_fr
24 wheel_speed_rl  25 wheel_speed_rr 26 core_temp_fl   27 core_temp_fr
28 core_temp_rl    29 core_temp_rr   30 suspension_fl  31 suspension_fr
32 suspension_rl   33 suspension_rr  34 tc             35 heading
36 pitch           37 roll           38 damage_front   39 damage_rear
40 damage_left     41 damage_right   42 damage_center  43 pit_limiter
44 abs_activity    45 lap_number     46 current_lap_ms 47 lap_position
```

The Pi rejects the packet if any of these holds:

- the mask has unknown bits set;
- RPM, steering or G-force channels are missing;
- a present value is not finite;
- a pedal is outside 0–1, or RPM is outside 0–20000;
- gear, lap number or current lap time is not a whole number.

Missing optional channels become `null`. Units are listed in
[`channels.md`](https://github.com/2thgun/rapid/blob/main/cpp/runtime/include/rapid/channels.md).

### Metadata payload (type 2)

Five strings in this order: track, car, driver, session, steering lock. Each
string is a `uint16` byte length followed by at most 512 UTF-8 bytes, with no
NUL. The steering lock is a decimal number of degrees, lock to lock. It is
empty when the simulator doesn't report one. Metadata is sent before the first
telemetry of a run and repeated every second, so a Pi that starts mid-session
can join.

### Status payload (type 3)

| Offset | Size | Field |
| --- | --- | --- |
| 52 | 1 | State: `0` waiting, `1` ready, `2` driving, `3` ended, `4` paused |
| 53 | 1 | Reserved, `0` |
| 54 | 2 | Text length (≤ 512) |
| 56 | 8 | Sent-packet count (informational) |
| 64 | n | UTF-8 status text (informational) |

Waiting and ready use their own control stream with flags `0`. Driving and
paused use flags `1`, and ended uses flags `3`. **Paused** keeps the recording
open with a gap. **Ended** retires the stream.

## Stream rules

- A stream must start with metadata (or a waiting/ready status).
- The simulator, active/control role and time direction can't change within a
  stream.
- Duplicate, out-of-order and retired-stream packets are rejected, and
  that holds across a Pi restart.
- Accepting a new stream retires the earlier ones.
- A gap in sequence numbers counts toward `packets_lost`. Recordings keep only
  the samples that were received. The Pi does not invent samples to fill a gap.
- The companion ends a run when the simulator's lap counter goes backwards
  (the session restarted), so the next sample starts a new recording.

## Pairing

Pairing issues the per-PC key over HTTPS on port 8003:

1. The owner opens a pairing window on the Pi, from the touchscreen or the
   setup page.
2. The companion connects and checks the Pi's certificate against the pinned
   fingerprint. It sends its label and an X25519 public key.
3. Both sides derive a short comparison code. The owner checks that the codes
   match and approves on the Pi.
4. The Pi wraps a fresh 256-bit key in a one-use envelope (X25519 → HKDF-SHA256
   → AES-256-GCM). The companion unwraps it and stores it with DPAPI.

The endpoints, message formats and state machine are specified in
[`companion/PAIRING-CONTRACT.md`](https://github.com/2thgun/rapid/blob/main/companion/PAIRING-CONTRACT.md).

## Compatibility

The Pi package and the companion must be upgraded together. A change to the
schema, such as schema 1 to schema 2, means an older companion is rejected as
invalid. To roll back, roll back both sides together.

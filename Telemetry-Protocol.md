# Telemetry protocol (v4, schema 3)

Binary datagrams from the companion to the Pi on **UDP 9001**. v4 is the only transport; the old unauthenticated JSON v3 is gone. Implementation: `cpp/runtime/src/native_v4.cpp` (decoder) and `companion/native/rapid-telemetry-daemon.cpp` (encoder).

## Authentication

- Every datagram ends with a 32-byte **HMAC-SHA256** over header and payload. The Pi checks it before parsing anything.
- Each paired PC has its **own 256-bit key** (up to 16).
- Not encrypted: anyone on the network can read telemetry, but nobody can forge it without a key.
- **Replay protection:** per-PC sequence/timestamp watermarks and retired stream IDs live in SQLite (fully synchronous), so they survive restarts. Deleting the database deletes that history.

## Datagram layout

Little-endian throughout. 52-byte header + payload + 32-byte HMAC; anything over 4096 bytes is dropped.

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
| 12 | 2 | Channel schema: `3` |
| 14 | 2 | Channel count: `63` |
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

Bit 2 clear → lap validity `null` (unknown). Bit 4 clear → delta `null`, so a real `0` is distinguishable from "no delta".

### Telemetry payload (type 1, 268 bytes)

| Offset | Size | Field |
| --- | --- | --- |
| 52 | 8 | Validity mask (`uint64`). Bit *n* set means channel *n* is present. |
| 60 | 4 | Completed lap time, `int32` ms |
| 64 | 4 | Delta, `int32` ms (meaningful only when flag bit 4 is set) |
| 68 | 252 | 63 × `float32` channels |

The whole datagram is 352 bytes. The channel order is:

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
48 steering_angle_deg
49 wheel_speed_mps_fl 50 wheel_speed_mps_fr 51 wheel_speed_mps_rl
52 wheel_speed_mps_rr 53 tyre_air_temp_fl   54 tyre_air_temp_fr
55 tyre_air_temp_rl   56 tyre_air_temp_rr   57 brake_temp_fl
58 brake_temp_fr      59 brake_temp_rl      60 brake_temp_rr
61 clutch             62 yaw_rate
```

The Pi rejects the packet if any of these holds:

- the mask has unknown bits set;
- RPM, steering or G-force channels are missing;
- a present value is not finite;
- a pedal is outside 0–1, or RPM is outside 0–20000;
- gear, lap number or current lap time is not a whole number.

Missing optional channels become `null`. Units are listed in
[`channels.md`](https://github.com/2thgun/rapid/blob/main/cpp/runtime/include/rapid/channels.md).
The schema reserves bits 53–56 for `TYRE_TAIR_*`, but current adapters do not
have an explicitly identified tyre-air source and therefore leave those bits
clear; core, tread, and generic tyre-temperature readings are not relabelled.

### Metadata payload (type 2)

Five strings: track, car, driver, session, steering lock. Each is a `uint16` length + up to 512 UTF-8 bytes (no NUL). Steering lock is lock-to-lock degrees as decimal text, empty if the sim doesn't report it. Sent before a run's first telemetry and every second after, so a Pi can join mid-session.

### Status payload (type 3)

| Offset | Size | Field |
| --- | --- | --- |
| 52 | 1 | State: `0` waiting, `1` ready, `2` driving, `3` ended, `4` paused |
| 53 | 1 | Reserved, `0` |
| 54 | 2 | Text length (≤ 512) |
| 56 | 8 | Sent-packet count (informational) |
| 64 | n | UTF-8 status text (informational) |

Flags: waiting/ready `0` (separate control stream), driving/paused `1`, ended `3`. **Paused** keeps the recording open with a gap; **ended** retires the stream.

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

The Pi package and the companion are a matched pair: upgrade and roll back both together. After a schema bump (1 → 2 → 3), an older companion is rejected as invalid.

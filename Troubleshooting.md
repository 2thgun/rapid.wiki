# Troubleshooting

## The Pi shows no live data

Check these in order:

1. **Is the simulator actually driving?** A menu, a replay or Content
   Manager's launcher sends nothing. Get into the car.
2. **Is the companion running?** Look for its tray icon, and use **Show status**.
   Make sure only one companion is running, under the same Windows user as the
   simulator.
3. **Are the PC and the Pi on the same network?** Guest Wi-Fi often blocks
   devices from talking to each other. If you're not sure, switch the Pi to
   **ACCESS POINT** and join the PC to `rapid`. The Pi is then at `192.168.1.64`.
4. **Is UDP port 9001 allowed?** A firewall on the PC or the network can block
   it.
5. **Is the companion paired with *this* Pi, and are both from the same
   release?** A companion from a different release, or one paired with a
   different Pi, is rejected. Pair again with `--pair`.

The companion's sent-packet count only proves that the PC sent packets. To
confirm the Pi accepted them, check the receiver counters on the Pi (see
below).

## The companion asks to pair every time

It keeps its key per Windows user. Running it as a different user, or from a
scheduled task under another account, needs a separate pairing. If the stored
key is damaged, the companion offers pairing again. That is expected.

## The companion exits immediately without a window

It was started without a console and isn't paired yet, so it had no way to ask
for the address. Run it once from a terminal, or double-click it, to pair.

## I can't reach the setup page

- The setup page is only on the Pi's own network. Choose **ACCESS POINT** in the
  touchscreen settings, join `rapid`, and open `https://192.168.1.64:8002/setup`.
- Accept the certificate warning after comparing the fingerprint.
- Tap **RESTART SETUP SERVICE** in the touchscreen settings.

## The screen is upside down or touch is off

- Orientation: set it on the setup page. If you don't confirm a wrong choice,
  the Pi undoes it after 30 seconds by itself.
- Touch: run **CALIBRATE TOUCH** from the touchscreen settings. If touch is too
  far off to reach the settings, use **Reset touchscreen calibration** on the
  setup page, then calibrate again.

## The Pi doesn't join home Wi-Fi

The Pi tries home Wi-Fi for 30 seconds, then starts the `rapid` network. Join
`rapid`, open the setup page and enter the Wi-Fi details again under
**Home Wi-Fi**.

## A recording is missing

A recording is written only after its session ends. Finish the session, or
exit the companion from the tray. The Pi also closes a session on its own once
the companion has been silent long enough. Then look under
`/var/lib/rapid/telemetry/` again.

## Receiver diagnostics (SSH)

```sh
curl -s http://127.0.0.1:8000/api/live
```

While you drive, the useful fields are:

| Field | Healthy value |
| --- | --- |
| `schema_version` | `4` |
| `telemetry_fresh` | `true` |
| `samples_received` | increasing |
| `recording` | `true` |
| `packets_auth_failed` | not increasing. If it increases, the PC is not paired with this Pi. |
| `packets_invalid` | not increasing. If it increases, the companion and the Pi are from different releases. |
| `packets_replayed` | not increasing. |
| `packets_lost` | Small numbers are normal on Wi-Fi. |

`curl http://127.0.0.1:8000/healthz` checks only that the runtime is up. It
says nothing about telemetry.

For service status and logs, see [Pi administration](Pi-Administration).

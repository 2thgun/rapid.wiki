# Troubleshooting

## No live data on the Pi

Check in order:

1. **Are you in the car?** Menus, replays and Content Manager's launcher send nothing.
2. **Is exactly one companion running** under the same Windows user as the simulator? Check the tray icon and **Show status**.
3. **Are the PC and the Pi on the same network?** Guest Wi-Fi often isolates devices. If unsure, switch the Pi to **ACCESS POINT** and join the PC to `rapid`; the Pi is then `192.168.1.64`.
4. **Is UDP 9001 allowed** through the PC's and the network's firewalls?
5. **Is the companion paired with *this* Pi, and from the same release?** If not, run `--pair` or update one side.

The companion's packet counter only proves the PC *sent* data. The Pi's counters (below) show whether it was accepted.

## The companion asks to pair every time

Pairing is stored per Windows user, so a different user or a scheduled task under another account needs its own pairing. A damaged key also triggers pairing again; that's expected.

## The companion exits without a window

It isn't paired and was started without a console, so it had nowhere to ask for the address. Double-click it, or run it from a terminal, to pair.

## The setup page won't open

- It only works on the Pi's own network: switch the Pi to **ACCESS POINT**, join `rapid`, and open `https://192.168.1.64:8002/setup`.
- Accept the certificate warning once the fingerprint matches.
- Tap **RESTART SETUP SERVICE** on the Pi.

## The owner password is forgotten

The setup page can't be opened because the owner password is forgotten: hold
**RESET OWNER ACCOUNT** on the Pi's settings page (top bar → `WIFI … ▾` →
SETTINGS) for about three seconds, then re-enroll with the new activation token
shown on the setup card. See [First-time setup](First-Time-Setup#forgot-the-owner-password).

## Wrong orientation or touch is off

- **Orientation:** a change you don't confirm reverts by itself after 30 seconds.
- **Touch:** run **CALIBRATE TOUCH**. If you can't reach it, use **Reset touchscreen calibration** on the setup page, then calibrate again.

## The Pi won't join home Wi-Fi

After 30 seconds it falls back to `rapid`. Join that network and re-enter your Wi-Fi under **Home Wi-Fi** on the setup page.

## A recording is missing

Files are written only when the session ends. Finish the session, or exit the companion from the tray; the Pi also closes a session on its own after a period of silence. Then check `/var/lib/rapid/telemetry/` again.

## Receiver counters (over SSH)

```sh
curl -s http://127.0.0.1:8000/api/live
```

While driving:

| Field | Healthy | If not |
| --- | --- | --- |
| `schema_version` | `4` | |
| `telemetry_fresh` | `true` | |
| `samples_received` | rising | |
| `recording` | `true` | |
| `packets_auth_failed` | flat | The PC isn't paired with this Pi. |
| `packets_invalid` | flat | The companion and the Pi are from different releases. The Pi journal names the reason (`v4 packet rejected as invalid: …`), at most once every 10 seconds. |
| `packets_replayed` | flat | |
| `packets_lost` | small | Some loss is normal on Wi-Fi. |

`/healthz` only shows that the runtime is up; it says nothing about telemetry. For services and logs, see [Pi administration](Pi-Administration).

# Touchscreen

The 480×320 dashboard runs separately from the recorder, so restarting the display never interrupts a recording.

## Top bar

- **Status:** what the Pi is doing, for example `IDLE` between sessions.
- **PUSH / POLL:** `PUSH` means live data is streaming. `POLL` is the fallback.
- **`WIFI … ▾`:** shows the current Wi-Fi mode. Tap it to open **SETTINGS**.

## Pages

| Page | Shows |
| --- | --- |
| **DRIVE** | Gear, RPM, lap, last lap, delta, throttle/brake bars, steering wheel, G-force |
| **TIMING** | Current/last/best lap, delta, sectors, lap number; track, car, driver, position |
| **VEHICLE** | Fuel, TC, ABS, pit limiter, wheel speeds, damage |
| **TYRES** | Core temperature, pressure, suspension travel |
| **GRAPHS** | 30-second throttle/brake and lateral/longitudinal G traces |

- If the simulator doesn't provide a value, it stays blank. The dashboard never invents a `0`.
- Wheel speed is the wheel's rotation in rad/s, not road speed.
- Pauses and menus show up as gaps in the graphs.

## Settings

- **Wi-Fi mode**
  - **HOME:** joins your Wi-Fi and falls back to the access point if that fails.
  - **ACCESS POINT:** starts `rapid`. The Pi is at `192.168.1.64` and the setup page is available.
  - **WI-FI OFF:** turns Wi-Fi off until you pick another mode or reboot.
- **Steering lock:** the wheel graphic's lock-to-lock angle for AC1, ACC and ACE, which don't report it. Use **−** / **+** (hold to repeat). **AUTO** clears your value. iRacing's own value always wins.
- **CALIBRATE TOUCH:** five targets, then one check tap. If the check misses, or 30 seconds pass without a tap, the old calibration comes back.
- **Setup page:** shows its address. **RESTART SETUP SERVICE** fixes a setup page that doesn't respond.
- **Pairing line:** the Pi's pairing address and short fingerprint, shown at all times, not only in Access Point mode.
- **PAIR A COMPANION:** shows the address and short fingerprint, with **OPEN PAIRING WINDOW** and **APPROVE**. See [Windows companion](Windows-Companion#pair-with-the-pi).
- **RESET OWNER ACCOUNT:** hold for about 3 seconds to clear the owner password and get a new activation token. Everything else is kept. See [First-time setup](First-Time-Setup#forgot-the-owner-password).

## Orientation prompt

After an orientation change on the setup page, the screen asks **KEEP THIS ORIENTATION?** Tap **KEEP**, or the old orientation comes back after 30 seconds.

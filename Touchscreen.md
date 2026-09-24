# Touchscreen

The Pi's 480×320 touchscreen is the live dashboard. It runs as its own
program, separate from the recorder, so restarting the display never interrupts
a recording.

## Top bar

- **Status:** the current state, such as `IDLE` or the session in progress.
- **PUSH / POLL:** `PUSH` means live data is streaming to the screen. `POLL`
  means the screen has fallen back to polling.
- **`WIFI … ▾`:** the current Wi-Fi mode. Tap it to open **SETTINGS**.

## Pages

Tap the tabs at the bottom to switch pages.

| Page | Shows |
| --- | --- |
| **DRIVE** | Gear, RPM, lap, last lap and delta, throttle and brake bars, steering wheel, G-force. |
| **TIMING** | Live timing (current, last and best lap, delta, sectors, lap number) and the session (track, car, driver, position). |
| **VEHICLE** | Car state (fuel, TC, ABS, pit limiter), wheel speeds and damage. |
| **TYRES** | Tyre core temperature and pressure, and suspension travel. |
| **GRAPHS** | 30-second traces of throttle and brake, and of lateral and longitudinal G, stacked vertically. |

Values the simulator doesn't provide stay blank; the dashboard never fills in
made-up numbers. A delta the simulator does not report is shown as blank, not
as 0. Wheel speed is the wheel's angular speed in rad/s, which is not the same
thing as road speed in km/h.

While the simulator is paused or in a menu, the graphs show a gap instead of
repeating old values.

## Settings

Tap `WIFI … ▾` to open the settings page.

### Wi-Fi mode

| Mode | Behavior |
| --- | --- |
| **HOME** | Joins your saved home Wi-Fi. If that fails, the Pi falls back to its access point. |
| **ACCESS POINT** | Starts the `rapid` network. The Pi is at `192.168.1.64`, and the setup page is available. |
| **WI-FI OFF** | Turns Wi-Fi off until you choose another mode or reboot. |

### Steering lock

AC1, ACC and ACE don't tell raPId the car's steering lock, so the on-screen
wheel uses the value you set here. Use **−** and **+** to set it; hold a button
to change the value quickly. **AUTO** clears your value. iRacing reports its own
lock, and that value always takes priority.

### Calibrate touch

Shows five targets and then a check target. Tap each one with your finger. If
the check tap misses, or if 30 seconds pass without a tap, the previous
calibration comes back.

### Setup page and restart

Shows the setup page address, and **RESTART SETUP SERVICE** restarts the setup
page service if it stops responding.

### Pair a companion

Opens the pairing screen. It shows the address and the short fingerprint to
type into the Windows companion, and has **OPEN PAIRING WINDOW** and
**APPROVE**. See [Windows companion](Windows-Companion#pair-with-the-pi).

## Orientation prompt

After you change the orientation on the setup page, the screen asks **KEEP THIS
ORIENTATION?** Tap **KEEP**. If you don't, the previous orientation comes back
after 30 seconds.

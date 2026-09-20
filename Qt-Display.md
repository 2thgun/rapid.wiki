# Qt touchscreen display

The C++ Qt Quick display reads the local runtime API and is the only live
dashboard. It provides Drive, Timing, Vehicle, Tyres and Graphs; the remote
browser dashboard was removed. The recorder remains a separate process.

Wheel speed is per-wheel angular speed in `rad/s`. The Qt display and recorder
use that unit; it is not vehicle speed in km/h.

Page buttons are 48 pixels high. The bordered Wi-Fi button opens a menu with
62-pixel Home, Access Point and Wi-Fi Off targets. Home is selected by the network
worker at startup.

While a saved orientation change is previewed, a **KEEP THIS ORIENTATION?** card
appears. **KEEP** confirms it. Otherwise the root applicator restores the
previous orientation after 30 seconds, whether or not the panel is usable.
Rotation is rendered by the Qt scene, not by `xrandr`: the helper only persists
the rotation/pending state and the panel picks it up without an X server
restart.

The two graphs are stacked vertically. They show a rolling 30-second window,
deduplicate source samples and leave gaps for menus, stale data, HTTP failures
and missing channels. Empty history shows the grid without inventing readings.

## Build and test

Install native dependencies from [operations](https://github.com/2thgun/rapid/wiki/Operations), then:

```sh
sudo apt-get install -y qt6-base-dev qt6-declarative-dev \
  qml6-module-qtquick qml6-module-qtquick-window qml6-module-qtqml-workerscript
cmake -S cpp -B cpp/build-qt -DCMAKE_BUILD_TYPE=Release \
  -DRAPID_BUILD_QT_DISPLAY=ON -DRAPID_BUILD_LOG_STATUS=ON
cmake --build cpp/build-qt -j2
ctest --test-dir cpp/build-qt --output-on-failure
```

Qt uses the established Xorg framebuffer. The kiosk sets
`QT_QUICK_BACKEND=software` for the GPIO framebuffer.

## Touch calibration

**CALIBRATE TOUCH** in the Wi-Fi menu shows five inset targets, then one
verification target. The panel passes the normalized taps to
`rapid-display-recovery --calibrate`. The helper fits an affine correction and
rejects collinear or inconsistent taps. It applies the result through the X input
`Coordinate Transformation Matrix`. A verification tap within 6% of the screen
confirms the calibration. A miss, or no tap within 30 seconds, restores the
previous one.

The calibration is saved in `/var/lib/rapid-setup/touch-calibration.conf` without
rotation, so an orientation change reuses it, and the Qt scene rotation turns
touch input with the picture. At startup `rapid-panel` records the matrix the X server
already applies from its own configuration, and later updates compose with it
rather than replace it. It also rolls back a calibration that an interrupted
session left unconfirmed. The setup page's reset removes the saved file; the
panel notices within a second and re-applies rotation over the X server's matrix.

This is covered by fake `xinput`/helper regressions only. Real evdev behavior,
device naming and physical tap accuracy are unverified.

## Install and recover

The packaged Pi uses `/usr/lib/rapid/rapid-panel` and the vendor display unit.
Use [Pi package](Pi-Package) for that deployment. The following is only the older
source-tree installation at `/home/rapid/raPId`, with its display built under
`cpp/build-qt`. Installing this unit on the packaged Pi would override its vendor
unit and launch the old binary. For a deliberate source-tree deployment, while
idle, preserve the current display unit as a private `.old` backup, then:

```sh
chmod +x systemd/rapid-qt-kiosk
sudo install -m 0644 systemd/rapid-display.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl restart rapid-display
```

Check all five pages, the Wi-Fi selector, the service journal and
`http://127.0.0.1:8000/healthz`. The engineering telemetry view remains available
at `http://rapid:8000/telemetry` (the old browser dashboard is gone; `/`
redirects there). Restore the saved service and reload systemd to roll back.

## Isolated graph fixture

`cpp/build-qt/rapid-qt-tests --serve` exposes synthetic readings on loopback port
18080 for two minutes. Launch Qt with `--endpoint http://127.0.0.1:18080` to inspect
changing graph lines and periodic menu gaps. This fixture never sends UDP,
changes Wi-Fi or writes recordings. Production uses port 8000.

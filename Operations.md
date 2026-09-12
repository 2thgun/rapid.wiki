# Pi operations

The network worker reports an error when AP or Off activation fails instead of
reporting the requested mode as active. Home activation still attempts AP
recovery on failure. This correction is in source and has not yet been deployed
to the development Pi.

Connect with `ssh rapid@rapid` and use the hostname rather than a DHCP address.

The development Pi now runs the ARM64 preview package. Its vendor units launch
`/usr/lib/rapid/` binaries; configuration is `/etc/rapid/config.toml` plus private
`/etc/rapid/runtime.env`, runtime data is `/var/lib/rapid`, and owner state is
`/var/lib/rapid-setup`. See [Pi package](Pi-Package). The package defaults to
loopback HTTP; the migrated Pi preserves its existing LAN listener. Remote
browser access is therefore a deployment setting, not a fresh-package default.

```sh
systemctl status rapid rapid-display rapid-log-status rapid-setup rapid-network-mode
journalctl -u rapid -u rapid-display -u rapid-log-status -f
curl http://127.0.0.1:8000/api/live
curl http://127.0.0.1:8001/api/log-status
```

The dashboard owns `/dev/tty1`. Its output is journal-only; do not restore
`journal+console`. Finalized recordings are read from `\\rapid\Telemetry`.
Keep the current GPIO overlay and touch calibration unless a physical-panel test
proves a replacement works.

The dashboard services intentionally do not wait for `network-online.target` at
boot. The dashboard only depends on local HTTP; telemetry clients reconnect when
the LAN is ready.

## Historical cloud-init recovery

The old installation used cloud-init; it is not the new image's provisioning
implementation. Fresh-device setup remains blocked in [#1](https://github.com/2thgun/rapid/issues/1).
A historical provisioning payload that builds the
runtime or restarts display services must not remain active for ordinary boots:
it leaves the panel at a login console while it runs. After a successful first
boot, preserve the seed as a private `.old` backup, replace it with an inert
cloud config, and create `/etc/cloud/cloud-init.disabled`. Keep the installed
services and network configuration; do not erase recordings or paired keys.

The Qt kiosk uses Xorg directly on the GPIO framebuffer. See [Qt setup](https://github.com/2thgun/rapid/wiki/Qt-Display) for display dependencies, installation and rollback.

## Source build for development

Install the distribution build dependencies, then build and test:

```sh
sudo apt-get install -y cmake g++ pkg-config libsystemd-dev libsqlite3-dev \
  libcurl4-openssl-dev libssl-dev nlohmann-json3-dev libboost-system-dev \
  libtomlplusplus-dev libargon2-dev
cmake -S cpp -B cpp/build -DCMAKE_BUILD_TYPE=Debug -DRAPID_BUILD_LOG_STATUS=ON
cmake --build cpp/build -j2
ctest --test-dir cpp/build --output-on-failure
```

`rapid-pi` serves the dashboard, telemetry APIs, WebSocket history and recorder.
It reads the existing TOML configuration and `RAPID_*` environment overrides.
The default asset directory is `cpp/assets/` relative to the service working
directory; override with `RAPID_ASSETS_DIRECTORY` if installing elsewhere.
The native service respects `[acc] enabled` and `[upload] enabled`.
For companion authentication, follow [v4 migration](https://github.com/2thgun/rapid/wiki/Telemetry-v4). A configured
`[app] companion_key` enables v4-only reception. The preview sets `require_v4=true`
and refuses startup with an empty key. Legacy reception remains only in source
configurations that explicitly permit keyless startup.

`systemd/rapid.service` is the older source-tree deployment unit, hardcoded to
`/home/rapid/raPId/cpp/build/rapid-pi`. Do not copy it into `/etc/systemd/system`
on the packaged Pi: it would override the vendor unit and run the old tree.
Build/package checks and deliberate migration are described in [Pi package](Pi-Package).

Native recording publishes session bundles when driving ends or the sender
disconnects. Successfully published channel spools remain as `.old` recovery
copies; failed publication leaves its spool available for retry. These recovery
copies consume disk space and currently require deliberate operator retention.

The package supplies `rapid-log-status.service`; its source-tree counterpart is
for older deployments only. It runs as `rapid`, with journal access.
For a dedicated Pi, `systemd/journald-rapid.conf` can be installed as
`/etc/systemd/journald.conf.d/rapid.conf` on the dedicated Pi to enable bounded
persistent logs and disable console forwarding.

## Dashboard Wi-Fi mode control

`rapid-network-mode.service` lets the dashboard select Home Wi-Fi, the
`rapid-demo` access point, or Wi-Fi Off. It uses a root-owned NetworkManager
worker; `rapid-pi` can only write a queued `home`, `ap` or `off` request in
`/run/rapid-network`.

The next package installs the worker as `/usr/lib/rapid/rapid-network-mode` with
a vendor unit. The commands below apply only to the older source-tree deployment
still present on the development Pi; do not install them over the packaged unit.

Install the service and script together, then enable it:

```sh
sudo install -m 0755 systemd/rapid-network-mode /usr/local/sbin/rapid-network-mode
sudo install -m 0644 systemd/rapid-network-mode.service /etc/systemd/system/rapid-network-mode.service
sudo systemctl daemon-reload
sudo systemctl enable --now rapid-network-mode
```

Qt offers a Home/AP/Off menu; the browser dashboard cycles the modes. The requesting
browser disconnects while `wlan0` changes networks. In AP mode the Pi is
`192.168.1.64`; in Home mode use its hostname or DHCP address. Selecting Off
disconnects Wi-Fi until Home or AP is selected from the physical panel.

Set the intended boot/home profile explicitly on a deployed Pi instead of relying
on NetworkManager's connection-list order:

```sh
sudo sh -c 'printf "%s\\n" "RAPID_HOME_CONNECTION=your-saved-wifi-profile" > /etc/rapid-network-mode.conf'
sudo nmcli connection modify rapid-demo connection.autoconnect yes connection.autoconnect-priority -100
sudo nmcli connection modify your-saved-wifi-profile connection.autoconnect yes connection.autoconnect-priority 100
sudo systemctl restart rapid-network-mode
```

This makes the saved home connection the normal boot path. The updated worker
tries Home for at most 30 seconds and explicitly starts the existing `rapid-demo`
profile within 15 seconds after failure. It cannot create a missing AP profile;
that remains part of first-boot provisioning. Keep
`/etc/rapid-network-mode.conf` private because its profile name
can identify a local network.

Before deployment, preserve changed files and units in a unique `.old` backup and
confirm the recorder is idle. After deployment check the four package services,
retained network worker, APIs, share and panel. Before restoring the old
source-tree units, preserve the latest `/var/lib/rapid` database and recordings:
the migration backup contains only the state at migration time. Restoring old
paths alone would hide later recordings and revert replay history. Reconcile
data and configuration deliberately while stopped, then reload/start the chosen
units and verify their executable paths.

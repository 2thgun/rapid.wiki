# Pi administration

Turn SSH on first from the setup page's [Device access](First-Time-Setup#device-access-ssh). Then:

```sh
ssh rapid@rapid        # or rapid@<ip>
```

## Services and logs

```sh
systemctl status rapid rapid-display rapid-setup rapid-network-mode rapid-log-status
journalctl -u rapid -u rapid-display -f
curl -s http://127.0.0.1:8000/api/live     # live state + receiver counters
curl -s http://127.0.0.1:8000/healthz      # runtime is up (nothing more)
```

Service roles are listed in [Architecture](Architecture#pi-programs-and-services). Restarting `rapid-display` is safe mid-session; restarting `rapid` ends the recording.

**Before restarting `rapid`, rebooting or upgrading:** check that nothing is recording. `/api/live` should show `"recording": false` and the screen should show `IDLE`.

## Configuration

`/etc/rapid/config.toml`. Any key can be overridden with its `RAPID_*` variable in `/etc/rapid/runtime.env`. Restart `rapid` after a change.

| Key | Default | Env | Meaning |
| --- | --- | --- | --- |
| `[app] host` | `127.0.0.1` | `RAPID_APP_HOST` | HTTP API address. Wi-Fi mode and upload changes are only accepted from the Pi itself. |
| `[app] port` | `8000` | `RAPID_APP_PORT` | HTTP API port |
| `[app] companion_port` | `9001` | `RAPID_COMPANION_PORT` | Telemetry UDP port |
| `[app] companion_host` | empty | `RAPID_COMPANION_HOST` | Only accept telemetry from this address |
| `[app] database_path` | `/var/lib/rapid/rapid.db` | `RAPID_DATABASE_PATH` | Runtime database (replay history) |
| `[app] telemetry_directory` | `/var/lib/rapid/telemetry` | `RAPID_TELEMETRY_DIRECTORY` | Recordings |
| `[app] assets_directory` | `/usr/share/rapid` | `RAPID_ASSETS_DIRECTORY` | Web assets |
| `[app] companion_key` | empty | `RAPID_COMPANION_KEY` | Legacy shared key (64 hex), for old demo kits only |
| `[setup] state_directory` | `/var/lib/rapid-setup` | `RAPID_SETUP_STATE_DIRECTORY` | Identity and paired PCs |
| `[pairing] enabled/host/port` | `true` / `0.0.0.0` / `8003` | `RAPID_PAIRING_*` | Pairing listener |
| `[acc] enabled` | `false` | `RAPID_ACC_ENABLED` | Optional ACC broadcasting client (not needed for ACC telemetry) |
| `[upload] enabled/url/token/policy` | `false` / – / – / `races` | `RAPID_UPLOAD_*` | Upload to an archive server; policy `races`, `all` or `manual` |

`require_v4` is ignored; it is still accepted so old configs load.

To reach `/telemetry` (the engineering view) from the network, set `[app] host = "0.0.0.0"`. It has no login, so only do this on a trusted network.

### Home Wi-Fi profile

The Wi-Fi controller uses the NetworkManager profile `rapid-home`, created by the setup page. To use a different saved profile instead, put this in `/etc/rapid-network-mode.conf` (keep the file private):

```sh
RAPID_HOME_CONNECTION=<profile name>
```

## Installing or upgrading the package

The package doesn't enable services itself; the image does that. On a Debian 13 (trixie) Pi with a working touchscreen:

```sh
sudo apt install ./rapid_<version>_arm64.deb
# first install only:
sudo systemctl enable --now rapid-firstboot rapid-provision rapid rapid-display \
  rapid-log-status rapid-setup rapid-network-mode \
  rapid-apply.path rapid-wifi.path rapid-account.path rapid-owner-reset.path
```

**Upgrading:** check nothing is recording, [back up](#backups), then `apt install` the new `.deb`. Update the companion to the **same release**, then do a short test drive.

Dev builds are versioned `0.9.9~dev.<commit-count>+<sha>`, so a newer commit always installs as an upgrade. `config.toml` is a conffile, so your edits survive upgrades.

## Backups

| Path | If lost |
| --- | --- |
| `/var/lib/rapid-setup/` | New identity; the owner account is gone and every PC must pair again |
| `/var/lib/rapid/rapid.db` | Replay history is gone |
| `/var/lib/rapid/telemetry/` | Recordings are gone |
| `/etc/rapid/` | Configuration is gone |

```sh
sudo systemctl stop rapid rapid-setup
sudo tar -C / -czf ~/rapid-backup-$(date +%F).tar.gz var/lib/rapid-setup var/lib/rapid etc/rapid
sudo systemctl start rapid-setup rapid
```

**Rolling back:** install the previous `.deb` **and** its matching companion. Restore state only if the new version changed it; restoring an old database over newer data rewinds replay history and hides newer recordings.

Never copy `/var/lib/rapid-setup/` to another Pi.

## Owner reset

The setup page has no "forgot password" path: the owner password is Argon2id-hashed
and can't be recovered. If the owner is locked out, enrollment can be reopened
from the panel's settings page — hold **RESET OWNER ACCOUNT** for three
seconds. A root helper (`rapid-owner-reset`, path-activated from the shared
`/run/rapid-apply` queue) clears only the owner password hash and reissues the
enrollment token; the device identity, paired PCs, calibration and device
access are untouched. The new token appears on the panel's setup card.

Security model: the reset is gated by **physical access** — the panel is the
trust boundary, like the first-boot activation token. There is no network or
API trigger: the request file is written only by the panel, and the setup page
offers no reset control. The `rapid` account owns `/var/lib/rapid-setup`, so
device access (SSH) already implies the same trust; the helper is the single
privileged path and adds no second authorization route.

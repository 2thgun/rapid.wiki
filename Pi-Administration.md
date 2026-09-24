# Pi administration

Everything here needs SSH. Turn it on from the setup page first, under
[Device access](First-Time-Setup#device-access-ssh).

```sh
ssh rapid@rapid        # or rapid@<ip-address>
```

## Services and logs

```sh
systemctl status rapid rapid-display rapid-setup rapid-network-mode rapid-log-status
journalctl -u rapid -u rapid-display -f
curl -s http://127.0.0.1:8000/api/live      # live state and receiver counters
curl -s http://127.0.0.1:8000/healthz       # runtime liveness only
```

The services are described in [Architecture](Architecture#pi-programs-and-services).
The touchscreen runs independently of the recorder: restarting
`rapid-display` doesn't interrupt a recording, but restarting `rapid` does.

**Before restarting `rapid`, rebooting or upgrading, make sure nothing is
recording.** `/api/live` must show `"recording": false`, and the touchscreen
must show `IDLE`.

## Configuration

`rapid-pi` reads `/etc/rapid/config.toml`. Every key can be overridden with a
`RAPID_*` variable in `/etc/rapid/runtime.env`. Restart `rapid` after a change.

| Section / key | Default in package | Environment | Meaning |
| --- | --- | --- | --- |
| `[app] host` | `127.0.0.1` | `RAPID_APP_HOST` | Address the HTTP API listens on. |
| `[app] port` | `8000` | `RAPID_APP_PORT` | HTTP API port. |
| `[app] companion_port` | `9001` | `RAPID_COMPANION_PORT` | Telemetry UDP port. |
| `[app] companion_host` | empty | `RAPID_COMPANION_HOST` | Accept telemetry only from this source address. |
| `[app] database_path` | `/var/lib/rapid/rapid.db` | `RAPID_DATABASE_PATH` | Runtime SQLite database (replay history). |
| `[app] telemetry_directory` | `/var/lib/rapid/telemetry` | `RAPID_TELEMETRY_DIRECTORY` | Where recordings go. |
| `[app] assets_directory` | `/usr/share/rapid` | `RAPID_ASSETS_DIRECTORY` | Web assets. |
| `[app] companion_key` | empty | `RAPID_COMPANION_KEY` | Legacy single shared key (64 hex). Only for old demo kits. |
| `[setup] state_directory` | `/var/lib/rapid-setup` | `RAPID_SETUP_STATE_DIRECTORY` | Device identity and paired PCs. |
| `[pairing] enabled` / `host` / `port` | `true` / `0.0.0.0` / `8003` | `RAPID_PAIRING_*` | Pairing listener. |
| `[acc] enabled` | `false` | `RAPID_ACC_ENABLED` | Optional ACC broadcasting-API client. It isn't needed for normal ACC telemetry. |
| `[upload] enabled` / `url` / `token` / `policy` | `false` / – / – / `races` | `RAPID_UPLOAD_*` | Optional upload to an archive server. `policy` is `races`, `all` or `manual`. |

`require_v4` is ignored. It is still accepted so that old config files load.

To expose the engineering view (`/telemetry`) on the network, set
`[app] host = "0.0.0.0"`. Only do this on a network you trust. The view has no
login.

### Home Wi-Fi profile

The Wi-Fi controller uses the NetworkManager profile `rapid-home`, which the
setup page creates. To make it use a different saved profile, create
`/etc/rapid-network-mode.conf` containing:

```sh
RAPID_HOME_CONNECTION=<profile name>
```

Keep that file private, because the profile name can identify your network.

## Installing or upgrading the package

The package doesn't enable services by itself. The release image does that. On
a Pi that runs Debian 13 (trixie) with the touchscreen working:

```sh
sudo apt install ./rapid_<version>_arm64.deb
# First install only:
sudo systemctl enable --now rapid-firstboot rapid-provision rapid rapid-display \
  rapid-log-status rapid-setup rapid-network-mode \
  rapid-apply.path rapid-wifi.path rapid-account.path
```

For an upgrade:

1. Confirm nothing is recording.
2. Back up the state (see below).
3. Run `sudo apt install ./rapid_<new-version>_arm64.deb`.
4. Upgrade the Windows companion to the **same release**. The two sides are a
   matched pair.
5. Check `systemctl status rapid` and do a short drive.

Development builds are versioned `0.9.9~dev.<commit-count>+<sha>`, so a newer
commit always installs as an upgrade. `config.toml` is a conffile, so your
edits survive upgrades.

## Backups

These hold state that can't be recreated:

| Path | Losing it means |
| --- | --- |
| `/var/lib/rapid-setup/` | A new device identity and certificate. Every PC must pair again, and the owner account is gone. |
| `/var/lib/rapid/rapid.db` | Replay history is lost. Old packets could be accepted again. |
| `/var/lib/rapid/telemetry/` | Your recordings are lost. |
| `/etc/rapid/` | Your configuration is lost. |

With `rapid` stopped:

```sh
sudo systemctl stop rapid rapid-setup
sudo tar -C / -czf ~/rapid-backup-$(date +%F).tar.gz \
  var/lib/rapid-setup var/lib/rapid etc/rapid
sudo systemctl start rapid-setup rapid
```

To roll back an upgrade, install the previous `.deb` **and** the matching
companion. Restore the state backup only if the newer version changed it.
Restoring an old database over newer data rolls back replay history and hides
newer recordings, so reconcile deliberately.

Never copy `/var/lib/rapid-setup/` to a different Pi. Each device must have
its own identity.

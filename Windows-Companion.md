# Windows companion

`rapid-telemetry-daemon.exe` is one portable program. It runs from any folder, even a USB stick, and needs no installer, config file or admin rights. It sits in the tray and sends telemetry to the Pi while a simulator runs.

## Get it

- **Setup page → Windows companion:** the MSI that matches your Pi.
- **GitHub release:** the portable `.exe` or `raPId-Companion.msi`.
- **From source:** [Building](Building#windows-companion).

The MSI installs to `Program Files\raPId` and adds two Start-menu entries: **raPId Companion** and **Pair raPId Companion with the Pi**.

The Pi and the companion must come from the same release. Mismatched versions don't connect.

## Pair with the Pi

Pair once per Windows user. The PC and the Pi need a shared network: your Wi-Fi, or the PC joined to `rapid`.

1. On the Pi, tap `WIFI … ▾` → **PAIR A COMPANION**. The screen shows the pairing address and a short fingerprint.
2. Tap **OPEN PAIRING WINDOW**. The setup page's **Paired PCs** section can open it too.
3. Start the companion. If it isn't paired yet, a console window asks for the address and fingerprint. Type what the Pi shows; either the 16-character fingerprint or the full 64-character one works.
4. Check that the code on the Pi matches the code on the PC, then tap **APPROVE** on the Pi.

The key is saved in `%LOCALAPPDATA%\raPId\pairing.key.dpapi`, protected by Windows. Nothing is written next to the `.exe`. After this, the companion just starts.

- **Re-pair** (for example after resetting the Pi): run `rapid-telemetry-daemon.exe --pair`, or use the Start-menu entry.
- The companion asks to pair again only if the Pi's identity changes. If the Pi is off, it keeps waiting and reconnects when the Pi is back.

## Everyday use

- Start the companion before or after the simulator. It checks for a simulator every 5 seconds.
- Tray menu: **Show status**, **Open telemetry folder**, **Exit**.
- Run one companion at a time, under the same Windows user as the simulator.

Supported simulators: see [Driving and recording](Driving-and-Recording#simulators).

## Options

You don't need any of these for normal use.

| Option | Default | Purpose |
| --- | --- | --- |
| `--pi-host HOST` | `rapid` | Pi hostname or IP. |
| `--pi-port PORT` | `9001` | Pi telemetry port (UDP). |
| `--sample-rate HZ` | `50` | Capture rate, 1–100. |
| `--local-recording` | off | Also save an `.ld` on the PC. |
| `--output-directory PATH` | `Documents\raPId Telemetry` | Local recordings and logs. |
| `--no-forward` | | Record locally only; no Pi or pairing needed. |
| `--headless` | | No tray icon or dialogs; errors go to stderr. |
| `--pair` | | Pair or re-pair (prompts for input). |
| `--pairing-url URL --certificate-fingerprint HEX --pairing-label NAME` | | Pair without prompts. |
| `--verify-setup-url URL --certificate-fingerprint HEX` | | Check the Pi's certificate, then exit. |
| `--config PATH` | `%LOCALAPPDATA%\raPId\daemon.conf` | Optional `key=value` file. |
| `--self-test --output-directory PATH` | | Run the built-in tests. |

`daemon.conf` keys: `pi_host`, `pi_port`, `sample_rate`, `local_recording`, `output_directory`, `no_forward` ([example](https://github.com/2thgun/rapid/blob/main/companion/daemon.conf.example)).

### Older demo kits

Kits with `START-RAPID.cmd`, `daemon.conf` and a plain-text `telemetry.key` still work. The legacy key options are `--auth-key`, `--auth-key-file`, `--auth-key-dpapi-file` and the `RAPID_TELEMETRY_KEY` variable. Precedence: command line, then the environment variable, then the config file. New setups should pair instead.

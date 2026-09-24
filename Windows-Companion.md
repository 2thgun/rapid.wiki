# Windows companion

The companion is a single program, `rapid-telemetry-daemon.exe`. It runs from
any folder, including a USB drive, and does not need an installer, a config
file or admin rights. It waits in the system tray. When a supported simulator
is running, it reads the telemetry and sends it to the paired Pi.

## Get it

Use any of these:

- **Setup page:** in **Windows companion**, download the copy that shipped with
  your Pi. This is the MSI installer. It is always the version that matches the
  Pi's software.
- **GitHub release:** `rapid-telemetry-daemon.exe` (portable) or
  `raPId-Companion.msi`.
- **Build it:** see [Building](Building#windows-companion).

The MSI installs to `Program Files\raPId` and adds two Start-menu entries,
**raPId Companion** and **Pair raPId Companion with the Pi**. The portable
`.exe` works the same way without installing anything.

The Pi and the companion must come from the same release. The telemetry
format changes between some releases, and a mismatched pair does not connect.

## Pair with the Pi

You pair once for each Windows user account. You need the Pi and the PC on the
same network. That can be home Wi-Fi, or the PC joined to the Pi's `rapid`
network.

1. On the touchscreen, tap the `WIFI … ▾` button at the top to open **SETTINGS**,
   then tap **PAIR A COMPANION**. The screen
   shows the **pairing address** and the first 16 characters of the Pi's
   **fingerprint**.
2. Tap **OPEN PAIRING WINDOW**. (You can also open it from **Paired PCs** on the
   setup page.)
3. Start the companion on the PC. If it has not been paired yet, a console
   window asks for the Pi's address and fingerprint. Type what the touchscreen
   shows. The fingerprint can be the 16-character short form or the full
   64 characters.
4. The Pi shows **PAIRING REQUEST** with the PC's name and a code, and the
   companion shows a code too. If the two codes match, tap **APPROVE** on the Pi.

The companion then saves its key for the current Windows user in
`%LOCALAPPDATA%\raPId\pairing.key.dpapi`, protected by Windows (DPAPI), and
starts running. No key is ever written next to the `.exe`. After that it starts
without asking anything.

To pair again, for example after resetting the Pi, run
`rapid-telemetry-daemon.exe --pair`, or use the **Pair raPId Companion with the
Pi** Start-menu entry.

The companion only asks you to pair again when the Pi's identity really
changes. If the Pi is off or out of range when the companion starts, the
companion keeps running and reconnects when the Pi comes back.

## Everyday use

- Start the companion before or after the simulator. It checks for simulator
  processes every five seconds and does nothing until it finds one.
- The tray icon's menu has **Show status**, **Open telemetry folder** and
  **Exit**.
- Run only one companion at a time, under the same Windows user as the
  simulator.

The simulators it detects are listed in
[Driving and recording](Driving-and-Recording).

## Options

Running the companion with no arguments is the normal case. The options below
are for advanced use and for automation.

| Option | Default | Purpose |
| --- | --- | --- |
| `--pi-host HOST` | `rapid` | The Pi's hostname or IP address. |
| `--pi-port PORT` | `9001` | The Pi's telemetry UDP port. |
| `--sample-rate HZ` | `50` | Capture rate, from 1 to 100. |
| `--local-recording` | off | Also write an emergency `.ld` copy on the PC. |
| `--output-directory PATH` | `Documents\raPId Telemetry` | Where local recordings and logs go. |
| `--no-forward` | | Record locally only. Nothing is sent to a Pi and no pairing is needed. |
| `--headless` | | No tray icon or dialogs. Errors go to stderr with a non-zero exit code. |
| `--pair` | | Pair or re-pair, prompting for the address and fingerprint. |
| `--pairing-url URL` `--certificate-fingerprint HEX` `--pairing-label NAME` | | Pair without prompts. |
| `--verify-setup-url URL --certificate-fingerprint HEX` | | Check the Pi's certificate against a fingerprint, then exit. |
| `--config PATH` | `%LOCALAPPDATA%\raPId\daemon.conf` | Optional `key=value` settings file. |
| `--self-test --output-directory PATH` | | Run the built-in tests. |

`daemon.conf` accepts `pi_host`, `pi_port`, `sample_rate`, `local_recording`,
`output_directory` and `no_forward`. An example is in
[`companion/daemon.conf.example`](https://github.com/2thgun/rapid/blob/main/companion/daemon.conf.example).

### Older demo kits

Demo folders made before pairing existed contain `START-RAPID.cmd`,
`daemon.conf` and a plain-text `telemetry.key`. They still work.
`--auth-key`, `--auth-key-file`, `--auth-key-dpapi-file` and the
`RAPID_TELEMETRY_KEY` environment variable are kept for those kits and for
automation. The key is chosen from, in order of precedence: the command line,
`RAPID_TELEMETRY_KEY`, then the config file. New installations should pair
instead.

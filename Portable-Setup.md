# Taking raPId to another simulator

Bring the configured Pi, its display, suitable power supply, network cables as
needed, and the complete tested companion folder with its configuration and
matching private v4 key. A fresh Pi does not yet have a complete supported
installation route; see [#1](https://github.com/2thgun/rapid/issues/1).

## Venue requirements

- A Windows PC running a supported simulator: ACC, AC, ACE or iRacing. Live
  acceptance across all four remains outstanding; this is not universal simulator support.
- Permission to run the companion and access simulator telemetry. No compiler
  or Python installation is needed to run the native companion. Any runtime DLL
  requirements depend on how the executable was built; test the actual binary
  on a clean PC before relying on an executable-only package.
- PC and Pi on a reachable local network. Configure the Pi for the venue Wi-Fi
  or connect it by Ethernet. Guest/client-isolated networks may prevent communication.
- Network policy allowing PC-to-Pi UDP port 9001. Browser diagnostics use TCP
  port 8000; optional recording access over SMB uses TCP port 445.
- A writable companion output directory. The current companion also records
  locally on the PC, so allow disk space and agree where venue recordings belong.

## Start a session

Run from PowerShell in the companion directory:

```powershell
.\rapid-telemetry-daemon.exe --protocol v4 --pi-host rapid --sample-rate 50 --auth-key-file .\telemetry.key
```

Use the Pi's current address with `--pi-host` if hostname discovery does not work.
Bring the private key file matching the Pi configuration; follow
[v4 setup](https://github.com/2thgun/rapid/wiki/Telemetry-v4). The current production Pi requires v4 and rejects
unauthenticated telemetry. Keep the key private when using a venue PC and remove
your copy from that PC when finished.

Legacy transport still exists in source, but is not the supported demo setup.
The preview package requires a v4 key before its runtime can start.

Open `http://rapid:8000/healthz` from the PC to check HTTP reachability. That does
not prove UDP is allowed; start driving and confirm the dashboard receives data.
The companion stays dormant while no supported simulator process is running.

Internet and an archive server are not required for local dashboard/recording
use. MoTeC is needed only to inspect exported recordings. No startup installation
is needed for a one-off companion run; quit it afterward.

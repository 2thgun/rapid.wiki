# Architecture

The Windows C++ companion reads simulator shared memory and forwards telemetry
to the Pi on UDP 9001. Authenticated binary v4 is the only companion transport;
the unauthenticated v3 JSON path has been removed. The optional ACC broadcaster
adapter uses UDP 9000.

- `rapid-pi` owns reception, live HTTP/WebSocket state, recording, recovery,
  SQLite persistence, power monitoring, the authenticated pairing listener (TLS,
  port 8003) and optional archive uploads.
- `rapid-qt-display` consumes the local HTTP API and draws the five-page touch UI.
  Restarting the display does not restart the recorder.
- `rapid-log-status` monitors the journal and serves activity notices on port 8001.
- `rapid-firstboot` creates the private device identity and first-boot setup
  state; `rapid-provision` brings up the setup access point as root;
  `rapid-apply` applies saved hostname and rotation; `rapid-wifi` joins Home
  Wi-Fi; `rapid-account` applies the owner-chosen SSH/sudo credential; and
  `rapid-display-recovery` owns the display rotation state and touch calibration.
- `rapid-setup-server` serves the setup page on the setup AP (loopback port
  8002): owner enrollment and login, saved desired settings, and the Windows
  companion download.
- `rapid-archive` provides authenticated resumable recording uploads as a
  separate optional server; it is not included in the Pi application package.

The runtime serves the engineering telemetry view at `/telemetry`; `/` redirects
there. The remote browser dashboard was removed ([#24](https://github.com/2thgun/rapid/issues/24));
the Qt panel is the only live dashboard. Live state is at `/api/live` and
`/api/v1/status`; the WebSocket endpoint is `/api/v1/live`.

The source is split per component under `cpp/`: `runtime/`, `pairing/`, `setup/`,
`archive/`, `log-status/` and `display/`, each with its own `CMakeLists.txt`.
Shared headers are in `cpp/include/rapid`; served data (`setup.html`,
`telemetry.html`, schemas and the wheel image) is in `cpp/assets/`. HTTP workers
and queues are bounded so slow viewers do not block telemetry ingestion.
Finalized recordings are exposed through the configured read-only SMB share.

See [operations](https://github.com/2thgun/rapid/wiki/Operations), [Qt display](https://github.com/2thgun/rapid/wiki/Qt-Display),
[protocol](https://github.com/2thgun/rapid/wiki/Telemetry-v4), [Pi package](https://github.com/2thgun/rapid/wiki/Pi-Package) and
[validation status](https://github.com/2thgun/rapid/wiki/Validation-Status).

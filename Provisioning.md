# Flash, configure and pair

## Agreed product flow

This section and its milestones describe the target behavior, not delivered
features. See Current implementation below and [Validation status](Validation-Status)
for what exists and has actually been tested.

Flash `rapid.img.xz`, boot into a device-specific AP, and open its setup page
from a phone or PC. Configure Wi-Fi, landscape orientation and touchscreen
calibration there. Download the Windows companion from the page or the
authenticated read-only `Telemetry\Setup` share. Compare the pairing code on
the Pi and PC, approve it, then drive. Remember trusted PCs for later visits.
Local setup and recording must work without internet or an account.

The first supported hardware profile is the existing Pi/GPIO touchscreen kit.
Its model, architecture, OS and display overlay were inventoried for the current
Pi 4 image profile; see [Pi package](Pi-Package). Planned 0/180-degree controls
are relative to the hardware's 90-degree base rotation; portrait is deferred.

## Implementation milestones

1. **Configuration and service boundary.** Persist unique identity and versioned
   configuration separately from installed binaries. Use atomic migrations and
   reject incompatible/corrupt state without silently creating a new identity.
   Add setup APIs and a constrained C++ privileged service; the web process must
   not execute arbitrary root commands. Runtime implementation stays in C++.
2. **Browser onboarding and recovery.** Add a mobile-friendly `/setup` page with
   Wi-Fi scan/join, hostname, AP credentials, orientation, calibration, paired
   PCs, downloads, storage status and sanitized diagnostics. Require owner
   authentication after bootstrap, session protection and CSRF checks. Bootstrap
   HTTP is limited to the protected setup AP; LAN management uses HTTPS with
   documented device certificate trust. No unauthenticated settings writes.
3. **Companion pairing and packages.** Provide a native C++ Windows pairing UI in
   both MSI and portable distributions. Store secrets with Windows DPAPI; the
   portable app writes settings to user application data. Discover Pis with
   manual-address fallback. Distribute downloads over HTTP(S) as well as SMB,
   so obtaining the installer does not require successful Windows share access.
4. **Image and acceptance.** Build a versioned Debian package and reproducible
   image using rpi-image-gen. Include prebuilt binaries, local web assets,
   companion packages, checksums and offline instructions. No boot-time builds.
   Test on a spare card, preserving the current installation and private keys.

### Network behavior

- First boot stays in setup AP until onboarding finishes. Show unique SSID,
  random AP password, Wi-Fi QR code and actual setup address on the Pi.
- Subsequent boots try saved Wi-Fi for 30 seconds, then start AP. UI startup
  does not wait for networking. Use a dedicated AP subnet and unique hostname.
- Preserve Home/AP/Off controls. Off is temporary until reboot. Home failure
  restores AP. Do not assume simultaneous AP and client operation on one radio.
- Replace the polling shell worker with C++ using NetworkManager D-Bus.
  Network transitions have operation IDs and observable progress/errors.
  Warn before disconnecting a browser; failed joining returns to AP.

### Display behavior

Browser calibration launches physical tap targets on the Pi. Validate the taps
and offer an accuracy check. Apply orientation and input coordinates together.
Preview changes for 30 seconds, then roll back unless confirmed; interrupted
confirmation also restores the previous configuration. Browser recovery remains
available when touch is unusable. Retain all five Qt pages and stacked graphs.

### Pairing and protocol

Open a two-minute pairing window from the panel or authenticated owner session.
Allow one pending request and bounded attempts. Compare a verification code
bound to the TLS connection on both screens, require confirmation before
transferring credentials, then pin the device identity.

Issue separate random telemetry keys to up to 16 remembered PCs. Show names and
last-seen times, allow immediate individual revocation, and refuse new pairing
at the limit until a device is removed. Authenticate the unchanged v4 packet
format against the bounded key set and scope replay state to the accepted PC.
Only one live sender owns telemetry; a second cannot interrupt it before the
existing inactivity timeout. Remove active companion v3 support during this
migration, preserving ACC's separate broadcast API.

### Release acceptance

- Fresh cards have distinct identities/credentials and no personal data.
- Setup works without keyboard, SSH, internet or developer tools.
- Wrong/absent Wi-Fi and interrupted setup recover; both landscape orientations
  and physical finger calibration pass, including timeout rollback.
- Two PCs pair/reconnect independently; revocation, mismatched/expired pairing,
  replay protection and competing senders behave correctly.
- MSI and portable packages work on clean Windows accounts; portable startup
  works without administrator rights where venue policy permits execution.
- Browser downloads work without SMB; authenticated share access also passes.
- Hosted Windows and Linux Debug/Release checks pass. Demonstrate real AC1 via
  Content Manager, live telemetry/graphs and a finalized MoTeC recording.
- Measure repeated cold boots: target usable UI within 30 seconds and fallback
  AP within 60 seconds. Record measurements, not inferred readiness.

Billing, licensing enforcement, automatic updates, portrait layouts and broader
hardware support are separate milestones. Commercial signing is separate from
unsigned test packages. SSH is disabled by default in the image, with explicit
support access. Update wiki progress after each verified milestone.

## Current implementation

`SetupStore` in C++ now initializes `setup.db` with a random device identity,
incomplete setup state, unique default hostname, rotation 0 and `home_then_ap`
desired boot policy. SQLite schema version 2 and FULL synchronous transactions
preserve state; revision checks reject stale updates. The internal update API
validates hostname, exact settings fields and rotations 0/180. These are desired
settings, **not applied network/display changes**.

Opt in with `[setup] state_directory` or `RAPID_SETUP_STATE_DIRECTORY`. Empty is
the default and creates no setup state. The parent must already exist; the leaf
is created mode 0700, or must already be private and owned by the service user.
Symlink paths and linked database files are rejected. Keep this directory out
of distributable images after initialization; a fresh image generates identity
on the target device. Provision the eventual packaged location separately from
the runtime database and recordings.

`GET /api/v1/setup` returns availability, schema version, revision, device ID,
setup completion and an explicit capability map. It excludes settings/secrets
and sends `Cache-Control: no-store`. Disabled returns 503; enabled non-GET
requests return 405. The runtime endpoint reports all management capabilities
false. The separate loopback setup server advertises `settings_write=true`
because it can save desired profile values; application capabilities remain false.

Owner authentication and a loopback-only browser sign-in/profile page now exist
in the separate C++ setup server. An authenticated owner may save the validated
desired hostname and landscape orientation through `POST /api/v1/settings`, with
an exact JSON request, CSRF token and revision compare-and-swap. Saving **does
not apply** any network or display change. Owner enrollment is currently a local
stdin command, or an opt-in browser route authorized with a private activation
token. Run the loopback setup server with `--enrollment-token-file PATH` to
enable the browser owner form. The file must contain 64 random lowercase hex
characters (an optional trailing newline is accepted), be a regular unlinked
file owned by the service user and have no group/other permissions. The token
is never returned by the API. Enrollment requires the token, exact same-origin
JSON and a valid new password; five attempts per minute are allowed. An existing
owner cannot be replaced, including after restart with the same token file.
The bootstrap file is no longer needed once the owner exists.

This route remains loopback-only: automatic token generation, physical display,
AP authorization and first-boot activation are not connected yet. The packaged
service does not enable browser enrollment by default. A single Debian
package recipe now assembles the Pi applications. See [Pi package](Pi-Package)
for build commands, security boundaries and exact remaining gaps.

No browser onboarding wizard beyond saved device-profile preferences, privileged
service, AP provisioning, pairing, calibration or image artifact exists yet. The tested ARM64 application package
is installed on the live Pi with preserved keys/data and a `.old` recovery copy.
The image profile passes metadata validation only. Next: HTTPS/AP authorization
and the C++ service boundary before applying network or display settings.

Tests cover identity persistence/uniqueness, independent stale writers,
validation, interrupted transactions, unknown schemas, corrupt state, private
directory enforcement, public-field filtering and real HTTP route behavior.
Consult the development log for actual build/test results.

Foundation source `f55bf82` passed Windows and Linux Debug/Release
[hosted verification](https://github.com/2thgun/rapid/actions/runs/34456072961).
This verifies the configuration foundation, not onboarding hardware acceptance.

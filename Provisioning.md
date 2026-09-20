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
   both MSI and portable distributions, paired directly with the `rapid-pi`
   telemetry program rather than the onboarding component. Store secrets with Windows DPAPI; the
   portable app writes settings to user application data. Discover Pis with
   manual-address fallback. Distribute downloads over HTTP(S) as well as SMB,
   so obtaining the installer does not require successful Windows share access.
4. **Image and acceptance.** Build a versioned Debian package and reproducible
   image using rpi-image-gen. Include prebuilt binaries, local web assets,
   companion packages, checksums and offline instructions. No boot-time builds.
   Test on a spare card, preserving the current installation and private keys.

### Network behavior

- First boot stays in the setup AP until onboarding finishes. It is an open
  network named `rapid`, or `rapid-####` when a `rapid` network is already in
  range; the Pi shows the SSID and setup address.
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
existing inactivity timeout. Active companion v3 support has been removed,
preserving ACC's separate broadcast API.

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
validates hostname, exact settings fields and rotations 0/180. These are
desired settings until the constrained application services report completion.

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

Owner authentication and a browser sign-in/profile page now exist in the separate
C++ setup server. It remains loopback-only by default. The packaged first-boot
provisioner starts it on its fixed setup-AP address with `--listen IPV4`; that
non-loopback listener refuses to start without a valid private activation token.
The configured numeric address becomes the exact accepted Host and Origin;
it is never taken from a browser request. An authenticated owner may save the validated
desired hostname and landscape orientation through `POST /api/v1/settings`, with
an exact JSON request, CSRF token and revision compare-and-swap. Saving **does
not apply** any network or display change directly. It queues the profile for
the separate constrained root applicator; the packaged applicator applies the
hostname and rotation through the preview/confirm recovery helper. Owner enrollment is currently a local
stdin command, or an opt-in browser route authorized with a private activation
token. Run the loopback setup server with `--enrollment-token-file PATH` to
enable the browser owner form. The file must contain 64 random lowercase hex
characters (an optional trailing newline is accepted), be a regular unlinked
file owned by the service user and have no group/other permissions. The token
is never returned by the API. Enrollment requires the token, exact same-origin
JSON and a valid new password; five attempts per minute are allowed. An existing
owner cannot be replaced, including after restart with the same token file.
The bootstrap file is no longer needed once the owner exists.

The first-boot C++ initializer creates and retains a random 256-bit activation
token and the setup-AP state in the private setup-state directory while
onboarding is unclaimed. Its protected local status file carries the configured
setup address, URL, SSID and token for the AP provisioner and physical display;
standard output and the journal remain secret-free. The setup AP is an open
network (`rapid`, or `rapid-####`), so no AP passphrase is generated. Re-running
the initializer preserves the same values, so interrupted onboarding does not
replace credentials already shown on the panel.

The packaged root C++ provisioner validates that local bootstrap record and
creates or updates only the fixed rapid-setup NetworkManager profile on wlan0.
It configures an open network, the resolved SSID (`rapid`, or `rapid-####`),
IPv4 shared mode and the fixed setup address, then activates the profile with a
bounded 15-second operation. It has no HTTP input and invokes NetworkManager
through fixed argument lists. After owner enrollment it leaves the retained
profile alone so the existing Home-to-AP recovery worker can use it.

The retained network controller reserves `rapid-home` as the managed Home
profile name. When it exists, it takes precedence over unrelated saved wireless
profiles; the existing explicit deployment override remains available. The
controller neither reads its passphrase nor writes it to public mode state.

Authenticated owners can now submit a Home Wi-Fi SSID and WPA passphrase through
the setup page. The setup service places the one-time request in its protected
runtime handoff; a root C++ service validates it, recreates only `rapid-home`
and makes a bounded connection attempt. The browser receives no password or
NetworkManager output. Failure is terminal and the existing controller restores
the setup AP on its next Home recovery attempt. Native and physical recovery
verification remains required before this is release-ready.

The Qt panel reads that protected local status file directly during unclaimed
onboarding and replaces the dashboard with a setup card showing the SSID, setup
URL and address (and the TLS certificate fingerprint). No setup secret is added
to the runtime HTTP API. The card disappears when the first-boot status no longer
contains bootstrap details.

After a successful owner claim, the setup server immediately removes those
bootstrap details from the local status file. The panel therefore returns to its
normal dashboard without waiting for a reboot; the private AP credentials and
recovery profile are retained locally.

Authenticated settings saves now queue the exact validated profile in a
root-owned runtime directory. A systemd path unit starts a constrained C++
applicator which accepts only that profile and applies its hostname through a
fixed hostnamectl invocation plus display rotation through the bounded
preview/confirm recovery helper. Wi-Fi application remains separate; the
authenticated setup page now exposes a calibration reset endpoint that removes
the package-owned stale calibration file safely.
The authenticated profile response exposes only a matching secret-free
completion record, allowing the browser to report hostname completion without
reading a root-owned file. Failed or malformed application requests are consumed
and produce a matching terminal-failure record, so the path unit cannot retry a
permanent error indefinitely. The owner explicitly retries by saving the
profile again.

A changed orientation is previewed rather than applied outright. `rapid-apply`
writes an `awaiting_confirmation` result, then waits up to 30 seconds for
`/run/rapid-apply/display-confirm.json` naming the same settings revision. The
owner creates that file with **KEEP** on the Pi panel, or with **Keep the new
orientation** on the setup page (`POST /api/v1/settings/confirm-display`).
Without it, the helper rolls back and the result reports `rolled_back`. This
works even if touch is unusable in the new orientation. Saving an unchanged
orientation skips the preview. The request is consumed before the wait, so a
save made meanwhile is applied next. Onboarding completion ignores results
that are awaiting confirmation, rolled back or failed.

When the matching hostname application and Home Wi-Fi join both report success,
the setup store records `setup_complete` without changing the settings revision.
This acknowledgement survives service restarts and stale result files cannot
complete a newer settings revision.
The local first-boot status changes to `complete` at the same point, so the
physical recovery surface does not continue to describe a configured device as
mid-onboarding.

The source tree now includes `rapid-display-recovery`, a privileged, bounded
orientation recovery helper. `--preview --rotation 0|180` applies an Xorg
rotation and records the previous value as a 30-second pending transaction;
`--confirm` commits it and `--rollback` restores the prior orientation.
`--reset-calibration --calibration-file PATH` removes a stale calibration file
without touching other display state. The helper also owns the touch input
matrix. It fits and previews panel calibration (`--calibrate`,
`--confirm-calibration`, `--rollback-calibration`), and applies rotation,
calibration and the X server's own matrix together. See
[Qt display](Qt-Display#touch-calibration). The helper is packaged and covered
by fake X input regressions, but the deployed output name, touch device
name and evdev behavior still require hardware confirmation.

Real-device AP/display acceptance is still pending.
The packaged service now exposes setup only on the configured AP
address and only while its private activation-token file authorizes that
listener. A single Debian
package recipe now assembles the Pi applications. See [Pi package](Pi-Package)
for build commands, security boundaries and exact remaining gaps.

On a fresh card, `rapid-pi` now starts after first-boot/AP provisioning even
without the legacy runtime environment file. Its dashboard API remains on
loopback, while the TLS pairing listener binds its separately configured
pairing address (the package uses `0.0.0.0:8003`) so a newly paired companion
can reach it through the setup AP.

The browser setup page now includes owner pairing-window controls (open/cancel,
comparison-code display and approval) in addition to device-profile preferences
and the hostname application boundary. Physical panel presentation, calibration
and the image artifact remain incomplete. The tested ARM64 application package
is installed on the live Pi with preserved keys/data and a `.old` recovery copy.
The image profile passes metadata validation only. Next: HTTPS/AP authorization
and the C++ service boundary before applying network or display settings.

The onboarding component remains separate from the telemetry programs. Its
pairing controls are transitional UI only: credential issuance and the pairing
state machine must move from `rapid-setup-server` to `rapid-pi`, with the
Windows companion as the other endpoint. Do not add new pairing transport or
credential logic to the onboarding service.

Tests cover identity persistence/uniqueness, independent stale writers,
validation, interrupted transactions, unknown schemas, corrupt state, private
directory enforcement, public-field filtering and real HTTP route behavior.
Consult the development log for actual build/test results.

Foundation source `f55bf82` passed Windows and Linux Debug/Release
[hosted verification](https://github.com/2thgun/rapid/actions/runs/34456072961).
This verifies the configuration foundation, not onboarding hardware acceptance.

# First-time setup

You set up a new Pi from a phone or computer's web browser. You do not need a
keyboard, SSH, or internet access.

## 1. Join the setup network

On first boot the Pi starts an open Wi-Fi network called **`rapid`**. If
another network called `rapid` is already in range, it uses `rapid-` followed by
four digits instead. The touchscreen shows a setup card with:

- the network name (SSID),
- the setup address, `https://192.168.1.64:8002/setup`,
- a one-time **activation token**,
- the Pi's certificate **fingerprint**.

Connect your phone or computer to that network. It has no password.

## 2. Open the setup page

Open the setup address in a browser. The Pi uses its own self-signed
certificate, so the browser shows a security warning. Before you continue past
the warning, check that the fingerprint in the browser's certificate details
matches the one on the touchscreen. The **Confirm this device** section at the
top of the page shows it again.

## 3. Create the owner account

Under **Create the owner account**, type the activation token from the
touchscreen and choose an owner password of 12 to 256 characters. This account
is the only one that can change the Pi's settings. Once it exists it cannot be
replaced from the browser, and the activation token is no longer shown on
screen.

After that, sign in with **Owner sign-in**. Sessions expire after 30 minutes.

## 4. Device settings

Each section saves on its own. The Pi applies each change through a separate
service, and the page shows the result.

| Section | What it does |
| --- | --- |
| **Device profile** | Sets the hostname and the screen orientation: normal or upside-down landscape. |
| **Home Wi-Fi** | Saves your Wi-Fi name and password. The Pi joins that network. The page never shows the password again. |
| **Touchscreen** | Starts touch calibration on the Pi's screen. **Reset touchscreen calibration** discards a bad calibration. |
| **Windows companion** | Downloads the companion that is bundled with this Pi. |
| **Paired PCs** | Opens a pairing window and approves a PC. See [Windows companion](Windows-Companion#pair-with-the-pi). |
| **Device access** | Sets the password or PIN of the `rapid` user, which is used for SSH and `sudo`, and manages SSH keys. |

### Orientation

A new orientation is only a preview until you confirm it. Tap **KEEP** on the
Pi, or **Keep the new orientation** on the setup page. If you do neither within
30 seconds, the Pi goes back to the previous orientation. That way a wrong
choice can't leave you with a screen you can't use. Touch input rotates with
the picture.

### Touch calibration

Tap **Calibrate touch on the Pi display**. The Pi shows five targets, then one
check target. Tap each target on the **Pi's screen**, not in the browser. The
calibration is kept only if the check tap lands close enough. If it misses, or
if you don't tap within 30 seconds, the Pi restores the previous calibration.

### Device access (SSH)

SSH is off in a fresh image, and the `rapid` user has no password. To turn on
SSH, set a **device password or PIN** of at least 4 characters. For real
security use 12 or more characters, or an SSH key. SSH and `sudo` use this
password.

Under **SSH keys** you can:

- **Generate a key and download it.** The browser creates the key pair and
  downloads the private key. Only the public key is sent to the Pi.
- Paste an existing public key.
- List, edit or remove the keys that are enrolled.

## 5. Finish

The touchscreen goes back to the normal dashboard as soon as the owner account
exists. Setup counts as complete once the Pi has also applied the hostname and
joined your home Wi-Fi.

On later boots the Pi tries your home Wi-Fi for 30 seconds. If it can't connect,
it starts the `rapid` network again, so you can always get back into setup.

## Changing settings later

The setup page is only available on the Pi's own network:

1. On the touchscreen, tap the `WIFI … ▾` button at the top to open
   **SETTINGS**, and choose **ACCESS POINT**.
2. Join the `rapid` network and open `https://192.168.1.64:8002/setup`.
3. Sign in with the owner password.

Choose **HOME** on the touchscreen when you are done. If the setup page does
not respond, tap **RESTART SETUP SERVICE** in the same menu.

Next: [Windows companion](Windows-Companion).

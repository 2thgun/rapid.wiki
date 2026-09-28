# First-time setup

All you need is a phone or laptop with a browser. A keyboard, SSH or internet access isn't needed.

## 1. Join the setup network

On first boot the Pi opens a Wi-Fi network called **`rapid`**. If another `rapid` network is nearby, it uses `rapid-####` instead. The network has no password. The screen shows:

- the network name
- the setup address: `https://192.168.1.64:8002/setup`
- a one-time **activation token**
- the Pi's certificate **fingerprint**

## 2. Open the setup page

Open the address. The browser shows a certificate warning because the Pi's certificate is self-signed. Before you accept it, check that the certificate's fingerprint matches the one on the Pi's screen. **Confirm this device** at the top of the page shows it too.

## 3. Create the owner account

Enter the activation token and an owner password of 12–256 characters. This owner is the only account that can change settings, and it can't be replaced from the browser. After this the token disappears from the screen and the Pi shows the dashboard.

Sign in with **Owner sign-in**. A session lasts 30 minutes.

## 4. Settings

Each section saves on its own and shows the result once the Pi has applied it.

| Section | Does |
| --- | --- |
| **Device profile** | Sets the hostname and the orientation (normal or upside-down landscape). |
| **Home Wi-Fi** | Saves your Wi-Fi name and password, and the Pi joins it. The password is never shown again. |
| **Saved Wi-Fi networks** | Lists the networks the Pi has saved and lets you edit (SSID/password) or remove them, like SSH keys. A stored password is never shown again. |
| **Setup access point** | Optionally protects the setup network with a password. Open by default. |
| **Touchscreen** | Starts calibration on the Pi's screen. **Reset touchscreen calibration** removes a bad one. |
| **Windows companion** | Downloads the companion that matches this Pi. |
| **Paired PCs** | Opens a pairing window and approves PCs. See [Windows companion](Windows-Companion#pair-with-the-pi). |
| **Device access** | Sets the SSH/`sudo` password for the `rapid` user and manages SSH keys. |

**Setup access point password.** The setup network is open by default so a
fresh device bootstraps with no secret. You can add a password under **Setup
access point** to protect it, or clear it to go back to open. The password
survives reboots. Anyone joining the setup network then needs it, including you,
so keep a note of it.

**Orientation.** A change is only a preview at first. Confirm it with **KEEP** on the Pi or **Keep the new orientation** on the page. Otherwise it reverts after 30 seconds. Touch input rotates with the picture.

**Touch calibration.** Tap five targets, then one check target, all on the **Pi's screen**. If the check tap misses, or you don't tap for 30 seconds, the old calibration comes back.

### Device access (SSH)

SSH is off until you set a **device password or PIN**. The minimum is 4 characters, but use 12 or more, or an SSH key. Under **SSH keys** you can:

- **Generate a key and download it.** The key is made in the browser, and only the public key is sent to the Pi.
- Paste an existing public key.
- List, edit or remove keys.

## 5. Done

Setup is complete once the hostname is applied and the Pi has joined your Wi-Fi. On later boots the Pi tries your Wi-Fi for 30 seconds, then falls back to the `rapid` network, so you can always get back into setup.

## Changing settings later

The setup page is only reachable on the Pi's own network:

1. On the Pi, tap `WIFI … ▾` (top bar) → **ACCESS POINT**.
2. Join `rapid` and open `https://192.168.1.64:8002/setup`.
3. Sign in, change what you need, then switch the Pi back to **HOME**.

If the page doesn't respond, use **RESTART SETUP SERVICE** in the same menu.

The same settings menu shows the Pi's TLS fingerprint and pairing address at
any time (not only while the setup AP is up), so a companion can be paired
without switching to the setup network first.

## Forgot the owner password

The owner password can't be recovered, but enrollment can be reopened from the
Pi's own screen — no SSH, SD-card access or re-flash needed:

1. On the Pi, tap `WIFI … ▾` (top bar) → **SETTINGS**.
2. Press and hold **RESET OWNER ACCOUNT** for about three seconds. The device
   identity, paired PCs, touch calibration and device access (SSH) are kept.
3. The setup card shows a new **activation token**. Join the `rapid` network,
   open `https://192.168.1.64:8002/setup` and create the owner account again
   with the new token.

Anyone standing at the Pi can do this, so physical access to the device is the
trust boundary — the same boundary the first-boot activation token already
assumes. There is no network or API trigger for the reset.

Next: [Windows companion](Windows-Companion)

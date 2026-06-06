# CredSniper v4.0 – Wiki Mini

Welcome to the **CredSniper v4.0** mini wiki. This page provides an overview of the tool, its features, and how to use it.

---

## What is CredSniper?

CredSniper is an **ESP8266 Wi‑Fi security assessment tool** that runs entirely on a NodeMCU board. It creates a local Wi‑Fi access point with a **web‑based control panel** for simulating various Wi‑Fi attacks in a controlled, educational environment.

---

## Features

| Category | Description |
|----------|-------------|
| **Evil Twin / Phishing** | Clones a target network and serves realistic login pages (6 social‑media templates included). |
| **Router Rescue (PhiSiFi)** | Asks for the Wi‑Fi password via a fake firmware‑update page and verifies it against the real network. |
| **Deauthentication** | Single‑target or multi‑target (Deauth‑All) deauth attacks. Auto‑pauses during password verification. |
| **Beacon Spam** | Creates 70+ fake networks (One Direction SSIDs) using channel‑hopping for maximum visibility. |
| **Rogue AP** | Creates an open AP with a custom SSID and channel – no existing network required. |
| **Stealth Mode** | Hides the admin AP’s SSID; setting persists across reboots. |
| **Live Logs** | Real‑time credential monitoring via `/logs` with auto‑refresh, clear, and stop‑attack controls. |
| **Credential Capture** | All form fields saved to SPIFFS (`/credentials.txt`). View, download, and delete all from the web UI. |
| **Custom Templates** | Upload your own `.html` files to use as phishing pages. |
| **Network Scanning** | Discover nearby networks with signal strength, BSSID, and channel. One‑click selection. |
| **Optimised UI** | Dark‑themed admin panel sent as a single payload (no streaming cut‑offs). Heap‑health watchdog. |

---

## Included Phishing Templates

| Template | Details |
|----------|---------|
| Google (3‑Step) | Email → Password → 2FA code. Victim’s email shown on password page. |
| Instagram | Session‑expired notice. |
| Facebook | Security alert + login form. |
| TikTok | Session timeout warning. |
| Pinterest | Authentication required notice. |
| Apple | Apple ID sign‑in with verification prompt. |
| Firmware Update | Professional router‑recovery page (Router Rescue). |

---

## Installation

### Prerequisites
- **Arduino IDE** with the ESP8266 board package (≥2.5.0)
- **USB drivers** for your NodeMCU (CH340 / CP210x)

### Steps
1. Download the **CredSniper.ino** sketch.
2. Open it in Arduino IDE.
3. Select board: **NodeMCU 1.0 (ESP‑12E Module)**.
4. Set **Flash Size** to **4MB**.
5. Click **Upload**.

After flashing, the device will create an AP named **CredSniper** (password `dewdew5218`).

---

## Usage

### Access the Control Panel
Open a browser and go to:  
**`http://192.168.4.1`**

You’ll see the admin dashboard with system status and attack controls.

### Typical Workflow
1. Click **🔍 Scan Networks** to see nearby Wi‑Fi networks.
2. Select a target from the table.
3. Choose a phishing template (e.g., Google) or upload your own.
4. Launch the attack:
   - **Start Evil Twin** – clones the target and serves the phishing page.
   - **Start Deauth** – (optional) disrupts clients on the selected network.
   - **Start Beacon Spam** – floods the area with fake SSIDs.
   - **Start Rogue AP** – creates a custom open network.
   - **Start Router Rescue** – serves the firmware‑update page and verifies the password.

### Live Logs
While an evil twin is active, captured credentials appear in real time at:  
**`http://192.168.4.1/logs`**

- **Clear Logs** – clears only the in‑memory buffer (SPIFFS file unchanged).
- **🛑 STOP ATTACK** – stops the evil twin and returns to the admin AP.

### View Saved Credentials
Go to **`http://192.168.4.1/view-credentials`** to:
- See all saved entries.
- Download as a `.txt` file.
- Delete all credentials.

---

## Router Rescue Mode (detailed)

1. **Scan & select** a target network.
2. Press **🔐 Start Router Rescue**.
3. The victim’s device will see a “Firmware Update Failed” page asking for the Wi‑Fi password.
4. After submission, a **20‑second progress bar** appears while the ESP tries to connect to the real network.
5. **Result:**
   - ✅ **Password correct** → saved as verified, attack stops, admin AP returns.
   - ❌ **Password wrong** → error page shown, attack stops, admin AP returns.

> **Note:** Deauth attacks automatically pause during the verification step to avoid self‑deauth.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Captive portal not popping up on iPhone** | Update `handleNotFound()` to return a 302 redirect for Apple’s detection URLs. The latest sketch already includes this fix. |
| **Admin panel cuts off halfway** | The panel is now sent as a single String; if you’re using an older version, ensure `showAdminPanel()` uses `webServer.send(200, "text/html", page)`. |
| **SPIFFS mount fails** | Flash the ESP with the correct SPIFFS size (4MB). If it still fails, format SPIFFS via the sketch. |
| **Live logs show no data** | Make sure the evil twin is active and you’ve captured at least one credential. If the issue persists, check that the JavaScript fetch call includes the `Authorization` header. |

---

## Disclaimer

**CredSniper is intended for educational and authorised security testing only.**

- Use only on networks you own or have explicit permission to test.
- The developer is not responsible for misuse, damage, or illegal activity.

---

## Credits

- **Spacehuhn Deauther** – inspiration for beacon spam and deauth logic.
- **Open‑source community** – various phishing template designs.

---

*This wiki will be updated as new features are added. For the latest source code, visit the [CredSniper GitHub repository](https://github.com/DawoodKhan5218/CredSniper).*
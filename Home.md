
<h1>CredSniper v3.0 — Wiki</h1>
<h2>📌 Overview</h2>
<p><strong>CredSniper v3.0</strong> is an <strong>ESP8266-based Wi‑Fi security testing framework</strong> built for <strong>educational and authorized penetration testing</strong>.<br />
It demonstrates common wireless attack vectors to help users understand and improve network security.</p>
<blockquote>
<p>⚠️ <strong>Legal Notice</strong><br />
This project is for <strong>educational purposes only</strong>.<br />
Use <strong>only on networks you own or have explicit permission to test</strong>.<br />
The developer is <strong>not responsible for misuse</strong>.</p>
</blockquote>
<hr />
<h2>🚀 Features</h2>
<ul>
<li>
<p><strong>Evil Twin System</strong></p>
<ul>
<li>Fake captive portals:
<ul>
<li>Google</li>
<li>Instagram</li>
<li>Facebook</li>
<li>TikTok</li>
<li>Pinterest</li>
<li>Apple</li>
<li>Custom html upload option</li>
</ul>
</li>
<li>Automatic credential capture (stored locally)</li>
<li>Auto return to admin panel after submission</li>
</ul>
</li>
<li>
<p><strong>Deauthentication Attack</strong></p>
<ul>
<li>Targeted deauth packets</li>
<li>Compatible with Android clients</li>
</ul>
</li>
<li>
<p><strong>Beacon Spam</strong></p>
<ul>
<li>Multiple fake SSID broadcasting</li>
<li>Network stress-testing simulation</li>
</ul>
</li>
<li>
<p><strong>Embedded Web Admin Panel</strong></p>
<ul>
<li>Control attacks via browser</li>
<li>View captured data</li>
<li>Lightweight &amp; fast UI</li>
</ul>
</li>
<li>
<p><strong>Battery Friendly</strong></p>
<ul>
<li>Optimized for portable ESP8266 setups</li>
</ul>
</li>
</ul>
<hr />
<h2>🧠 How It Works (High Level)</h2>
<p>CredSniper operates by:</p>
<ol>
<li>Creating a <strong>fake access point</strong></li>
<li>Redirecting users to a <strong>captive portal</strong></li>
<li>Logging submitted credentials locally</li>
<li>Allowing control via a <strong>web-based admin panel</strong></li>
</ol>
<p>No data is transmitted externally.</p>
<hr />
<h2>🧰 Hardware Requirements</h2>

Component | Recommended
-- | --
Board | ESP8266 (NodeMCU / Wemos D1 Mini)
Power | 18650 Li‑ion Battery
Antenna | Optional 5 dBi external
Storage | SPIFFS (internal flash)


<hr />
<h2>💻 Software Requirements</h2>
<ul>
<li>Arduino IDE or PlatformIO</li>
<li>ESP8266 Board Package</li>
<li>USB Drivers (CH340 / CP2102)</li>
</ul>
<hr />
<h2>📥 Installation</h2>
<ol>
<li>Install <strong>Arduino IDE</strong></li>
<li>Add <strong>ESP8266 board support</strong></li>
<li>Clone or download the repository</li>
<li>Open the main <code>.ino</code> file</li>
<li>Select correct board &amp; COM port</li>
<li>Upload to ESP8266</li>
</ol>
<hr />
<h2>🔧 Usage</h2>
<ol>
<li>Power on the ESP8266</li>
<li>Connect to the device’s Wi‑Fi AP</li>
<li>Open the <strong>admin panel</strong> in a browser</li>
<li>Select desired testing module</li>
<li>Monitor results via the interface</li>
</ol>
<hr />
<h2>📂 Data Storage</h2>
<ul>
<li>Credentials are stored locally using <strong>SPIFFS</strong></li>
<li>No cloud, no external servers</li>
<li>Data clears when flash is erased</li>
</ul>
<hr />
<h2>❓ FAQ</h2>
<p><strong>Q: Is this tool beginner-friendly?</strong><br />
Yes — suitable for <strong>intermediate beginners</strong> learning Wi‑Fi security concepts.</p>
<p><strong>Q: Does it support ESP32?</strong><br />
Currently <strong>ESP8266 only</strong>.</p>
<p><strong>Q: Is this illegal?</strong><br />
Not if used <strong>ethically and legally</strong> on authorized networks.</p>
<hr />
<h2>🧑‍💻 Credits</h2>
<ul>
<li>Developed by <strong>Dawood Khan</strong></li>
<li>Inspired by <strong>spacehuhn’s ESP8266 research</strong></li>
<li>Community &amp; open-source contributors</li>
</ul>
<hr />
<h2>📜 License</h2>
<p>This project is released under the <strong>MIT License</strong>.<br />

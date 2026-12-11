# Troubleshooting and FAQ

Common diagnostic questions, v1.4.0 migration notes, and solutions for DecaTone hardware and server setups.

---

## 1. Hardware, Audio & Bell Ringer Issues

### Q: Dialed digits are occasionally miscounted or break ratio reads unusually.
- **Fix**:
  1. Dial **`611`** on the handset or check **Phone Settings → Dial Diagnostics** for live **PPS (Pulses Per Second)** and **Full-Cycle Break Ratio** (optimal governor speed: `8.5 – 11.5 PPS`, ~60% break).
  2. Clean the dial pulse leaf contacts (`GPIO 5`) and off-normal shunt switch (`GPIO 6`) with contact cleaner, and lubricate the governor gears if PPS exceeds 12.
  3. Confirm your chassis runs **v1.4.0** firmware, which uses `esp_timer_get_time()` + `gpio_get_level()` inside IRAM ISRs and tracks both break and inter-pulse make intervals for accurate telemetry.

### Q: My twin-gong mechanical bell does not chime loudly or only hits one gong.
- **Fix**:
  1. Verify you are using a **DRV8871 H-Bridge** (not a single `IRF640N` MOSFET) wired to **GPIO 7 (`IN1`)** and **GPIO 15 (`IN2`)** with `28V–44V` DC boost supply and a **`0.47µF–1.0µF` ≥250V polypropylene film capacitor** in series with the coils. Polarized C4A/GPO ringers require bipolar AC reversal to strike both gongs.
  2. Run **Phone Settings → Resonance Sweep** (`calibration_step`) across `15 Hz – 35 Hz` to tune to your ringer's mechanical peak.
  3. Add a `1000µF` electrolytic capacitor across the HV boost rail if bell strikes cause voltage brownouts on the 5V supply.

---

## 2. TLS, Browser Vault & Connectivity FAQ

### Q: Browser shows a plain HTTP fallback warning or fails to persist my identity keys across reloads.
- **Cause**: Browsers restrict non-extractable WebCrypto IndexedDB key storage to secure contexts (`https://` or `http://localhost`). Over plain `http://192.168.x.x`, DecaTone safely runs `@noble/curves` + `@noble/ciphers` in volatile RAM so your private keys are never exposed in `localStorage`/`sessionStorage`, prompting for password re-unlock on full reloads.
- **Fix**: Enable **HTTPS** using **Admin Center → Networking & TLS**:
  - Put DecaTone behind your reverse proxy (`proxy` mode, trust your proxy's address and run **Test proxy setup**),
  - Enable **Automatic Let's Encrypt ACME** (`acme` mode on a public domain), or
  - Enable **Private LAN Root CA** (`local_ca` mode) and install `decatone-local-ca.crt` on your devices.

### Q: The ESP32-S3 fails WSS TLS handshake against my `local_ca` server.
- **Fix**:
  1. Ensure your server hostname/LAN IP is listed under **Admin Center → Networking & TLS → Local CA Host / IP SANs** and regenerate the leaf cert if you changed IPs.
  2. Flash **v1.4.0** firmware. v1.4.0 never auto-pins a CA: if the handshake fails with an empty NVS `local_ca_pem`, paste `decatone-local-ca.crt` directly in the Captive Portal (`http://192.168.4.1`, using the per-device WPA2 password printed to USB Serial).
  3. Verify OTA binaries include a matching 64-char `sha256` digest; v1.4.0 rejects OTA downloads that lack a valid ECDSA P-256 signature (provision `ota_pub_b64` in the setup portal) or a matching SHA-256.

### Q: Reverse proxy setup shows wrong client IP or cookie doesn't stick over HTTPS.
- **Fix**: Open **Admin Center → Settings → Networking, TLS Termination & Reverse Proxy** *through your proxy's address*, set **Behind a reverse proxy** to **Yes**, and press **Test proxy setup**. Use the one-click **Trust detected proxy** / **Use only &lt;proxy IP&gt;** buttons so only your proxy is trusted; `req.ip`, rate limits and `req.secure` (`HttpOnly` / `SameSite=Lax` cookies) then honor `X-Forwarded-*` headers. Hop counts such as `1` can no longer be saved in the UI. See the [Reverse Proxy guide](https://github.com/TylerHats/DecaTone/blob/main/docs/reverse-proxy.md).

### Q: Everyone behind my proxy gets "Too many requests" (HTTP 429).
- **Cause**: Since v1.4.2 every API route is rate limited. If the proxy isn't trusted, all clients appear to come from the proxy's address and share one per-IP budget.
- **Fix**: Trust the proxy as described above and confirm the **Client address** check in **Test proxy setup** shows your real IP.

---

## 3. Telephony, TTS & Voicemail FAQ

### Q: I reset my password and want to ensure I don't lose old voicemails.
- During onboarding (or in **Phone Settings**), save your **Crockford Base32 Account Recovery Key**. Supplying that Recovery Key on the password reset page unwraps your existing voicemail identity keypair cleanly without rotating it (`keypairRotated: false`).

### Q: Switching to Kokoro Neural TTS takes a moment on the first test.
- Kokoro-82M (`q8` ONNX weights, ~86 MB) is downloaded **on demand** into `/app/backend/data/tts-kokoro/` with live progress UI and automatically unloads from RAM when idle. While downloading or if offline, DecaTone seamlessly falls back to Piper / eSpeak-NG / procedural synthesis.

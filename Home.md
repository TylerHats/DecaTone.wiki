# DecaTone Documentation Wiki

Welcome to the official **DecaTone v1.4.2** documentation wiki (server v1.4.2, ESP32-S3 firmware v1.4.0). DecaTone is an open-source, self-hosted private telephone switch and VoIP hardware system designed to revive vintage rotary telephones by replacing their internal electromechanical central-office circuitry with an **ESP32-S3** microcontroller linked to a hardened Node.js switchboard.

> [!CAUTION]
> Vintage telephones converted with **DecaTone** operate exclusively over a private IP switchboard. They are **NOT** connected to the PSTN and **CANNOT place 911, 999, 112, or any public emergency calls**. Always keep a cellular or landline telephone accessible for emergencies.

---

## 📖 Wiki Navigation

1. **[Hardware Wiring and Pinouts](Hardware-Wiring-and-Pinouts)**
   - Hosyond ESP32-S3 pin mappings, 3.3V logic-level **DRV8871 H-Bridge** AC bell driver (`GPIO 7 IN1` & `GPIO 15 IN2`, `0.47µF–1.0µF` film cap), continuous 32 kHz → 16 kHz ADC1_CH0 DMA MAX4466 microphone capture, MAX98357A I2S DAC, and rotary/hook switch wiring.
2. **[Firmware Flashing and Setup](Firmware-Flashing-and-Setup)**
   - PlatformIO compilation (`v1.4.0`), WPA2 setup portal (`DecaTone-Setup-XXXX` with a per-device 10-character password printed to USB Serial), manual Local Root CA pinning (`/api/tls/ca.crt`), verified WSS TLS (`beginSslWithCA`), ECDSA P-256 signed + SHA-256 verified OTA, and 5-second `BOOT` factory reset.
3. **[Backend, TLS & Docker Deployment](Backend-and-Docker-Deployment)**
   - Multi-arch Docker Hub deployment (`tylerhats/decatone:1.4.2` / `latest`, mirrored on `ghcr.io/tylerhats/decatone`, for `linux/amd64` and `linux/arm64` on `node:22-trixie-slim`), **Unified TLS Manager** (`proxy` with dynamic `trust_proxy`, automatic `acme` Let's Encrypt HTTP-01, and `local_ca`), **Dual Offline Neural TTS** (Piper default + on-demand Kokoro ONNX), WAL `VACUUM INTO` compressed backups & restore, magic-byte branding security, and Home Assistant MQTT, and the full **environment variable reference**.
4. **[Phone Numbering, Routing and Dial Codes](Phone-Numbering-and-Routing)**
   - Composite `(area_code, phone_number)` allocation, service lines (`0`, `00`, `0+Ext`, `069`, `072+Ext`, `073`, `078`, `079`, `111`, `119`/`099`, `411`, `567`/`300`, `611`, `711`, `900`–`909`), in-call commands (`0`, `1`, `2`, `3+Ext`, `8` Park/Unpark, Hook-Flash), and E911 dialing intercept.
5. **[Audio Normalization and Bell Ringer Tuning](Audio-and-Bell-Ringer-Tuning)**
   - 32 kHz → 16 kHz hardware ADC DMA, 5-slot `[0x04]` / `[0x06]` inbound conference mixer, browser `AudioWorklet` DSP, DRV8871 H-Bridge (`16.6Hz–50Hz`), automated acoustic resonance sweep (`calibration_step` / `calibration_stop`), and customizable ring cadences.
6. **[User and Admin Operations Guide](User-and-Admin-Guide)**
   - HttpOnly cookie sessions, non-extractable WebCrypto IndexedDB vaults (and `@noble/*` HTTP LAN fallback), ECDSA identity-signed E2EE + 2-word ZRTP Safety Words, Account Recovery Keys, `WEB-MON-*` monitor-only tabs, Decline-to-Voicemail, Dual TTS & TLS admin UI, and WAL backup restore.
7. **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)**
   - DRV8871 H-Bridge ringer diagnostics, Unified TLS / Local CA / `trust_proxy` / HTTP LAN fallback FAQ, Recovery Key & voicemail decryption FAQ, Piper/Kokoro weights FAQ, and rotary PPS / full-cycle break ratio diagnostics.

---

## 🚀 Technical Summary (v1.4.2)

- **Target Microcontroller**: Hosyond ESP32-S3-WROOM-1 (Dual-Core 240MHz Xtensa LX7, 8MB Octal PSRAM, 16MB Flash).
- **Backend Runtime**: Node.js 22 (`node:22-trixie-slim` Debian 13 glibc), TypeScript, SQLite3 (WAL mode), Express + WebSocket VoIP switchboard, Unified TLS Manager, Piper / Kokoro / eSpeak-NG offline TTS.
- **Frontend**: React 18, Vite, `AudioWorklet` real-time DSP, WebCrypto IndexedDB non-extractable vaults + `@noble/*` HTTP LAN fallback.
- **Official Multi-Arch Docker Hub Images (`linux/amd64`, `linux/arm64`)**: `tylerhats/decatone:1.4.2` and `tylerhats/decatone:latest` (also on `ghcr.io/tylerhats/decatone`).

---

## 🆕 What's New in v1.4.2

- **API rate limiting** on every authenticated, admin and static route (per-IP before login, per-user after), with tight caps on sensitive actions. ESP32 phone traffic keeps its own limits.
- **Reverse proxy support**: a setup-wizard proxy step, trusted-proxy settings in Admin Center that apply without a restart, and a live **Test proxy setup** check. Saved hop-count settings migrate automatically to `loopback, uniquelocal`. See the [Reverse Proxy guide](https://github.com/TylerHats/DecaTone/blob/main/docs/reverse-proxy.md).
- **Graceful `docker stop`**: the server handles `SIGTERM` and shuts down cleanly in under a second.
- Firmware is unchanged (still v1.4.0); no reflash needed.

## 🆕 What's New in v1.4.0

- **End-to-end encrypted calls with verification**: ECDSA-signed ephemeral P-256 keys, spoken 2-word Safety Codes (dial `5`), TOFU identity-key pinning (`dt_tofu`; dial `9` to trust a changed key), per-sender Anti-Replay Windows, optional IMA-ADPCM / Opus codecs.
- **Zero-Access chunked DTVM2 voicemail** with `[0x03]` streaming so handsets can play full 5-minute messages.
- **Signed OTA firmware**: ECDSA P-256 signature + SHA-256, HTTPS same-origin only (`OTA_ALLOW_UNSIGNED_DEV=0`); provision `ota_pub_b64` in the setup portal.
- **Hardened provisioning**: per-device WPA2 setup password, no silent CA auto-pinning, hardware proof-of-possession on registration.
- **Backend hardening**: Host-header poisoning guard (`ALLOWED_HOSTS`, `PUBLIC_BASE_URL`), strict WebSocket `Origin` checks (`CORS_ORIGIN`), pair-gated switchboard commands.
- **Docker image** now built on `node:22-trixie-slim` (Debian 13).

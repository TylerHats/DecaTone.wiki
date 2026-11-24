# DecaTone Documentation Wiki

Welcome to the official **DecaTone v1.3.0** documentation wiki. DecaTone is an open-source, self-hosted private telephone switch and VoIP hardware system designed to revive vintage rotary telephones by replacing their internal electromechanical central-office circuitry with an **ESP32-S3** microcontroller linked to a hardened Node.js switchboard.

> [!CAUTION]
> Vintage telephones converted with **DecaTone** operate exclusively over a private IP switchboard. They are **NOT** connected to the PSTN and **CANNOT place 911, 999, 112, or any public emergency calls**. Always keep a cellular or landline telephone accessible for emergencies.

---

## 📖 Wiki Navigation

1. **[Hardware Wiring and Pinouts](Hardware-Wiring-and-Pinouts)**
   - Hosyond ESP32-S3 pin mappings, 3.3V logic-level **DRV8871 H-Bridge** AC bell driver (`GPIO 7 IN1` & `GPIO 15 IN2`, `0.47µF–1.0µF` film cap), continuous 32 kHz → 16 kHz ADC1_CH0 DMA MAX4466 microphone capture, MAX98357A I2S DAC, and rotary/hook switch wiring.
2. **[Firmware Flashing and Setup](Firmware-Flashing-and-Setup)**
   - PlatformIO compilation (`v1.3.0`), WPA2 setup portal (`DecaTone-Setup-XXXX` / password `decatone`), Local Root CA pinning (`/api/tls/ca.crt`), verified WSS TLS (`beginSslWithCA`), mandatory SHA-256 OTA verification, and 5-second `BOOT` factory reset.
3. **[Backend, TLS & Docker Deployment](Backend-and-Docker-Deployment)**
   - Multi-arch Docker Hub deployment (`tylerhats/decatone:1.3.0` / `latest` for `linux/amd64` and `linux/arm64` on `node:22-slim`), **Unified TLS Manager** (`proxy` with dynamic `trust_proxy`, automatic `acme` Let's Encrypt HTTP-01, and `local_ca`), **Dual Offline Neural TTS** (Piper default + on-demand Kokoro ONNX), WAL `VACUUM INTO` compressed backups & restore, magic-byte branding security, and Home Assistant MQTT.
4. **[Phone Numbering, Routing and Dial Codes](Phone-Numbering-and-Routing)**
   - Composite `(area_code, phone_number)` allocation, service lines (`0`, `00`, `0+Ext`, `069`, `072+Ext`, `073`, `078`, `079`, `111`, `119`/`099`, `411`, `567`/`300`, `611`, `711`, `900`–`909`), in-call commands (`0`, `1`, `2`, `3+Ext`, `8` Park/Unpark, Hook-Flash), and E911 dialing intercept.
5. **[Audio Normalization and Bell Ringer Tuning](Audio-and-Bell-Ringer-Tuning)**
   - 32 kHz → 16 kHz hardware ADC DMA, 4-slot `[0x04]` inbound conference mixer, browser `AudioWorklet` DSP, DRV8871 H-Bridge (`16.6Hz–50Hz`), automated acoustic resonance sweep (`calibration_step` / `calibration_stop`), and customizable ring cadences.
6. **[User and Admin Operations Guide](User-and-Admin-Guide)**
   - HttpOnly cookie sessions, non-extractable WebCrypto IndexedDB vaults (and `@noble/*` HTTP LAN fallback), ECDSA identity-signed E2EE + 2-word ZRTP Safety Words, Account Recovery Keys, `WEB-MON-*` monitor-only tabs, Decline-to-Voicemail, Dual TTS & TLS admin UI, and WAL backup restore.
7. **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)**
   - DRV8871 H-Bridge ringer diagnostics, Unified TLS / Local CA / `trust_proxy` / HTTP LAN fallback FAQ, Recovery Key & voicemail decryption FAQ, Piper/Kokoro weights FAQ, and rotary PPS / full-cycle break ratio diagnostics.

---

## 🚀 Technical Summary (v1.3.0)

- **Target Microcontroller**: Hosyond ESP32-S3-WROOM-1 (Dual-Core 240MHz Xtensa LX7, 8MB Octal PSRAM, 16MB Flash).
- **Backend Runtime**: Node.js 22 (`node:22-slim` Debian glibc), TypeScript, SQLite3 (WAL mode), Express + WebSocket VoIP switchboard, Unified TLS Manager, Piper / Kokoro / eSpeak-NG offline TTS.
- **Frontend**: React 18, Vite, `AudioWorklet` real-time DSP, WebCrypto IndexedDB non-extractable vaults + `@noble/*` HTTP LAN fallback.
- **Official Multi-Arch Docker Hub Images (`linux/amd64`, `linux/arm64`)**: `tylerhats/decatone:1.3.0` and `tylerhats/decatone:latest`.

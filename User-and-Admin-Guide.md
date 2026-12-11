# User and Admin Operations Guide

This guide covers daily operation of the DecaTone v1.4.2 web switchboard, E2EE key verification, Recovery Keys, WebPhone & hardware workflows, and administration.

---

## 1. User Guide

### Authentication, Cookie Sessions & Vault Security
- **HttpOnly Cookie Auth**: Logins, registrations, and WebSocket connections authenticate automatically via secure `HttpOnly` session cookies—no bearer tokens are ever stored in `localStorage`.
- **HTTPS Non-Extractable Vault vs. HTTP LAN Warning**: When accessed over HTTPS or `localhost`, your P-256 identity keypair is persisted as non-extractable WebCrypto `CryptoKey` handles in IndexedDB (`decatone_vault_db`). On plain HTTP LAN URLs (where browsers disable `crypto.subtle`), DecaTone activates its `@noble/*` RAM-only crypto fallback and displays an informational HTTP banner reminding you to refresh/unlock or configure HTTPS via `local_ca` / reverse proxy.

### E2EE Verification Badges & Safety Words
- Every active peer or multi-party WebPhone call displays an E2EE verification badge (`verified`, `legacy_unsigned`, or `mismatch` warning) derived from ECDSA identity signatures (`decatone-e2ee-v1`), together with **2-word ZRTP Safety Words** so callers can confirm zero-MITM key agreement aloud (hardware handsets: dial `5`). Peer identity keys are pinned on first use (TOFU); if a contact's key changes, media keys are withheld until you confirm the change in the Web UI or by dialing `9` on a handset.

### Account Recovery Keys (Zero-Access Voicemail)
- During onboarding (or under **Phone Settings → Voicemail Recovery Key**), generate and back up your **Crockford Base32 Recovery Key**.
- If you ever reset a forgotten password via email (`/reset-password`), entering your Recovery Key unwraps your existing identity keypair and re-seals it under the new password (`keypairRotated: false`) so all previously recorded ECIES voicemails remain decryptable.

### Interactive Bell 500 Rotary Dial & Monitor Mode
- **Dial Anywhere**: Drag the authentic counterclockwise Bell 500 rotor to the finger stop, click digits `0`–`9`, or type `0`–`9` on your keyboard.
- **Global WebPhone & Monitor-Only Tabs (`WEB-MON-*`)**: Background browser tabs monitor incoming ring alerts, mute toggles, and CDRs without registering duplicate audio softphones unless activated.
- **Decline-to-Voicemail**: Incoming call modals include an instant **Decline to Voicemail** button (`call_decline_to_voicemail`) alongside Answer and Hangup.
- **Lazy Voicemail Decryption**: Recorded `.enc` voicemails in your inbox are fetched and decrypted strictly on demand when you click **Play**.

---

## 2. Admin Center Guide

Open **Admin Center** for complete switchboard management:

1. **System Overview & Metrics**: Active calls, online handsets, users, voicemail storage, and lazy-loaded dashboard tabs.
2. **User & Extension Management**: Roles (`admin` / `user`), enable/disable accounts, admin password resets, and composite `(area_code, phone_number)` editing.
3. **Hardware Fleet Inspector**: Live monitoring of online ESP32-S3 phones (firmware version, Wi-Fi RSSI, free heap/PSRAM, PPS, break/make ratio), remote test ring, reboot, OTA dispatch, and unpairing.
4. **Voice & Offline TTS Engine**: Switch between **Piper Neural ONNX** (lightweight default), on-demand **Kokoro-82M q8 ONNX** (live download progress bar), and **eSpeak-NG**, configure `system_timezone` (used by `411`), `weather_location` / units (used by `711`), and preview synthesized WAV voices immediately.
5. **Networking & Unified TLS**: Switch between `proxy` (with live trusted-proxy setting and **Test proxy setup** check), `acme` (automated Let's Encrypt HTTP-01), and `local_ca` (download `decatone-local-ca.crt`, view SHA-256 fingerprint, customize SAN hostnames/IPs, or rotate Root CA).
6. **Backups & Disaster Recovery**: One-click WAL `VACUUM INTO` `.tar.gz` creation, download, automated schedule/retention pruning, **in-app backup restoration**, and archive deletion.
7. **System Updates & Custom Firmware OTA**: Container-aware channel selection (`stable` / `beta` / `alpha`), custom ESP32-S3 `.bin` upload with automatic SHA-256 caching, and fleet OTA broadcast.
8. **Branding, SMTP & Home Assistant MQTT**: Magic-byte validated logo/favicon/navbar icons, SMTP test emails, and Home Assistant MQTT + rotary trigger codes (`900`–`909`).

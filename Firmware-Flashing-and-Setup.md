# Firmware Flashing and Setup Guide

This guide covers compiling, flashing, provisioning, CA pinning, and OTA updating the DecaTone **v1.4.0** firmware on **ESP32-S3** microcontrollers.

---

## 1. Prerequisites & Compilation

### Hardware Specifications
- **Microcontroller**: Hosyond ESP32-S3 DevKit-C (`esp32-s3-devkitc-1`, Dual-Core 240MHz Xtensa LX7, 8MB Octal PSRAM, 16MB Flash).
- **Power Management**: Dynamic frequency scaling between **80 MHz** on-hook standby (Wi-Fi modem sleep) and **240 MHz** during calls/ringing.
- **Partition Layout**: Dual OTA partitions (`ota_0` / `ota_1`), NVS flash, and SPIFFS.

### Flashing with PlatformIO
1. Install VS Code with **PlatformIO IDE** or PlatformIO CLI (`pip install platformio`).
2. Connect the **Native USB / CDC** port of your ESP32-S3.
3. Build and upload:
   ```bash
   cd firmware
   pio run --target upload
   pio device monitor -b 115200
   ```

---

## 2. Captive Portal Wi-Fi & Local CA Provisioning

On first boot (or after a 5-second factory reset):

1. The ESP32-S3 launches a **WPA2-protected** Wi-Fi access point named **`DecaTone-Setup-XXXX`** (last 4 hex digits of MAC) with a **per-device 10-character WPA2 password** derived from the device identity and printed to the USB Serial console on boot (`[Provisioning] Captive Portal Started ... WPA2 Password: '...'`). There is no shared default password in v1.4.0.
2. Connect from your phone or computer and open the captive portal (`http://192.168.4.1`).
3. Configure:
   - **Wi-Fi SSID & Password**: Your 2.4 GHz network credentials.
   - **DecaTone Server Base URL**: e.g. `https://phone.example.com`, `https://192.168.1.50:4000`, or `http://192.168.1.50:4000`.
   - **Local CA Certificate (PEM, Optional)**: Paste your DecaTone Private LAN CA (`decatone-local-ca.crt` downloaded from the Web UI or `/api/tls/ca.crt`) when running in `local_ca` HTTPS mode. The CA is **never pinned automatically**: if the TLS handshake fails without a pinned Local CA the firmware logs `configure ca.crt via setup portal` and refuses to connect, so download `decatone-local-ca.crt` from the Web UI (or `/api/tls/ca.crt`) and paste it here.
   - **Hardware Profile & Bell Frequency**: Select your chassis (`western_electric_500`, etc.) and bell frequency (`20.0 Hz` default).
   - **OTA Signing Public Key (`ota_pub_b64`, required for production OTA)**: The base64 ECDSA P-256 public key shown in Admin Center; production firmware refuses OTA images that are not signed by it.
   - **Unique Device ID & NVS Public Key**: Generated permanently in NVS on first boot (`dev_priv` / `dev_pub`).
4. Click **Save & Provision Hardware**.

> [!TIP]
> Wi-Fi outages never wipe your NVS configuration; the device retries Wi-Fi non-blockingly every 10 seconds. To unpair and re-enter setup mode at any time, hold **`BOOT` (`GPIO 0`)** continuously for **5 seconds** (`factory_reset`).

---

## 3. Security, Audio & E2EE Architecture (v1.4.0)

- **TOFU Key Pinning & Spoken Safety Codes (new in v1.4.0)**: Peer identity keys are pinned across calls (`dt_tofu` LRU in NVS). During a call, dial `5` to hear the 2-word Safety Code and `9` to trust a changed peer key. `legacyUnsigned` downgrades on pinned peers are rejected and media keys are withheld on mismatch.
- **Hardware Proof-of-Possession**: Each device holds a permanent P-256 NVS identity key and proves possession via ECDSA `register_challenge` before registering.

- **Verified WSS & OTA TLS**: `network_client` and `ota_updater` bundle trusted public roots ([tls_ca_bundle.h](https://github.com/TylerHats/DecaTone/blob/main/firmware/src/tls_ca_bundle.h): ISRG Root X1/X2, DigiCert Global Root G2, GTS Root R1) combined dynamically with any pinned Local CA PEM via `Provisioning.buildEffectiveCaBundle()` and `m_webSocket.beginSslWithCA(...)`.
- **Signed OTA (ECDSA P-256 + SHA-256)**: With the default `OTA_ALLOW_UNSIGNED_DEV=0`, Over-The-Air updates (`ota_available`) require an `https://` same-origin URL, a valid ECDSA P-256 signature verifiable with the provisioned `ota_pub_b64` (or compiled `OTA_SIGNING_PUBKEY_B64`), and a matching 64-character hex SHA-256 checksum before the new OTA slot is activated. Setting `OTA_ALLOW_UNSIGNED_DEV=1` skips the signature check and is for development only.
- **ECDSA Identity-Signed E2EE, TOFU Pinning & Key Ring**: Ephemeral P-256 call keys are signed (`"decatone-e2ee-v1:<callId>:<ephPub>"`) using the device's NVS identity key (`signEphemeralKey`), peers are verified (`verifyPeerEphemeralKey`), and rotated keys (`e2ee_leader_changed`) are retained in a 4-slot `MediaKeySlot` ring buffer.
- **32 kHz Hardware ADC DMA & 5-Slot Mixer**: Continuous ESP-IDF ADC DMA at 32 kHz decimates 2:1 to jitter-free 16 kHz PCM, while `AudioManager::pushInboundSlotAudio()` mixes slot 0 plus up to 4 dynamic `[0x04]` / `[0x06]` conference participants with per-slot dynamic levelers.
- **Chunked DTVM2 `[0x03]` Voicemail Streaming**: Dialing `0` streams binary `[0x03]` encrypted voicemail chunks with `voicemail_chunk_ack` flow control into bounded PSRAM rings (full 5-minute voicemails, beyond the 2 MB PSRAM cap) for in-place ECIES + AES-256-GCM decryption and sends `voicemail_playback_done` when playback completes.

---

## 4. Custom Firmware Overrides

In **Admin Center → Hardware & Fleet → Firmware OTA Manager**, administrators can upload a custom ESP32-S3 `.bin` (`0xE9` magic header, dual-OTA layout), automatically compute/cache its SHA-256 digest (`firmwareCache.ts`), and broadcast OTA updates to connected hardware phones, or revert to the official GitHub release channel.

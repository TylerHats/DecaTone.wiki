# Firmware Flashing and Setup Guide

This guide covers compiling, flashing, provisioning, CA pinning, and OTA updating the DecaTone **v1.3.0** firmware on **ESP32-S3** microcontrollers.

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

1. The ESP32-S3 launches a **WPA2-protected** Wi-Fi access point named **`DecaTone-Setup-XXXX`** (last 4 hex digits of MAC) with password **`decatone`**.
2. Connect from your phone or computer and open the captive portal (`http://192.168.4.1`).
3. Configure:
   - **Wi-Fi SSID & Password**: Your 2.4 GHz network credentials.
   - **DecaTone Server Base URL**: e.g. `https://phone.example.com`, `https://192.168.1.50:4000`, or `http://192.168.1.50:4000`.
   - **Local CA Certificate (PEM, Optional)**: Paste your DecaTone Private LAN CA (`decatone-local-ca.crt` downloaded from the Web UI or `/api/tls/ca.crt`) when running in `local_ca` HTTPS mode. If left blank during initial provisioning against an HTTPS LAN server with an empty NVS `local_ca_pem`, the firmware automatically probes `/api/tls/ca.crt` once on TLS handshake failure and pins it into NVS.
   - **Hardware Profile & Bell Frequency**: Select your chassis (`western_electric_500`, etc.) and bell frequency (`20.0 Hz` default).
   - **Unique Device ID & NVS Public Key**: Generated permanently in NVS on first boot (`dev_priv` / `dev_pub`).
4. Click **Save & Provision Hardware**.

> [!TIP]
> Wi-Fi outages never wipe your NVS configuration; the device retries Wi-Fi non-blockingly every 10 seconds. To unpair and re-enter setup mode at any time, hold **`BOOT` (`GPIO 0`)** continuously for **5 seconds** (`factory_reset`).

---

## 3. Security, Audio & E2EE Architecture (v1.3.0)

- **Verified WSS & OTA TLS**: `network_client` and `ota_updater` bundle trusted public roots ([tls_ca_bundle.h](https://github.com/TylerHats/DecaTone/blob/main/firmware/src/tls_ca_bundle.h): ISRG Root X1/X2, DigiCert Global Root G2, GTS Root R1) combined dynamically with any pinned Local CA PEM via `Provisioning.buildEffectiveCaBundle()` and `m_webSocket.beginSslWithCA(...)`.
- **Mandatory SHA-256 OTA Verification**: All Over-The-Air firmware updates (`ota_available`) require a valid 64-character hex SHA-256 checksum matching the streamed binary before activating the new OTA slot.
- **ECDSA Identity-Signed E2EE & 4-Slot Key Ring**: Ephemeral P-256 call keys are signed (`"decatone-e2ee-v1:<callId>:<ephPub>"`) using the device's NVS identity key (`signEphemeralKey`), peers are verified (`verifyPeerEphemeralKey`), and rotated keys (`e2ee_leader_changed`) are retained in a 4-slot `MediaKeySlot` ring buffer.
- **32 kHz Hardware ADC DMA & 4-Slot Mixer**: Continuous ESP-IDF ADC DMA at 32 kHz decimates 2:1 to jitter-free 16 kHz PCM, while `AudioManager::pushInboundSlotAudio()` mixes up to 4 concurrent `[0x04]` conference participants with per-slot dynamic levelers.
- **Chunked `[0x03]` PSRAM Voicemail Streaming**: Dialing `0` streams binary `[0x03]` encrypted voicemail chunks into Octal PSRAM (up to 2 MB cap) for in-place ECIES + AES-256-GCM decryption and sends `voicemail_playback_done` when playback completes.

---

## 4. Custom Firmware Overrides

In **Admin Center → Hardware & Fleet → Firmware OTA Manager**, administrators can upload a custom ESP32-S3 `.bin` (`0xE9` magic header, dual-OTA layout), automatically compute/cache its SHA-256 digest (`firmwareCache.ts`), and broadcast OTA updates to connected hardware phones, or revert to the official GitHub release channel.

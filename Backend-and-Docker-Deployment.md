# Backend, Unified TLS & Docker Deployment Guide

DecaTone runs as a self-hosted multi-arch **Docker** service (`node:22-slim` Debian glibc) or natively on **Node.js 22+**.

---

## 1. Quick Start via Docker Compose (Recommended)

DecaTone publishes **multi-architecture Docker images** (`linux/amd64` and `linux/arm64`) to Docker Hub:
- **`tylerhats/decatone:1.3.0`** (Versioned Release)
- **`tylerhats/decatone:latest`** (Stable Tracking)

```yaml
services:
  decatone:
    image: tylerhats/decatone:latest
    container_name: decatone-app
    restart: unless-stopped
    ports:
      - "4000:4000"
      # Uncomment below to enable built-in Automatic Let's Encrypt (ACME HTTP-01):
      # - "80:80"
    environment:
      - PORT=4000
      - NODE_ENV=production
      - JWT_SECRET=${JWT_SECRET:-}
      # Set TRUST_PROXY=1 (or trusted proxy IP/CIDR) when behind Nginx/Traefik/Caddy,
      # or configure Trust Proxy dynamically inside Admin Center -> Networking & TLS.
      - TRUST_PROXY=${TRUST_PROXY:-}
      # Optional overrides: proxy | acme | local_ca
      - TLS_MODE=${TLS_MODE:-}
      - ACME_HTTP_PORT=${ACME_HTTP_PORT:-80}
      # Optional cookie Secure flag ('true' | 'false'); auto-detected from req.secure by default
      - COOKIE_SECURE=${COOKIE_SECURE:-}
    volumes:
      - decatone-data:/app/backend/data
      - decatone-uploads:/app/backend/uploads

volumes:
  decatone-data:
  decatone-uploads:
```

Launch using the installer script (`./install.sh` auto-generates a 256-bit `JWT_SECRET` in `.env` with `chmod 600`) or directly:
```bash
docker compose up -d
```

Open `http://<server-ip>:4000` (or your HTTPS reverse proxy URL) to complete the Setup Wizard.

---

## 2. Unified TLS Manager (`proxy`, `acme`, `local_ca`)

Configure TLS in **Admin Center → Networking & TLS** (or override via `TLS_MODE` / `TRUST_PROXY`):

1. **Reverse Proxy Mode (`proxy`, default)**:
   - DecaTone serves clean HTTP behind Nginx Proxy Manager, Caddy, or Traefik.
   - **Dynamic `trust_proxy` Setting**: Defaults to `false` to prevent `X-Forwarded-For` / `X-Forwarded-Proto` spoofing on direct port-4000 setups. Enable (`true`, hop count `1`, or specific proxy CIDR/IP) inside the Web UI when running behind a reverse proxy—Express reloads immediately with no restart required.
2. **Automatic Let's Encrypt (`acme` mode)**:
   - Ideal for bare-metal or port-forwarded Docker deployments (expose port `80` in `docker-compose.yml` or run behind an HTTP-01 pass-through).
   - Automatically registers an ACME account, solves HTTP-01 challenges (`/.well-known/acme-challenge/*`), stores certs under `/app/backend/data/tls/acme/`, renews automatically before expiry, and hot-reloads the live HTTPS listener.
3. **Private LAN Root CA (`local_ca` mode)**:
   - Generates a private X.509 Root CA (`local-ca.crt`) and leaf certificate (`local-leaf.crt`) with customizable hostnames/IP SANs (automatically including detected LAN IPs and `.local` hosts).
   - Enables HTTPS + `WSS` + WebCrypto non-extractable IndexedDB vaults without internet/domain requirements.
   - Public endpoints `/api/tls/ca.crt` and `/api/tls/info` serve the Root CA for one-click browser trust import and automatic ESP32-S3 CA pinning.

### Nginx & Caddy Examples (for `proxy` Mode)

```nginx
server {
    listen 443 ssl http2;
    server_name phone.example.com;

    ssl_certificate /etc/letsencrypt/live/phone.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/phone.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }
}
```

```caddy
phone.example.com {
    reverse_proxy localhost:4000
}
```

---

## 3. Dual Local Offline Neural TTS (`Piper` & Optional `Kokoro`)

The `node:22-slim` Debian container supports two offline local neural engines plus formant fallback—zero cloud APIs required:
- **Piper Neural ONNX (Default)**: Ultra-fast, lightweight local speech synthesis managed directly from Setup Wizard or **Admin Center → Voice & TTS**.
- **Kokoro-82M q8 ONNX (`kokoro-js`, Optional)**: High-expressiveness neural voices stored in `/app/backend/data/tts-kokoro/`. Weights (~86 MB q8 ONNX) download **on demand** when selected or triggered from the UI with live progress bar polling (`/api/admin/tts/download-status`) and automatic idle RAM unloading.
- **Fallback**: `espeak-ng` and a zero-dependency multi-phoneme Klatt formant synthesizer guarantee voice prompts always work even offline.

---

## 4. Upgrading DecaTone & Container Immutability

When running in Docker:
- In-container git self-updates are automatically disabled to preserve container immutability; the **Release Channel** setting controls ESP32-S3 firmware updates.
- Pull the latest multi-arch container image cleanly:
  ```bash
  docker pull tylerhats/decatone:latest && docker compose up -d
  ```

---

### Compressed Backups & Disaster Recovery

DecaTone provides atomic SQLite WAL backups (`VACUUM INTO`) archived as `.tar.gz` bundles in `/app/backend/data/backups/`:
1. `decatone.db` — Clean SQLite snapshot (all accounts, composite `(area_code, phone_number)` routing, phones, call logs, friends, settings).
2. `branding/` — Uploaded logo, favicon, and navbar icon assets.
3. `uploads/` — Encrypted voicemails (`*.enc`) and custom greetings.
4. `backup_metadata.json` — Timestamp, DecaTone version (`1.3.0`), and migration level.

In **Admin Center → Backups & Restore**:
- Configure automated backup intervals (hourly, daily, weekly) and retention count pruning (`backup_retention_count`).
- **Safe Restoration (`POST /api/admin/backups/restore`)**: Validates tar entries against path traversal and symlinks, halts active calls, closes live SQLite WAL/SHM handles, restores `decatone.db`, `branding/`, and `uploads/`, re-runs migrations, and reloads TLS/MQTT dynamically.
- **Delete (`DELETE /api/admin/backups/:filename`)**: Remove unneeded backup archives cleanly from disk.

---

## 5. Custom Branding & Whitelabel Security

In **Admin Center → Settings & Whitelabeling**, upload custom header logos, favicons, and navbar icons. All uploads are inspected via **binary magic-byte validation** accepting strictly verified **PNG, JPEG, WebP, and ICO** images while rejecting SVGs or disguised HTML payloads to prevent stored XSS.

---

## 6. Home Assistant MQTT & Rotary Triggers

1. Open **Admin Center → Settings & MQTT** and configure your MQTT broker URL, credentials, discovery prefix (`homeassistant`), and intercom PIN.
2. Each paired phone exposes HA MQTT Discovery entities (hook state, ring state, call state, volume/mic sliders, DND switch, PPS telemetry, TTS announcements).
3. Define rotary automation shortcodes under **`900`–`909`** (e.g., `901` → *Porch Lights*) to publish MQTT triggers directly from a vintage rotary dial.

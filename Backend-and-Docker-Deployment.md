# Backend, Unified TLS & Docker Deployment Guide

DecaTone runs as a self-hosted multi-arch **Docker** service (`node:22-trixie-slim` Debian 13 glibc) or natively on **Node.js 22+**.

---

## 1. Quick Start via Docker Compose (Recommended)

DecaTone publishes **multi-architecture Docker images** (`linux/amd64` and `linux/arm64`) to Docker Hub:
- **`tylerhats/decatone:1.4.2`** (Versioned Release; `:1.4` and `:1` track the latest patch / minor)
- **`tylerhats/decatone:latest`** (Stable Tracking)
- The same tags are mirrored to **`ghcr.io/tylerhats/decatone`**. Pre-releases only get their exact version tag.

```yaml
services:
  decatone:
    image: tylerhats/decatone:latest
    container_name: decatone-app
    restart: unless-stopped
    ports:
      - "4000:4000"
      # Uncomment below to enable built-in Automatic Let's Encrypt (ACME HTTP-01):
      # - "80:8080"
    environment:
      - PORT=4000
      - NODE_ENV=production
      - JWT_SECRET=${JWT_SECRET:-}
      # Behind Nginx/Traefik/Caddy: trusted proxy IPs/CIDRs (e.g. 172.18.0.0/16 or "loopback, uniquelocal").
      # Overrides the setup wizard / Admin -> Networking & TLS value. See docs/reverse-proxy.md.
      - TRUST_PROXY=${TRUST_PROXY:-}
      # Optional overrides: proxy | acme | local_ca
      - TLS_MODE=${TLS_MODE:-}
      - ACME_HTTP_PORT=${ACME_HTTP_PORT:-8080}
      # Optional cookie Secure flag ('true' | 'false'); auto-detected from req.secure by default
      - COOKIE_SECURE=${COOKIE_SECURE:-}
      # See section 7 for what each of these does
      - PUBLIC_BASE_URL=${PUBLIC_BASE_URL:-}
      - ALLOWED_HOSTS=${ALLOWED_HOSTS:-}
      - CORS_ORIGIN=${CORS_ORIGIN:-}
      - HTTPS_PORT=${HTTPS_PORT:-}
      - SSL_CERT=${SSL_CERT:-}
      - SSL_KEY=${SSL_KEY:-}
      - SMTP_ALLOW_SELF_SIGNED=${SMTP_ALLOW_SELF_SIGNED:-}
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
   - **Dynamic `trust_proxy` Setting**: Defaults to `false` to prevent `X-Forwarded-For` / `X-Forwarded-Proto` spoofing on direct port-4000 setups. The setup wizard asks whether DecaTone is behind a proxy; **Yes** pre-fills `loopback, uniquelocal`, and **Test proxy setup** offers one-click buttons to narrow it to your proxy's exact address or Docker network. The same controls live in **Admin Center → Settings → Networking, TLS Termination & Reverse Proxy**, and changes apply immediately with no restart. Trusted proxies are IPs, CIDR ranges or the presets `loopback`, `uniquelocal` and `linklocal`; hop counts can no longer be saved in the UI (saved hop counts from older versions are migrated to `loopback, uniquelocal` automatically).
   - Full guide with Nginx, Caddy and Traefik examples: **[Reverse Proxy Setup](https://github.com/TylerHats/DecaTone/blob/main/docs/reverse-proxy.md)**.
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
        proxy_set_header Host $http_host;   # keeps a non-443 port ($host drops it)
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

Then trust the proxy (for example `TRUST_PROXY=loopback` when it runs on the same host) and run **Test proxy setup** through the proxy's address.

---

## 3. Dual Local Offline Neural TTS (`Piper` & Optional `Kokoro`)

The `node:22-trixie-slim` Debian container supports two offline local neural engines plus formant fallback—zero cloud APIs required:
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
- The server handles `SIGTERM`, so `docker stop` / `docker compose down` close WebSockets and checkpoint the database cleanly in under a second.

---

### Compressed Backups & Disaster Recovery

DecaTone provides atomic SQLite WAL backups (`VACUUM INTO`) archived as `.tar.gz` bundles in `/app/backend/data/backups/`:
1. `decatone.db` — Clean SQLite snapshot (all accounts, composite `(area_code, phone_number)` routing, phones, call logs, friends, settings).
2. `branding/` — Uploaded logo, favicon, and navbar icon assets.
3. `uploads/` — Encrypted voicemails (`*.enc`) and custom greetings.
4. `backup_metadata.json` — Timestamp, DecaTone version (for example `1.4.2`), and migration level.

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

---

## 7. Environment Variable Reference

All variables are **optional**. Set them in a `.env` file next to `docker-compose.yml` (Compose passes the ones listed in its `environment:` block through) or add them to the `environment:` block yourself. Several of these can also be changed at runtime in **Admin Center → Networking & TLS** / **System Settings**; where both exist, the environment variable wins (or is noted below).

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `JWT_SECRET` | auto-generated | Session-signing secret (min. 32 chars). If `data/jwt.secret` already exists it takes priority; otherwise this value is used, and if unset/insecure a random 512-bit secret is generated and saved to `data/jwt.secret`. `install.sh` writes one to `.env` for you. |
| `PORT` | `4000` | Port the HTTP (or native HTTPS) server listens on. |
| `NODE_ENV` | `production` in Docker | When `production`, WebSocket upgrade `Origin` headers must match `CORS_ORIGIN` or the request's own host (same-origin); clients that send no `Origin` (e.g. the ESP32 firmware) are allowed. |
| `DATA_DIR` | `backend/data` (`/app/backend/data` in Docker) | SQLite database, `jwt.secret`, firmware, branding, TLS material, TTS models, backups. Keep on a persistent volume. |
| `UPLOADS_DIR` | `backend/uploads` (`/app/backend/uploads` in Docker) | Voicemails and greetings. Keep on a persistent volume. |
| `PUBLIC_BASE_URL` | derived | Absolute public URL (`http://` or `https://`, e.g. `https://phone.example.com`) used when DecaTone builds links in emails (welcome, password reset, voicemail notification, test email). Overrides the `public_base_url` system setting. When unset, DecaTone falls back to the saved setting, the ACME domain, then a validated `Host` header (see `ALLOWED_HOSTS`), and finally `http://localhost:PORT`. **Set this when running behind a reverse proxy.** |
| `ALLOWED_HOSTS` | _(empty)_ | Comma-separated extra hostnames/IPs (ports ignored) that are trusted in the `Host` header when building public URLs. Always trusted: `localhost`, `127.0.0.1`, `::1`, the machine hostname (and `<hostname>.local`), the host's non-internal interface IPs, the ACME domain and Local CA hosts. Untrusted `Host` headers are ignored and logged. |
| `CORS_ORIGIN` | _(empty = same-origin only)_ | Comma-separated allowed browser/WebSocket origins, e.g. `https://phone.example.com`. A literal `*` is ignored (cookie auth requires explicit origins). Hostnames listed here are also added to the trusted-host list. |
| `TRUST_PROXY` | _(empty)_ | Trusted reverse proxies: IPs/CIDRs and the presets `loopback`, `uniquelocal`, `linklocal` (e.g. `172.18.0.0/16` or `loopback, uniquelocal`), `false`, or a hop count `1`-`10` (legacy; logs a warning at startup). Overrides the value saved in the setup wizard / Admin Center; an invalid value is logged and treated as `false`. See the [Reverse Proxy guide](https://github.com/TylerHats/DecaTone/blob/main/docs/reverse-proxy.md). |
| `COOKIE_SECURE` | auto | `true` / `false` forces the `Secure` flag on the session cookie. Auto-detected from the request when unset (needs the proxy to be trusted when TLS terminates at a proxy). |
| `TLS_MODE` | _(empty)_ | `proxy`, `acme` or `local_ca`. When set, it locks the mode (the Admin Center selector is read-only). When unset the saved setting is used (default `proxy`). |
| `ACME_HTTP_PORT` | `80` (`8080` in the Docker image) | Port for the built-in ACME HTTP-01 challenge listener. In Docker publish it with `-p 80:8080`. |
| `SSL_CERT` / `SSL_KEY` | _(empty)_ | Paths to a PEM certificate and private key (both required and readable) for native HTTPS termination. When both exist they take precedence over ACME / Local CA credentials. |
| `HTTPS_PORT` | `443` | Only used when validating the `Host` header port while building public URLs: `Host: name:<HTTPS_PORT>` is accepted in addition to `80`, `443` and `PORT`. It does not change the listening port (use `PORT`). Set it if your external HTTPS port is not 443. |
| `SMTP_ALLOW_SELF_SIGNED` | `false` | Fallback for **Allow self-signed SMTP certificate** (`true`/`false`) when the setting has not been saved in Admin Center. Only enable for trusted internal mail servers. Other SMTP settings (host, port, user, password, from) are configured in Admin Center, not by environment variable. |
| `PIPER_SHA256_X64` / `PIPER_SHA256_ARM64` | pinned hashes | Expected SHA-256 of the Piper TTS release archive downloaded on demand. Override only if you pin a different Piper build. |
| `IS_DOCKER` / `DOCKER_CONTAINER` | auto | Set either to `true` to force "running in Docker" detection (which disables the automatic in-app server updater). `/.dockerenv` is detected automatically. |

Example `.env`:

```bash
JWT_SECRET=<64+ random hex characters>
PUBLIC_BASE_URL=https://phone.example.com
ALLOWED_HOSTS=phone.example.com
CORS_ORIGIN=https://phone.example.com
# Address(es) of your reverse proxy; run "Test proxy setup" in Admin Center to confirm
TRUST_PROXY=172.18.0.0/16
```

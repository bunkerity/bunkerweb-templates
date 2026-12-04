<p align="center">
  <img src="https://raw.githubusercontent.com/chatwoot/chatwoot/refs/heads/develop/.github/screenshots/header-dark.png" alt="Chatwoot logo" width="100%" alt="Header light mode" />
</p>

<h1 align="center">Chatwoot</h1>

<p align="center">A Chatwoot security hardend Template.</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.19-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.19" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Chatwoot-4.20.3-0b5577?labelColor=1d6f93&style=flat" alt="Chatwoot 4.20.3" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#docker-compose-example">Docker Compose example</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#custom-configs">Custom configs</a> ·
  <a href="#validation">Validation</a>
</p>

## Disclaimer
Please follow the Chatwoot seup guide, the below examples work but were used just as replacement for the original Chatwoot Compose and Env file database preparation and other steps described in the original <a href="https://developers.chatwoot.com/self-hosted/deployment/docker#steps-to-deploy-chatwoot-using-docker-compose">Chatwoot Guide</a> still need to be followed.

## At a glance

| Fact | Value |
| --- | --- |
| Template id | `chatwoot` |
| Configs | 1 |
| Upstream | `http://chatwoot:3000` |

## Prerequisites

- A running Chatwoot server that BunkerWeb can reach.
- A public hostname pointing to BunkerWeb.
- Access to the BunkerWeb web UI or service environment variables.

## Install

1. Import `template.json` (Templates → **Create new template** → **Raw**, then upload or paste it).
2. When the **Missing Custom Configs** dialog appears, upload every file listed in the [Custom
   configs](#custom-configs) section from `configs/`, then save. Be aware that on BunkerWeb 1.6.X, USE_MODSECURITY_GLOBAL_CRS=yes skips per-service modsec-crs configs. An operator can upload this file as instructed and still have none of its exclusions applied. This template needs the default USE_MODSECURITY_GLOBAL_CRS=no set in order to exclude based on the exclusion file.
3. Assign `USE_TEMPLATE=chatwoot` to the service, or select **Chatwoot** in the web UI.
4. Replace `SERVER_NAME`, `EMAIL_LETS_ENCRYPT` and `REVERSE_PROXY_HOST` with values for your
   deployment.
5. Reload BunkerWeb, open the public URL, and test sign-in and the main workflow of the application
   (for example an upload, download or API call).

## Placeholders

The values below are examples. Replace them with your own before using the template:

- `example.com` → your own domain name
- `admin@example.com` → your own email address
- `http://chatwoot:3000` → the name of the service's container on the shared Docker network, or its
  IP address and port, for example `http://10.0.0.5:8080`
- `replace-with-your-crowdsec-api-key` → the API key generated in CrowdSec (for example with
  `cscli bouncers add <name>`)
- `example-user` → your own username

## Notes

- **Certificates:** the HTTP challenge needs port 80 on BunkerWeb to be reachable from the internet
  for every domain in `SERVER_NAME`.
- **Upstream:** `http://chatwoot:3000` is a container name and port. It only resolves when BunkerWeb
  and the application share a Docker network (the Compose example joins the external `bw-services`
  network; attach BunkerWeb to the same network); otherwise replace it with the IP address and port
  of the service, for example `http://10.0.0.5:8080`.
- **WebSockets:** enabled on the proxied route.
- **Uploads:** `MAX_CLIENT_SIZE=25m` limits each request, not the total size of a file sent by a
  chunked client. Raise it only if clients need larger single requests.
- **Methods:** only the listed HTTP methods are accepted; anything else is rejected before reaching
  the application.
- **Custom configs (`modsec-crs`):** ModSecurity rules loaded before the OWASP Core Rule Set
  (typically rule exclusions / false-positive fixes).
- **CrowdSec:** `127.0.0.1` points to the BunkerWeb container itself. If CrowdSec runs in another
  container or on another host, use its container name or IP address in `CROWDSEC_API` and
  `CROWDSEC_APPSEC_URL`.
- **Anti-bot:** `ANTIBOT_IGNORE_URI`
  (`^/widget ^/api/ ^/cable ^/packs/ ^/assets/ ^/rails/active_storage/ ^/.well-known/ ^/auth/`)
  skips the challenge for those paths because API clients cannot solve it. Those paths are protected
  only by the application and the other security features.
- **Allowlist:** `WHITELIST_IP` is empty by default. Add only the IP addresses or ranges that may
  bypass the security checks, and review the list regularly.
- **ModSecurity rule IDs:** rules written for these configs use IDs from the local-use range
  (1–99999), never the ranges reserved for the OWASP Core Rule Set. Keep each template inside its
  own small block of IDs so templates do not collide.
- **Displaying Widgets on websites.** In order to be able to display the chat widget on other websites you need to allow those domains to load the widget by adding `CORS_ALLOW_ORIGIN=(example\.com)$` that is needed in addition to adding the domain in chatwoot it self.


## Settings

### Server / Core

Configure server / core settings.

| Setting | Value | Description |
| --- | --- | --- |
| `SERVER_NAME` | `chatwoot.example.com` | Domain name(s) this service answers for. |
| `INTERCEPTED_ERROR_CODES` | `404 405 413 429 500 501 502 503 504` | Upstream status codes replaced by BunkerWeb error pages. |
| `ALLOWED_METHODS` | `GET\|POST\|HEAD\|PUT\|DELETE\|PATCH\|OPTIONS` | HTTP methods that are accepted; all others are rejected. |

### SSL / Let's Encrypt

Configure ssl / let's encrypt settings.

| Setting | Value | Description |
| --- | --- | --- |
| `AUTO_LETS_ENCRYPT` | `yes` | Whether Let's Encrypt certificates are obtained and renewed automatically. |
| `EMAIL_LETS_ENCRYPT` | `admin@example.com` | Contact email registered with Let's Encrypt. |

### Reverse Proxy

Configure reverse proxy settings.

| Setting | Value | Description |
| --- | --- | --- |
| `USE_REVERSE_PROXY` | `yes` | Whether requests are forwarded to an upstream application. |
| `REVERSE_PROXY_INTERCEPT_ERRORS` | `no` | Whether BunkerWeb replaces upstream error pages with its own error pages. |
| `REVERSE_PROXY_HOST` | `http://chatwoot:3000` | Upstream application: container name, or IP address and port. |
| `REVERSE_PROXY_WS` | `yes` | Whether WebSocket connections are allowed on the proxied route. |
| `REVERSE_PROXY_BUFFERING` | `no` | Whether BunkerWeb buffers upstream responses before sending them to the client. |
| `REVERSE_PROXY_REQUEST_BUFFERING` | `no` | Whether BunkerWeb buffers the whole client request before forwarding it upstream. |
| `REVERSE_PROXY_READ_TIMEOUT` | `3600s` | Maximum time to wait for the upstream to send data. |
| `REVERSE_PROXY_SEND_TIMEOUT` | `3600s` | Maximum time to wait while sending data to the upstream. |

### Rate Limiting

Configure rate limiting settings.

| Setting | Value | Description |
| --- | --- | --- |
| `LIMIT_REQ_RATE` | `25r/s` | Allowed request rate for the matching URL (for example 15r/s). |
| `LIMIT_REQ_URL_1` | `^/auth/` | URL path the rate limit applies to. |
| `LIMIT_REQ_RATE_1` | `6r/s` | Allowed request rate for the matching URL (for example 15r/s). |

### Security

Configure security settings.

| Setting | Value | Description |
| --- | --- | --- |
| `USE_ANTIBOT` | `javascript` | Challenge visitors to block bots. |
| `ANTIBOT_IGNORE_URI` | `^/widget ^/api/ ^/cable ^/packs/ ^/assets/ ^/rails/active_storage/ ^/.well-known/ ^/auth/` | URL patterns (regex) that skip the anti-bot challenge, for example API routes. |
| `USE_CROWDSEC` | `yes` | Whether the CrowdSec integration is enabled. |
| `CROWDSEC_API` | `http://127.0.0.1:8080` | URL of the CrowdSec local API. |
| `CROWDSEC_API_KEY` | `replace-with-your-crowdsec-api-key` | API key generated in CrowdSec for the BunkerWeb bouncer. |
| `CROWDSEC_APPSEC_URL` | `http://127.0.0.1:7422` | URL of the CrowdSec AppSec component. |

Custom configs: `modsec-crs/modsec-crs-exclude-chatwoot.conf`

### Performance

Configure performance settings.

| Setting | Value | Description |
| --- | --- | --- |
| `CLIENT_CACHE_CONTROL` | `no-cache` | — |
| `GZIP_PROXIED` | `expired no-cache no-store private auth` | Which proxied responses are compressed, based on their caching headers. |
| `MAX_CLIENT_SIZE` | `25m` | Maximum size of a single request body. |
| `SERVE_FILES` | `no` | Whether BunkerWeb serves static files itself (off when proxying an app). |

### Whitelist / Allowlist

Configure whitelist / allowlist settings.

| Setting | Value | Description |
| --- | --- | --- |
| `WHITELIST_IP` |  | IP addresses or ranges that bypass the security checks. |
| `WHITELIST_URI` | `/widget /cable /api /packs /assets` | — |

### Other

Configure other settings.

| Setting | Value | Description |
| --- | --- | --- |
| `USE_CORS` | `yes` | — |
| `CORS_ALLOW_ORIGIN` | `(palmcoasty\.com\|contact-system\.palmcoasty\.com\|git\.palmcoasty\.com\|pages\.palmcoasty\.com\|registry\.palmcoasty\.com\|cdn\.web-ide\.gitlab-static\.net)$` | — |
| `CORS_ALLOW_METHODS` | `GET, POST, HEAD, PUT, DELETE, PATCH, OPTIONS` | — |
| `CROSS_ORIGIN_OPENER_POLICY` | `unsafe-none` | — |
| `CROSS_ORIGIN_EMBEDDER_POLICY` | `unsafe-none` | — |
| `CROSS_ORIGIN_RESOURCE_POLICY` | `cross-origin` | — |
| `REMOVE_HEADERS` | `Server Expect-CT X-Powered-By X-AspNet-Version X-AspNetMvc-Version Public-Key-Pins X-Frame-Options` | — |
| `KEEP_UPSTREAM_HEADERS` |  | Upstream headers that BunkerWeb passes through instead of overwriting. |
| `CONTENT_SECURITY_POLICY` | `object-src 'none'; form-action 'self'; frame-ancestors 'self' palmcoasty.llc www.palmcoasty.llc;` | — |
| `PERMISSIONS_POLICY` | `accelerometer=(), camera=(self), fullscreen=(self), clipboard-write=(self), geolocation=(), microphone=(self), display-capture=(self)` | — |
| `X_FRAME_OPTIONS` |  | Controls whether the site may be embedded in frames. |
| `COOKIE_FLAGS` |  | Flags (HttpOnly, Secure, SameSite…) added to cookies. |
| `USE_ROBOTSTXT` | `yes` | Whether BunkerWeb serves a generated robots.txt file. |

## Custom configs

Files are referenced relative to the template's `configs/` directory and grouped by BunkerWeb config
type.

| Type | File in repository | Reference in `template.json` | Purpose |
| --- | --- | --- | --- |
| `modsec-crs` | `templates/chatwoot/configs/modsec-crs/modsec-crs-exclude-chatwoot.conf` | `modsec-crs/modsec-crs-exclude-chatwoot.conf` | ModSecurity rules loaded before the OWASP Core Rule Set (typically rule exclusions / false-positive fixes). |

## Docker Compose example

The values below are placeholders (usernames and passwords). Replace them with your own values
before deploying.

```compose
# ─────────────────────────────────────────────
# Chatwoot · BunkerWeb · iDrive E2 S3 stack
# ─────────────────────────────────────────────
x-chatwoot-env: &chatwoot-env
  env_file: .env
  environment:
    - NODE_ENV=production
    - RAILS_ENV=production
    - INSTALLATION_ENV=docker

services:
  # ── Chatwoot web + API ────────────────────────
  chatwoot:
    image: chatwoot/chatwoot:v4.20.3
    restart: unless-stopped
    entrypoint: docker/entrypoints/rails.sh        # CRITICAL - was missing
    command: bundle exec rails s -p 3000 -b 0.0.0.0
    <<: *chatwoot-env
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - chatwoot_storage:/app/storage
      - chatwoot_public:/app/public
    networks:
      - bw-services
      - internal
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  # ── Chatwoot Sidekiq worker ───────────────────
  sidekiq:
    image: chatwoot/chatwoot:v4.20.3
    restart: unless-stopped
    command: bundle exec sidekiq -C config/sidekiq.yml
    <<: *chatwoot-env
    volumes:
      - chatwoot_storage:/app/storage
      - chatwoot_public:/app/public
    networks:
      - internal
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

  # ── PostgreSQL ────────────────────────────────
  postgres:
    image: pgvector/pgvector:pg16                  # FIXED: v4 requires pgvector
    restart: unless-stopped
    environment:
      POSTGRES_DB: chatwoot_production
      POSTGRES_USER: "example-user"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U chatwoot -d chatwoot_production"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ── Redis ─────────────────────────────────────
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --requirepass "${REDIS_PASSWORD}" --appendonly yes
    volumes:
      - redis_data:/data
    networks:
      - internal
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

# ─────────────────────────────────────────────
volumes:
  chatwoot_storage:
  chatwoot_public:
  postgres_data:
  redis_data:

networks:
  bw-services:
    external: true
  internal:
    driver: bridge
```
## ENV example
```env
# =============================================================
# Chatwoot · iDrive E2 · BunkerWeb  –  environment variables
# =============================================================

# ── Domain & TLS ─────────────────────────────────────────────
CHATWOOT_DOMAIN=example.com
LE_EMAIL=admnin@example.com
FORCE_SSL=true
ENABLE_RACK_ATTACK=true
TRUSTED_PROXIES=127.0.0.1,::1,replace-with-reverse-proxy-ip

# ── Rails ────────────────────────────────────────────────────
RAILS_ENV=production
NODE_ENV=production
SECRET_KEY_BASE=replace-with-your-own-created-secret

# ── Database ─────────────────────────────────────────────────
POSTGRES_PASSWORD=choose-and-replace-with-your-own-password
DATABASE_URL=postgresql://chatwoot:${REDIS_PASSWORD}@postgres:5432/chatwoot_production

# ── Redis ────────────────────────────────────────────────────
REDIS_PASSWORD=choose-and-replace-with-your-own-password
REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379

# ── Action Cable ─────────────────────────────────────────────
CABLE_ADAPTER=async
ACTION_CABLE_ALLOWED_REQUEST_ORIGINS=https://example.com

# ── Storage: iDrive E2 S3-compatible ─────────────────────────
ACTIVE_STORAGE_SERVICE=s3_compatible

STORAGE_ACCESS_KEY_ID=your-generated-access-key-id
STORAGE_SECRET_ACCESS_KEY=your-generated-secret-access-key
STORAGE_REGION=your-idrive-e2-bucket-region
STORAGE_BUCKET_NAME=your-idrive-e2-bucket-name
STORAGE_ENDPOINT=your-idrave-e2-bucket-endpoint-url
STORAGE_FORCE_PATH_STYLE=true

STORAGE_ASSET_SIGNING_DURATION=300

# ── Outbound SMTP ─────────────────────────────────────────────
MAILER_SENDER_EMAIL=noreply@example.com
SMTP_ADDRESS=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USERNAME=noreply@example.com
SMTP_PASSWORD=your-email-address-password
SMTP_AUTHENTICATION=login
SMTP_ENABLE_STARTTLS_AUTO=true
SMTP_OPENSSL_VERIFY_MODE=peer

# ── Inbound email ─────────────────────────────────────────────
MAILER_INBOUND_EMAIL_DOMAIN=
# INBOUND_EMAIL_SERVICE=sendgrid

# ── Application URLs ──────────────────────────────────────────
FRONTEND_URL=https://example.com

# ── Feature flags ─────────────────────────────────────────────
ENABLE_ACCOUNT_SIGNUP=false
USE_INBOX_AVATAR_FOR_BOT=true
CHATWOOT_DISABLE_USER_PROFILE_UPDATE=false
DISABLE_TELEMETRY=true

# ── Logging ───────────────────────────────────────────────────
RAILS_LOG_TO_STDOUT=true
LOG_LEVEL=info
LOG_SIZE=500

# ── Sidekiq ───────────────────────────────────────────────────
SIDEKIQ_CONCURRENCY=10
```


## Validation

Before importing the template:

```bash
cd templates/chatwoot
jq . template.json
jq -e --arg expected "$(basename "$PWD")" '.id == $expected' template.json
jq -e '(.settings | keys | sort) == ([.steps[] | .settings[]] | sort)' template.json
for f in $(jq -r '.configs[]' template.json); do
  test -f "configs/$f" || { echo "missing: $f" >&2; exit 1; }
done
```

## Validated
- Chatwoot version v4.20.3
- Till now everything has been tested.
- Everything works as expected except Voice recording which i am investigating as for why it doesn't record.
- Though it is possible that it has to do with the S3 being main storage, which would probably only be fixable by using local storage.

## Tested:

### Bunkerweb
- 1.6.17
- 1.6.18 Pending
- 1.6.19 Pending

### Chatwoot
- 4.20.3


After applying it:

- Confirm the BunkerWeb scheduler reload completes without a template or unknown-setting error.
- Sign in and test the main workflow of the application (for example an upload, download or API
  call).
- Check BunkerWeb logs for rate-limit, bad-behaviour, and ModSecurity events before changing
  security controls.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

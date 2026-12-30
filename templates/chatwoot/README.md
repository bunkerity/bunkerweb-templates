<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/chatwoot.svg" alt="Chatwoot logo" width="96" height="96" />
</p>

<h1 align="center">Chatwoot</h1>

<p align="center">Customer support desk and website chat template with message-aware WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Chatwoot-4.21.0-248651?labelColor=1d6f93&style=flat" alt="Chatwoot 4.21.0" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-chatwoot-for-the-proxy">Configure Chatwoot</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

Chatwoot is a support desk with a chat widget for your websites. A bare BunkerWeb service breaks it:
the dashboard answers `403` right after sign-in, the widget stays blank on your site, voice messages
do not record, API tokens are refused and a customer cannot paste an error message. This template
fixes these points and keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                          |
| ----------- | ---------------------------------------------- |
| Template id | `chatwoot`                                     |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Chatwoot 4.21.0 |
| Configs     | 1 (modsec-crs)                                 |
| Rule ids    | `9898000` to `9898999`                         |
| Upstream    | `http://chatwoot:3000`                         |

## Prerequisites

- A running BunkerWeb with its web UI. Only 1.6.20 was tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation.
- A hostname of its own, such as `chat.example.com`, with a certificate. Browsers allow the
  microphone only over HTTPS.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate.
- A Docker network named `bw-services` that BunkerWeb and Chatwoot share. The Compose files of the
  quickstart guide define it. With another setup, run `docker network create bw-services` and connect
  BunkerWeb to it.
- Enough memory on BunkerWeb for uploads: one 45 MB attachment raised it by about 450 MB.

## Configure Chatwoot for the proxy

The two files below start Chatwoot behind BunkerWeb. Keep them in one folder. The
[Chatwoot guide](https://developers.chatwoot.com/self-hosted/deployment/docker) describes the
other variables.

`docker-compose.yml`:

```yaml
x-chatwoot: &chatwoot
  image: chatwoot/chatwoot:v4.21.0
  env_file: .env
  environment:
    NODE_ENV: production
    RAILS_ENV: production
    INSTALLATION_ENV: docker
  restart: unless-stopped
  volumes:
    - storage:/app/storage
  depends_on:
    - postgres
    - redis

services:
  chatwoot:
    <<: *chatwoot
    entrypoint: docker/entrypoints/rails.sh
    command: ["bundle", "exec", "rails", "s", "-p", "3000", "-b", "0.0.0.0"]
    networks:
      - default
      - bw-services

  sidekiq:
    <<: *chatwoot
    command: ["bundle", "exec", "sidekiq", "-C", "config/sidekiq.yml"]

  postgres:
    image: pgvector/pgvector:pg16
    restart: unless-stopped
    environment:
      POSTGRES_DB: chatwoot_production
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set it in .env}
    volumes:
      - postgres:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    env_file: .env
    command: ["sh", "-c", 'exec redis-server --requirepass "$$REDIS_PASSWORD"']
    volumes:
      - redis:/data

volumes:
  storage:
  postgres:
  redis:

networks:
  bw-services:
    external: true
```

`.env` (replace the host name, the three secrets and the mail server):

```env
FRONTEND_URL=https://chat.example.com
FORCE_SSL=true
ENABLE_ACCOUNT_SIGNUP=false
# openssl rand -hex 64
SECRET_KEY_BASE=replace-with-a-long-random-hex-string
POSTGRES_HOST=postgres
POSTGRES_USERNAME=postgres
# openssl rand -hex 24, one for each password
POSTGRES_PASSWORD=replace-with-a-password
REDIS_PASSWORD=replace-with-another-password
REDIS_URL=redis://redis:6379
ACTIVE_STORAGE_SERVICE=local
RAILS_LOG_TO_STDOUT=true
MAILER_SENDER_EMAIL=support@example.com
# For a mail server without sign-in, delete the SMTP_USERNAME, SMTP_PASSWORD and
# SMTP_AUTHENTICATION lines: empty values still make Chatwoot sign in.
SMTP_ADDRESS=smtp.example.com
SMTP_PORT=587
SMTP_DOMAIN=example.com
SMTP_USERNAME=support@example.com
SMTP_PASSWORD=replace-with-the-mail-password
SMTP_AUTHENTICATION=login
SMTP_ENABLE_STARTTLS_AUTO=true
```

Then create the database and start:

```bash
docker compose run --rm chatwoot bundle exec rails db:chatwoot_prepare
docker compose up -d
```

Notes:

- `POSTGRES_HOST` and `POSTGRES_USERNAME` are required: without them the start script waits for the
  database forever.
- `FRONTEND_URL` must be the public HTTPS address. Chatwoot builds attachment, widget and mail links
  from it.
- Chatwoot needs no proxy list. It trusts private networks, and the template sends it the address
  that BunkerWeb sees.
- Do not publish port 3000: a client that reaches it skips BunkerWeb.
- If BunkerWeb answers `502` after you recreate the Chatwoot container, for example on an upgrade,
  restart BunkerWeb: it still holds the address of the old container.
- Open the site as soon as it is online: the first person on the setup page becomes the super admin.
- **S3 storage** instead of the local volume: set `ACTIVE_STORAGE_SERVICE=s3_compatible` with
  `STORAGE_ACCESS_KEY_ID`, `STORAGE_SECRET_ACCESS_KEY`, `STORAGE_REGION`, `STORAGE_BUCKET_NAME`,
  `STORAGE_ENDPOINT` and `STORAGE_FORCE_PATH_STYLE`. Not tested with this template.

### The chat widget on your websites

In Chatwoot, create a **Website** inbox and copy its script into your site. In the inbox
configuration, fill **Allowed Domains** with the sites that may show the widget, for example
`https://shop.example.com`. Browsers then refuse to show it anywhere else. An empty list lets any
site show it.

No CORS setting is needed, in BunkerWeb or elsewhere.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload `configs/modsec-crs/chatwoot_false_positives.conf`
   when the **Missing Custom Configs** dialog lists it.
2. Create a service in **Easy** mode and pick **Chatwoot** in the **Templates** dropdown. Replace
   `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off, turn on
   `USE_CUSTOM_SSL` in the same step and upload your certificate and key in the two **data** fields.
3. If Chatwoot has another address, replace `http://chatwoot:3000` in `REVERSE_PROXY_HOST`.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then open the hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Chatwoot as usual, then
read the **Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back
to `block`. In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity
refusal. NGINX still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL
protocol or CRS plugin: add those on the service or globally, and check that agents, the widget and
API clients still work. API clients cannot solve an antibot challenge.

### Locked out

| What you see                              | Who blocks you                                    | What to do                                                                                 |
| ----------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `429` with a "Retry after" message        | Chatwoot                                          | It allows 5 sign-ins per 5 minutes and address. Wait                                       |
| `429` page at sign-in                     | BunkerWeb                                         | The hourly limit of your address is used up                                                |
| BunkerWeb's `403` page everywhere         | BunkerWeb, you are banned                         | Remove the ban on the **Bans** page of the web UI                                          |
| `403` again soon after the ban is removed | BunkerWeb, your browser repeats a refused request | Find the rule on the **Reports** page. Remove the ban, then delete the cookies of the site |

A ban can also be removed with
`docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>`.

For a large team behind one address, Chatwoot reads `RACK_ATTACK_ALLOWED_IPS` to lift its own
limits for that address.

## Settings

### Upstream and headers

- `REVERSE_PROXY_WS` is `yes`: without it the dashboard and the widget get no live messages.
- `REVERSE_PROXY_UNDERSCORES_IN_HEADERS` is `yes`: API clients send the token in the
  `api_access_token` header, which NGINX otherwise drops (`401`).
- `REVERSE_PROXY_HEADERS` replaces `X-Forwarded-For` with the address that BunkerWeb sees, and empties
  `Client-IP`, which makes Chatwoot answer `500`. If another proxy that you trust stands in front of
  BunkerWeb, set up `USE_REAL_IP`.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`: the interface and API clients read Chatwoot's errors.
- `PERMISSIONS_POLICY` allows the microphone, for voice messages, and full screen. BunkerWeb's default
  forbids both. The list is short on purpose: Chatwoot copies every sign-in header into a cookie, and
  the default list brings it close to the 4096-byte limit of browsers.
- `CONTENT_SECURITY_POLICY` has no `frame-ancestors` and `X_FRAME_OPTIONS` is empty, so that Chatwoot
  decides who may frame each page. It keeps `SAMEORIGIN` on the dashboard and the help center, and
  sends the **Allowed Domains** of an inbox on the widget.
- `REFERRER_POLICY` is `strict-origin`. The dashboard writes searched words into its address, and the
  WAF then refused every request of the search page, which banned the address.
- `HTTP - General`: requests up to 50 MB, which covers all the files of one message together, the
  methods Chatwoot uses, and bodies without files up to 1 MB, for long messages. In a website inbox,
  Chatwoot itself refuses a file over 40 MB by default.

### Limits and bans

- `LIMIT_CONN_MAX_HTTP1` is `100`: each open dashboard or widget holds one WebSocket.
- `LIMIT_REQ_RATE` is `30r/s` per address and path.
- `LIMIT_REQ_RATE_1` is `60r/h` on `/auth/sign_in`, `/auth/password` and `/super_admin/sign_in`, each
  counted apart. `BLACKLIST_URI` refuses their other spellings, such as `/auth/sign_in.json`.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `401` and `404`, which Chatwoot sends in normal use (ended
  sessions, paid features, missing files), and `429`, so that Chatwoot's own limits cannot ban a
  whole office.

## WAF exceptions

`configs/modsec-crs/chatwoot_false_positives.conf` holds every exception. Most name the address,
the method and the fields they cover, and the CRS still checks the rest. Four are wider: `9898100`
and `9898101` free their cookies on every address, and `9898102` and `9898500` apply to any method.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working.

| Rules                  | What was blocked                                                                                                     |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `9898100`              | Every dashboard page after sign-in (`942151`), and now and then any page (`942100`), on the two sign-in cookies      |
| `9898101` to `9898103` | Now and then a widget visitor (`930120` on the widget token) or a super admin form (`942100` on its hidden token)    |
| `9898110` to `9898119` | Strong passwords: sign-in, reset, profile, two-factor removal, help center portal, sign-up, users, inbox mail server |
| `9898120` to `9898126` | Messages, notes, canned responses, the widget, the public API, surveys, signature                                    |
| `9898130`, `9898131`   | Help center articles, their unpublished changes and search engine texts, and categories                              |
| `9898140` to `9898142` | Macros, automation rules, custom attribute definitions                                                               |
| `9898150` to `9898152` | Search boxes of the dashboard and of the help center                                                                 |
| `9898160` to `9898162` | Webhooks, dashboard apps and widget pages at an IP address (`931100`)                                                |
| `9898170`, `9898171`   | Downloads of attachments, and files that agents attach, named like `server.log`, `dump.sql` or `.env`                |
| `9898500`              | Conversations and articles that quote an error message                                                               |

**Cost.** The CRS no longer checks:

- **Free text**: messages (also from anonymous widget visitors and the public API), email copies of
  replies, notes, canned responses, survey comments, agent signatures, help center titles,
  descriptions, articles and search engine texts, custom attribute descriptions and patterns,
  searched words, and macro and automation texts and condition values. No file access, remote file
  inclusion, command, code injection, request forgery, XSS, SQL injection or request splitting rule
  reads these fields. Where they are sent in a request body, rule `921110` no longer reads that
  body. Chatwoot shows messages as Markdown and does not run the HTML they hold.
- **Passwords**, on the pages and API requests that receive them. Rule `921110` still reads the whole
  request body: a password that holds a web request line, such as `get x http/1`, is refused.
- **The two sign-in cookies** `cw_d_session_info` and `_chatwoot_session`.
- **Two random tokens**, each from one rule only: the widget token `cw_conversation`, as cookie and
  in the address of the widget (`930120`), and `authenticity_token` on the super admin and first-run
  forms (`942100`).
- **Leaks in the answers** of the account API, the widget, the public API and the help center.
- **Rule `931100`** on webhook, dashboard app, inbox, macro, automation and visitor page addresses.
- **Files**: rule `932180` on the names of files that agents attach, and the extension and file name
  rules on attachment downloads. Files that visitors send keep every rule.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/modsec-crs/chatwoot_false_positives.conf`](configs/modsec-crs/chatwoot_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode), in front
of Chatwoot 4.21.0 (`chatwoot/chatwoot:v4.21.0`, `pgvector/pgvector:pg16`, Redis 7) with local
storage and a test mail server, in headless Chrome and with scripted API calls.

| Scenario                                                                                  | Result                                 |
| ----------------------------------------------------------------------------------------- | -------------------------------------- |
| Setup, sign-in, invited agent, password reset by mail, super admin pages                  | Done                                   |
| Replies and notes holding shell, SQL, HTML, URLs, log lines, code blocks and stack traces | Sent and read back                     |
| Canned responses, macros, automation rules, contacts and CSV import, labels, reports      | Saved                                  |
| Help center portal, article with code and an image, public pages and search               | Shown                                  |
| Edit of a published article holding commands, then publish                                | Saved and published                    |
| Widget on another site: messages, an image, reload, agent reply live                      | Done                                   |
| Widget on a site outside **Allowed Domains**                                              | Refused by the browser                 |
| Voice messages in an API and a website inbox                                              | Recorded, stored byte for byte, played |
| Image, PDF and 20 MB attachments read back                                                | Same SHA-256                           |
| Dashboard idle for more than two minutes, then a message from outside                     | Shown without reload                   |
| API with `api_access_token`, public client API from another site                          | Accepted                               |
| 40 live connections from one address                                                      | All open                               |
| Sign-in with forged client address headers                                                | Chatwoot logs the real address         |
| 76 requests that the exclusions let through, sent without them then with them             | Refused, then accepted by the WAF      |
| The same 76 with hostile text in another field, or with the freed field sent twice        | Refused (`403`)                        |
| The 61 of them that carry the field in the body, with it also in the address              | Refused (`403`)                        |
| Refused session cookie, widget token and form token, without their exception then with it | Refused, then accepted by the WAF      |

These checks pass, run from the root of the repository:

```bash
jq . templates/chatwoot/template.json
pre-commit run --files templates/chatwoot/template.json
```

`nginx -t` also passes in the BunkerWeb container with the template imported.

## Known limits

- These stay checked, so a path, a command or a `localhost` link in them is refused: contact
  descriptions, custom attribute values (also sent by your website or the public API), inbox
  greetings and the settings of the super admin.
- Only the first five actions and conditions of a macro or automation rule are freed.
- A file path or `localhost` link in any other field, such as a team name, is refused too.
- BunkerWeb refuses a request body without files over 1 MB.
- A file that a visitor or a public API client sends is refused (`403`, rule `932180`) when its name
  looks like a configuration file, such as `.env` or `Dockerfile`. The widget only shows it in red,
  and each refusal counts towards a ban. Agents can attach such files.
- Anyone who can open the widget can upload up to 50 MB at once, and BunkerWeb holds about ten times
  that in memory while it checks it. Size its memory for several uploads, or lower
  `MAX_CLIENT_SIZE`.
- Ten answers `403` in a minute lead to a ban of the address, so of everyone behind it.
- Live messages travel over a WebSocket, which the WAF does not inspect once it is open.
- **Not tested**: S3 storage, an email inbox, social and phone channels, third-party integrations,
  Captain, the mobile apps, two-factor and single sign-on, sign-up, the platform API, HTTP/3 and a
  certificate from Let's Encrypt.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

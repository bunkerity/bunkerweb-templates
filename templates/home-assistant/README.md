<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/home-assistant.svg" alt="Home Assistant logo" width="96" height="96" />
</p>

<h1 align="center">Home Assistant</h1>

<p align="center">Home automation template with WebSocket, camera and automation-aware WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Home_Assistant-2026.12.3-248651?labelColor=1d6f93&style=flat" alt="Home Assistant 2026.12.3" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-home-assistant-for-the-proxy">Configure Home Assistant</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, you cannot sign in to Home Assistant, automations with a template are
refused, and two devices that open the interface together get their address banned for a day. This
template sets what the web client, the mobile apps, cameras, webhooks and API clients need, and
keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                                   |
| ----------- | ------------------------------------------------------- |
| Template id | `home-assistant`                                        |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Home Assistant 2026.12.3 |
| Requires    | `BunkerWeb >= 1.6.17`                                   |
| Configs     | 2 (server-http, modsec-crs)                             |
| Rule ids    | `9889000` to `9889999`                                  |
| Upstream    | `http://homeassistant:8123`                             |

## Prerequisites

- [Home Assistant Container](https://www.home-assistant.io/installation/linux#docker-compose) 2026.8 or
  later, already installed, with an administrator account. Home Assistant OS and its apps were not
  tested: see [Known limits](#known-limits).
- A running BunkerWeb with its web UI, 1.6.17 or later: before that version, the rewrite that
  gives uploads their own entry would skip the bans, the rate limits and ModSecurity. Prefer 1.6.20, the
  only version tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation and
  the setup wizard.
- A hostname of its own, such as `home.example.com`. Home Assistant does not support a sub-path.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate. For
  a private one, a certificate and its key that your devices trust.
- For a public hostname, IP banning in Home Assistant or two-factor sign-in: see [Sign-in](#sign-in).

## Configure Home Assistant for the proxy

> [!IMPORTANT]
> Do this first, at Home Assistant's own address (`http://<server>:8123`). Until it trusts BunkerWeb, it
> answers `400: Bad Request` to every request that comes through it.

1. Open **Settings > System > Network**, then **Reverse proxy** in the **HTTP server** card.
2. Turn on **Trust X-Forwarded-For**.
3. Under **Trusted proxies**, add the Docker network that BunkerWeb uses to reach Home Assistant, as a
   network and not as a single address, for example `172.18.0.0/16`. This command prints it:

   ```bash
   docker network inspect <network> --format '{{(index .IPAM.Config 0).Subnet}}'
   ```

4. Select **Save**, then **Save and restart**. When Home Assistant is back, **Confirm** the new settings:
   after 5 minutes without a confirmation, it returns to the old ones.

These settings left `configuration.yaml` in Home Assistant 2026.8. They are described in the
[HTTP documentation](https://www.home-assistant.io/integrations/http/#reverse-proxies).

**Still a `400`?** The Home Assistant log names the address to trust: `A request from a reverse proxy
was received from 172.18.0.5`. Add the network of that address.

**With `network_mode: host`**, as in the official Compose file, Home Assistant is on no Docker network
and the name `homeassistant` does not exist for BunkerWeb. Use the numeric address of the server as the
upstream, such as `http://192.168.1.10:8123`. A name added with `extra_hosts` does not work: BunkerWeb
asks Docker's DNS server, which does not know it. The address to trust is still the one of BunkerWeb's
Docker network. If the server has a firewall, let that network reach port 8123.

**Port 8123.** A client that reaches it skips BunkerWeb. Without `network_mode: host`, do not publish it,
or bind it to `127.0.0.1`. With it, close the port on the firewall for everything that should not use it.

**Restoring a backup** also restores these settings. A backup made before you trusted BunkerWeb brings
the `400` back: open Home Assistant at its own address and do the steps again.

### Your address was banned during the installation

With BunkerWeb's defaults, ten `400` within a minute ban your address for a day, and BunkerWeb then
answers `403` to everything. This template no longer counts `400`, but a ban taken before stays. Remove
it on the **Bans** page of the BunkerWeb web UI, or with
`docker exec <bunkerweb container> bwcli unban <your address>`.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload `configs/server-http/home-assistant_uploads.conf` and
   `configs/modsec-crs/home-assistant_false_positives.conf` when the **Missing Custom Configs** dialog
   lists them.
2. Create a service in **Easy** mode and pick **Home Assistant** in the **Templates** dropdown. Replace
   `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off, turn on
   `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If Home Assistant has another address, replace `http://homeassistant:8123` **twice**:
   `REVERSE_PROXY_HOST` in step 2, and `REVERSE_PROXY_HOST_1` in step 3. Keep `$request_uri` at the end
   of the second one. With only the first one changed, the interface works but uploads fail.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   hostname.
5. In the mobile apps, use the hostname (`https://home.example.com`) as the external URL.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Home Assistant as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and errors

- `REVERSE_PROXY_WS` is `yes`. The interface runs over a WebSocket and shows nothing without it.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. Home Assistant explains its errors in the answer, such as a
  missing field in an automation. BunkerWeb's error page would replace the explanation.
- `ALLOWED_METHODS` adds `PUT` (webhooks), `DELETE` (automations, integrations, uploaded files),
  `OPTIONS` (Google Cast) and `PATCH`, which Home Assistant OS accepts for the pages of its apps.

### Uploads

ModSecurity loads the whole body of a request into memory before it checks it. Backups, media and files
of integration forms have their own reverse proxy entry instead, the settings that end in `_1`:

- `REVERSE_PROXY_URL_1` is the internal name of that entry. Clients never use it.
  `configs/server-http/home-assistant_uploads.conf` sends four addresses there: `/api/backup/upload`,
  `/api/onboarding/backup/upload` (first start only), `/api/media_source/local_source/upload` and
  `/api/file_upload`.
- `REVERSE_PROXY_MODSECURITY_1` and `REVERSE_PROXY_REQUEST_BUFFERING_1` are `no`: BunkerWeb passes the
  file on while it arrives.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_1` is `0`, no limit, because a backup has none in Home Assistant.
  Home Assistant refuses media over 20 MB and form files over 100 MB. Enter a size to set your own
  limit. The rest of the site keeps BunkerWeb's default of `10m`.
- `REVERSE_PROXY_READ_TIMEOUT_1` is `3600s`. Home Assistant answers a backup upload only after it has
  copied the file to every storage you chose, a cloud drive included. With the default of `60s`, a server
  that took 75 seconds to answer ended in a `504`.
- `CLIENT_BODY_TIMEOUT` is `60s`, NGINX's own default: how long an upload may stand still. With
  BunkerWeb's 10 seconds, a 1.1 GB backup was cut when the client paused for 20 seconds.

| Upload                         | Extra memory in BunkerWeb  | Same upload with ModSecurity on |
| ------------------------------ | -------------------------- | ------------------------------- |
| 1.1 GB backup                  | 1 MB                       | not tested                      |
| 99 MB form file                | 1 MB                       | 754 MB                          |
| 3 of 99 MB at once, no account | 3 MB, refused before 10 MB | 1,195 MB, refused at the end    |

> [!WARNING]
> The WAF reads nothing of these uploads: not the file, its name or its form fields, nor the address, the
> headers and the cookies of that request.

What still protects these addresses: Home Assistant only accepts a file from a signed-in user, and
stopped a 1.1 GB backup without an account after 6 MB. The first-start address answers `404` once the
setup is done. BunkerWeb still applies the bans, the rate and connection limits and the allowed methods.

Only a `POST` whose address is written exactly like one of the four reaches the upload entry. The WAF
still checks everything else, such as another spelling, or the `DELETE` on `/api/file_upload` that removes
a file. The same file sets two values that BunkerWeb has no service setting for:

- `client_body_buffer_size` is `1024k`. Over HTTP/2 a client may only have that much on its way: with
  50 ms of latency, an upload ran at 18 MB/s with it and at 1.2 MB/s without it. It costs about 1 MB of
  memory for each large body being sent.
- `send_timeout` is `60s`: how long a client may stop reading. With BunkerWeb's 10 seconds, a backup
  download paused for 20 seconds was cut.

`HTTP3` is `no`: over HTTP/3 the same upload stayed at 1 MB/s, and NGINX takes that window from its
default server, not from this service. Browsers use HTTP/2 instead.

### Rates, connections and bans

BunkerWeb counts requests per client address and exact path. Devices behind one internet connection
share an address.

- `LIMIT_REQ_RATE` is `20r/s`. Five browsers with an empty cache asked for one file 10 times in a second.
- `LIMIT_REQ_RATE_1` is `100r/s` on `/api/hls/` and `/api/webhook/`. Each person who watches a camera asks
  for one playlist 4 times per second, and the Android app registers its sensors one after the other, up
  to 50 per second. With `20r/s`, a phone with 150 sensors got its address banned.
- `LIMIT_CONN_MAX_HTTP2` is `400` and `LIMIT_CONN_MAX_HTTP1`, which counts WebSocket connections, is
  `50`. With the defaults of 100 and 10, none of five browsers finished loading.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `400`. Home Assistant sends it to every tab that opens again
  after its session has ended: ten old tabs were enough for a ban. **Cost:** a scanner that only collects
  `400` answers is no longer banned. Requests that the CRS refuses still count.

### Sign-in

Home Assistant answers `200` to a wrong password, so BunkerWeb's bans never see it. Two limits slow down
password guessing:

- `LIMIT_REQ_RATE_2` is `60r/h`: 60 sign-in pages per hour and address.
- `LIMIT_REQ_RATE_3` is `10r/h`: 10 tries per hour on each of these pages, two-factor codes included.

These limits slow a guesser, but do not stop one. Home Assistant keeps a sign-in page open until a right
password or a restart. Someone who opens 60 pages each hour and keeps them all gains 600 more tries per
hour, every hour. Other spellings of the two addresses, with encoded letters or a double slash, count in
the same limits or do not reach the sign-in. After ten tries, load the page again. Someone who insists is
banned (ten `429` within a minute).

> [!IMPORTANT]
> With a public hostname, turn on IP banning (below) or two-factor sign-in for every account.

Home Assistant can also ban addresses: turn on **Enable IP banning** and turn off
**Unlimited login attempts** in the **HTTP server** card. That ban never expires, applies to
everyone behind the address, and an old tab with an ended session counts as a failed login. To lift
it, remove the address from `ip_bans.yaml` in the configuration folder and restart Home Assistant.

### Browser features and headers

- `PERMISSIONS_POLICY` is BunkerWeb's default list with eight features allowed:

| Feature                                        | Used for                                             |
| ---------------------------------------------- | ---------------------------------------------------- |
| `microphone`                                   | Talking to Assist                                    |
| `camera`                                       | Scanning QR codes                                    |
| `geolocation`                                  | The home position during the setup                   |
| `autoplay`, `media-playback-while-not-visible` | Camera streams, spoken answers, media in the browser |
| `fullscreen` (every site)                      | Cameras, and pages embedded in a **Webpage** card    |
| `picture-in-picture`                           | Keeping a camera on top of other windows             |
| `screen-wake-lock`                             | Keeping a wall tablet awake                          |

- `REFERRER_POLICY` is `no-referrer`, the value Home Assistant sends. BunkerWeb's default would
  replace it with a weaker one.

## WAF exceptions

`configs/modsec-crs/home-assistant_false_positives.conf` holds every exception. Each one names a
path, a method and the fields or the rule it covers. Only the three about the names of commands apply to
every path. The CRS still checks the rest.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working: you can no longer sign in.

| Rules                | What was blocked                                                                                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `9889100`            | Every sign-in and the first pages of the setup, sent as `text/plain` (`920420`), and 1 random password in 60                                                                          |
| `9889101`, `9889102` | The password of a Home Assistant Cloud account, and of an encrypted backup when it is downloaded: 1 random password in 35                                                             |
| `9889110`            | 1 automation in 5 of the Home Assistant documentation, 1 script in 14, template helpers, integrations with a local address or a password, repairs that ask for a password             |
| `9889120`            | Half of the documented templates when a client has them rendered through the API (`934200`)                                                                                           |
| `9889121`            | The template widget and tile of the Android app, and the Apple Watch complications of the iOS app when it does not encrypt them (`934200`)                                            |
| `9889130`            | In actions, events, states and webhooks: fields that start with a local address, such as `http://192.168.1.20:8080/` (`931100`), and a size of exactly 2 or 4 GiB in bytes (`942220`) |
| `9889131`            | About 1 English notification in 100: "Timeout ...", a line that starts with "Update", an error with a program path                                                                    |
| `9889132`, `9889133` | In the same requests, an IPv6 address such as `http://[fd00::10]:8080/` and a folder such as `/media/Films/[2023]` (`932130`)                                                         |
| `9889134`, `9889135` | Actions written as in the documentation: a picture saved in `/tmp/` (`930120`), an MQTT message with a template (`934200`), a query of the SQL integration                            |
| `9889140`, `9889141` | Pictures whose file name has an apostrophe, such as `photo d'été.png` (`920120`), and media in a folder such as `[1973] Album` (`932130`)                                             |
| `9889150`            | The explanation when an automation, a helper, a template or an action has a mistake: the page only showed a network error (`953100`, `956100`)                                        |
| `9889151`            | The log, as soon as one of its lines holds an error such as `TypeError:`                                                                                                              |
| `9889200`            | Names such as `ansible` or `docker-compose` in the address of an automation, a webhook or an area (`932260`)                                                                          |
| `9889210`, `9889211` | The same names for an automation, a script, a phone or an account                                                                                                                     |

**Cost.** Besides uploads (see [Uploads](#uploads)), the CRS no longer checks:

- **Passwords at sign-in and during the setup.** Home Assistant compares them with a hash. The user name
  stays checked.
- **The content of automations, scripts, scenes and integration forms**, and templates sent to be
  rendered. Home Assistant only accepts them from an administrator, who can already run commands on the
  server with an automation. An administrator token that leaks gives that right too: keep it secret.
- **Templates of the mobile apps.** Anyone who knows the webhook address of a phone, 64 random
  characters, can have one rendered. Home Assistant asks for nothing else.
- **Repairs, and the passwords of the cloud account and of a backup.** The rest of these requests stays
  checked, except for repairs.
- **Parts of actions, events, states and webhooks**: a numeric address, a few whole numbers, and a file
  name written with brackets to hide it, such as `/[b]in/id`. In an action, also eight rules on shell
  commands, PHP and SQL in `message`, system paths in `file` and `filename`, templates in `filename` and
  `payload`, and the SQL rules on the query of `sql.query`.
- **Two rules on the answers** that explain an error, and all of them on the logs, which Home Assistant
  only gives to an administrator.
- **An apostrophe in the file name of a picture.** Home Assistant stores the picture under a random name.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

The interface sends almost everything else over its WebSocket, which ModSecurity never reads, with or
without this template.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and the
ids of the rules that matched. A `413` is the size limit, a `429` the rate or connection limit.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/server-http/home-assistant_uploads.conf`](configs/server-http/home-assistant_uploads.conf):
  sends uploads, and nothing else, to the entry without ModSecurity, and sets the upload buffer and
  `send_timeout`.
- [`configs/modsec-crs/home-assistant_false_positives.conf`](configs/modsec-crs/home-assistant_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode), in front
of Home Assistant Container 2026.12.3, on Docker 26.1 with Docker Compose 2.26, with its limits and
bans on. What failed was compared with Home Assistant called directly over HTTPS.

The rows marked "WAF only" were measured on BunkerWeb alone, in front of a server that answers everything,
to judge many values of each field.

| Scenario                                                                                                                                                                                  | Result through the template                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The 297 web and API addresses found in the source code, each called at least once                                                                                                         | 246 gave a normal answer. 50 gave the same error as without BunkerWeb (no device, no account, other port), and the WAF refuses raw audio: see [known limits](#known-limits) |
| Interface used in Chromium: dashboards, automations, scripts, scenes, areas, people, energy, lists, calendar, helpers, integrations, repairs, backups, network, logs, tools, voice, media | Every HTTP request expected from these actions was sent. One was refused: an event with the text "l'été ; portail n°2 ouvert"                                               |
| Map moved and zoomed, list of integrations scrolled: up to 288 requests in one second                                                                                                     | No request refused                                                                                                                                                          |
| 48,532 requests: every field of the actions, forms and webhooks, with usual, empty, long, accented and listed values (WAF only)                                                           | 0.8 % refused, against 11.3 % without the template: see [known limits](#known-limits)                                                                                       |
| 184 answers that hold an error, a log or free text (WAF only)                                                                                                                             | None cut, against 141 without the template                                                                                                                                  |
| Sign-in, wrong password, two-factor code, sign-out, 10 old tabs opened again after their session ended                                                                                    | No ban                                                                                                                                                                      |
| 5 browsers with an empty cache opening three pages each at once                                                                                                                           | All open in 29 s, no request refused                                                                                                                                        |
| WebSocket, `/api/stream` and MCP events, quiet for 11 minutes                                                                                                                             | Still open                                                                                                                                                                  |
| 1.1 GB backup uploaded and downloaded with a 20 second pause, HTTP/1.1 and HTTP/2                                                                                                         | Complete, same checksum                                                                                                                                                     |
| New Home Assistant restored from that backup at its first start, in Chromium                                                                                                              | Complete, sign-in with the restored account                                                                                                                                 |
| 336 raw requests that try to reach the upload entry with something else (other methods, encoded or doubled slashes, `..`, letter case)                                                    | None gets past the WAF                                                                                                                                                      |
| Sign-in limits, with 9 spellings of the address                                                                                                                                           | 60 pages and 10 tries, whatever the spelling                                                                                                                                |
| Automations, scripts, scenes, webhooks, phones and an account named `ansible` or `docker-1`                                                                                               | None refused, through the API and in Chromium                                                                                                                               |
| 2,000 requests with such a name in each field and part of an address, on the CRS alone                                                                                                    | 29 refused, in addresses with encoded characters. Without these rules, 1,809                                                                                                |

These scenarios ran on the version before, and were not run again: the last change added `PATCH` and
rules `9889101`, `9889102`, `9889132` to `9889135`, `9889141` and `9889151`, and extended `9889110`,
`9889130` and `9889150`.

| Scenario                                                                                                                       | Result through the template                                             |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| First start in Chromium: account, home position, analytics                                                                     | Complete                                                                |
| Assist: a typed request, then a spoken one with the microphone and a spoken answer                                             | Accepted                                                                |
| Templates of the mobile apps: the Android form, and iOS complications with up to 72 fields. Then 13 requests that imitate them | All 5 accepted, all 13 imitations refused                               |
| RTSP camera: HLS with 4 viewers for 3 minutes, MJPEG, WebRTC                                                                   | Same as direct, no freeze over 2 seconds                                |
| Home Assistant restarted with 8 tabs open. A browser frozen for 11 minutes, as on a sleeping laptop                            | Every tab back, no ban                                                  |
| Upload entry: a banned address, 90 uploads at once, 65 slow uploads open together, methods that are not allowed                | `403`, `429` past 20 per second, `429` past the connection limit, `405` |
| 1,311 automations, scripts, scenes and templates of the Home Assistant documentation                                           | None blocked                                                            |
| 8,000 random passwords, at sign-in and in integration forms                                                                    | None blocked                                                            |
| 4,000 French and 4,000 English sentences as notifications                                                                      | 1 and 5 blocked, such as "Power (W) exceeds ..."                        |

<details>
<summary>Attack requests sent through the template</summary>

53 typical payloads (SQL injection, XSS, file access, command and template injection, and others) were
sent to 164 fields, on BunkerWeb alone and with the rate limits and bans off, so that each request was
judged by the CRS alone. The CRS blocks 97.1 % of them without the template and 84.8 % with it. All the
difference comes from the fields below.

| Place                                                                                                                                 | Blocked, out of 53                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Fields without an exception                                                                                                           | 51, as without the template: `` `id` `` and an address written `0x7f000001` pass           |
| Fields of actions, events, states and webhooks                                                                                        | 48. The others are file names in brackets, such as `/[b]in/id`, and a numeric IPv6 address |
| `message` of an action                                                                                                                | 44                                                                                         |
| `query` of `sql.query`                                                                                                                | 37: the integration runs SQL queries                                                       |
| Name of a file in the media browser                                                                                                   | 32, against 36 without the template                                                        |
| Passwords, content of automations, scripts and scenes, integration and repair forms, rendered templates, templates of the mobile apps | None or almost none: these fields are not checked (see [WAF exceptions](#waf-exceptions))  |
| Any part of an upload                                                                                                                 | None: uploads do not go through the WAF (see [Uploads](#uploads))                          |

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/home-assistant/template.json
pre-commit run --all-files
npx -y prettier@3 --check templates/home-assistant/README.md
```

`nginx -t` also passes in the BunkerWeb container with the template imported. `crs-linter` ran on a copy
of `home-assistant_false_positives.conf`, with empty tag and exclusion lists (`tags`, `excl`):

```bash
crs-linter -v 4.30.0 -t tags -f excl -E excl -T tests -d . -r rules/home-assistant_false_positives.conf
```

It reports the missing `ver` action, tags and tests, which do not apply to templates, and one unused
variable: it does not see that `&TX:home_assistant_expression` reads it.

## Known limits

- **Home Assistant OS and its apps** (formerly add-ons) were not tested. Their addresses were only called
  with a simulated Supervisor that gives fixed answers. App pages (`/api/hassio_ingress/`) carry the
  traffic of any application, so expect refusals. The default port of Home Assistant OS is also 80, not 8123.
- **JSON without its type.** Devices and scripts must send `Content-Type: application/json`, as the Home
  Assistant documentation asks. Without it, or with `text/plain`, they get a `403` (`920420`, `920640`),
  even if Home Assistant accepted them directly. Ten within a minute ban their address, which may be the
  one of your whole home.
- **JSON over 128 KiB** gets a `400` (`9800200`): a very long automation, a large sensor attribute, or a
  picture encoded in a webhook. Raise `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` if you need it.
- **Raw audio sent to `/api/stt/`** is blocked (`920420`). Assist in the browser and in the apps uses the
  WebSocket instead.
- **States that hold an error message** of a program, such as a MySQL or Java error, cut the
  connection when a client reads them through the API: the CRS takes them for a leak. This does not
  affect the interface.
- **Free text sent through the API**, such as a shopping list item, a sentence to speak, a question to
  Assist, an event or a state: about 1 long English sentence in 150 is refused, such as "No devices
  found; make sure ...". So is an amount written "5 $ (about 4 €)", and code or a system path in an
  event, a state or a webhook. The interface sends these texts over its WebSocket.
- **Media files named like a database or a log** (`.db`, `.log`, `config.ini.jpg`) cannot be opened from
  the media browser (`920440`, `930130`).
- **WebRTC cameras** send their video straight from Home Assistant to the browser, not through BunkerWeb.
  From outside your network, the player uses HLS.
- **Not tested**: the published mobile apps (their requests were rebuilt from their source code), a real
  Home Assistant Cloud account, Google Assistant and Alexa accounts, a real Google Cast device, and the
  integrations that need a device or an account. For those, requests with the shape found in their source
  code were sent, and BunkerWeb let them through.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

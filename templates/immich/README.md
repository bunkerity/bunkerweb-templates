<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/immich.svg" alt="Immich logo" width="96" height="96" />
</p>

<h1 align="center">Immich</h1>

<p align="center">Photo and video library template with upload-aware WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Immich-4.0.1-248651?labelColor=1d6f93&style=flat" alt="Immich 4.0.1" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-immich-for-the-proxy">Configure Immich</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

Immich receives large videos, serves hundreds of thumbnails per screen and stores free text: file
names, captions, album names, comments. With BunkerWeb's defaults the web client cannot stay signed
in, large uploads fail, and two devices that open Immich together get their address banned for a
day. This template sets what the web client, the mobile app and the CLI need, and keeps the OWASP
CRS in blocking mode.

## At a glance

| Fact        | Value                                        |
| ----------- | -------------------------------------------- |
| Template id | `immich`                                     |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Immich v4.0.1 |
| Requires    | `BunkerWeb >= 1.6.18`                        |
| Configs     | 2 (server-http, modsec-crs)                  |
| Rule ids    | `9888000` to `9888999`                       |
| Upstream    | `http://immich-server:2283`                  |

## Prerequisites

- Immich v4 running from the
  [official Docker Compose file](https://docs.immich.app/install/docker-compose), with BunkerWeb on
  a Docker network that reaches the `immich-server` container.
- A running BunkerWeb with its web UI, 1.6.18 or later: earlier versions give another number to the
  rule that refuses long lists, and their Easy mode does not keep Let's Encrypt turned off. Before
  1.6.17, the rewrite that keeps edits and deletions behind the WAF would also skip the bans, the
  rate limits and ModSecurity. Prefer 1.6.20, the only version tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation
  and the setup wizard.
- A hostname of its own, such as `photos.example.com`, on the standard port 443. Immich does not
  support a sub-path.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate. For
  a private one, a certificate and its key that your devices trust.

## Configure Immich for the proxy

- Do not publish port 2283 on every interface, as the official Compose file does: a client that
  reaches it skips BunkerWeb. Remove the `ports` entry, or bind it to `127.0.0.1`.
- Immich trusts a proxy with a private address. If BunkerWeb reaches it from a public address, set
  `IMMICH_TRUSTED_PROXIES` to that address so Immich sees the address of the client.
- In the mobile app, use the public address (`https://photos.example.com`) as the server URL.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload `configs/server-http/immich_uploads.conf` and
   `configs/modsec-crs/immich_false_positives.conf` when the **Missing Custom Configs** dialog lists
   them.
2. Create a service in **Easy** mode and pick **Immich** in the **Templates** dropdown. Replace
   `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off, turn on
   `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If your Immich container has another name, replace `http://immich-server:2283` **twice, with the
   same address**: `REVERSE_PROXY_HOST` in step 2 for the site, and `REVERSE_PROXY_HOST_1` in step 3
   for the uploads. With only the first one changed, the site works but every upload fails.
4. In step 3, lower `REVERSE_PROXY_MAX_CLIENT_SIZE_1` if you want to limit the size of a video. The
   same limit applies to a database backup.
5. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   public hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Immich as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and errors

- `REVERSE_PROXY_WS` is `yes`. Each open tab keeps two WebSocket connections. Without it they are
  refused with a `400`, retried, and the address is banned within seconds.
- `REVERSE_PROXY_READ_TIMEOUT` and `REVERSE_PROXY_SEND_TIMEOUT` are `600s`, the values of the
  [Immich reverse proxy guide](https://docs.immich.app/administration/reverse-proxy): how long
  BunkerWeb waits for Immich. `send_timeout`, how long it waits for a client that stops reading, has
  the same value in `configs/server-http/immich_uploads.conf`. With BunkerWeb's 10 seconds, a download
  paused for 20 seconds was cut.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. A shared link with a password answers `401` with a JSON
  body that tells the page to ask for it. BunkerWeb's error page would replace that body, and the
  visitor would never see the password field.
- `ALLOWED_METHODS` adds `PUT`, `PATCH` and `DELETE`, which the API uses to edit and delete.

### Uploads

ModSecurity loads the whole body of a request into memory before it checks it, whatever its limits
say. A 1.1 GB video took 1.9 GB of memory, a 2.4 GB one 3.6 GB, even when the sender had no account.
So photos and videos have their own reverse proxy entry, the settings that end in `_1`:

- `REVERSE_PROXY_URL_1` matches two addresses and nothing else: `/api/assets`, where the web client,
  the mobile app and the CLI send files, and `/api/admin/database-backups/upload`, where an
  administrator restores a database backup.
- `REVERSE_PROXY_MODSECURITY_1` is `no`: ModSecurity does not run on these uploads.
- `REVERSE_PROXY_REQUEST_BUFFERING_1` is `no`: BunkerWeb passes the file on while it arrives. Immich
  checks the account before it reads the file: in the test, an upload without an account stopped after
  1 or 2 MB.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_1` is `50000m`, the value of the Immich guide. The rest of the site
  keeps BunkerWeb's default of `10m`.
- `CLIENT_BODY_TIMEOUT` is `60s`, NGINX's own default: how long an upload may stand still. With
  BunkerWeb's 10 seconds, an upload was refused when the client lost its network for 20 seconds.

| Upload                       | Extra memory in BunkerWeb | Temporary disk space | Same upload with ModSecurity on |
| ---------------------------- | ------------------------- | -------------------- | ------------------------------- |
| 1.1 GB                       | 5 MB                      | none                 | 1.9 GB, 1.1 GB on disk          |
| 2.4 GB                       | 4 MB                      | none                 | 3.6 GB, 2.4 GB on disk          |
| 9 GB, on a server with 8 GB  | 1 MB                      | none                 | not tested                      |
| 3 of 2.4 GB at the same time | 6 MB                      | none                 | not tested                      |
| 1.1 GB without an account    | 3 MB, refused in 25 ms    | none                 | 1.9 GB, refused at the end      |

> [!WARNING]
> The WAF reads nothing of an upload: not the file, its name or its form fields, nor the address, the
> headers and the cookies of that request.

What still protects the upload addresses: Immich accepts a file only from a signed-in user, an API key
or a shared link that allows uploads, and a backup only from an administrator. BunkerWeb still applies
the bans, the lists of refused addresses, the rate and connection limits and the allowed methods.

Immich writes photos and videos to disk as they arrive, but loads a **database backup** into its own
memory: a 1 GB backup took 1.9 GB more. Copy a larger one into the `backups` folder of your upload
location instead, as the
[Immich backup guide](https://docs.immich.app/administration/backup-and-restore) describes.

`/api/assets` also edits (`PATCH`) and deletes (`DELETE`) photos.
`configs/server-http/immich_uploads.conf` keeps them behind the WAF: only a `POST` whose address is
written exactly like one of the two above reaches the upload entry. Any other request gets a trailing
slash and goes to the main entry, with ModSecurity. **Do not delete that file** while
`REVERSE_PROXY_MODSECURITY_1` is `no`.

The same file sets `client_body_buffer_size` to `1024k`, as the Immich guide does. Over HTTP/2 a
client may only have that much on its way: with 50 ms of latency, an upload ran at 17 MB/s with it and
at 1.2 MB/s without it. It costs about 1 MB of memory for each large body being sent, on every route.

`HTTP3` is `no` for the same reason: over HTTP/3 the same upload stayed at 1 MB/s, and NGINX takes that
window from its default server, not from this service. Browsers use HTTP/2 instead.

### Rates, connections and bans

BunkerWeb counts requests per client address and exact path. Devices behind one internet connection
share an address.

- `LIMIT_REQ_RATE` is `20r/s`. An arrow key held down in the viewer asks for `/api/faces` about ten
  times per second.
- `LIMIT_REQ_RATE_1` is `300r/s` on `/api/timeline/bucket` and `/api/assets`. Dragging the timeline
  scrubber across 20 years of photos makes about 125 requests per second, and the CLI with 15
  parallel uploads of small files about 80.
- `LIMIT_REQ_RATE_2` is `60r/h` on sign-in and on the password of a shared link, each counted on its
  own. Immich has no such limit. This one leaves a password guesser about 1,400 tries per day and
  address. Correct passwords count too. After 60 tries, the address gets a `429` until the oldest
  ones are an hour old, and it is banned if it insists (ten `429` within a minute). The rest of the
  site keeps working before the ban. Raise the value if more than 60 people sign in or open a
  protected link from the same address within an hour, for example guests on the Wi-Fi of a wedding.
- `BLACKLIST_URI` refuses every other spelling of those two addresses, such as `/api/Auth/login` or
  `/api/auth/login/`, with a `403` that counts for the bans. Immich ignores upper case and a trailing
  slash, but BunkerWeb matches and counts each spelling on its own: without this setting, 250 wrong
  passwords in 48 seconds went past the limit. The apps only use the normal spelling. This value
  replaces a `BLACKLIST_URI` that you set for all services: add your own patterns to the same field,
  separated by a space.
- `LIMIT_CONN_MAX_HTTP2` is `400`. The first page load runs about 100 requests at once, so two
  devices that open Immich together already pass the default of 100. In the test, 400 was enough for
  five browsers. BunkerWeb counts the requests of an address over all its services: one that keeps the
  default of 100 may answer `429` while the same address loads Immich.
- `LIMIT_CONN_MAX_HTTP1` is `50`. WebSocket connections count here, two per tab: with the default of
  10, some of the connections of seven tabs were refused.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out two codes that Immich sends in normal use, because ten of them
  within a minute ban the address for a day:
  - `401`: when a session has ended, each tab that opens again gets six of them before it shows the
    sign-in page. With the default list, two old tabs were enough for a ban.
  - `404`: Immich answers it for a thumbnail it has not generated yet, so looking at a new import was
    enough for a ban.

  **Cost:** a scanner that only collects `401` or `404` answers is no longer banned. Neither is an
  address that tries wrong passwords, which also answer `401`: `LIMIT_REQ_RATE_2` and `BLACKLIST_URI`
  slow it down instead. Requests that the CRS refuses still count, and so do wrong PIN codes on the
  locked folder, which answer `400`.

### Cookies and browser features

- `COOKIE_FLAGS_1` keeps `Secure` and `SameSite=Lax` on `immich_is_authenticated` but leaves
  `HttpOnly` off: the web client reads this cookie to know that you are signed in. It only holds
  `true`. The session token, `immich_access_token`, stays `HttpOnly`.
- `PERMISSIONS_POLICY` is BunkerWeb's default list with six features allowed for Immich:

| Feature                                                        | Used for                                                                     |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `media-playback-while-not-visible`                             | Video playback in Chromium: without it the spinner stays and slideshows stop |
| `fullscreen`                                                   | Full screen in the viewer and in slideshows                                  |
| `publickey-credentials-create` and `publickey-credentials-get` | Adding a passkey and signing in with it                                      |
| `geolocation`                                                  | The "my position" button of the map                                          |
| `screen-wake-lock`                                             | Keeping the screen on during uploads                                         |

- `REFERRER_POLICY` is `strict-origin`. By default, the browser repeats the whole address of the page in
  the `Referer` header of every image and API call. On a folder or a search called
  `Photos d'été (2023)`, the CRS then refused the thumbnails, and ten refusals ban the address.

Immich sends its own Content Security Policy and BunkerWeb keeps it, so the template sets none.

## WAF exceptions

`configs/modsec-crs/immich_false_positives.conf` holds every exception. Each one names the CRS rules it
turns off, the paths and the methods, and the fields when there are only a few. Only the three
about the names of commands apply to every path. Every other CRS rule still checks these requests.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working.

| Rules                                        | What was blocked                                                                                                                                                                                                                                              |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `9888100`                                    | The duplicate check when one file name looks like an attack: the CLI then reported that everything was already uploaded and sent nothing                                                                                                                      |
| `9888101`, `9888102`                         | Lists over 128 KiB (`9800200`): more than about 1,300 files in a duplicate check, or 3,300 photos added to an album, downloaded or deleted at once                                                                                                            |
| `9888103`                                    | The mobile app confirming what it synchronised, once an account had been deleted (`932260`)                                                                                                                                                                   |
| `9888110` to `9888115`, `9888118`, `9888119` | Names such as `Photos d'été (2023)` for an album, a person, a tag, an account, an API key, a passkey, an automation or a backup plan (`942100`), captions such as "as seen from the street" (`942360`) or "people watch a man" (`932230`, `932235`, `932250`) |
| `9888116`                                    | An address such as `http://192.168.1.20/` in a description, a comment, an automation or the settings (`931100`)                                                                                                                                               |
| `9888117`                                    | Exclusion patterns of an external library or a backup, such as `**/.DS_Store` (`930120`) or `**/*.{tif,psd}` (`932280`)                                                                                                                                       |
| `9888120`, `9888121`                         | Brackets after a slash (`932130`): a tag or an album called `Trips/[2023] Nice`, the folder `/photos/[2023]`, a storage template, a server with an IPv6 address                                                                                               |
| `9888122`                                    | Sizes of exactly 2 or 4 GiB (`942220`). Immich proposes 4 GiB for downloaded archives, so any download of several photos was refused                                                                                                                          |
| `9888123`, `9888124`                         | Database backups, because their name ends in `.sql.gz` (`930120`, `930130`): download, deletion and restoration                                                                                                                                               |
| `9888130`                                    | About 1 random password in 60, at sign-in, sign-up, password change, on user accounts, shared links and when a password confirms a PIN change                                                                                                                 |
| `9888131`, `9888132`, `9888134`              | Administration settings and their test buttons: local service addresses, custom CSS, e-mail templates and secrets                                                                                                                                             |
| `9888133`                                    | The return from a sign-in provider that runs on a numeric address (`931100`)                                                                                                                                                                                  |
| `9888140`                                    | The error message of Immich when the sign-in provider does not answer (`956100`): the connection was cut instead                                                                                                                                              |
| `9888200`                                    | Names such as `ansible` or `docker-compose` in the address of a shared link (`932260`)                                                                                                                                                                        |
| `9888210`, `9888211`                         | The same names for an album, a tag, a person, a library or an account                                                                                                                                                                                         |

**Text exceptions depend on the text.** Rules `9888110`, `9888111`, `9888118`, `9888119` and `9888120`
first look for the signs of an attack in the whole request: operators, comments, separators, SQL verbs,
pipes, substitutions. When one is there, the matching exceptions do not apply and the CRS judges the
request as usual.

**Cost.** Besides uploads (see [Uploads](#uploads)), the CRS no longer checks:

- **Passwords and administration secrets.** Immich hashes the passwords of accounts. It keeps those of
  shared links as they are and shows them to the owner of the link. Only administrators can change the
  secrets.
- **File names and checksums in the duplicate check.** Immich only sends the names back to the client.
- **Local addresses in the settings and in automations.** An administrator can make Immich call any
  address of your network. In an automation, any user can do so, except for the usual forms of
  loopback and cloud metadata addresses, which stay refused.
- **SQL in the texts of the administrator**: the message of the sign-in page and the e-mail templates.
  Immich only displays or sends them.
- **System folders among the import paths of a library or a backup** (`930120`): an administrator
  chooses these folders.
- **File names written with brackets**, a way to hide a path from a filter, in the requests of rule
  `9888121`. Immich never gives these texts to a shell.
- **Long lists.** Rules `9888101` and `9888102` turn off the check that refuses a body ModSecurity cannot
  read, because it passes 128 KiB or is malformed. These routes take UUIDs, a few numbers and switches,
  the names of the duplicate check and the name of a downloaded archive. On every other route, such a
  body gets a `400`.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and the
ids of the rules that matched, and a `400` on a long or malformed body shows `9800200`. A `403` on a
sign-in address written another way comes from `BLACKLIST_URI`. A `413` is the size limit, a `429` the
rate or connection limit.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/server-http/immich_uploads.conf`](configs/server-http/immich_uploads.conf): keeps every
  request that is not an upload behind ModSecurity, and sets the upload buffer and `send_timeout`.
- [`configs/modsec-crs/immich_false_positives.conf`](configs/modsec-crs/immich_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode), in front
of Immich v4.0.1 with its machine learning service, on Docker 26.1 with Docker Compose 2.26. There
were two kinds of tests:

- **On the real service**, with the limits and bans on: every web page and API address of Immich, each
  screen in Chromium, the requests of the mobile app, maintenance mode and a database restore. What
  failed was compared with the same request sent directly to Immich.
- **On the CRS alone**, with the limits and bans off and in front of a server that accepts everything:
  12,872 requests that give every field its usual, longest, accented and extreme values.

The mail server, the Apprise server, the sign-in provider and the passkey device were simulated, and
the licence addresses ran in the test mode of Immich.

| Scenario                                                                                                                                                    | Result through the template                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The 503 web and API addresses of Immich, on the real service                                                                                                | 475 succeed, 23 fail in the same way as direct, 5 stay blocked (see [Known limits](#known-limits))                                                        |
| 87 pages in Chromium: 879 buttons and menus, 213 dialogs filled in and sent                                                                                 | No request refused by BunkerWeb                                                                                                                           |
| Photos and an album downloaded as an archive in Chromium, by the owner and through a shared link                                                            | All received                                                                                                                                              |
| The 19 sections of the system settings, changed and saved in Chromium                                                                                       | 18 saved; Immich refuses e-mail turned on without a mail server                                                                                           |
| 12,872 requests with ordinary and extreme values, on the CRS alone                                                                                          | 310 refused: text that looks like SQL, numbers such as `2147483648`, bare IP addresses in the sign-in provider fields, and the addresses of the row above |
| Web client in Chromium: sign-in, timeline, viewer, video, map, albums, search, settings, shared links with and without a password                           | Same as direct                                                                                                                                            |
| Passkey: added in the account settings, then 25 sign-ins (virtual authenticator)                                                                            | 25 of 25                                                                                                                                                  |
| 5 browsers with an empty cache opening the timeline at once, then 8 open tabs                                                                               | No request refused, all 16 WebSocket connections open                                                                                                     |
| A session ended from another device, then four old tabs opened again                                                                                        | Sign-in page, no ban                                                                                                                                      |
| 60 wrong passwords, then more                                                                                                                               | `401` 60 times, then `429`; the other pages still open, then a ban when the address insists                                                               |
| 7 other spellings of the two sign-in addresses (upper case, trailing or doubled slash, encoded letter), HTTP/1.1 and HTTP/2                                 | All `403`, then a ban                                                                                                                                     |
| Dragging the scrubber across 20 years, then 125 timeline requests per second for 4 seconds                                                                  | No request refused                                                                                                                                        |
| Official CLI: 14 files with difficult names, then 4,000 files with `-c 15`                                                                                  | All uploaded                                                                                                                                              |
| Mobile upload requests, built with the Dart `http` library of the app                                                                                       | All accepted                                                                                                                                              |
| Uploads of 1.1, 2.4 and 9 GB, then 3 of 2.4 GB at once                                                                                                      | All `201`                                                                                                                                                 |
| 116 raw requests that try to reach the upload entry with something else (other methods, encoded or doubled slashes, `..`, letter case), HTTP/1.1 and HTTP/2 | None gets past the WAF                                                                                                                                    |
| Database backups of 5 and 60 MB, 40 profile images                                                                                                          | All accepted                                                                                                                                              |
| A download and an upload that stand still for 20 seconds, HTTP/1.1 and HTTP/2                                                                               | Both complete                                                                                                                                             |
| Lists of 25,000 photo identifiers and of 5,000 file names, download of 4,000 photos in one archive, deletion of 3,900 photos                                | Accepted                                                                                                                                                  |
| 36,000 real photo captions (English, French, German) as descriptions                                                                                        | None blocked                                                                                                                                              |
| 448 French album names and 3,000 random passwords                                                                                                           | None blocked                                                                                                                                              |
| Albums, tags, people, libraries, accounts and shared links named `ansible` or `docker-1`                                                                    | None refused, through the API and in Chromium                                                                                                             |
| 1,950 requests with such a name in each field and part of an address, on the CRS alone                                                                      | 12 refused, in addresses with an accent or a space. Without these rules, 1,880                                                                            |

<details>
<summary>Attack requests sent through the template</summary>

Each request was judged by the CRS alone: rate limits and bans off, in front of a server that accepts
everything.

53 payloads (11 SQL injection, 6 XSS, 6 file access, 11 command injection, 14 shell expressions and
patterns, 5 internal addresses) were sent to the 58 fields and 9 addresses that have exceptions, then
again with another method, to another route, as a form or under another name. Of these 13,250 requests,
12,042 were blocked. The others are:

| Not blocked                                                                                                     | Requests |
| --------------------------------------------------------------------------------------------------------------- | -------- |
| Any payload in the passwords of the e-mail and Apprise settings: these fields are not checked                   | 318      |
| Two file names written with brackets (rule `9888121`)                                                           | 366      |
| A bare `` `id` `` and an unusual spelling of a loopback address, which no active CRS rule looks for             | 488      |
| Loopback and metadata addresses in the machine learning, sign-in provider and Apprise addresses of the settings | 24       |
| SQL in the message of the sign-in page                                                                          | 12       |

39 typical payloads were also sent to each place below.

| Place                                                                   | Blocked                                                                    |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Custom CSS (administrators)                                             | 35 of 39, against 38 without the template                                  |
| Bulk edit and deletion on `/api/assets`: 8 fields and query strings     | 38 of 39 in each, as without the template                                  |
| 8 places on other routes, headers and cookies included                  | Same as without the template                                               |
| Attack placed after 200 KB or 2.2 MB of padding, outside the long lists | All refused with a `400`                                                   |
| Password and name in the duplicate check                                | None: these fields are not checked (see [WAF exceptions](#waf-exceptions)) |
| Any part of an upload                                                   | None: uploads do not go through the WAF (see [Uploads](#uploads))          |

</details>

With the limits and bans on, the web client, CLI and mobile scenarios ran without a `429` or a ban,
and repeated attack requests got their address banned within a few seconds.

These checks pass, run from the root of the repository:

```bash
jq . templates/immich/template.json
pre-commit run --all-files
```

`nginx -t` also passes in the BunkerWeb container with the template imported. `crs-linter` ran on a copy
of `immich_false_positives.conf`, with empty tag and exclusion lists (`tags`, `excl`):

```bash
crs-linter -v 4.30.0 -t tags -f excl -E excl -T tests -d . -r rules/immich_false_positives.conf
```

It reports only the missing `ver` action, tags and tests, which do not apply to templates, and three
variables as unused that later rules read.

## Known limits

- **Text that stays blocked** (`403`): HTML with an image tag, complete SQL queries, shell command
  lines, `../`, `/etc/hosts`, and a semicolon followed by an SQL verb, as in "beach day; select the
  best". Immich shows a generic error and does not save the text. Ten such refusals within a minute ban
  the address for a day: lift the ban on the **Bans** page.
- **An automation that calls the same host** (`http://localhost`, `http://127.0.0.1`) or a cloud metadata
  address is refused by rule `934110`, because any user can create one. Give the address of the service
  on your network instead.
- **A public port other than 443.** Immich compares the address of the page with the `Host` header, from
  which BunkerWeb drops the port. Set `REVERSE_PROXY_CUSTOM_HOST` to the name and port. Not tested.
- **Editing more than about 3,300 photos at once** (date, description, archive) gets a `400`. Select
  fewer photos, or raise `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` a little: the CRS reads long lists
  slowly.
- **The resumable upload API** (`/api/uploads`, marked alpha) is blocked by rule `920420`. Immich
  4.0.1 does not use it in the web client, the mobile app or the CLI.
- **The polling fallback of the WebSocket** (`POST /api/socket.io`) is blocked by the same rule. The web
  client and the mobile app connect with a WebSocket only.
- **A tool that sends its API key in the address** (`?apiKey=`) can get a `403` on the duplicate check
  when a file name holds an apostrophe. Send the key in the `x-api-key` header, as the official CLI does.
- **Not tested**: the published mobile app (its upload requests were reproduced with the same Dart
  HTTP library), sign-in with a real OAuth provider, the FUTO backup addresses that need a
  FUTO account (they were called, and answer with the same error as direct), and hardware transcoding.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

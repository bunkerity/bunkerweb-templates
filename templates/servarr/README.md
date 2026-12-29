<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/servarr-light.svg">
    <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/servarr.svg" alt="Servarr logo" width="96" height="96" />
  </picture>
</p>

<h1 align="center">Servarr</h1>

<p align="center">Sonarr, Radarr, Lidarr and Prowlarr template with title, API and sign-in tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Sonarr-4.0.20.3014-248651?labelColor=1d6f93&style=flat" alt="Sonarr 4.0.20.3014" />
  <img src="https://img.shields.io/badge/Radarr-7.1.2.11103-248651?labelColor=1d6f93&style=flat" alt="Radarr 7.1.2.11103" />
  <img src="https://img.shields.io/badge/Lidarr-3.1.6.5079-248651?labelColor=1d6f93&style=flat" alt="Lidarr 3.1.6.5079" />
  <img src="https://img.shields.io/badge/Prowlarr-3.2.1.5871-248651?labelColor=1d6f93&style=flat" alt="Prowlarr 3.2.1.5871" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-the-applications-for-the-proxy">Configure the applications</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, the first start of these applications cannot be finished, nothing can be saved or
deleted, titles such as `What If (2022)` cannot be searched, and most forms for indexers and applications are
refused. This template sets what the web interfaces, their API clients and Prowlarr need, and keeps the
OWASP CRS in blocking mode.

Create **one BunkerWeb service per application**, all four with this same template.

## At a glance

| Fact        | Value                                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| Template id | `servarr`                                                                                                     |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Sonarr 4.0.20.3014, Radarr 7.1.2.11103, Lidarr 3.1.6.5079, Prowlarr 3.2.1.5871 |
| Requires    | `BunkerWeb >= 1.6.18`                                                                                         |
| Configs     | 2 (server-http, modsec-crs)                                                                                   |
| Rule ids    | `9892000` to `9892999`                                                                                        |
| Upstream    | `http://sonarr:8989`                                                                                          |

| Application | Upstream to enter      | API       |
| ----------- | ---------------------- | --------- |
| Sonarr      | `http://sonarr:8989`   | `/api/v3` |
| Radarr      | `http://radarr:7878`   | `/api/v3` |
| Lidarr      | `http://lidarr:8686`   | `/api/v1` |
| Prowlarr    | `http://prowlarr:9696` | `/api/v1` |

## Prerequisites

- One or more of the four applications, in containers named `sonarr`, `radarr`, `lidarr` and `prowlarr` on
  a Docker network that BunkerWeb shares. They publish no official image: the tests used the ones of
  LinuxServer (`lscr.io/linuxserver/<name>`).
- A running BunkerWeb with its web UI, 1.6.18 or later. Prefer 1.6.20, the only version tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation and the
  setup wizard.
- A hostname for each application, such as `sonarr.example.com`.
- For public hostnames, port 80 open to the Internet, so Let's Encrypt can issue the certificates. For
  private ones, a certificate and its key that your devices **and the other applications** trust.

## Configure the applications for the proxy

> [!IMPORTANT]
> Finish the first start of each application before you open its hostname to the Internet. Until a
> user name and a password are set, anyone who opens the page can set them, and read the API key.

Do this in each application. Turn on **Show Advanced** to see every field.

1. Under **Settings > General > Security**, keep **Authentication** on `Forms (Login Page)` and
   **Authentication Required** on `Enabled`.
2. In **Trusted Networks**, enter the Docker network that BunkerWeb uses to reach the applications, for
   example `172.18.0.0/16`, and nothing wider. This command prints it:

   ```bash
   docker network inspect <network> --format '{{(index .IPAM.Config 0).Subnet}}'
   ```

3. In **Allowed Hosts**, enter the hostname of the service, and the name of the container if other
   applications use it, for example `sonarr.example.com,sonarr`. The application answers `400` to any other
   name.
4. Save, then restart the application: it reads both lists when it starts.

The same settings as environment variables, here for Sonarr. Replace `SONARR` with the name of the other
applications:

```yaml
environment:
  SONARR__SERVER__TRUSTEDNETWORKS: "172.18.0.0/16"
  SONARR__SERVER__ALLOWEDHOSTS: "sonarr.example.com,sonarr"
```

**Trusted Networks** is recent: Sonarr 4.0.20.3014, Radarr 6.4.3, Lidarr 3.1.5 and Prowlarr 2.6.3 are the first
releases that have it. In `config.xml` it is `<TrustedNetworks>`. While it is empty, the application ignores
the headers of BunkerWeb: it takes every request for plain HTTP.

### Disabled for Local Addresses

**Authentication Required** has a second value, `Disabled for Local Addresses`, which lets private addresses in
without a password. 52 ways to pass for one were tried through BunkerWeb on the four applications, with forged
`X-Forwarded-For`, `X-Real-IP`, `Forwarded`, `CF-Connecting-IP` and `True-Client-IP` headers among them:

| Trusted Networks         | Visitor with a public address | Visitor with a private address                       |
| ------------------------ | ----------------------------- | ---------------------------------------------------- |
| Empty                    | Password asked, always        | Password asked, always                               |
| The network of BunkerWeb | Password asked, always        | Gets in without a password, which the setting allows |
| All of `10.0.0.0/8`      | Password asked, always        | Gets in without a password                           |

> [!WARNING]
> This holds only while BunkerWeb sees the real address of its visitors. Behind Docker Desktop, a tunnel or
> another proxy, it may see a private one for everybody: **the whole Internet then gets in without a
> password.** Keep `Enabled` unless the log of BunkerWeb shows public addresses.

### URL Base

A hostname of its own for each application is the simplest. The template also covers **URL Base**
(such as `/sonarr`, under **Settings > General > Host**) with the service still on `/`: write it in
lower case, or you cannot reach the sign-in page. Several applications under one hostname, each on
its own path, need one service with several `REVERSE_PROXY_URL_*` entries: this template does not
set that up.

### Locked out

| What you see                                            | Who refuses     | What to do                                                                                                                                    |
| ------------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| BunkerWeb's `403` page for every address of the service | BunkerWeb       | Remove the ban on the **Bans** page of the web UI, or with `docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>` |
| `429` on the sign-in page                               | BunkerWeb       | Wait: the limit is 60 requests per hour and per address                                                                                       |
| `400`, `Invalid Hostname`                               | The application | Add the hostname to **Allowed Hosts**, or remove `<AllowedHosts>` from `config.xml` and restart                                               |
| The sign-in page again after a right password           | The application | Clear the cookies of the hostname. A lost password is reset in `config.xml`, see the [Servarr wiki](https://wiki.servarr.com/)                |

A ban taken with BunkerWeb's defaults, before you installed this template, stays for a day. The
applications never block an address, however many wrong passwords it sends.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload `template.json` in
   **Raw** mode, then upload `configs/server-http/servarr_uploads.conf` and
   `configs/modsec-crs/servarr_false_positives.conf` when the **Missing Custom Configs** dialog lists them.
2. Create a service in **Easy** mode and pick **Servarr** in the **Templates** dropdown. Replace
   `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off, turn on
   `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. For Radarr, Lidarr or Prowlarr, replace `http://sonarr:8989` with the address from
   [At a glance](#at-a-glance) in **two places**: `REVERSE_PROXY_HOST` in step 2 and `REVERSE_PROXY_HOST_1` in
   step 3. Keep `$request_uri` at the end of the second one. With only the first one changed, the interface
   works but restoring a backup goes to the wrong application.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the hostname.
5. Create one more service, from step 2, for each other application.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use the application as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream, methods and errors

- `REVERSE_PROXY_WS` is `yes`. Each open page keeps a WebSocket on `/signalr/messages` for the queue and the
  progress of tasks.
- `ALLOWED_METHODS` adds `PUT` and `DELETE`, which every save and every deletion use. With the default, the
  first start stopped on its first window.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. The applications explain their refusals in the answer, for example
  `Unable to connect to indexer` or `'Port' must be between 1 and 65535`. With BunkerWeb's error pages, the
  forms stayed red without a reason.
- `REVERSE_PROXY_READ_TIMEOUT` is `300s`. A manual search answers only when the slowest indexer has, and Sonarr
  and Radarr ask it several times in a row. With an indexer that took 75 seconds, the default of 60 seconds
  ended in a `504`.

### Restoring a backup

A backup holds the whole database: 3 MB with Sonarr, 7 MB with Radarr and 11 MB with Lidarr on a test library
of a few hundred titles. BunkerWeb stops at 10 MB, and ModSecurity would load the file into memory. The address
that restores an uploaded backup, `/api/v3/system/backup/restore/upload` or its `v1` form, has its own reverse
proxy entry, the settings that end in `_1`:

- `REVERSE_PROXY_URL_1` is the internal name of that entry. Clients cannot use it.
  `configs/server-http/servarr_uploads.conf` sends the uploads there.
- `REVERSE_PROXY_MODSECURITY_1` is `no`.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_1` is `500m`, the limit of Sonarr. The rest of the site keeps BunkerWeb's default
  of `10m`. Radarr and Lidarr accept more, Prowlarr 256 MB.
- `REVERSE_PROXY_REQUEST_BUFFERING_1` is `no`: BunkerWeb passes the file on as it arrives. The applications check
  the session or the API key first, so they refuse a visitor without either **before the file is sent**.
- `CLIENT_BODY_TIMEOUT` is `60s`, NGINX's own default: how long an upload may stand still. The same file sets
  `send_timeout` to 60 seconds, for a download that stands still. With BunkerWeb's defaults, a pause of 10
  seconds ended both.

> [!WARNING]
> The WAF reads nothing of these uploads: not the file, nor the address, the headers and the cookies of that
> request.

### Limits and bans

Without these settings, five browsers behind one address could not open a library: BunkerWeb banned the
address within 40 seconds.

- `LIMIT_REQ_RATE` is `30r/s` for each address and each path.
- `LIMIT_REQ_RATE_2` is `200r/s` for six addresses that are asked many times in a row. Every open page asks
  for the list of tasks and the details of the queue again whenever something changes. Bazarr asks for the
  episodes of each series, and Recyclarr sends each custom format, one after the other at the same address. At
  `30r/s`, a library of 315 series was enough to ban Bazarr.
- `LIMIT_CONN_MAX_HTTP2` and `LIMIT_CONN_MAX_HTTP3` are `800`, `LIMIT_CONN_MAX_HTTP1` is `50`. Each poster of a
  library is a request of its own, and a browser keeps up to 128 of them waiting. Five browsers that scrolled a
  library of films together passed 400.
- `LIMIT_REQ_RATE_1` is `60r/h` on the sign-in page. The applications answer a wrong password with a
  redirect, not with an error, and never block an address: BunkerWeb's defaults let 3,456 passwords
  through per hour. A sign-in counts for two, the page and the form.
- `BLACKLIST_URI` refuses the other ways to write the address of the sign-in page, such as `/Login` or
  `/login/`, and every address under it. The applications accept them, and each one would get its own count.
- `BAD_BEHAVIOR_STATUS_CODES` is `403 405 429 444`. A changed API key makes every open tab answer
  `401`: up to 49 in a minute with six tabs of Radarr. A test that fails answers `400`, and Prowlarr
  causes one for each indexer it sends to an application that refuses it at first. These codes no
  longer count, or whole homes and Prowlarr would be banned for a day.

## WAF exceptions

`configs/modsec-crs/servarr_false_positives.conf` holds every exception. Each one names the
addresses, the method and the fields or rules it covers. Only the three about the names of commands
apply to every address. The CRS still checks the rest. Except for those three, the live updates and the
sign-in, all of them concern addresses that need a session or the API key.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working: many titles and most indexers are refused.

| Rules                | Serves                   | What was blocked                                                                                                                     |
| -------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `9892100`            | All                      | Live updates: with the default, Sonarr's pages never refreshed by themselves (`920420`)                                              |
| `9892110`            | All                      | Some random passwords at sign-in                                                                                                     |
| `9892120`            | All, one field in Radarr | **Settings > General**: passwords, update method, folders, certificate paths, local addresses. The OpenID Connect secret is Radarr's |
| `9892121`            | Not Prowlarr             | **Settings > Media Management**: import script and recycling bin                                                                     |
| `9892130`            | All                      | Forms of indexers, download clients, notifications, import lists, applications and indexer proxies                                   |
| `9892131`            | Not Prowlarr             | Root folder of several import lists changed together                                                                                 |
| `9892132`            | Not Prowlarr             | Buttons that sign in to Plex and other services, with a folder under `~/.config` in the form (`930120`)                              |
| `9892140`            | Not Prowlarr             | Regular expressions of custom formats, automatic tags and release profiles: 7 of the 235 formats of the TRaSH guides for Sonarr      |
| `9892150`            | All                      | Titles, summaries, folders and links, when something is added, saved, grabbed or imported                                            |
| `9892151`            | Not Prowlarr             | The default delay profile, because of its order number (`942220`)                                                                    |
| `9892160`            | All                      | Searches such as `What If (2022)` or `Doctor Sleep`, folder browser, and what the others ask Prowlarr for                            |
| `9892161`            | All                      | The page that adds a title, reloaded with such a search in its address                                                               |
| `9892170`            | Sonarr, Radarr           | Library import: `400` from about 17 series                                                                                           |
| `9892171`            | All                      | Manual import from about 240 files, long forms of some Prowlarr indexers: `400` past 128 KB                                          |
| `9892200`            | All                      | Names such as `ansible` or `docker-compose` in the address of a title (`932260`)                                                     |
| `9892210`, `9892211` | All                      | The same names for a tag, a profile, a folder or an account                                                                          |
| `9892500`, `9892501` | All                      | Error messages of the applications and their logs: the connection was cut                                                            |

**Cost.** Besides restored backups (see [Restoring a backup](#restoring-a-backup)), the CRS no longer checks:

- **Passwords**, at sign-in and in the settings. The user name stays checked.
- **The forms of indexers, download clients, notifications, lists and applications.** The
  application contacts the addresses and starts the scripts that these forms give. Anyone with a
  session or the API key can already do both.
- **Regular expressions** of custom formats, automatic tags and release profiles, which are only matched with
  release names.
- **System file names** (`930120`, one rule) in the requests of the buttons that sign in to Plex, Trakt, Spotify
  and the like, in the form and in the address. Every other rule still reads them.
- **SQL and shell commands in titles, folders, links and searches**, the return address of the sign-in page
  included, and one rule each on system files (`930120`), numeric addresses (`931100`), PHP functions
  (`933160`), cloud metadata addresses (`934110`) and JavaScript (`941390`). HTML in a title and paths
  that climb with `../` are still refused.
- **Long lists**: the library import, and any body past 128 KB on the addresses of `9892170` and `9892171`. The
  address, the headers and the cookies of these requests stay checked.
- **Data leaks in the answers of the API and in the logs**, that only a signed-in user reads.
- **The body of the live updates**, which holds the name of a protocol. It needs the API key.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and the ids of
the rules that matched. A `401` comes from the application: the session or the API key is not valid. A `413` is
the size limit, a `429` the rate or connection limit.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/server-http/servarr_uploads.conf`](configs/server-http/servarr_uploads.conf): sends the backups to
  restore, and nothing else, to the entry without ModSecurity, and sets the download timeout.
- [`configs/modsec-crs/servarr_false_positives.conf`](configs/modsec-crs/servarr_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode, one
service for each application) on a new installation, in front of the four applications on Docker
26.1 with Docker Compose 2.26, with its limits and bans on. The applications were also tested
directly, to tell their own errors from BunkerWeb's, and behind BunkerWeb's defaults, to find what
breaks.

| Scenario                                                                                                                                                                        | Result through the template                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| First start of the four applications in Chromium: user name and password chosen through BunkerWeb                                                                               | Complete                                                                                                                    |
| 5 browsers with an empty cache behind one address: posters scrolled in libraries of up to 420 titles, 3 more tabs each, then other pages                                        | No request refused, no ban, ready in 3 to 13 s (3 to 6 s without BunkerWeb)                                                 |
| Tabs left open while the API key changes, the application restarts or the user signs out                                                                                        | No ban, with up to 49 `401` in a minute                                                                                     |
| The interface used step by step: titles added, edited together, imported by hand, queue, history, calendar and its iCal feed, logs, tasks, backup made, downloaded and restored | Complete                                                                                                                    |
| Every settings page: 261 windows, one for each type of indexer, download client, notification, import list and application, filled, tested and saved                            | Same as direct. No request refused by BunkerWeb                                                                             |
| All 1,009 addresses and methods of the interface and the API, in 4,927 requests with their parameters                                                                           | Same as direct, except a file that only Internet Explorer asks for (`browserconfig.xml`) and two forms that no client sends |
| 11,119 requests with realistic titles, folders, links, passwords and messages, in English and French                                                                            | 12 refused, in forms that no client sends. With the defaults, 13 to 19 %                                                    |
| Prowlarr linked to the three others through BunkerWeb: 14 indexers of which 12 empty, searches with up to 120 releases, 9 downloads                                             | Accepted, no ban                                                                                                            |
| Recyclarr 8 with the 477 custom formats of the TRaSH guides, Seerr, and Bazarr with 315 series                                                                                  | No request refused by BunkerWeb, no ban. Recyclarr stops on a `500` of Sonarr and Radarr, with or without BunkerWeb         |
| 165 calls of LunaSea (Android, iOS) and Seerr, rebuilt from their source code                                                                                                   | Same as direct                                                                                                              |
| 48 titles such as `M*A*S*H` or `[REC]` searched with the real metadata services, 12 titles and an album added                                                                   | Same as direct                                                                                                              |
| Radarr: sign-in through OpenID Connect with Dex, then sign-out                                                                                                                  | Complete                                                                                                                    |
| Manual search with an indexer that takes 75 seconds                                                                                                                             | Complete after 75 s (Prowlarr), 151 s (Radarr) and 234 s (Sonarr)                                                           |
| Backups downloaded and sent with a pause of 20 seconds                                                                                                                          | Complete                                                                                                                    |
| A page of each application left open and idle for 12 minutes                                                                                                                    | The live connection stays open                                                                                              |
| Lists of 1,000 items: files to import, episode files, releases, exclusions                                                                                                      | Accepted                                                                                                                    |
| 298 raw requests that try to reach the upload entry with something else (other methods, encoded or doubled slashes, `..`, letter case)                                          | None reaches it. Without `servarr_uploads.conf`, 24 do                                                                      |
| 40 uploads of 60 MB at once without a session, on each application                                                                                                              | `401` before the files are sent, then `429` and a ban                                                                       |
| Passwords guessed from one address, with 64 spellings of the sign-in address, while somebody else signs in                                                                      | 60 passwords judged per hour, then `429` and a ban. The other person signs in                                               |
| Private addresses forged in 52 ways, with **Disabled for Local Addresses**                                                                                                      | No visitor with a public address gets in, whatever **Trusted Networks** holds                                               |
| **URL Base** set to the name of the application, with the same calls and the same guesses                                                                                       | Same as direct, and the same 60 passwords per hour                                                                          |
| Tags, profiles, custom formats, folders and the account of Sonarr named `ansible` or `docker-1`                                                                                 | None refused, through the API and in Chromium                                                                               |
| 2,000 requests with such a name in each field and part of an address, on the CRS alone                                                                                          | None refused. Without these rules, 629                                                                                      |

<details>
<summary>Attack requests sent through the template</summary>

42 typical payloads (8 SQL injection, 7 XSS, 7 file access, 8 command injection, 6 template injection, 6 others)
were sent to each place below, with the rate limits and bans off so that each request was judged by the CRS alone.

| Place                                                                                                                                                 | Blocked, defaults | Blocked, template |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- | ----------------- |
| Titles, summaries, paths of a command, links of a release, root folders                                                                               | 41 of 42          | 20 of 42          |
| Folder browser                                                                                                                                        | 41 of 42          | 23 of 42          |
| Searches, name of a downloaded file, return address of the sign-in page                                                                               | 41 of 42          | 27 of 42          |
| Update and import scripts                                                                                                                             | 41 of 42          | 31 of 42          |
| Application URL, then recycling bin                                                                                                                   | 41 of 42          | 38, then 40 of 42 |
| Passwords, forms of indexers, download clients, notifications and applications, expressions of custom formats and release profiles, library import    | 41 of 42          | None: not checked |
| Buttons that sign in to Plex and other services, in the form and in the address                                                                       | 41 of 42          | 40 of 42          |
| Body of the live updates                                                                                                                              | 42 of 42          | None: not checked |
| 32 other places: user name, other fields and parameters of the same addresses, other methods, the same fields sent as a form, other settings, API key | 40 or 41 of 42    | The same          |
| Cookies, paths, then headers                                                                                                                          | 37, 22, 17 to 20  | The same          |

In titles, searches and folders, the exceptions let all the SQL payloads through, and all but one or two of the
shell commands. Titles and folders also accept system file names, such as `file:///etc/passwd`, and numeric
addresses. HTML and `../../etc/passwd` stay refused there. A `{% for %}` loop passes with or without the
template.

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/servarr/template.json
pre-commit run --all-files
```

`nginx -t` also passes in the BunkerWeb container with the template imported. `crs-linter` ran on a copy of
`servarr_false_positives.conf`, with empty tag and exclusion lists (`tags`, `excl`):

```bash
crs-linter -v 4.30.0 -t tags -f excl -E excl -T tests -d . -r rules/servarr_false_positives.conf
```

It reports only the missing `ver` action, tags and tests, which do not apply to templates.

## Known limits

- **Monitoring tools** must ask `/ping`, which needs no session. One that opens `/` or `/login` every minute is
  sent to the sign-in page and uses up its 60 requests per hour.
- **Backups over 500 MB** are refused with a `413`. Raise `REVERSE_PROXY_MAX_CLIENT_SIZE_1` for them.
- **Several applications under one hostname** need another setup, see [URL Base](#url-base).
- **Not tested**: HTTP/3, the published mobile apps, real download clients, indexers, notification services and
  import lists (one of each type was created and tested against a simulated service), other applications of the
  family such as Readarr and Whisparr, and other versions.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/seerr.svg" alt="Seerr logo" width="96" height="96" />
</p>

<h1 align="center">Seerr</h1>

<p align="center">Film and series request template with title, issue and notification WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Seerr-3.5.2-248651?labelColor=1d6f93&style=flat" alt="Seerr 3.5.2" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-seerr-for-the-proxy">Configure Seerr</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

Seerr is the common successor of Overseerr and Jellyseerr. With BunkerWeb's defaults, it cannot save
most settings or delete anything, a search for `What If (2022)` is refused, and a comment that quotes
an error message makes the whole issue unreadable. A few people browsing posters behind one address
also end up banned. This template fixes these points, limits the sign-in attempts that Seerr does not
limit, and keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                      |
| ----------- | ------------------------------------------ |
| Template id | `seerr`                                    |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Seerr 3.5.2 |
| Configs     | 1 (modsec-crs)                             |
| Rule ids    | `9896000` to `9896999`                     |
| Upstream    | `http://seerr:5055`                        |

## Prerequisites

- Seerr 3.5 in a container named `seerr`, on a Docker network that BunkerWeb shares.
- A running BunkerWeb with its web UI. Only 1.6.20 was tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation.
- A hostname of its own, such as `seerr.example.com`: Seerr does not work under a path.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate.

## Configure Seerr for the proxy

- **Settings > General > Application URL**: `https://seerr.example.com`. Seerr builds the links of its
  notifications and of the password reset from it.
- **Settings > Network > Enable Proxy Support**: on, then restart Seerr. Its log and Jellyfin then see
  the address of the visitor instead of the address of BunkerWeb.
- **Settings > Network > Enable CSRF Protection**: optional. It works with this template. It needs
  HTTPS and a restart of Seerr.
- **Port 5055**: a client that reaches it skips BunkerWeb. Do not publish it, or bind it to
  `127.0.0.1`.

Run the first-start assistant as soon as the service is online: the first person to open the page
becomes the administrator.

### Locked out

| What you see                       | Who blocks you | What to do                                                                                                                                    |
| ---------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `429` at sign-in or password reset | BunkerWeb      | The hourly limit of your address is used up. Attempts leave the count one hour after they were made                                           |
| BunkerWeb's `403` page everywhere  | BunkerWeb      | Remove the ban on the **Bans** page of the web UI, or with `docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>` |

Seerr never blocks an account or an address. Jellyfin can: it has its own limit of failed sign-ins
per account.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload `configs/modsec-crs/seerr_false_positives.conf` when
   the **Missing Custom Configs** dialog lists it.
2. Create a service in **Easy** mode and pick **Seerr** in the **Templates** dropdown. Replace
   `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off, turn on
   `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If Seerr has another address, replace `http://seerr:5055` in `REVERSE_PROXY_HOST`, in step 2.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then open the hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Seerr as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and browser headers

- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`: the interface and API clients read Seerr's error messages.
- `REVERSE_PROXY_HEADERS` replaces `X-Forwarded-For` with the address that BunkerWeb sees. Without it,
  a visitor could write any address in the log of Seerr. If another proxy that you trust stands in
  front of BunkerWeb, set up `USE_REAL_IP`.
- `REFERRER_POLICY` is `strict-origin`. The page then sends its host name only, and not the search
  text, with each request.
- `COOKIE_FLAGS_1` leaves the `XSRF-TOKEN` cookie readable by the page. BunkerWeb hides every cookie
  from scripts by default, and the CSRF option of Seerr then refuses every change.

> [!NOTE]
> Posters come straight from TMDB unless **Enable Image Caching** is on. Both ways work. Do not add a
> `Cross-Origin-Embedder-Policy: require-corp` header: 105 of the 113 pictures of the home page
> disappeared with it.

### Limits and bans

BunkerWeb counts requests per client address and exact path. A rate per second covers the current
second and the whole one before: `30r/s` allows a burst of 30 requests, then about 15 per second.

- `ALLOWED_METHODS` adds `PUT` and `DELETE`, which Seerr uses to edit and to delete.
- `LIMIT_CONN_MAX_HTTP2` and `LIMIT_CONN_MAX_HTTP3` are `500`, against 100. A page of posters opens
  dozens of requests at once: with the default, five browsers behind one address were refused, then
  banned.
- `LIMIT_REQ_RATE` is `30r/s`, for people who share an address.
- `LIMIT_REQ_RATE_1` is `60r/h` on `/api/v1/auth/local` and `/api/v1/auth/jellyfin`, each counted
  apart. Seerr accepts any number of passwords, so this limit is the only one. Raise it if many people
  share one address.
- `LIMIT_REQ_RATE_2` is `20r/h` on `/api/v1/auth/reset-password`: each request can send an email.
- `LIMIT_REQ_RATE_3` is `60r/h` on `/api/v1/user/<id>/settings/linked-accounts/jellyfin`. A signed-in
  user links a Jellyfin account there, and Seerr tries the password on Jellyfin without any limit.
- `BLACKLIST_URI` refuses the other ways to write these four addresses, such as `/API/v1/auth/local`.
  Seerr accepts them, and each one would get its own count.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out three codes that Seerr sends in normal use: `401` for a tab
  whose session has ended, `404` for a title without ratings, and `400` for a search of the logs with a
  quote, which the page repeats every five seconds. Wrong passwords answer `401` or `403`: the hourly
  limit covers them, and its `429` still counts towards a ban.

These limits are per address. Somebody with many addresses gets more tries: use long passwords.

## WAF exceptions

`configs/modsec-crs/seerr_false_positives.conf` holds every exception. Each one names the addresses
and the fields or rules it covers. Only the three about the names of commands apply to every address.
The CRS still checks the rest.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working.

| Rules                           | What was blocked                                                                                               |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `9896100`                       | Every page, for the rare session whose random cookie looks like the name of a system file (`930120`)           |
| `9896110`                       | Random passwords, at sign-in and when they are chosen                                                          |
| `9896120`, `9896121`, `9896122` | Titles such as `What If (2022)` in the search box, the watchlist, the blocklist and the home page sliders      |
| `9896130`                       | Folders under `~/.config` or that start with a tag in square brackets, in advanced requests and override rules |
| `9896131`, `9896500`            | Issues and comments that quote an error, a command or a file name: first their sending, then their reading     |
| `9896140`, `9896141`, `9896142` | Links to local services, folders, some site names and the password of an outgoing proxy                        |
| `9896143`, `9896144`            | Notifications: local addresses, passwords and the default body of the webhook (`942550`)                       |
| `9896145`, `9896146`            | The search box of the logs, and the button that empties the DNS cache of `localhost` and similar names         |
| `9896200`                       | Names such as `ansible` or `docker-compose` in an address (`932260`)                                           |
| `9896210`, `9896211`            | The same names for a server, a folder, a user or a search                                                      |

**Cost.** The CRS no longer checks:

- **The text of issues and comments**, which anyone who may open an issue can write. Seerr shows it
  as Markdown and does not run the HTML it holds.
- **Passwords**, and the search box of the logs.
- **The webhook form**, for administrators only.
- **SQL and command injection in titles and searches**, and one rule each on PHP functions (`933160`)
  and JavaScript (`941390`). The other rules, such as those on HTML, still read them.
- **SQL injection in the name of the site.**
- **Three rules about addresses and two about folders**, in the settings that hold them.
- **Leaks in the answers** of the issues and of the logs.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/modsec-crs/seerr_false_positives.conf`](configs/modsec-crs/seerr_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode) on a new
installation, in front of Seerr 3.5.2 (`ghcr.io/seerr-team/seerr:v3.5.2`, SQLite), its limits and
bans on, with real Jellyfin, Radarr and Sonarr servers. The bench had no Internet access: TMDB and
TheTVDB answers were recorded beforehand and replayed, and `plex.tv`, the Plex server, Tautulli and
the notification services were simulated. Lines marked ¹ come from a test bench without Seerr:
BunkerWeb with these exceptions, in front of a server that accepts everything. Lines marked ² ran
before three settings were added or changed: `REVERSE_PROXY_HEADERS`, the connection limits and the
ban codes. `BLACKLIST_URI` came last, after every line but the one about guessed passwords.

| Scenario                                                                                                       | Result                                                                                  |
| -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 26,424 requests made from Seerr's code: 4,717 real titles, paths, passwords, error messages, usual values ¹    | None refused. Without the template: 1,114                                               |
| 183 real objects read from Seerr (settings, users, requests, issues), sent back whole ¹                        | 1 refused: a new issue sent with a list of comments, which no known client does         |
| The 320 entries of Seerr (API, pages, pictures, service worker), called on Seerr ²                             | All reached it. Only a missing page, the API root and one simulated rating answer `404` |
| First-start assistant in Chromium, with Jellyfin ² and with simulated Plex ²                                   | Done, libraries included                                                                |
| 89 pages in Chromium ²                                                                                         | 2,977 pictures shown. 12 are missing in Seerr                                           |
| Requests, issues, users, sliders, jobs, settings and the 10 notification forms, saved and tested in Chromium ² | All saved                                                                               |
| Issues whose comments quote 20 errors, stack traces and pieces of code ²                                       | Sent, read, edited and listed                                                           |
| Quick Connect, linked accounts ², password reset from the emailed link ²                                       | Done                                                                                    |
| 5 browsers with an empty cache at once from one address, picture cache on                                      | 3,643 requests, none refused, 766 pictures shown                                        |
| Requests from ended sessions and missing titles (66 answers `401` or `500` in a minute)                        | No ban                                                                                  |
| 306 users changed at once                                                                                      | Saved                                                                                   |
| Sign-in with a forged `X-Forwarded-For`, **Enable Proxy Support** on                                           | Seerr logs the real address                                                             |
| **Enable CSRF Protection** on: sign-in and a saved form                                                        | Accepted                                                                                |
| API calls with a key and the names of 10 kinds of client, such as Home Assistant and mobile apps               | Accepted                                                                                |
| Passwords and resets guessed, with 15 spellings of each address                                                | `429` after 60 passwords and 20 resets. The other spellings are refused or count too    |
| Users, Radarr and Sonarr servers, folders and a search named `ansible` or `docker-1`                           | None refused, through the API and in Chromium                                           |
| 2,000 requests with such a name in each field and part of an address, on the CRS alone                         | 5 refused, in addresses with encoded characters. Without these rules, 1,951             |

<details>
<summary>Attack requests sent through the template ¹</summary>

53 typical payloads (SQL injection, XSS, file access, command injection, template injection and
others) were sent to each place, with the rate limits and bans off.

| Place                                                                          | Blocked, defaults | Blocked, template |
| ------------------------------------------------------------------------------ | ----------------- | ----------------- |
| Passwords, text of issues and comments, webhook form                           | 51 to 53 of 53    | None: not checked |
| Search box of the logs                                                         | 51 of 53          | 3 of 53           |
| Search box, titles of the watchlist, the blocklist and the sliders             | 51 of 53          | 23 of 53          |
| Links to local services                                                        | 51 of 53          | 36 of 53          |
| Folders and the name of the site                                               | 51 to 53 of 53    | 40 of 53          |
| User name, email address, host name and other fields                           | 51 of 53          | 51 of 53          |
| The loosened fields, sent to another address, as a form or with another method | 51 to 53 of 53    | 51 of 53          |

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/seerr/template.json
pre-commit run --files templates/seerr/template.json
```

`nginx -t` also passes in the BunkerWeb container with the template imported.

## Known limits

- Seerr refuses searches that hold a bracket or a quote (`400`) in two places: the search box of the
  logs, and home page sliders of the **TMDB Search** type.
- Seerr accepts forms up to 100 KB (`413` beyond). BunkerWeb refuses those over 128 KB with `400`.
- Four extreme numbers are refused in every field, by rule `942220`: `2147483647`, `2147483648`,
  `4294967296` and `-2147483648`. No screen of Seerr sends them.
- A transfer that stops for more than 10 seconds is cut. This is BunkerWeb's default for all
  services (`CLIENT_BODY_TIMEOUT` and `SEND_TIMEOUT`).
- Ten answers `403` in a minute lead to a ban. A user without rights who opens the settings pages by
  their address, or ten wrong passwords of a local account in a minute, get there.
- **Not tested**: a real Plex account or server, Emby, real notification services, a real push
  message in the browser, the apps that use the API of Seerr (only their calls were made),
  PostgreSQL, HTTP/3 and a certificate from Let's Encrypt.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/qbittorrent.svg" alt="qBittorrent logo" width="96" height="96" />
</p>

<h1 align="center">qBittorrent</h1>

<p align="center">BitTorrent client template with polling, torrent name and link-aware tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/qBittorrent-5.3.1-248651?labelColor=1d6f93&style=flat" alt="qBittorrent 5.3.1" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-qbittorrent-for-the-proxy">Configure qBittorrent</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, you cannot get past the qBittorrent sign-in page or save the options.
Typing a folder gets your address banned for a day, and so does a tab left open after its session
has ended. This template sets what the web interface, Sonarr and other API clients need, and keeps
the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                            |
| ----------- | ------------------------------------------------ |
| Template id | `qbittorrent`                                    |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, qBittorrent 5.3.1 |
| Requires    | `BunkerWeb >= 1.6.17`                            |
| Configs     | 2 (server-http, modsec-crs)                      |
| Rule ids    | `9890000` to `9890999`                           |
| Upstream    | `http://qbittorrent:8080`                        |

## Prerequisites

- qBittorrent 5.3 with its web interface, in a container named `qbittorrent` on a Docker network
  that BunkerWeb shares. The template works the same with the official image
  (`qbittorrentofficial/qbittorrent-nox`) and the one of LinuxServer
  (`lscr.io/linuxserver/qbittorrent`): same port, 8080, and same address, `/`. If you changed
  `QBT_WEBUI_PORT` or `WEBUI_PORT`, use that port in the template.
- A running BunkerWeb with its web UI, 1.6.17 or later: before that version, the rewrite that gives
  `.torrent` files their own entry would skip the bans, the rate limits and ModSecurity. Prefer
  1.6.20, the only version tested. The [quickstart
  guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation and the setup
  wizard.
- A hostname of its own, such as `torrent.example.com`.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate.
  For a private one, a certificate and its key that your devices trust.

This template covers the web interface only. The BitTorrent port (6881 by default, TCP and UDP) is not
HTTP: publish it from the qBittorrent container, not through BunkerWeb.

## Configure qBittorrent for the proxy

> [!IMPORTANT]
> Do this before you open the hostname to the Internet. qBittorrent blocks an address for an hour
> after five wrong passwords. Until it trusts BunkerWeb, it sees every visitor under BunkerWeb's
> address: **one person who guesses passwords locks everybody out.**

1. If qBittorrent is new, read its temporary password in the log of the container, sign in as `admin`,
   then set your own under **Tools > Options > WebUI**. The temporary one changes at each start.

   ```bash
   docker logs qbittorrent
   ```

2. On the same page, turn on **Enable reverse proxy support**.
3. In **Trusted proxies list**, enter the Docker network that BunkerWeb uses to reach qBittorrent, for
   example `172.18.0.0/16`. This command prints it:

   ```bash
   docker network inspect <network> --format '{{(index .IPAM.Config 0).Subnet}}'
   ```

4. Select **Save** and sign in again through the hostname. The log now shows your own address, and the
   session cookie gets its `Secure` flag.

**Bypass authentication.** Leave **Bypass authentication for clients in whitelisted IP subnets**
off, or make sure that the network of BunkerWeb is not in its list. Without the reverse proxy
support, a list that holds it lets anyone in without a password.

**Port 8080.** A client that reaches it skips BunkerWeb. Do not publish it, or bind it to `127.0.0.1`.

**Host names.** **Server domains** is `*` by default. If you change it, enter the hostname of the
service, or qBittorrent answers `401` to everybody and BunkerWeb bans them.

### Locked out

| What you see                                                | Who blocks you | What to do                                                                                                                                    |
| ----------------------------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `Your IP address has been banned after too many failed ...` | qBittorrent    | Wait an hour, or restart the container. If it happens to everybody at once, do the steps above                                                |
| BunkerWeb's `403` page for every address of the service     | BunkerWeb      | Remove the ban on the **Bans** page of the web UI, or with `docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>` |

A ban taken with BunkerWeb's defaults, before you installed this template, stays for a day.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload
   `configs/server-http/qbittorrent_large_requests.conf` and
   `configs/modsec-crs/qbittorrent_false_positives.conf` when the **Missing Custom Configs** dialog
   lists them.
2. Create a service in **Easy** mode and pick **qBittorrent** in the **Templates** dropdown. Replace
   `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off, turn on
   `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If qBittorrent has another address, replace `http://qbittorrent:8080` in **three places**:
   `REVERSE_PROXY_HOST` in step 2, `REVERSE_PROXY_HOST_1` and `REVERSE_PROXY_HOST_2` in step 3. Keep
   what follows the address in the last two: `$request_uri` and `/api/v2/app/version`. With only the
   first one changed, the interface works but adding a `.torrent` file fails.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   hostname.
5. In Sonarr, Radarr and other clients, use the hostname, port `443` and SSL.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use qBittorrent as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit. The upload of a `.torrent` file to `parseMetadata` also
still needs a signed-in session.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and errors

- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. qBittorrent explains its refusals in the answer, for
  example `Your IP address has been banned after too many failed authentication attempts`. With
  BunkerWeb's error page, the sign-in form showed the HTML code of that page instead.

qBittorrent uses no WebSocket, and `GET`, `POST` and `HEAD` are the only methods it accepts, so
`REVERSE_PROXY_WS` and `ALLOWED_METHODS` keep their defaults.

### Large requests

The interface sends all the `.torrent` files you choose in one request to
`/api/v2/torrents/parseMetadata`, up to 64 MB. BunkerWeb stops at 10 MB, and ModSecurity needs up to
seven times the size of the files in memory. That address, which does nothing else, has its own
reverse proxy entry, the settings that end in `_1`:

- `REVERSE_PROXY_URL_1` is the internal name of that entry. Clients cannot use it.
  `configs/server-http/qbittorrent_large_requests.conf` sends the uploads there.
- `REVERSE_PROXY_MODSECURITY_1` is `no`.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_1` is `64m`, the limit of qBittorrent. The rest of the site keeps
  BunkerWeb's default of `10m`.
- `REVERSE_PROXY_AUTH_REQUEST_1` makes BunkerWeb ask qBittorrent whether the visitor is signed in
  **before it reads the files**. The settings that end in `_2` are that question: a request for
  qBittorrent's version with the headers of the upload, without its content. Their `64m` is needed
  too: with `10m`, larger uploads got a `500`.

> [!WARNING]
> The WAF reads nothing of these uploads: not the files, nor the address, the headers and the
> cookies of that request.

**What somebody without an account can still do there.** Send the headers of a request, and get a
`403`. 40 uploads of 60 MB at once took no disk and no memory in qBittorrent. Without the check,
they took 2.4 GB of disk, then all the 3 GB of memory that qBittorrent's container was allowed, and
qBittorrent stopped. Past 120 uploads per minute the answer is `429`, and ten of these lead to a ban.

BunkerWeb still applies the bans, the rate and connection limits and the allowed methods. Only a
`POST` whose address is written exactly like that one reaches the entry. The WAF still checks
everything else, such as another spelling or method.

**The other addresses**, such as `/api/v2/torrents/add`, have no such check, with or without this
template: BunkerWeb and ModSecurity read up to 10 MB before qBittorrent refuses the request. 15
forms of 9 MB at once took 134 MB of disk and about 400 MB of memory, the same as with BunkerWeb's
defaults. The template allows 400 requests at once per address instead of 100 (see below), so one
address can take more.

**Many torrents selected.** The windows for the location, the tags and the limits receive the hash
of every selected torrent in their address. NGINX stopped at 8 KB and closed the connection: from
about 250 torrents, the window stayed empty. The same file raises the limit to 64 KB, about 1,400
torrents.

`MODSECURITY_REQ_BODY_NO_FILES_LIMIT` is `1048576`, 1 MB, for forms without files. With the default,
128 KB, pasting 100 magnet links with 20 trackers each, or selecting more than about 3,000 torrents,
got a `400`. Above 128 KB, only the API is accepted, sign-in aside, and only when no field holds an
HTML tag or `../` (rules `9890190` to `9890200`). The CRS then leaves the fields unread. The rest
gets a `413`, which keeps the load on BunkerWeb low.

### Rates, connections and bans

BunkerWeb counts requests per client address and exact path. Devices behind one internet connection
share an address.

- `LIMIT_REQ_RATE` is `30r/s`. The page loads itself twice after the sign-in, so the default of two
  requests per second stopped everybody there. Each open tab then asks for changes every 1.5
  seconds. Outside `/api/v2/torrents/`, the busiest address reached 21 in a second.
- `LIMIT_REQ_RATE_3` is `200r/s` for `/api/v2/torrents/`, where some work comes one request at a
  time on a single path: **Replace All** in the window that renames files sends more than 100 in a
  second, scripts based on `qbittorrent-api` reached 60, and VueTorrent adds files with one request
  each, all at once.
- `LIMIT_REQ_RATE_2` is `120r/m` for the upload entry. The interface sends one request each time you
  choose files. VueTorrent sends one for each file you look at in its preview: going through them as
  fast as a script can took 90 per minute.
- The addresses of the three limits must not overlap: BunkerWeb uses the first one that matches, in
  no particular order. So `LIMIT_REQ_URL_3` leaves out `parseMetadata`.
- `LIMIT_CONN_MAX_HTTP2` and `LIMIT_CONN_MAX_HTTP3` are `400`. With the default of 100, none of five
  browsers with an empty cache finished loading, and their address got banned.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `400`, `403` and `404`, which qBittorrent sends during
  normal use:

  - `403` to a tab whose session has ended, every 1.5 seconds until you close it. qBittorrent
    forgets every session when it restarts, so each update banned the people who had a tab open. It
    also keeps 15 sessions at most, and drops the oldest one when somebody else, or a script, signs
    in.
  - `404` and `400` while you type a folder: the interface looks it up at each letter. One folder of
    25 letters was enough for a ban.

  **Cost:** a client that only collects these answers is no longer banned: a scanner that looks for
  pages, or somebody whose requests the CRS refuses. Each request is still refused. Wrong passwords
  (`401`), forbidden methods (`405`) and going over the limits (`429`) still count.

### Sign-in

qBittorrent answers `401` to a wrong password, on the sign-in address and on any other one with an
`Authorization: Basic` header. BunkerWeb still counts that code: ten within a minute ban the address
for a day. qBittorrent blocks an address for an hour after five wrong passwords
(**Ban client after consecutive failures** in its options). Keep that option on.

`LIMIT_REQ_RATE_1` is `30r/m` on `/api/v2/auth/login`, against 120 with BunkerWeb's defaults. The
five people who sign in together from one address, and a script that signs in every few seconds,
stay under it. Encoded spellings of the address count in the same limit.

### Browser headers

- `REFERRER_POLICY` is `strict-origin`. The windows of the interface carry the links, names or
  folders in their address, and the browser repeats that address in the `Referer` header of each
  request the window makes. With several links in one window, the CRS refused every script of the
  window and the request that adds the torrents (`921140`). The browser now sends the host name
  only, which is all qBittorrent compares.
- `PERMISSIONS_POLICY` is BunkerWeb's default list with one change:
  `focus-without-user-activation=(self)`. The windows (rename, location, tags, links) put the cursor
  in their field when they open. With the default, Chromium browsers refuse it and what you type is
  lost until you click in the field.

## WAF exceptions

`configs/modsec-crs/qbittorrent_false_positives.conf` holds every exception. Each one names the
addresses, the method and the fields or rules it covers. Only the three about the names of commands
apply to every address. The CRS still checks the rest.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working: you can no longer save the options.

| Rules                | What was blocked                                                                                                                                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `9890100`            | 1 random password in 45 at sign-in                                                                                                                                                                                        |
| `9890180`, `9890200` | These two refuse: more than 10,000 fields (`413`, or `400` in JSON), and more than 128 KB for the CRS to read (`413`). They keep the load on BunkerWeb low                                                                |
| `9890110`            | Every save of the options, 1 RSS rule in 10, cookies for downloads, the state of the interface                                                                                                                            |
| `9890120`            | 1 torrent, file or category name in 30, such as `Perl Jam Session`, `PHP & MySQL` or `The Linux Command Line - bash, sed & awk`, and searches for them                                                                    |
| `9890130`            | Trackers, web seeds, RSS feeds, search plugins and links to a numeric address, such as `http://192.168.1.20:9117/dl/...` (`931100`), or to the server itself, such as `http://127.0.0.1:9117/dl/...` (`934110`, `934190`) |
| `9890140`            | Download folders under `/tmp` (`930120`), and the suggestions while you type a folder such as `/downloads/[2023]` (`932130`, `942100`)                                                                                    |
| `9890141`, `9890142` | The free space of folders such as `Books/Linux & Bash`, and their suggestions for a program that encodes the name (`932235`, `932260`, `932370`)                                                                          |
| `9890150`            | The windows that open with such a name, link or folder in their address: they stayed empty                                                                                                                                |
| `9890160`            | `.torrent` files sent by VueTorrent, `qbittorrent-api` and others, with an apostrophe in their name (`920120`)                                                                                                            |
| `9890170`            | Speed limits, share limits and sizes of exactly 2 or 4 GiB, or the largest value a field takes (`942220`)                                                                                                                 |
| `9890300`            | Names such as `ansible` or `docker-compose` in an address (`932260`)                                                                                                                                                      |
| `9890310`, `9890311` | The same names for a category, a tag, a torrent, a folder or the account                                                                                                                                                  |
| `9890500`            | Text files downloaded from the **Content** tab that hold a line of PHP or a database error: the connection was cut                                                                                                        |
| `9890510`            | The message `Save path cannot be empty`, sent to a client that gives no folder: the connection was cut (`953100`)                                                                                                         |

**Cost.** Besides `.torrent` files (see [Large requests](#large-requests)), the CRS no longer checks:

- **The password at sign-in.** qBittorrent compares it with a hash. The user name stays checked.
- **The options, RSS rules and cookies for downloads.** qBittorrent only accepts them from a signed-in
  user, who can already run commands on the server with **Run external program**.
- **Shell commands in names, comments, links and folders**, and one rule each on SQL (`942100`),
  JavaScript (`941370`), numeric addresses (`931100`) and system files (`930120`). HTML in a name and
  paths that climb with `../` are still refused. If your external program passes `%N` (the name of the
  torrent) to a shell, quote it: the author of a torrent chooses its name, with or without a WAF.
- **Some commands in the two folder lookups** (suggestions and free space). Unless the folder holds
  one of `;` `|` `$` `` ` `` `<` `>` `{` `\` `&&` `//` or a line break, `932235`, `932260` and
  `932370` do not read it, so `x & id` or `x & uname -a` gets through. qBittorrent only lists the
  folder or reads its free space, and starts no shell for either.
- **Links to the server itself or to the metadata service of a cloud provider** (`934110`, `934190`),
  in the fields that hold a link. qBittorrent opens the links a signed-in user gives it. On a cloud
  server, close the metadata address to the qBittorrent container.
- **A dozen fixed numbers** (`942220`), on the addresses that take a limit or a size.
- **Lists of links or torrents over 128 KB**, when they hold no HTML tag and no `../`: see
  [Large requests](#large-requests).
- **The names of `.torrent` files**, for one rule. qBittorrent ignores these names.
- **Data leaks in the files you download**, which only come from your torrents, and one rule
  (`953100`) on the answers of the two addresses that change a folder.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule. Four
rules only hold another one back, so never delete one of them alone: that would let more through. They
are `9890141` (for `9890142`), `9890190` and `9890191` (for `9890192`), and `9890310` (for `9890311`).

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and
the ids of the rules that matched. A `403` with nothing in `error.log` comes from qBittorrent: the
session has ended. A `413` is the size limit, a `429` the rate or connection limit.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/server-http/qbittorrent_large_requests.conf`](configs/server-http/qbittorrent_large_requests.conf):
  sends the `.torrent` files chosen in the interface, and nothing else, to the entry without
  ModSecurity, and accepts the long addresses of the windows.
- [`configs/modsec-crs/qbittorrent_false_positives.conf`](configs/modsec-crs/qbittorrent_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode) on a new
installation, in front of qBittorrent 5.3.1 on Docker 26.1 with Docker Compose 2.26. qBittorrent was
also tested directly over HTTPS, to tell its own errors from BunkerWeb's. The torrents were
generated for the tests, with a private tracker and a second client as a peer.

**Folder lookups, 2026-12-29.** Rules `9890141` and `9890142` came after the results below. With
the template imported through the web UI (**Easy** mode), 190 signed-in requests to the two lookups
ran without and with them, then a `.torrent` file was added in Chromium to
`/config/Books/Linux & Bash`. Of the requests refused before, only ordinary folder names and
commands chained with a single `&` now pass. A hostile second or repeated argument and each listed
character still get `403`.

**In front of qBittorrent, with the limits and bans on.** The first three rows ran on the final
rules, except `9890510`, which they showed was missing. The template was then imported again, and
the two addresses of that rule were tested. The other rows ran before three CRS exceptions were
widened (`9890130`, `9890140`, `9890150`) and `9890170` was added. No setting has changed since.

| Scenario                                                                                                                                            | Result through the template                                                               |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| The 132 actions of the API, each with every field and its longest, smallest and largest values, in about 4,200 requests                             | Every action answers. Only made-up values such as `exec("hello") tutorial.py` are refused |
| Every address of the interface, of the API and of VueTorrent 2.40, with each method: 298, compared with the access log                              | All called. 3 always answer an error (`404`, `500`), as they do directly                  |
| Every menu, window, tab and option of the interface used once in Chromium, about 200 actions, and its 61 languages                                  | Accepted                                                                                  |
| First start of a new LinuxServer container in Chromium: temporary password, own password, reverse proxy support, sign in again                      | Complete, cookie with its `Secure` flag                                                   |
| `.torrent` files added in the interface, one then 50 at once, and several links in one window (magnet and local address)                            | Accepted                                                                                  |
| Torrents renamed, moved, tagged, limited, stopped, exported, created. Trackers, web seeds, categories. 500 files renamed at once                    | Accepted                                                                                  |
| Location, tags and share ratio with 100, 250 and 700 torrents selected                                                                              | Accepted                                                                                  |
| Options saved with a program to run and complex passwords. RSS feed, search with 40 results, log                                                    | Accepted                                                                                  |
| 5 browsers with an empty cache at once, then a second tab each                                                                                      | All open in 10 s, no request refused                                                      |
| The same 10 tabs open for 15 minutes, while other clients work                                                                                      | 4,004 refreshes of the list, none refused                                                 |
| 5 tabs left open after their session ended, then a new sign-in                                                                                      | Same as direct: 49 `403` in 20 s, no ban                                                  |
| A folder of 25 letters typed by hand                                                                                                                | Same as direct: 20 `404`, no ban                                                          |
| Text files, a page of PHP and database errors, and a 1.6 GB file, downloaded from the **Content** tab                                               | Complete                                                                                  |
| Sonarr: connection test, a release sent as a file, one as a magnet link, its queue                                                                  | Accepted                                                                                  |
| `qbittorrent-api` in loops, VueTorrent 2.40, API key, `Authorization: Basic`, and clients with no `Referer` or no `User-Agent`                      | Accepted                                                                                  |
| 100 files chosen at once in VueTorrent, 69 of them opened in its preview in 46 s, then added                                                        | Accepted, one request per file                                                            |
| Requests of the qBitController (Android) and qBitControl (iOS) apps, rebuilt from their source code: 50 kinds of call                               | Same as direct                                                                            |
| 164 raw requests that try to reach the upload entry or its check with something else (other methods, encoded or doubled slashes, `..`, letter case) | None gets past the WAF. 44 do without the `server-http` file                              |
| 40 uploads of 60 MB at once without a session, then 120 more                                                                                        | `403` before the files are read, then `429` and a ban                                     |
| Passwords guessed from one address, with 15 spellings of the sign-in address, HTTP/1.1 and HTTP/2, while somebody else signs in                     | 5 tries reach qBittorrent, then a ban. The other person signs in                          |
| Categories, tags, folders, RSS rules, torrents and the account named `ansible` or `docker-1`                                                        | None refused, through the API and in Chromium                                             |
| 1,078 requests with such a name in each field and part of an address, on the CRS alone                                                              | None refused. Without these rules, 779                                                    |

**The CRS alone, on a stand-in server.** 42,610 requests with realistic names, links, folders, comments,
passwords and options, in English and French, went through the same template to a small Node.js server
that always answers `200`, with the rate limits and bans off. They measure what the CRS refuses, not
what qBittorrent answers:

- With the defaults, 3,893 of them were refused. With the template, 3: the tag
  `DNS-over-HTTP/3 queries ratio` (`921130`), a comment with `file (` (`933160`), and several links added
  together whose titles hold the words union, select and from (`942270`).
- 5 others, the windows opened for 500 selected torrents, got a `431` from the stand-in server,
  which takes 16 KB of headers at most. In front of qBittorrent, the same five windows open.
- 5,554 more requests cover each field of each address with its longest, smallest and largest values.
  With the defaults, 1,018 were refused. With the template, 152: names made up to look like an attack,
  such as `exec("hello") tutorial.py`, numbers like 2147483647 in fields that never reach them, and 12
  more windows for 500 torrents.

A sample of 838 of the 42,610 requests, about 12 of each kind, was then sent to qBittorrent with the
limits and bans on: BunkerWeb refused none.

<details>
<summary>Attack requests sent through the template</summary>

53 typical payloads (SQL injection, XSS, file access, shell commands, requests to internal services)
were sent to each place below, 4,876 requests in all. They ran on the stand-in server described under
the first table, so that each one was judged by the CRS alone.

| Place                                                                                                  | Blocked, defaults | Blocked, template |
| ------------------------------------------------------------------------------------------------------ | ----------------- | ----------------- |
| Names of torrents, files, categories and RSS rules, comments, words to search                          | 51 of 53          | 27 or 28 of 53    |
| Links to add, trackers, web seeds, RSS feeds                                                           | 51 of 53          | 24 of 53          |
| Download folders                                                                                       | 51 of 53          | 21 of 53          |
| Folder suggestions while you type                                                                      | 51 of 53          | 34 of 53          |
| Address of the windows                                                                                 | 51 of 53          | 17 of 53          |
| Password at sign-in, options, cookies for downloads, definition of an RSS rule, state of the interface | 51 of 53          | None: not checked |
| User name, speed limits, other fields of the sign-in, options and folder addresses, any other address  | 51 of 53          | The same          |

What the exceptions let through in names, links and folders is shell commands, such as `$(id)`, six SQL
conditions, such as `' OR '1'='1`, and in links the address of the server itself. Folders and windows
also let system file names through, but not `../../etc/passwd`.

In the first round of tests, with 42 other payloads, the name of a `.torrent` file sent to
`torrents/add` went from 33 blocked to 18. Headers and paths stayed the same as with the defaults.

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/qbittorrent/template.json
pre-commit run --all-files
```

`nginx -t` also passes in the BunkerWeb container with the template imported. `crs-linter` ran on a
copy of `qbittorrent_false_positives.conf`, with empty tag and exclusion lists (`tags`, `excl`):

```bash
crs-linter -v 4.30.0 -t tags -f excl -E excl -T tests -d . -r rules/qbittorrent_false_positives.conf
```

It reports only the missing `ver` action, tags and tests, which do not apply to templates.

## Known limits

- **Folder names with a semicolon**, such as `Python; Docker courses`, get no suggestions, and the
  add window shows no free space for them: BunkerWeb answers `403`. You can still type the name,
  add torrents with it and move torrents to it.
- **Some other folder names are refused** in these two lookups by rules that stay on, such as
  `PHP & MySQL` (`932340`), `ssh notes` under `Docker & Kubernetes` (`932230`, `932250`) or
  `Sed & Awk (2nd edition)` (`932250`). Saving and adding still work.
- **Suggestions for a name with `&`.** The web interface of qBittorrent 5.3.1 sends the name cut at
  the `&`, so it suggests nothing inside such a folder, with or without BunkerWeb. The log can show
  a `403` (`932260`) for these lookups, as for `curl & wget guides`. Pick the folder from the
  suggestions of its parent.
- **`.torrent` files over 10 MB sent by other clients** to `/api/v2/torrents/add` get a `413`: that
  address also takes names and links, so it stays behind the WAF. The interface uses the upload
  entry instead.
- **More than about 1,400 torrents selected**: the windows that receive them in their address stay
  empty. Stop, start and delete are not concerned.
- **Scripts that sign in for each request** get a `429` past 30 sign-ins per minute from one
  address, and ten of these within a minute lead to a ban. Keep the session, or use an API key.
- **Some names are still refused**, such as a tag with `HTTP/3` in it (`921130`), a comment with `file (`
  (`933160`) or a category that holds `/etc/passwd` (`930120`).
- **Not tested**: HTTP/3, the published mobile apps, Radarr (it uses the same calls as Sonarr), and
  versions before qBittorrent 5.3.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/adguard-home.svg" alt="AdGuard Home logo" width="96" height="96" />
</p>

<h1 align="center">AdGuard Home</h1>

<p align="center">DNS filter template with DNS-over-HTTPS, long filtering lists and lockout protection</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/AdGuard_Home-1.0.3-248651?labelColor=1d6f93&style=flat" alt="AdGuard Home 1.0.3" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-adguard-home-for-the-proxy">Configure AdGuard Home</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, one web page is enough to get a browser that uses your DNS-over-HTTPS
service banned for a day, clients that send their questions with `POST` get no answer, and most
filtering lists cannot be saved. Behind a proxy, AdGuard Home also sees every visitor under one
address, so its sign-in lockout applies to everybody at once. This template adapts BunkerWeb to the
web interface and the DNS-over-HTTPS service, and keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                             |
| ----------- | ------------------------------------------------- |
| Template id | `adguard-home`                                    |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, AdGuard Home 1.0.3 |
| Requires    | `BunkerWeb >= 1.6.18`                             |
| Configs     | 1 (modsec-crs)                                    |
| Rule ids    | `9891000` to `9891999`                            |
| Upstream    | `http://adguard-home:3000`                        |

## Prerequisites

- AdGuard Home 1.0 in a container named `adguard-home`, on a Docker network that BunkerWeb shares.
- A running BunkerWeb with its web UI, 1.6.18 or later: earlier versions give another number to the
  rule that refuses long lists. Prefer 1.6.20, the only version tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation and
  the setup wizard.
- A hostname of its own, such as `dns.example.com`.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate.
  For a private one, a certificate and its key that your devices trust. DNS-over-HTTPS clients
  refuse any other certificate.

This template covers HTTP only: the web interface and DNS-over-HTTPS. Plain DNS (port 53),
DNS-over-TLS and DNS-over-QUIC (port 853) do not go through BunkerWeb.

## Configure AdGuard Home for the proxy

### First start

> [!IMPORTANT]
> Do this before you create the service in BunkerWeb. Until the assistant is finished, **the first
> visitor chooses the administrator's password.**

1. Open the assistant directly, for example on `http://127.0.0.1:3000` of the server, with the port
   published on that address only.
2. For the web interface, enter port **3000** instead of the 80 it proposes. The address is then the
   same before and after the assistant, and it is the one this template uses. If you keep 80, set
   `http://adguard-home:80` in the template: with 3000, BunkerWeb answers `502`.
3. Set the user name and the password, and finish the assistant.

The assistant also works through BunkerWeb. Its last button, **Open dashboard**, then leads to port
3000 of your hostname, which does not answer: open `https://dns.example.com/` instead. The interface
does the same after **Reset DNS protocols**, or when you turn encryption off or remove its
certificate.

### Trusted proxy, DNS-over-HTTPS and sign-in attempts

These settings do not exist in the web interface. Stop AdGuard Home first, because it writes its
file again when it stops, then change these values in `AdGuardHome.yaml`:

```yaml
auth_attempts: 20
http:
  doh:
    insecure_enabled: true
dns:
  trusted_proxies:
    - 127.0.0.0/8
    - 172.18.0.0/16
```

- `auth_attempts` (recommended) is the number of wrong passwords in a minute after which AdGuard
  Home refuses every sign-in for 15 minutes. The default, 5, is meant for one visitor. Behind a
  proxy, all of them add up. BunkerWeb limits each address instead. What it costs: somebody who has
  many addresses gets more tries, 19 a minute instead of 4. Choose a long random password.
- `insecure_enabled` lets AdGuard Home answer DNS-over-HTTPS questions that arrive over HTTP, since
  BunkerWeb holds the certificate. Without it, `/dns-query` answers `404`, and BunkerWeb bans the
  devices that keep asking. Before AdGuard Home 0.107.74, this setting was `allow_unencrypted_doh`,
  under `tls`.
- `trusted_proxies` is the Docker network that BunkerWeb uses to reach AdGuard Home. Without it,
  every DNS-over-HTTPS client has the address of BunkerWeb in the query log, and the rules for one
  client have no effect. This command prints the network:

  ```bash
  docker network inspect <network> --format '{{(index .IPAM.Config 0).Subnet}}'
  ```

Leave **Automatically redirect from HTTP to HTTPS** off in the encryption settings: BunkerWeb
already does it, and the two would redirect the visitor in a loop.

**Port 3000.** A client that reaches it skips BunkerWeb. Do not publish it, or bind it to
`127.0.0.1`.

**Clients.** The address of the service is `https://dns.example.com/dns-query`, or
`https://dns.example.com/dns-query/<ClientID>` to recognise a device wherever it is. A public
DNS-over-HTTPS service answers anyone: list your devices under **Allowed clients** in the DNS
settings if it is only for you.

**Privacy.** The access log of BunkerWeb holds the address of the client and each question sent with
`GET`, in a form that is easy to decode. The anonymity and retention settings of AdGuard Home do not
apply to that log.

### Locked out

| What you see                                                 | Who blocks you | What to do                                                                                                                                    |
| ------------------------------------------------------------ | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| The sign-in form shows HTML code with `429`                  | BunkerWeb      | More than two attempts in a minute from your address. Wait a minute                                                                           |
| `429` with `auth: blocked for`, for everybody                | AdGuard Home   | Restart its container, or wait 15 minutes. Users already signed in are not affected                                                           |
| BunkerWeb's `403` page everywhere, and no DNS on the devices | BunkerWeb      | Remove the ban on the **Bans** page of the web UI, or with `docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>` |

A ban taken with BunkerWeb's defaults, before you installed this template, stays for a day.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload
   `configs/modsec-crs/adguard-home_false_positives.conf` when the **Missing Custom Configs** dialog
   lists it.
2. Create a service in **Easy** mode and pick **AdGuard Home** in the **Templates** dropdown.
   Replace `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off,
   turn on `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If AdGuard Home has another address, replace `http://adguard-home:3000` in `REVERSE_PROXY_HOST`,
   in step 2.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use AdGuard Home as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream, errors and methods

- `REVERSE_PROXY_HEADERS` removes three headers that visitors can send:
  - `Authorization`. AdGuard Home also accepts a user name and a password in this header. Without
    it, every sign-in goes through the sign-in page and its limit. The web interface does not use
    it. Scripts do: see [API clients](#api-clients).
  - `CF-Connecting-IP` and `True-Client-IP`. AdGuard Home believes them before the address that
    BunkerWeb sends. Anyone could pass for another device in the query log and in the rules for one
    client.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. AdGuard Home explains its refusals in the answer, for
  example `url already exists`. With BunkerWeb's error page, the interface showed the HTML code of
  that page instead.
- `ALLOWED_METHODS` adds `PUT` to BunkerWeb's defaults. The interface uses it to change a rewrite,
  the blocked services, the safe search, the query log and the statistics.

### Size of the requests

`MAX_CLIENT_SIZE` is `1m`, against 10 MB with the defaults. That is about 35,000 filtering rules.
AdGuard Home reads 64 KB at most, except for the filtering rules and the access lists, where it
accepts 4 MB. For a longer list, raise it to `4m`, or put the list on a web server and add its
address to the blocklists. A visitor without an account can also send requests of that size, so keep
it as low as your lists allow.

### Rates, connections and bans

BunkerWeb counts requests per client address and exact path. Devices behind one internet connection
share an address. A rate per second covers the current second and the whole one before: `30r/s`
allows a burst of 30 requests, then about 15 per second.

- `LIMIT_REQ_RATE_2` is `1000r/s` for `/dns-query`, about 500 questions per second in a row. A
  browser sends two questions for each name on a page. Three of them, opening pages with 60 names at
  the same time, sent 360 per second for two seconds. Every device of the house uses this same path,
  unless it has a ClientID. While one address asked 480 questions per second, another service behind
  the same BunkerWeb answered as fast as usual. Each ClientID is a path of its own, with a count of its
  own: a client that changes it at every question has no rate limit. List your devices under **Allowed
  clients** in AdGuard Home to refuse the others.
- `LIMIT_CONN_MAX_HTTP2` and `LIMIT_CONN_MAX_HTTP3` are `500`. BunkerWeb counts each question that
  waits for its answer. With the default of 100 and a slow upstream server, one page with 60 names
  in one browser passed the limit, and the address was banned: no more DNS for the whole house.
- `LIMIT_REQ_RATE` is `30r/s` elsewhere. With the default of two requests per second, three of five
  browsers that opened the interface together could not finish. The busiest path reached 16 in a
  second.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `401`, which AdGuard Home sends to a tab whose session has
  ended. Going back to ten old tabs gives about 40 of them, and that banned the administrator. A
  wrong password answers `403`, which still counts.

### Sign-in

AdGuard Home has its own lockout for wrong passwords. Behind a proxy it sees every visitor under the
address of BunkerWeb, even with `trusted_proxies`, so the lockout applies to everybody. The limit
for each visitor has to be in BunkerWeb.

`LIMIT_REQ_RATE_1` is therefore `2r/m` on `/control/login`: each address gets two attempts per
minute, right or wrong. Other spellings of the address count in the same limit. Somebody who keeps
guessing is banned.

- **What it costs.** After two typing mistakes, you wait for a minute. When five browsers signed in
  at the same moment from one address, the last ones got in after two minutes.
- **What it does not cover.** The attempts of several addresses still add up in AdGuard Home. With
  `auth_attempts: 20`, the administrator signs in while six addresses guess. Over IPv6, one visitor
  has as many addresses as they want, and no limit per address holds them: rely on the password.

### API clients

The Home Assistant integration, `adguardhome-sync` and the Prometheus exporters send the user name
and the password in the `Authorization` header, which this template removes. They get a `401`.

**Best:** let them reach AdGuard Home directly, on the Docker network or the local one, for example
`http://adguard-home:3000`.

**Through BunkerWeb**, allow their addresses one by one:

1. Add a custom configuration of type `server-http` to the service:

   ```nginx
   # Only these addresses may send a user name and password to AdGuard Home
   set $adguard_authorization "";
   if ($remote_addr ~ "^(192\.168\.1\.20|192\.168\.1\.21)$") {
       set $adguard_authorization $http_authorization;
   }
   ```

2. In `REVERSE_PROXY_HEADERS`, replace `Authorization ""` with
   `Authorization $adguard_authorization`.

Check the password of these clients: the sign-in limit does not apply to them.

## WAF exceptions

`configs/modsec-crs/adguard-home_false_positives.conf` holds every exception. Each one names the
addresses, the method and the fields or rules it covers. Only the three about the names of commands
apply to every address. The CRS still checks the rest.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working.

| Rules                | What was blocked                                                                                                                                                                                                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `9891100`, `9891101` | Every DNS question sent with `POST` (`920420`): `curl`, and Chromium browsers when the address is entered without `{?dns}`. With `GET`, nothing was blocked, but the CRS took 5 ms of processor time for each question, and a page of 60 names waited 0.8 s for its answers instead of 0.4 s |
| `9891110`            | 1 random password in 50 at sign-in                                                                                                                                                                                                                                                           |
| `9891120`            | 1 filtering rule in 8, such as <code>&#124;&#124;bash.org^</code>, and every list of 60. The same for access lists and the names left out of the log                                                                                                                                         |
| `9891121`            | Lists over 128 KB, about 4,500 rules                                                                                                                                                                                                                                                         |
| `9891130`            | Upstream servers with a numeric address, such as `https://1.1.1.1/dns-query` (`931100`), for the whole service or for one client                                                                                                                                                             |
| `9891131`            | Upstream servers and lists with an IPv6 address, such as `tls://[2620:fe::fe]:853` or `http://[fd00::10]/list.txt` (`932130`)                                                                                                                                                                |
| `9891140`            | Blocklists and allowlists with a numeric address, such as `http://192.168.1.10/list.txt` (`931100`)                                                                                                                                                                                          |
| `9891150`            | Certificates and keys given by their path under `/etc/letsencrypt` or `/etc/ssl` (`930120`)                                                                                                                                                                                                  |
| `9891160`            | `4294967295`, the largest number that the DNS, client and DHCP settings accept, such as a lease without an end (`942220`)                                                                                                                                                                    |
| `9891200`            | Names such as `ansible` or `docker-compose` in an address (`932260`)                                                                                                                                                                                                                         |
| `9891210`, `9891211` | The same names for a client, a DNS rewrite, a list or the account                                                                                                                                                                                                                            |

**Cost.** The CRS no longer checks:

- **Well-formed DNS questions**, headers, cookies and body included. A `GET` question holds a single
  argument, `dns`, made of letters, digits, `-` and `_`. A `POST` question has the type
  `application/dns-message` and no argument. Everything else on this address is still checked, and
  the rate limits, counted for each exact address, and the bans still apply. ModSecurity rules of your own do not run on
  these questions either.
- **The password at sign-in.** AdGuard Home compares it with a hash. The user name stays checked.
- **The content of the filtering rules, the access lists and the names left out of the query log and
  the statistics.** Past 128 KB, ModSecurity does not read the first two at all. AdGuard Home only
  accepts them from the signed-in administrator, and only matches domain names with them. The
  address, the headers and the cookies of these requests stay checked.
- **Numeric addresses**, for one rule, where AdGuard Home expects a server or a list. It contacts
  the addresses that the administrator gives, with or without a WAF.
- **Shell patterns**, for one rule, in the requests for upstream servers, clients and lists, and only
  when nothing in them looks like a shell expression: `$`, `<`, `>`, or square brackets after a slash
  around anything but an IPv6 address.
- **The largest numbers**, for one rule, in ten number fields.
- **System file names**, for one rule, in the two paths of the encryption settings. Paths that climb
  with `../` are still refused.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and
the ids of the rules that matched. A `403` with nothing in `error.log` comes from AdGuard Home:
wrong password. After a refusal by the WAF, the interface goes back to the sign-in page, and it
sometimes says **Changes saved** although nothing was.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/modsec-crs/adguard-home_false_positives.conf`](configs/modsec-crs/adguard-home_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode) on a new
installation, in front of AdGuard Home 1.0.3 (`adguard/adguardhome:v1.0.3`) on Docker 26.1, with its
limits and bans on. AdGuard Home was also tested directly over HTTPS, to tell its own errors from
BunkerWeb's, and behind BunkerWeb's defaults, to find what breaks. Unless a line says otherwise,
everything below ran on the final version. Lines marked ¹ ran before the last two exceptions,
`9891131` and `9891160`, were added. The settings and the other exceptions are the same.

| Scenario                                                                                                                                                                                                                                                                   | Result through the template                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| First-run assistant of a new container, with port 3000, then an update of AdGuard Home started from the interface                                                                                                                                                          | Complete                                                                                                                                        |
| Every window and form of the interface in Chromium: rules, lists, rewrites, blocked services, schedule, safe search, upstream servers and their test, clients, access lists, encryption, DHCP settings and static leases, query log, statistics, Apple profiles, languages | Accepted                                                                                                                                        |
| All 71 operations of the API, then the pages, their files and `/dns-query`: 6,478 requests made from AdGuard Home's OpenAPI file, with every field empty, usual, at its limits, with accents and punctuation                                                               | Same answers as directly, except for the texts and invalid addresses listed under Known limits, and for a few values that no known client sends |
| Custom rules: 300, 4,000 and 34,000 lines. Access lists: 3,000 and 20,000 entries of each kind ¹                                                                                                                                                                           | Saved in less than half a second, and read back                                                                                                 |
| 5 browsers with an empty cache sign in at once from one address ¹                                                                                                                                                                                                          | 2 at once, the others after one or two minutes                                                                                                  |
| 15 tabs open for 13 minutes ¹                                                                                                                                                                                                                                              | All still signed in, nothing refused but sign-ins over the limit                                                                                |
| 10 tabs left open after their session ended, then a new sign-in ¹                                                                                                                                                                                                          | Same as direct: about 40 `401`, no ban                                                                                                          |
| 3 Chromium browsers behind one address open pages with 60 names, with `GET`, then with `POST` and a slow upstream server ¹                                                                                                                                                 | 360 questions in the busiest second, none refused                                                                                               |
| Firefox, `curl --doh-url`, and `dnsproxy` with a ClientID ¹                                                                                                                                                                                                                | Every name resolved                                                                                                                             |
| 480 questions per second from one address, in front of another service ¹                                                                                                                                                                                                   | 95% of the answers of the other service under 60 ms, against 280 ms when the CRS reads the questions                                            |
| `CF-Connecting-IP`, `True-Client-IP`, `X-Real-IP` and `X-Forwarded-For` forged by a client ¹                                                                                                                                                                               | The query log shows the real address                                                                                                            |
| Passwords guessed from six addresses at once, with `auth_attempts: 20`. Then 17 spellings of the sign-in address, HTTP/1.1 and HTTP/2 ¹                                                                                                                                    | The administrator signs in from another address. Every spelling counts in the same limit                                                        |
| `Authorization` header sent by a visitor ¹                                                                                                                                                                                                                                 | Never reaches AdGuard Home                                                                                                                      |
| `adguardhome-sync` (200 rewrites at once), a Prometheus exporter and the library of the Home Assistant integration, with the `server-http` configuration above ¹                                                                                                           | Accepted. Without it, `401`                                                                                                                     |
| 11,509 requests with realistic rules, names, servers, lists, paths and passwords, in English and French                                                                                                                                                                    | 176 refused. With the defaults, 2,563                                                                                                           |
| 10,000 questions about popular domain names                                                                                                                                                                                                                                | None refused, before the template was written                                                                                                   |
| 40 requests of 0.9 MB at once without a session ¹                                                                                                                                                                                                                          | 28 MB of disk, 103 MB of memory                                                                                                                 |
| Clients, DNS rewrites, searches and the account named `ansible` or `docker-1`                                                                                                                                                                                              | None refused, through the API and in Chromium                                                                                                   |
| 207 requests with such a name in each field and part of an address, on the CRS alone                                                                                                                                                                                       | None refused. Without these rules, 192                                                                                                          |

<details>
<summary>Attack requests sent through the template</summary>

42 typical payloads (8 SQL injection, 7 XSS, 7 file access, 8 command injection, 6 template
injection, 6 others) were sent to each place below, with the rate limits and bans off so that each
request was judged by the CRS alone.

| Place                                                                                                                                                                       | Blocked, defaults   | Blocked, template                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------ |
| Password at sign-in, filtering rules, access lists, names left out of the log                                                                                               | 41 of 42            | None: not checked                                      |
| Upstream servers, fields of a client, addresses of the lists                                                                                                                | 41 of 42            | 40 of 42: `http://192.168.1.1/shell.txt?cmd=id` passes |
| Paths of the certificate and of the key                                                                                                                                     | 41 of 42            | 40 of 42: `/etc/passwd%00` passes                      |
| 24 other places: user name, query strings, the same fields sent as a form, with another content type or on another address, names of lists, rewrites, search, DNS questions | 41 of 42            | The same                                               |
| Cookies, then headers and ClientID, then paths, except on well-formed DNS questions                                                                                         | 40, 23 and 22 of 42 | The same                                               |

260 raw requests also tried to use the exception for filtering rules on something else (encoded or
doubled slashes, `..`, letter case, other methods and content types). The only ones that keep it are
other spellings of the same two addresses, and `PUT`, which AdGuard Home answers with `405`.

802 shell expressions, such as `/e[t]c/passwd`, `$(id)` and `<(id)`, were sent through the exception
for IPv6 addresses: as a server, as the address or the name of a list, alone or after a real
address, and written with `\u0024`. All of them were refused.

256 more tried to pass for a DNS question: a second argument, an encoded character, padding, another
method, type, spelling or address. None of them skipped the CRS.

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/adguard-home/template.json
pre-commit run --all-files
```

`nginx -t` also passes in the BunkerWeb container with the template imported. `crs-linter` ran on a
copy of `adguard-home_false_positives.conf`, with empty tag and exclusion lists (`tags`, `excl`):

```bash
crs-linter -v 4.30.0 -t tags -f excl -E excl -T tests -d . -r rules/adguard-home_false_positives.conf
```

It reports only the missing `ver` action, tags and tests, which do not apply to templates.

## Known limits

- **Speed.** BunkerWeb adds about 5 ms to a DNS question. A page of 60 names waits 0.4 s for its
  answers, against 0.25 s directly.
- **More than a household.** BunkerWeb opens a new connection to AdGuard Home for each question, and
  Linux keeps the closed ones for a minute. After half a minute at 480 questions per second, they
  slowed down the other services too. If you expect that much, let Linux use them again, with this
  in the BunkerWeb service of your Compose file:

  ```yaml
  sysctls:
    - net.ipv4.tcp_tw_reuse=1
  ```

- **Slow connections.** BunkerWeb closes a transfer that stops for 10 seconds. Saving or opening a
  long list over a bad connection can fail. Try again.
- **Some texts are still refused**: `/etc/hosts`, `grep` or `sleep(8h)` in the name of a list or of
  a client, in a comment between upstream servers, and the name `whoami.akamai.net` outside the
  filtering rules.
- **Scripts that send an invalid address**, in the DHCP settings for example: BunkerWeb closes the
  connection instead of passing on the `400` and its message. The interface checks the addresses
  before it sends them.
- **First-run assistant through BunkerWeb**: 1 random password in 50 is refused there. Do it
  directly.
- **Not tested**: HTTP/3, a certificate from Let's Encrypt, Apple devices, Android's and AdGuard's
  own applications, addresses handed out by the DHCP server (only its settings were tested), and
  versions before AdGuard Home 1.0.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

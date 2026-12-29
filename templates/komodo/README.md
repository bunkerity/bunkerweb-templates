<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/komodo.svg" alt="Komodo logo" width="96" height="96" />
</p>

<h1 align="center">Komodo</h1>

<p align="center">Docker deployment manager template with terminals, remote agents and webhooks</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Komodo-2.4.0-248651?labelColor=1d6f93&style=flat" alt="Komodo 2.4.0" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-komodo-for-the-proxy">Configure Komodo</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, Komodo cannot save most compose files, environments and scripts, a stack
named `node` cannot be opened, and terminals, webhooks and passkeys do not work. This template lets
the code that Komodo runs through, limits the sign-in attempts, and keeps the OWASP CRS in blocking
mode.

> [!WARNING]
> An administrator signed in to Komodo controls every server it manages. The WAF does not judge the
> commands of a signed-in user, and sees nothing inside a terminal. Read
> [Protect the access](#protect-the-access) before you publish Komodo on the Internet.

## At a glance

| Fact        | Value                                       |
| ----------- | ------------------------------------------- |
| Template id | `komodo`                                    |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Komodo 2.4.0 |
| Requires    | `BunkerWeb >= 1.6.18`                       |
| Configs     | 1 (modsec-crs)                              |
| Rule ids    | `9897000` to `9897999`                      |
| Upstream    | `http://komodo-core:9120`                   |

## Prerequisites

- Komodo Core 2.4 in a container named `komodo-core`, on a Docker network that BunkerWeb shares.
- A running BunkerWeb with its web UI, 1.6.18 or later: earlier versions give another number to the
  rule that refuses bodies over 128 KB. Only 1.6.20 was tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation.
- A hostname of its own, such as `komodo.example.com`.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate.

## Configure Komodo for the proxy

Set this variable on the Core container, then recreate it:

```yaml
environment:
  KOMODO_HOST: "https://komodo.example.com"
```

`KOMODO_HOST` is the public address. Komodo builds the OpenID Connect returns, the addresses of the
webhooks and the passkeys from it.

Leave `KOMODO_TRUSTED_PROXIES` empty when BunkerWeb reaches Komodo over a private network, which is
the case of a Docker network. Komodo then reads the address of the visitor that BunkerWeb sends, for
its own limit of attempts and for the address lists of the API keys.

**Port 9120.** A client that reaches it skips BunkerWeb. Do not publish it, or bind it to
`127.0.0.1`.

**OpenID Connect.** The return address to register at the provider is
`https://komodo.example.com/auth/oidc/callback`.

**Remote Periphery agents.** Set `PERIPHERY_CORE_ADDRESS` to `komodo.example.com` on each agent. It
connects to Core through BunkerWeb: the server that it manages needs no open port.

**Webhooks.** Set `KOMODO_WEBHOOK_SECRET`, or a secret on each resource. The WAF does not read the
body of a webhook, and Komodo refuses what is not signed with the secret.

### Protect the access

These protections are off by default:

- **Two-factor sign-in.** Turn on a passkey or the codes of an authenticator application in the
  **Profile** page of each user.
- **Addresses.** In BunkerWeb, `USE_WHITELIST` alone refuses no address. To let only your networks
  in, set `USE_GREYLIST` to `yes` and `GREYLIST_IP` to their addresses. The agents and the servers
  that send webhooks need to be on the list too.
- **Terminals.** `PERIPHERY_DISABLE_TERMINALS` and `PERIPHERY_DISABLE_CONTAINER_TERMINALS` set to
  `true` on an agent turn them off for its server.
- **API keys.** Give each key an expiry date and the list of addresses allowed to use it.
- **Accounts.** A new account stays disabled until an administrator enables it.
  `KOMODO_DISABLE_USER_REGISTRATION` set to `true` closes the sign-up form.

### Locked out

| What you see                            | Who blocks you | What to do                                                                                                                                    |
| --------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `429` with a message, for a few seconds | Komodo         | Five failures in 15 seconds from one address. Wait 15 seconds                                                                                 |
| `429` at sign-in, with BunkerWeb's page | BunkerWeb      | The hourly limit of your address is used up. Attempts leave the count one hour after they were made                                           |
| BunkerWeb's `403` page everywhere       | BunkerWeb      | Remove the ban on the **Bans** page of the web UI, or with `docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>` |

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload
   `configs/modsec-crs/komodo_false_positives.conf` when the **Missing Custom Configs** dialog
   lists it.
2. Create a service in **Easy** mode and pick **Komodo** in the **Templates** dropdown.
   Replace `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off,
   turn on `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If Komodo has another address, replace `http://komodo-core:9120` in `REVERSE_PROXY_HOST`
   in step 2, and in `REVERSE_PROXY_HOST_1` and `REVERSE_PROXY_HOST_2` in step 3.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Komodo as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream, terminals and agents

- `REVERSE_PROXY_URL_1` is `/ws/`: live updates, terminals and remote agents are WebSockets. Komodo
  sends a ping at least every 30 seconds, so the default timeout of 60 seconds is enough.
- `REVERSE_PROXY_URL_2` is `/terminal/execute`, which returns the output of a command while it runs.
  `REVERSE_PROXY_BUFFERING_2` is `no` so that each line arrives at once, and
  `REVERSE_PROXY_READ_TIMEOUT_2` is `3600s`: a command silent for more than 60 seconds would be cut.
- `REVERSE_PROXY_HEADERS` and its two numbered versions replace `X-Forwarded-For` with the address
  that BunkerWeb sees. Without them, Komodo believes an address made up by a visitor who comes from
  a private network.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. Komodo explains its refusals in the answer, and the
  interface and scripts read it.

### Rates, bans and passkeys

BunkerWeb counts requests per client address and exact path. A rate per second covers the current
second and the whole one before: `30r/s` allows a burst of 30 requests, then about 15 per second.

- `LIMIT_REQ_RATE` is `30r/s`. Five browsers behind one address, opening a page every second,
  sent up to 14 requests in two seconds to the same address.
- `LIMIT_REQ_RATE_2` is `60r/s` on `/user`, which every page asks for several times: the same five
  browsers sent 27 requests in two seconds.
- `LIMIT_REQ_RATE_1` is `60r/h` on the addresses that take a password or a code. Komodo stops an
  address for 15 seconds after five failures, which still leaves more than a thousand tries per
  hour. Each address of the list has its own count.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `401` and `429`. Komodo sends `401` to old tabs whose session
  has ended. It sends `429` to a whole address for 15 seconds after five failures, and counts as one
  every live-update connection closed before it signed in: a few pages opened and closed quickly are
  enough, with or without BunkerWeb. Wrong passwords stay covered by the hourly limit, which refuses
  further tries without banning.
- `PERMISSIONS_POLICY` is BunkerWeb's default list with two changes: `publickey-credentials-create`
  and `publickey-credentials-get` are allowed for Komodo. Without them, the browser refuses
  passkeys.

## WAF exceptions

`configs/modsec-crs/komodo_false_positives.conf` holds every exception. Each one names the addresses
and the fields or rules it covers. The CRS still checks the rest.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working.

| Rules                                      | What was blocked                                                                                                                     |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `9897100`, `9897110`, `9897120`, `9897130` | Compose files, environments, Dockerfiles, scripts, commands, log searches, secrets and URLs, and every resource named like a program |
| `9897140`                                  | Resource syncs, compose files, Dockerfiles, scripts and logos over 128 KB                                                            |
| `9897150`                                  | Random passwords at sign-in and sign-up                                                                                              |
| `9897160`                                  | OpenID Connect when Komodo or the provider has a numeric address (`931100`)                                                          |
| `9897170`                                  | Terminals opened with a command, or on a container named like a program                                                              |
| `9897180`                                  | Remote agents, which send no `User-Agent`, and servers named like a program                                                          |
| `9897190`                                  | GitHub and GitLab webhooks, and every one of them over 128 KB                                                                        |
| `9897200`                                  | The pages of configs, secrets, volumes and images named like a protected file, and three files of the interface                      |
| `9897500`                                  | Logs, compose files and command output that quote an error message or source code, in the answers                                    |

**Cost.** The CRS no longer checks:

- **The code, commands, texts and secrets of the API.** Komodo answers `401` to anyone who is not
  signed in. The other fields are looked at first: a sign of an attack in a name, an identifier, a
  folder or a URL, and the whole request goes through the CRS.
- **The body over 128 KB of twelve writes**: creation and edit of a sync, a stack, a build or an
  action, the three writes of a file, and the logo. All need a session.
- **Passwords**, at sign-in, at sign-up and in the account forms.
- **The command in the address of a terminal**, which Komodo runs only after the sign-in.
- **The body of webhooks.** The URL, the headers and the cookies stay checked.
- **Leaks in the answers** under `/read`, `/write`, `/execute`, `/docs` and `/client`, and of
  `/terminal/execute`.

BunkerWeb checks the opening of a WebSocket, then nothing of what goes through it: neither the keys
typed in a terminal, nor what an agent sends.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/modsec-crs/komodo_false_positives.conf`](configs/modsec-crs/komodo_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode) on a new
installation, in front of Komodo 2.4.0 with MongoDB 8, its limits and bans on. Periphery drove a
separate Docker engine with Swarm. The lines marked ¹ come from a test bench without Komodo:
BunkerWeb with this template, in front of a server that accepts everything. The line marked ² ran
before three settings were added or changed: the `X-Forwarded-For` header, `429` left out of the ban
codes and the rate of `/user`. That rate came last: only the lines about the five browsers and the
guessed passwords ran after it.

| Scenario                                                                                                                                                | Result                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 8,765 requests made from Komodo's code: usual values, code, accents, large bodies ¹                                                                     | 30 refused: 23 with values no client sends, 7 over 128 KB in the form described in Known limits. Without the template: 1,439 |
| The 695 entries of the API and pages of the interface, called on Komodo with real servers, stacks, deployments, builds, repositories, syncs and a swarm | None refused by BunkerWeb. 9 only answer with an error in this set-up (see Known limits)                                     |
| Every section of the interface in Chromium, a stack created, a script edited and run, a terminal                                                        | No request refused, no error in the console                                                                                  |
| Sign-up, wrong password, authenticator code, recovery code, passkey, OpenID Connect with Dex                                                            | Signed in, or refused by Komodo as expected                                                                                  |
| Terminals on a server, a container, a stack service and a deployment: resize, 100,000 lines                                                             | Complete                                                                                                                     |
| The same terminals and the live updates, without activity ²                                                                                             | Still open after 10 minutes                                                                                                  |
| Command output through the API: line by line, 2.7 MB, and silent for 75 seconds                                                                         | Complete                                                                                                                     |
| Signed GitHub and GitLab webhooks on every resource, up to 473 KB                                                                                       | Accepted. A wrong signature gets `401`                                                                                       |
| Three remote agents behind one address, one of them cut for 20 seconds                                                                                  | Connected, then back by itself                                                                                               |
| Komodo's own command-line client, with an API key and with a signing key                                                                                | Lists, a deployment, an action and variables                                                                                 |
| 5 browsers with an empty cache at once from one address                                                                                                 | No request refused by BunkerWeb, no ban                                                                                      |
| 60 requests with a session token that Komodo no longer accepts                                                                                          | `401`, then `429`, from Komodo. No ban                                                                                       |
| An address made up in `X-Forwarded-For` or `X-Real-IP`                                                                                                  | Ignored: Komodo records the real one                                                                                         |
| Passwords guessed, with 22 spellings of the addresses                                                                                                   | `429` after 60 tries on the password, the generic and the code addresses, no ban. The spellings that sign in share the count |

<details>
<summary>Attack requests sent through the template ¹</summary>

53 typical payloads (SQL injection, XSS, file access, command injection, template injection and
others) were sent to each place, with the rate limits and bans off.

| Place                                                                                                             | Blocked, defaults | Blocked, template                                  |
| ----------------------------------------------------------------------------------------------------------------- | ----------------- | -------------------------------------------------- |
| Compose file, environment, script, command, log search, passwords, body of a signed webhook                       | 51 of 53          | None: not checked                                  |
| Command in the address of a terminal                                                                              | 51 of 53          | 3 of 53                                            |
| Folders, file paths, links, addresses of servers and alerts, logo                                                 | 51 of 53          | 50 of 53                                           |
| 33 other places: names, identifiers, tags, user name, codes, unknown fields, query strings, OpenID Connect return | 51 to 53 of 53    | 51 to 53 of 53                                     |
| The same fields sent to another address, under another name or with another method                                | 51 to 53 of 53    | 51 to 53 of 53                                     |
| The same fields sent as a form                                                                                    | 51 to 53 of 53    | 51 to 53 of 53, except the body of a webhook: none |

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/komodo/template.json
pre-commit run --all-files
```

## Known limits

- Two forms of the API exist: `/write/UpdateStack`, which the interface uses, and `/write` with the
  name of the operation in the body, which the Rust and command-line clients use. With the second, a
  body over 128 KB is refused with `400`. The limit of 128 KB also applies to every write outside the
  twelve listed above, such as the value of a variable.
- When a few pages are opened and closed quickly, Komodo answers `429` to the whole address for up to
  15 seconds. It does so without BunkerWeb too. If many people share one address, raise
  `KOMODO_AUTH_RATE_LIMIT_MAX_ATTEMPTS`.
- A command sent through `/terminal/execute` that stays silent for more than an hour is cut.
- **Reached Komodo, without success**: the exchange of a token from an outside issuer, the supporter
  key and logo, the cancellation of an operation when none runs, and the update check of a deployment
  whose registry has no HTTPS.
- **Not tested**: sign-in with GitHub or Google, builders on AWS, real GitHub or GitLab servers,
  third-party tools such as MCP servers, HTTP/3, a certificate from Let's Encrypt and FerretDB
  instead of MongoDB.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

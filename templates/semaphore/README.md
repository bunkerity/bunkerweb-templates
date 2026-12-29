<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/semaphore.svg" alt="Semaphore UI logo" width="96" height="96" />
</p>

<h1 align="center">Semaphore UI</h1>

<p align="center">Ansible and Terraform interface template with live logs, remote runners and webhooks</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Semaphore_UI-2.20.26-248651?labelColor=1d6f93&style=flat" alt="Semaphore UI 2.20.26" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-semaphore-for-the-proxy">Configure Semaphore</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, Semaphore cannot save an Ansible template: the word `ansible` alone is
refused. Edits, webhooks, remote runners and restored backups are refused too, and the live log
stops after a minute of silence. This template lets the code that Semaphore runs through, limits the
sign-in attempts that Semaphore does not limit, and keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                               |
| ----------- | --------------------------------------------------- |
| Template id | `semaphore`                                         |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Semaphore UI 2.20.26 |
| Requires    | `BunkerWeb >= 1.6.18`                               |
| Configs     | 1 (modsec-crs)                                      |
| Rule ids    | `9895000` to `9895999`                              |
| Upstream    | `http://semaphore:3000`                             |

## Prerequisites

- Semaphore UI 2.20 in a container named `semaphore`, on a Docker network that BunkerWeb shares.
- A running BunkerWeb with its web UI, 1.6.18 or later: earlier versions give another number to the
  rule that refuses bodies over 128 KB. Only 1.6.20 was tested. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation.
- A hostname of its own, such as `semaphore.example.com`.
- For a public hostname, port 80 open to the Internet, so Let's Encrypt can issue the certificate.

## Configure Semaphore for the proxy

Set these variables on the Semaphore container, then recreate it:

```yaml
environment:
  SEMAPHORE_WEB_ROOT: "https://semaphore.example.com"
  SEMAPHORE_TOTP_ENABLED: "true"
  SEMAPHORE_TOTP_ALLOW_RECOVERY: "true"
```

- `SEMAPHORE_WEB_ROOT` is the public address. Semaphore builds the links of its messages, the
  OpenID Connect returns and the addresses of its webhooks from it. It also makes the session cookie
  `Secure`, and refuses every write that comes from a page of another site.
- The two others turn on the codes of an authenticator application (recommended).

If you use the audit log, two more values let it show the address of the visitor instead of the
address of BunkerWeb. The network must be a JSON list, or Semaphore does not start:

```yaml
SEMAPHORE_AUDIT_INSTANCE_ID: "main"
SEMAPHORE_AUDIT_TRUSTED_PROXY_CIDRS: '["172.18.0.0/16"]'
```

This command prints the network:

```bash
docker network inspect <network> --format '{{(index .IPAM.Config 0).Subnet}}'
```

**Port 3000.** A client that reaches it skips BunkerWeb. Do not publish it, or bind it to
`127.0.0.1`.

**OpenID Connect.** The return address to register at the provider is
`https://semaphore.example.com/api/auth/oidc/<provider>/redirect`.

**Remote runners.** Set `SEMAPHORE_WEB_ROOT` to the same public address on each runner. A runner
that registers itself is inactive: turn it on in the **Runners** page. Mark it as default if your
templates have no runner tag, or tasks fail with `no runners available`.

**Webhooks.** Give every integration an authentication method: GitHub, token or HMAC. The WAF does
not read the body of a webhook, and without a method, anyone who knows its address can start the
task.

### Locked out

| What you see                                   | Who blocks you | What to do                                                                                                                                    |
| ---------------------------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `429` at sign-in, with the code or to recover  | BunkerWeb      | The hourly limit of your address is used up. Attempts leave the count one hour after they were made                                           |
| BunkerWeb's `403` page everywhere              | BunkerWeb      | Remove the ban on the **Bans** page of the web UI, or with `docker exec <bunkerweb container> bwcli unban <your address> -service <hostname>` |
| `CROSS_ORIGIN_REQUEST_BLOCKED` with every save | Semaphore      | `SEMAPHORE_WEB_ROOT` is not the address in your browser                                                                                       |

Semaphore never blocks an account or an address.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload
   `configs/modsec-crs/semaphore_false_positives.conf` when the **Missing Custom Configs** dialog
   lists it.
2. Create a service in **Easy** mode and pick **Semaphore UI** in the **Templates** dropdown.
   Replace `www.example.com` with your hostname. If the name is private, turn Let's Encrypt off,
   turn on `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If Semaphore has another address, replace `http://semaphore:3000` in `REVERSE_PROXY_HOST` in step 2
   and in `REVERSE_PROXY_HOST_1` in step 3.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Semaphore as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and live log

- `REVERSE_PROXY_URL_1` is `/api/ws`, the WebSocket that brings the task logs and statuses to the
  page. Semaphore sends a ping every 108 seconds, and BunkerWeb closes a silent connection after 60:
  `REVERSE_PROXY_READ_TIMEOUT_1` is `300s`, on this address only.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. Semaphore explains its refusals in the answer, and
  scripts read it.

### Methods and sizes

- `ALLOWED_METHODS` adds `PUT` and `DELETE`, which every edit needs, `OPTIONS` for webhooks, and
  `LOCK` and `UNLOCK` for the Terraform state (paid editions).
- `MAX_CLIENT_SIZE` is `50m`, against 10 MB with the defaults. GitHub webhooks go up to 25 MB, and
  a Terraform state or a backup can be larger than 10 MB. Lower it if you use none of them.

### Rates and bans

BunkerWeb counts requests per client address and exact path. A rate per second covers the current
second and the whole one before: `30r/s` allows a burst of 30 requests, then about 15 per second.

- `LIMIT_REQ_RATE` is `30r/s`. Three busy runners behind one address sent 3 requests per second on
  average and 5 at most, all to the same path. Raise it beyond about ten runners behind one address.
- `LIMIT_REQ_RATE_1` is `60r/h` on `/api/auth/login`. Semaphore accepts any number of passwords, so
  this limit is the only one. Each display of the sign-in page counts too, so it means about 30
  sign-ins per hour and per address. Raise it if many people share one. The same address with a
  slash at the end has its own count.
- `LIMIT_REQ_RATE_2` is `20r/h` on `/api/auth/verify` and `/api/auth/recovery`, each counted apart.
  A code has six digits.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `401`, which Semaphore sends to old tabs whose session has
  ended, and to the sign-in page. Wrong passwords answer `401` too: the hourly limit covers them,
  and its `429` still counts towards a ban.

These limits are per address. Somebody with many addresses gets more tries: use long passwords and
the codes.

## WAF exceptions

`configs/modsec-crs/semaphore_false_positives.conf` holds every exception. Each one names the
addresses and the fields or rules it covers. The CRS still checks the rest.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions stop working.

| Rules                                      | What was blocked                                                                                                                |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `9895100`, `9895110`, `9895120`            | Every Ansible template (`932260`), every variable group with a secret (`930120`), most variables, inventories, scripts and URLs |
| `9895130`                                  | Random passwords, and an account named `ansible`                                                                                |
| `9895140`                                  | OpenID Connect returns from a provider with a numeric address (`931100`)                                                        |
| `9895150`, `9895160`, `9895170`, `9895180` | The Ansible results of a task, the list of playbooks of a repository, and two task numbers, `2147483648` and `4294967296`       |
| `9895190`                                  | One kind of event in the filter of the audit log                                                                                |
| `9895200`                                  | GitHub pull requests, many pushes, Terraform states and backups, and every one of them over 128 KB                              |
| `9895210`                                  | Every registration and every log of a remote runner, sent without a `Content-Type` header (`920340`, `920640`)                  |
| `9895500`                                  | Task logs that quote an error message or source code, and the description of the API, in the answers                            |

**Cost.** The CRS no longer checks:

- **The text and code of projects, templates, tasks, schedules, keys, applications and runners.**
  Only a signed-in user can send it. The other fields are looked at first: a sign of an attack in
  one of them, or in the address of a repository, and the whole request goes through the CRS.
  `last_task`, which the interface sends back with a template and Semaphore ignores, is not looked
  at.
- **Passwords**, at sign-in and in the account forms.
- **The body of webhooks, Terraform states and restored backups.** The URL, the headers and the
  cookies stay checked.
- **What runners send.** Semaphore accepts it only with the token of a runner.
- **Leaks in the answers** under `/api/project`, `/api/projects`, `/api/tasks`, `/api/events`,
  `/api/audit` and `/api/internal/runners`, and in `/swagger/api-docs.yml`, the description of the API.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/modsec-crs/semaphore_false_positives.conf`](configs/modsec-crs/semaphore_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode) on a new
installation, in front of Semaphore UI 2.20.26 (`semaphoreui/semaphore:v2.20.26`, free edition,
SQLite) with three remote runners, its limits and bans on. The lines marked ¹ come from a test bench
without Semaphore: BunkerWeb with this template, in front of a server that accepts everything. Lines
marked ² ran before the last corrections: `last_task` and public keys left out of the search for
signs, and the description of the API. The last correction, the slash at the end of the sign-in
addresses, came after every line but the one about guessed passwords.

| Scenario                                                                                                                                         | Result                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| 8,173 requests made from Semaphore's code, on its 373 API entries: usual values, code, accents, large bodies ¹                                   | 4 refused, all with values no client sends. Without the template: 2,905                   |
| The same 373 entries and the 54 pages, called on Semaphore ²                                                                                     | All reached it. 81 only answer with an error in this set-up (see Known limits)            |
| Every page in Chromium, then keys, repositories, inventories, variables, schedules, applications, users, templates, tokens and a restored backup | All saved                                                                                 |
| Tasks with Ansible, Bash, Python, Terraform, OpenTofu and Terragrunt on remote runners, with a survey, a stop and a confirmation ²               | All succeeded                                                                             |
| A 10,000-line log, downloaded (1.8 MB)                                                                                                           | Complete                                                                                  |
| Live log connection without activity                                                                                                             | Still open after 10 minutes ²                                                             |
| Signed webhooks: GitHub, token and HMAC, up to 376 KB ²                                                                                          | Task started                                                                              |
| Backup of 688 KB restored ²                                                                                                                      | Restored                                                                                  |
| Authenticator code, recovery code ², OpenID Connect with Dex                                                                                     | Signed in                                                                                 |
| Semaphore's own command-line client, with an API token ²                                                                                         | Lists, a task followed to its end and a backup                                            |
| 5 browsers with an empty cache at once from one address ²                                                                                        | 490 requests, none refused                                                                |
| 60 requests from old tabs whose session has ended ²                                                                                              | `401` from Semaphore, no ban                                                              |
| A write sent from a page of another site ²                                                                                                       | Refused by Semaphore (`403`)                                                              |
| Passwords and codes guessed, with 14 spellings of the address                                                                                    | `429` after 60 passwords, 20 codes and 20 recovery codes. A slash at the end counts apart |

<details>
<summary>Attack requests sent through the template ¹</summary>

53 typical payloads (SQL injection, XSS, file access, command injection, template injection and
others) were sent to each place, with the rate limits and bans off.

| Place                                                                                                           | Blocked, defaults | Blocked, template                                  |
| --------------------------------------------------------------------------------------------------------------- | ----------------- | -------------------------------------------------- |
| Password at sign-in, of a user and of a key; variables, message and description; name of a runner               | 51 to 53 of 53    | None: not checked                                  |
| Body of a webhook, of a restored backup and of a Terraform state                                                | 51 of 53          | None: not checked                                  |
| Addresses of repositories, hosts, webhooks and secret storages                                                  | 51 of 53          | 44 of 53: internal addresses and paths are allowed |
| 25 other places: user name, code, types, colours, numbers, unknown fields, query strings, OpenID Connect return | 51 to 53 of 53    | 51 of 53                                           |
| The loosened fields of a form or a task, sent to another address, as a form or with another method              | 51 to 53 of 53    | 51 of 53                                           |

</details>

These checks pass, run from the root of the repository:

```bash
jq . templates/semaphore/template.json
pre-commit run --all-files
```

`nginx -t` also passes in the BunkerWeb container with the template imported.

## Known limits

- An inventory, a variable group or any other form over 128 KB is refused with `400`. A static
  inventory of 2,300 hosts passes, one of 3,000 does not. Keep larger ones in the repository, as a
  file.
- A webhook sent as `text/plain` is refused (`920420`). Use JSON or a form.
- A transfer that stops for more than 10 seconds is cut. This is BunkerWeb's default for all
  services (`CLIENT_BODY_TIMEOUT` and `SEND_TIMEOUT`).
- When a task writes thousands of lines at once, Semaphore closes the live log connection, with or
  without BunkerWeb. The log is complete when you reload the page.
- **Paid editions**: roles, workflows, project runners, the export of the audit log and the Terraform
  state were called, but the free edition refuses them. Their methods and request bodies pass on the
  test bench ¹.
- **Not tested**: LDAP, external secret storages, PowerShell and Pulumi tasks (their
  tools were missing on the runners), real GitHub or GitLab servers, HTTP/3, a certificate
  from Let's Encrypt and other databases than SQLite.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

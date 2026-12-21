<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/proxmox.svg" alt="Proxmox VE logo" width="96" height="96" />
</p>

<h1 align="center">Proxmox VE</h1>

<p align="center">Hypervisor web interface template with console and API tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Proxmox_VE-9.3.1-248651?labelColor=1d6f93&style=flat" alt="Proxmox VE 9.3.1" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a>
</p>

Serve the [Proxmox VE](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview)
web interface, its API and the browser consoles at the root of a dedicated hostname. The template
keeps the WebSocket consoles open while they are idle, stops password guessing on the sign-in
route and lets the interface do its normal work with the CRS in blocking mode: sign in, create a
virtual machine, save notes and comments, change a password.

## At a glance

| Fact        | Value                                           |
| ----------- | ----------------------------------------------- |
| Template id | `proxmox-ve`                                    |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Proxmox VE 9.3.1 |
| Configs     | 4 (modsec-crs)                                  |
| Rule ids    | `9886000` to `9886999`                          |
| Upstream    | `https://192.168.1.10:8006`                     |

## Prerequisites

- A Proxmox VE node that BunkerWeb can reach on port 8006. `pveproxy` answers HTTPS with its own
  certificate, which the template does not verify (`REVERSE_PROXY_SSL_VERIFY` keeps its default
  `no`). In a cluster, point the template at one node: `pveproxy` forwards calls for the other
  nodes itself.
- A running BunkerWeb 1.6.20 with its web UI. The
  [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the installation
  and the setup wizard.
- A hostname such as `pve.example.com` that points to BunkerWeb. The template assumes Proxmox VE
  is mounted at `/`.
- A certificate for that hostname: keep Let's Encrypt on for a public name. Otherwise turn it off
  and set up a
  [custom certificate](https://docs.bunkerweb.io/latest/features/#custom-ssl-certificate)
  (`USE_CUSTOM_SSL`, then `CUSTOM_SSL_CERT` and `CUSTOM_SSL_KEY`, or `CUSTOM_SSL_CERT_DATA` and
  `CUSTOM_SSL_KEY_DATA` to paste the text). Without either, BunkerWeb serves a self-signed
  certificate and browsers warn.

## Configure Proxmox VE for the proxy

- Let `pveproxy` answer BunkerWeb only, so clients cannot bypass it on port 8006. Proxmox VE
  reads `ALLOW_FROM`, `DENY_FROM` and `POLICY` from `/etc/default/pveproxy`, as the
  [pveproxy manual](https://pve.proxmox.com/pve-docs/pveproxy.8.html) describes. This README does
  not test that setting.
- The node sees only the address of BunkerWeb. A fail2ban rule on the node would ban BunkerWeb for
  everyone, so rely on the sign-in rate of this template (see [Request rates](#request-rates)).
- For WebAuthn, set the origin and the relying party id of the datacenter to the public
  hostname. This README does not test WebAuthn.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload the four files from `configs/modsec-crs/` when
   the **Missing Custom Configs** dialog lists them.
2. Create a service in **Easy** mode and pick **Proxmox-ve** in the **Templates** dropdown. Replace
   `pve.example.com` with your hostname. Turn Let's Encrypt off if the name is private or you
   provide a certificate.
3. In step 2, replace `https://192.168.1.10:8006` with the address of your node, keeping the
   scheme and the port. Keep the path at `/`.
4. Walk the other steps, save, wait about 20 seconds for BunkerWeb to apply them, then sign in
   through the public hostname.

## Settings

### Upstream, consoles and errors

`REVERSE_PROXY_WS` is on for the noVNC and xterm.js consoles. BunkerWeb closes a proxied
connection that stays silent for 60 seconds by default, and the noVNC console is silent while
nothing changes on the screen of the virtual machine. The template raises
`REVERSE_PROXY_READ_TIMEOUT` and `REVERSE_PROXY_SEND_TIMEOUT` to `3600s`, so an idle console stays
open for an hour.

**Cost:** a client that opens a connection and then goes silent holds a worker connection for up
to an hour. Lower both values if you do not leave consoles open.

`REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. With BunkerWeb's default, an error from Proxmox VE (a
`400` that names the field that is wrong, a `500` with the reason) is replaced by BunkerWeb's error
page, and the interface and API clients lose the message.

### Methods and uploads

`ALLOWED_METHODS` is `GET|POST|HEAD|PUT|DELETE`: the API creates with `POST`, edits with `PUT` and
removes with `DELETE`.

`MAX_CLIENT_SIZE` is `128m`. BunkerWeb keeps an upload in memory while the CRS reads it. In a
container limited to 2.4 GB, the memory of the container peaked about 450 MB above its idle level
for an upload of 50 MB, 890 MB for 100 MB and 1.35 GB for 150 MB, and uploads of 300 MB and more
killed an nginx worker. Raise the limit only together with the memory of BunkerWeb. For a large
ISO image, use the **Download from URL** button, where the node fetches the image itself (a 71 MB
download passed through the template), or copy the file to the node.

### Request rates

BunkerWeb limits the requests per client address and exact path. `LIMIT_REQ_RATE` is `10r/s`: the
busiest view of the interface, the system log of a node, asks for the same path about once per
second, and a cold page load fetches about 35 static files within a second.

`LIMIT_REQ_RATE_1` is `5r/m` on `^/api2/(json|extjs)/access/ticket$`, the route that receives
every sign-in and every ticket renewal. BunkerWeb counts rejected requests too. It counts per
client address and per exact path, so `/api2/json/access/ticket` and `/api2/extjs/access/ticket`
each allow five requests per minute from one address. Five requests per minute on a path leave
room for three mistyped passwords and the real one. The sixth request on the same path within a
minute answers `429`. A guessing client that alternates both paths gets about ten attempts per
minute from one address.

> [!WARNING]
> A user who sends a sixth sign-in request on the same path within a minute gets a `429` and has
> to wait. The rate counts every client behind the same address, so do not lower it for an office
> whose users sign in through one gateway.

Repeated `401`, `403`, `404` and `429` answers also count toward BunkerWeb's bad behavior ban. An
expired session makes the interface ask two paths three times each, answered with six `401`, and
then show the sign-in window. That stays under the default limit of ten denied requests in a
minute. Past it, BunkerWeb bans the client address from this service for 24 hours and every request
gets a bare `403` page. A password manager or a script that retries a sign-in can cause that. Lift
the ban on the **Bans** page of the web UI, or run `bwcli unban <ip>` on the BunkerWeb host.

### Antibot

`USE_ANTIBOT` stays `no`. API clients with a token and the consoles cannot solve a challenge.

### API clients

An API client sends its token to the public hostname, with the same path as on the node:

```sh
curl -H 'Authorization: PVEAPIToken=user@realm!tokenid=<secret>' \
  https://pve.example.com/api2/json/nodes
```

With a certificate from a private certificate authority, pass that authority's certificate with
`--cacert <ca-file>`. With a self-signed certificate, pass the certificate itself the same way. Do
not turn certificate checks off with `-k`: anyone who can intercept the connection could then
impersonate BunkerWeb and capture the token. A sign-in with a wrong password answers `401` on
`/api2/json/access/ticket` and `200` with an error text on the route the web interface uses,
`/api2/extjs/access/ticket`. Each of the two paths has its own sign-in rate.

## WAF exceptions

The CRS reads the free text that Proxmox VE stores and the paths its interface calls. Four files in
`configs/modsec-crs/`, one easy mode step each, remove the matches that blocked normal work. Each
rule names the route, the HTTP method and the field. Everything it does not name stays checked.
To switch one area off, open the service in easy mode, go to its step, empty the editor and save.
BunkerWeb keeps an empty custom config of that name, so the file stays off. To switch it back on,
open the **Configs** page and delete that empty config: the file of the template returns after
the reload.

A blocked request is written to `error.log` with rule `949110` and the ids of the rules that
matched, which the web UI shows on its **Logs** page.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service
> `modsec-crs` files and the exceptions do nothing.

| File                                        | What it lets through                                                                  | Rules                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------- |
| `proxmox-ve_ui_false_positives.conf`        | Sign-in, the Create VM wizard (CPU type list) and the noVNC console                   | `9886100`, `9886101`   |
| `proxmox-ve_notes_false_positives.conf`     | Notes and snapshot descriptions with commands, file paths, code blocks and local URLs | `9886110`, `9886111`   |
| `proxmox-ve_comments_false_positives.conf`  | Comments of firewall objects, users, groups, API tokens, pools and backup jobs        | `9886120`, `9886121`   |
| `proxmox-ve_passwords_false_positives.conf` | The password field (form-encoded) at sign-in, at a password change and at user creation | `9886130` to `9886132` |

### Sign-in, wizard and console

The interface asks the node called `localhost` before it knows the real node name, at sign-in
(`GET /api2/extjs/nodes/localhost/subscription`) and in the Create VM wizard (the CPU types and
their flags). CRS rule `934190` takes the word for an internal host and answers `403`: without
the rule every sign-in shows "Connection error - server offline?" and the CPU type list stays
empty. Rule `9886100` removes the address check of `934190` for `GET` requests below that node
name. The arguments and the cookies stay checked.

The console window reads `/novnc/package.json`, which rule `930130` blocks as a restricted file. The
console works without it and only logs an error. Rule `9886101` lets `GET` through for that exact
path.

### Notes and comments

Notes (`description`) and comments (`comment`) are free text that administrators fill with
commands, file paths, code blocks and test URLs. The CRS rules for command injection, file access
and server-side request forgery (tags `attack-rce`, `attack-lfi` and `attack-ssrf`) block about 7
in 48 realistic comments, every note with a shell block and every note or comment with a URL to
`localhost`, `127.0.0.1` or a cloud metadata address. The rules `9886110` and `9886111` (notes)
and `9886120` and `9886121` (comments) remove those three groups for that one argument, on the
routes where the interface saves it:

- Notes: a virtual machine, a node, the datacenter and snapshots.
- Comments: firewall aliases, security groups and their rules, IP sets and their entries, firewall
  rules at the datacenter, node and virtual machine level, users, groups, API tokens, resource
  pools and backup jobs.

`POST` creates and `PUT` edits, and each rule names its method.

**Cost:** on those routes the three groups no longer read the two fields. Proxmox VE never fetches
a URL written in a note or a comment, so the request forgery group protects nothing there. The
cross-site scripting and SQL injection rules still read both fields, so a note or a comment with
a script tag or SQL text gets a `403`. Proxmox VE renders notes as HTML, which is why they stay
checked. Every other argument of the same request keeps every check: a URL to `localhost` in
another field still gets a `403`. A client that sends a JSON body keeps every check on those
fields, because the argument is then called `json.description` or `json.comment`.

A blocked save shows "Connection error - server offline?" in the Proxmox VE window, not a `403`.

### Passwords

Proxmox VE never shows or interprets a password, and a random password uses every printable
character, so it trips CRS rules of many groups: scripts, SQL, commands, file access, PHP, Node.js
and LDAP injection, and the check for unusual characters. 4 of 220 random passwords of a password
manager got a `403` on the three routes, and so does every password that looks like a command or
SQL text. Rules `9886130` (sign-in and ticket renewal, `POST`), `9886131` (password change,
`PUT`) and `9886132` (creation of a user, `POST`) remove every CRS rule (tag `OWASP_CRS`) for the
argument `password` only. The user name and every other argument stay checked.

**Cost:** on those three routes no CRS rule reads the argument `password`.

The rules name the form field `password` (`ARGS:password`), which the web interface and API clients
that form-encode their body send. A client that sends a JSON body sends it as `json.password`,
which keeps every CRS check.

## Known limits

- Not covered: SPICE (the raw TCP port 3128 of `spiceproxy`), Proxmox Backup Server, Proxmox
  Datacenter Manager and clustering of more than one upstream.
- Comments and descriptions on other objects (realms, HA groups and resources, replication jobs,
  notification endpoints, device mappings, SDN) and on containers are not covered and keep every
  check. The container console is not tested.
- `GET /api2/json/nodes/<node>/netstat`, which the interface does not call, still gets a `403`
  from rule `932260` on the word in the path.
- `HEAD /` answers `501` from Proxmox VE itself.

## Files

- [template.json](template.json) contains the eight guided steps.
- [proxmox-ve_ui_false_positives.conf](configs/modsec-crs/proxmox-ve_ui_false_positives.conf),
  [proxmox-ve_notes_false_positives.conf](configs/modsec-crs/proxmox-ve_notes_false_positives.conf),
  [proxmox-ve_comments_false_positives.conf](configs/modsec-crs/proxmox-ve_comments_false_positives.conf)
  and
  [proxmox-ve_passwords_false_positives.conf](configs/modsec-crs/proxmox-ve_passwords_false_positives.conf)
  hold the rules.

## Validation

Tested with `bunkerity/bunkerweb-all-in-one:1.6.20` in blocking mode, OWASP CRS 4.30.0 and
Proxmox VE 9.3.1. The Proxmox VE test node was the Proxmox VE 9.3.1 packages in a privileged
container on Debian 13 (no kernel packages, virtual machines without KVM), reached over HTTPS on
port 8006. Imported through the web UI, walked all eight Easy mode steps and checked the SHA-256 of
the four deployed files and `nginx -t`.

- In Chrome, signed in as `root@pam` with no connection error (only the subscription notice of
  Proxmox VE itself), opened the Create VM wizard with its CPU type list (118 types), opened the
  noVNC console with no error in the browser console and left it idle for 5 minutes 35 seconds with
  the WebSocket still open. With BunkerWeb's default timeouts it had closed every 61 seconds.
- In the same browser, saved the notes of a virtual machine with a shell block, added a firewall
  alias with the comment `ssh from trusted, sudo access for ops, /etc/hosts entry and wget mirror`
  and changed a user's password with the interface window, then with 40 random passwords: every
  request answered `200`.
- With an API token, 36 routes of notes and comments answered `200` for three realistic texts each
  with the rules in place, and `403` before. The same routes answered `403` for a script tag and
  for SQL text. 50 more probes (another field, another method, another route, a cookie, a
  query argument with another name) kept their `403`.
- On six of those routes (notes of a virtual machine with `PUT` and `POST`, notes of a node,
  aliases with `POST` and `PUT`, IP sets), a URL to `localhost`, to `127.0.0.1` or to a cloud
  metadata address in a note or a comment answered `403` before (rules `934110` and `934190`) and
  `200` after, also from the notes window of the interface. Script and SQL text with the same URL
  still answered `403`, and so did the URL in another argument, in a query argument with another
  name, in a JSON body and on a route the template does not name. A query argument with the same
  name as the covered field (`description` or `comment`) on a covered route and method gets the same
  exception as the body field, because ModSecurity's `ARGS` includes query arguments.
- About 300 random passwords on the sign-in, password change and user creation routes, and four
  rounds of 1800 values of the argument in one request, matched no CRS rule.
- With the template's `128m` limit, a 100 MB upload went through and 150 MB answered `413` from
  `MAX_CLIENT_SIZE`. With an `8g` limit, a 150 MB upload went through, and uploads of 300 MB and
  more stopped a BunkerWeb worker for lack of memory
  (see [Methods and uploads](#methods-and-uploads)).

Not tested: a physical node, a cluster, containers (LXC), SPICE, WebAuthn, the `pveproxy` access
list, and BunkerWeb 1.6.17.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

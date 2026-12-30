<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/passbolt.svg" alt="Passbolt logo" width="96" height="96" />
</p>

<h1 align="center">Passbolt</h1>

<p align="center">Password manager template with encrypted-field WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Passbolt-5.18.0-248651?labelColor=1d6f93&style=flat" alt="Passbolt 5.18.0" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-passbolt-for-the-proxy">Configure Passbolt</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#clients">Clients</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

Passbolt encrypts passwords, resource details and keys in the browser or in the app before it sends
them. The server receives long, random-looking OpenPGP text that the OWASP CRS cannot read, and by
chance a piece of it looks like a shell command or a script. About 2 encrypted fields in 100 are
refused, so saving a password, sharing it with many users or signing in fails at random. With
BunkerWeb's defaults Passbolt also does not work at all: setup never finishes, edits, shares and
deletes answer `405`, every create that carries a secret answers `403`, and the interface stays blank
on its translation files.

This template puts Passbolt Community Edition behind BunkerWeb with the CRS in blocking mode. It lets
the encrypted text through only where Passbolt sends it, one route and one method per exception, and it
sets the methods, request rates, body limit, cookie and header values that Passbolt needs.

## At a glance

| Fact        | Value                                                                  |
| ----------- | ---------------------------------------------------------------------- |
| Template id | `passbolt`                                                             |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Passbolt CE 5.18.0                      |
| Configs     | 4 (modsec-crs, one per area)                                           |
| Rule ids    | `9884000` to `9884999`                                                 |
| Upstream    | `http://passbolt:80`                                                   |

## Prerequisites

- Passbolt **Community Edition** 5.18.0, Docker image `passbolt/passbolt:5.18.0-3-ce`, with its
  database and the two persistent volumes of the
  [official Docker setup](https://www.passbolt.com/docs/hosting/install/ce/docker/):
  `/etc/passbolt/gpg` (the server key; losing it breaks the trust of every extension) and
  `/etc/passbolt/jwt` (losing it signs out the mobile and desktop apps). Passbolt Pro and Cloud
  features are not covered. Passbolt publishes no reverse proxy guide: this setup is community-tested,
  not endorsed by Passbolt.
- BunkerWeb on the same Docker network as the Passbolt container, so that the name in the template
  resolves.
- A public host name that points at BunkerWeb, and a certificate that the clients trust. The browser
  extension refuses an untrusted or mismatched certificate, and Passbolt's mobile and desktop apps
  need HTTPS with a trusted certificate as well. A private name with your own certificate authority
  works when the browser trusts that authority (import it into the browser's certificate store) and
  you give the certificate as a custom certificate, see [Install](#install).
- A mail server that Passbolt can reach: the invitation and recovery mails use it.
- CRS 4 and `USE_MODSECURITY_GLOBAL_CRS` left at `no`: the exceptions use the `OWASP_CRS/ATTACK-RCE`
  tag of CRS 4, and with `yes` BunkerWeb skips the per-service `modsec-crs` configs, so they do not
  load.
- The BunkerWeb web UI (easy mode), or the ability to edit multisite settings.

> [!WARNING]
> Keep Passbolt's ports (`80`, `443`) off the host and off every network except the one BunkerWeb
> shares with it. Port `80` serves the whole application in clear text, and the exceptions below
> assume that every request passes the WAF.

## Configure Passbolt for the proxy

Set these on the Passbolt container before you import the template. Passbolt builds its links, trusts
the proxy and checks its own health from them.

| Variable                                    | Value                                          | Without it                                                                                                  |
| ------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `APP_FULL_BASE_URL`                         | `https://passbolt.example.com`, the public address, no trailing slash and no port | The setup link, the mails and the extension's trusted domain carry the wrong address. Its host must be the template's `SERVER_NAME`. |
| `PASSBOLT_SECURITY_PROXIES_ACTIVE`          | `true`                                         | Passbolt reads the proxy's address as the client address.                                                   |
| `PASSBOLT_SECURITY_PROXIES_TRUSTED_PROXIES` | the plain IP address that BunkerWeb has on the network it shares with Passbolt | Passbolt does not see the request as HTTPS. With `PASSBOLT_SSL_FORCE` it answers every page with a redirect to itself. |

- `PASSBOLT_SECURITY_PROXIES_TRUSTED_PROXIES` takes plain IP addresses, comma separated. A network
  range or a host name is ignored without any message.
- `PASSBOLT_SSL_FORCE`: leave it unset, or set it to `true` only together with the two variables
  above. With the trusted proxy active it passes without a redirect. Without the trusted proxy every
  address answers `302` to itself and the health check fails (the one in Passbolt's official compose
  file, or `cake passbolt healthcheck`; the image itself defines none). Passbolt's
  [environment reference](https://www.passbolt.com/docs/hosting/environment-reference/) says that
  with it unset the application shows an "unsafe mode" banner.
- The same container calls `<APP_FULL_BASE_URL>/healthcheck/status.json` on itself, so the public
  name must resolve from inside the container and go through BunkerWeb. Add the address of
  BunkerWeb to the Passbolt service:

  ```yaml
  services:
    passbolt:
      extra_hosts:
        - "passbolt.example.com:<BunkerWeb IP>"
  ```

  That call goes to port `443` of the BunkerWeb address. The official BunkerWeb image listens on
  `8080` and `8443` inside the container and Docker maps `80` and `443` to them on the host, so on
  the Docker network nothing answers on `443`. Make BunkerWeb listen on `80` and `443` there: set
  `HTTP_PORT=80` and `HTTPS_PORT=443` on the scheduler and add
  `sysctls: net.ipv4.ip_unprivileged_port_start: 0` to the `bunkerweb` service (nginx runs as
  uid `101`), then publish `80:80` and `443:443`. The `80:8080` mapping of the official compose file
  would point at a port that nothing listens on any more, so HTTP redirects and HTTP certificate
  validation would no longer reach BunkerWeb. The tests ran the same way with the all-in-one image,
  with `HTTP_PORT`, `HTTPS_PORT` and that `sysctls` entry on its container. Without it `cake passbolt
  healthcheck` prints `Could not reach the /healthcheck/status`, and every call Passbolt makes to its
  own public name is refused.
- The database, mail and key variables are the ones of the official compose file:
  `DATASOURCES_DEFAULT_HOST`, `DATASOURCES_DEFAULT_USERNAME`, `DATASOURCES_DEFAULT_PASSWORD`,
  `DATASOURCES_DEFAULT_DATABASE`, `EMAIL_TRANSPORT_DEFAULT_HOST`, `EMAIL_TRANSPORT_DEFAULT_PORT`,
  `EMAIL_TRANSPORT_DEFAULT_TLS`, `EMAIL_DEFAULT_FROM` and `PASSBOLT_KEY_EMAIL`. For a mail server
  without TLS (a mail catcher) set `EMAIL_TRANSPORT_DEFAULT_TLS` to `0`: with `false` the invitation
  mails stay in the queue and the interface shows no error, and `cake passbolt send_test_email` still
  works, which hides the fault. The template was tested with exactly these and no other Passbolt
  variable.
- The root image listens on port `80`, which is what the template uses. The `-non-root` image
  listens on `8080` (Passbolt's documentation): use `http://passbolt:8080` as the upstream there.
  That image was not tested.
- A public port other than `443` was not tested.
- Choose the final public address before you invite anyone. Passbolt's documentation says that
  changing from HTTP to HTTPS later unlinks every user's extension.
- Create the first administrator. The command prints a one-time setup link that starts with your
  public address (check that it does; the same link is mailed to the user once mail works). The user
  opens it in the browser with the extension installed:

  ```sh
  docker exec -u www-data passbolt /usr/share/php/passbolt/bin/cake passbolt register_user \
    -u admin@example.com -f First -l Last -r admin
  ```

  Replace `passbolt` with the name of your Passbolt container.
- To check the proxy setup from Passbolt's side, run its health check. It reports the full base URL
  and fails when the public name does not reach Passbolt through BunkerWeb:

  ```sh
  docker exec -u www-data passbolt /usr/share/php/passbolt/bin/cake passbolt healthcheck
  ```

- Passbolt's web installer (the `/install/` pages, only present on an instance that is not yet
  configured) was not tested. The Docker image does not use it: it installs from the variables above.

## Install

Import `template.json` and the four files under `configs/modsec-crs/` using the repository
[installation guide](../../README.md#install), or its plugin bundle layout. In the web UI raw import
the config dialog lists the files as `modsec_crs/passbolt_<area>_false_positives.conf` (with an
underscore; the areas are `resources`, `keys`, `signin` and `v4`): upload each file there anyway.
Then create the service with **Passbolt** picked in the **Templates** dropdown above the steps, and
change only:

1. Step **Web service - Domains and TLS**: `SERVER_NAME`, the host of `APP_FULL_BASE_URL`. Turn
   Let's Encrypt off for a name that is not public. On BunkerWeb 1.6.20 the switch is saved with the
   new service. On 1.6.17 it is not saved when you create the service: open the saved service, switch
   it off and save again.
2. Step **Web service - Upstream and errors**: `REVERSE_PROXY_HOST`, if your container is not called
   `passbolt` or listens on another port. Keep the port in the address and no trailing slash or path.
3. Leave the step **HTTP - Methods, request rates and cookies** and the four **CRS exclusions** steps
   as they are, unless a [setting](#settings) below needs a change. The one change you may want is
   to [remove the version 4 file](#waf-exceptions).

To use your own certificate instead of Let's Encrypt, open the saved service, switch to **Advanced**
mode, open **Custom SSL certificate**, switch on **Use custom certificate** and give the certificate
and key (paths, or pasted data), then save. With paths, the files must be readable where the
scheduler reads them: in a multi-container install, mount them in the scheduler container. The
BunkerWeb user (uid `101` in the official images) must be able to read both files: with a key it
cannot read BunkerWeb serves its default self-signed certificate. On 1.6.20 the template's values stay in place after that save. On 1.6.17 the
**Advanced** form does not carry them: use **Global Settings**, tab **Custom SSL certificate**
instead, which applies to every service.

Before you rely on blocking mode on your instance:

1. Open the saved service in **Advanced** mode, tab **General**, and set **Security mode** to
   `detect`.
2. Use every client you run (browser extension, command line, apps) and exercise what your team
   does: create and edit passwords, share them to a group, import a file, sign in again after a
   restart. Read the BunkerWeb **Logs**.
3. Check that no rule outside the [WAF exceptions](#waf-exceptions) below fires on your traffic.
4. Set **Security mode** back to `block` and repeat the workflows.

**Bans.** A false positive answers `403` in block mode. The default bad-behavior status list is
`400 401 403 404 405 429 444`: ten matching answers in one minute ban the client for one day. A
normal session already adds one to four (the first load of a signed-out page answers `401`, which
counts), and a script that posts a wrong body adds one for every `400`. To lift a ban, run
`bwcli unban -service passbolt.example.com <ip>` inside the BunkerWeb container, with your
`SERVER_NAME`. `bwcli unban <ip>` alone reports a global unban and does not lift a service ban.

## Settings

| Setting | Value | Why |
| --- | --- | --- |
| `SERVER_NAME` | `passbolt.example.com` | Placeholder. It must be the host of Passbolt's `APP_FULL_BASE_URL`: the extension trusts that domain from the setup link. |
| `AUTO_LETS_ENCRYPT` | `yes` | The extension and the apps refuse an untrusted or mismatched certificate. Turn it off for a private name. |
| `USE_REVERSE_PROXY`, `REVERSE_PROXY_URL` | `yes`, `/` | Proxy the whole application. |
| `REVERSE_PROXY_HOST` | `http://passbolt:80` | The Passbolt container. `http://passbolt:8080` for the `-non-root` image (not tested). |
| `REVERSE_PROXY_INTERCEPT_ERRORS` | `no` | The clients read every error answer as Passbolt JSON. With the default `yes`, creating a user whose name is taken showed "An internal error occurred. The server response could not be parsed." instead of "The username is already in use.", and the command line printed `invalid character '<'` instead of "The resource does not exist.". BunkerWeb's own `429` page stays HTML either way. |
| `SERVE_FILES` | `no` | Everything comes from Passbolt. |
| `ALLOWED_METHODS` | `GET\|POST\|HEAD\|PUT\|DELETE` | The default (`GET\|POST\|HEAD\|QUERY`) answered `405` on every edit, share and delete. The extension and the apps send no `OPTIONS` or `PATCH`. Each `405` also counts toward a ban. |
| `LIMIT_REQ_RATE` | `11r/s` | The default `2r/s` let two of nine page requests through in one second and answered `429` to the other seven. The busiest page is the mobile transfer: 7 requests in two seconds on one address. BunkerWeb counts per client address and exact path. |
| `LIMIT_REQ_URL_1`, `LIMIT_REQ_RATE_1` | `^/resources\.json$`, `42r/s` | A file import posts one request per item to that path, 12 to 14 per second (28 in the busiest two seconds). Without this entry 25 of 36 parallel posts answered `429`. A script that posts faster gets `429`, which also counts toward a ban. |
| `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` | `1m` | Passbolt's largest body is the one that creates a new metadata key (key rotation). See below. |
| `COOKIE_FLAGS_1` | `csrfToken SameSite=Lax` | See below. |
| `REFERRER_POLICY` | `same-origin` | BunkerWeb would replace Passbolt's `same-origin` with its default `strict-origin-when-cross-origin`. |

**Body limit.** Rotating the metadata key posts one body that grows with the number of users: about
250 KB for 108 users, roughly 2.3 KB per user with the Ed25519 keys that the extension creates. `1m`
should fit about 450 users of that kind. That figure is an estimate from the 108-user measurement,
not a measured rotation. RSA keys are larger (not measured), so treat about 200 users as the
planning margin: above it, raise `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` (for example to `2m`) before
the first rotation. BunkerWeb answers `400` with its own page only when a body is larger than the
configured limit. Sharing a password to 100 users posts about 107 KB.

**Cookie.** BunkerWeb adds `HttpOnly` to every cookie. Passbolt's own pages read the CSRF cookie
`csrfToken` from the page script, so with `HttpOnly` three actions fail with `403` and a CSRF
message: saving the **Multi Factor Authentication** administration settings, saving **Email
notifications**, and the account recovery e-mail page, which shows the misleading text "Access to this
service requires an invitation". The template drops `HttpOnly` from that one cookie. Passbolt never
sets it there itself. Every other cookie, the session cookies included, keeps `HttpOnly`. Signing in,
the code page of the two-factor sign-in, enrolling TOTP from the profile and the recovery link do not
need it.

**Left at their defaults, on purpose:**

- `MAX_CLIENT_SIZE` (`10m`): Passbolt's largest upload is the avatar, 5 MB at most. A 3 MB avatar
  passed.
- Bad behavior: normal sessions never came close to the threshold.
- `PROXY_BUFFER_SIZE`: a sign-in with an RSA 4096 key, whose answer carries a 1,707 byte token and
  3,282 bytes of headers, passes with the default buffers.
- Security headers: Passbolt's own content security policy, `X-Frame-Options` and
  `Permissions-Policy` reach the browser unchanged (`KEEP_UPSTREAM_HEADERS` keeps them by default), so
  no header is doubled.
- The default bad user agent list: the command line, the mobile apps and the Windows app (read in
  their source) send no user agent that matches an entry, and the browsers ran without a block.

## WAF exceptions

The CRS stays on for everything except the traffic below. Every exception names one route and one
method, and it also accepts the optional `.json` ending that Passbolt allows on every route. What
each one skips is stated in the **Where** column: named fields, argument names, the answer, or, for
four rules, every argument of a request that meets the guard described below the table. The
comments of the rules in the web UI say the same.
"Command-injection checks" below means every rule tagged `OWASP_CRS/ATTACK-RCE` (the `932xxx` rules)
together with rule `941120`, which are the checks that random encrypted text trips.

The rules sit in four files, one per area, and the template has one easy-mode step for each. Each
file opens with a comment that says what it covers and what removing it does. To switch one area
off, open the service in easy mode, go to the step named in the last column, delete all the text of
its editor and save: BunkerWeb then no longer loads that file (tested with the version 4 file). The
rules of the other three files keep working, and the requests of that area get a `403` again
whenever the encrypted text trips a check, as the removal runs under [Validation](#validation) show.

| File (in `configs/modsec-crs/`) | Rule ids | Covers | Step |
| --- | --- | --- | --- |
| `passbolt_resources_false_positives.conf` | `9884100`, `9884101`, `9884200`, `9884210`, `9884211` | Create, edit, share and group update | `CRS exclusions - passwords, sharing and groups` |
| `passbolt_keys_false_positives.conf` | `9884230` to `9884233`, `9884240`, `9884241`, `9884250` | Shared metadata keys, private key copies, session keys, key rotation and upgrade | `CRS exclusions - keys, session keys and rotation` |
| `passbolt_signin_false_positives.conf` | `9884220`, `9884260`, `9884270`, `9884500` | Account setup and recovery, app and extension sign-in, translation files | `CRS exclusions - sign in, setup and translations` |
| `passbolt_v4_false_positives.conf` | `9884400`, `9884401` | Clear text address and description of resource type v4 | `CRS exclusions - resource type v4` |

**The version 4 file can go.** It is the one file that covers a format Passbolt 5 no longer sends:
an instance whose resources all use a v5 type, and whose organization creates no v4 resource, does
not need it. Remove it (step `CRS exclusions - resource type v4`) and the address and description
checks come back on `POST /resources` and `PUT /resources/<id>`: rule `931100` on an IP address,
rules `932130` and `934110` on an IPv6 address, and rule `930120` on a file path or a shell command
in the description. Keep it while a resource of type v4 is created or edited with such values.

The table below lists each rule. The table above says which file holds it.

| Rule ids | Route and method | Where | Checks skipped there |
| --- | --- | --- | --- |
| `9884100`, `9884101` | `POST /resources`, then `PUT /resources/<id>`, `/share/resource/<id>`, `/groups/<id>` | all argument names | rule `930120` on argument names only |
| `9884200` | `POST /resources` (new password, TOTP, every imported item) | `metadata`, the secret, `description` | command-injection checks |
| `9884210` | `PUT /resources/<id>` (edit) | `metadata`, `description` | command-injection checks |
| `9884211` | `PUT /resources/<id>`, `/share/resource/<id>`, `/groups/<id>`, only for a JSON body whose encrypted list (`secrets[].data`) holds OpenPGP text | every argument | command-injection checks |
| `9884220` | `POST /setup/complete/<id>`, `/setup/recover/complete/<id>` | the new public key | command-injection checks |
| `9884230`, `9884233` | `POST /metadata/keys`, `POST /metadata/keys/private`, only for a JSON body whose encrypted entries hold OpenPGP text | every argument | command-injection checks |
| `9884231`, `9884232` | `PUT /metadata/keys/<id>`, `PUT /metadata/keys/private/<id>` | `armored_key`, `data` | command-injection checks |
| `9884240`, `9884241` | `POST /metadata/session-keys`, `POST` and `PUT /metadata/session-keys/<id>` | `data` | command-injection checks |
| `9884250` | `POST /metadata/rotate-key/resources`, `POST /metadata/upgrade/resources`, only for a JSON body whose entries hold OpenPGP text in `metadata` | every argument | command-injection checks |
| `9884260` | `POST /auth/jwt/login` (mobile and Windows sign-in) | `challenge` | command-injection checks |
| `9884270` | `POST /auth/verify` (extension sign-in) | `server_verify_token` | command-injection checks |
| `9884400`, `9884401` | `POST /resources`, `PUT /resources/<id>` | `uri`, `description` | rules `931100`, `932130` and `934110` on `uri`, rule `930120` on `description` |
| `9884500` | `GET /locales/<language>/<file>.json` | the answer | rule `953100` on the answer body |

The four rules that read no argument are `9884211`, `9884230`, `9884233` and `9884250`. Each one runs
after the body is parsed and acts only when all of this holds: the route and method of the table,
the body was read as JSON, at least one entry of the route's encrypted list holds armored OpenPGP
text (the value starts with `-----BEGIN PGP MESSAGE-----`), and no argument of the query string has
a name that starts with `json.`. The list is `secrets[].data` for `9884211`,
`metadata_private_keys[].data` for `9884230`, the `data` of each entry of the body array for
`9884233` and the `metadata` of each entry of the body array for `9884250`. A query string argument
with the name of an entry, a body that is not JSON, and entries that are not OpenPGP text do not
activate the all-argument exception. An edit without a password change, a share that only removes
users and a group
update that adds no member send no encrypted list, so they avoid the all-argument exception of
`9884211`. They still use the other exceptions of the table: `9884101` on argument names for the
three `PUT` routes, and `9884210` and `9884401` on the fields they name for an edit. The guard
checks the shape of the body, not that the text is a valid message: a JSON body in which one list
entry starts with the OpenPGP marker gets the exception for all its arguments. That is the cost of
an exception that has to cover numbered entries. On the three key routes Passbolt 5.18.0 refuses a
body without encrypted entries (`POST /metadata/keys` needs at least one private key, the private
key share and the rotation and upgrade batches need a non-empty `data` or `metadata` in every entry;
read in the API source), so every genuine request meets the guard.

Why each one is needed:

- **Create, edit, share and group update** send an encrypted `secrets` list: a create always, an edit
  only when the password changes, a share to new users, a group update that adds a member. Rule
  `930120` reads the argument name `secrets` as an operating system file name, so every such request
  was blocked. Command-injection rules also hit about 2 in 100 encrypted fields, and a share to 50
  users is blocked about half the time. An edit that keeps the password sends only the encrypted
  `metadata`.
- **Setup, recovery and the metadata key routes** send public keys, encrypted private keys and
  bundles of session keys. A session key bundle can reach 80 KB and was blocked about 1 time in 5.
- **Sign-in** posts an encrypted message to the server on every sign-in: the extension on
  `/auth/verify` (blocked 1.2 percent of the time: 22 of 1,794 test requests) and the mobile apps on
  `/auth/jwt/login`.
- **Version 4 instances** (created before Passbolt 5.4, or still set to resource type v4) send the
  name, user name and address in clear text. The browser extension also sends the description in
  clear text, but only once the user turns the Note into a description with **Convert to
  description**. The Note, a CSV import and `go-passbolt-cli` 0.5.3 send it encrypted. An IP address
  in the address field of a router or a NAS trips `931100` about 1 time in 10. An IPv6 address in
  square brackets trips `932130` (it looks like a shell pattern), and `[::1]` trips `934110` too, so
  the save answers `403` and the tenth block in a minute bans the client for a day. A file path or a
  shell command in a clear text description trips `930120`. Passbolt 5 encrypts those fields on a
  new instance.
- **Translation files** hold texts such as "must be greater than 0", which rule `953100` reads as a
  PHP error message and cuts, so the page stays blank. All 17 languages Passbolt ships were checked.

**Cost of the exceptions:**

- On the routes above, the named checks no longer read what the **Where** column names. Where it says
  every argument they no longer read the query string either, and on a version 4 instance not the
  name, user name and address either. The SQL injection, file inclusion, PHP and other script rules
  still read every field, and rule `949110`, the blocking decision, is never excluded.
- **Combined effect on `PUT /resources/<id>`.** An edit without a password change loses the
  command-injection checks on `metadata` and `description` only (`9884210`), plus the `uri` checks
  of the last bullet but one on a version 4 instance. An edit that changes the password also carries
  the encrypted list, so rule `9884211` applies as well when its guard holds (JSON body, OpenPGP
  text in the list, no `json.` argument in the query string): on that request the
  command-injection checks read no argument at all. `/share/resource/<id>` and `/groups/<id>` lose
  them on every argument when the guard holds, and on none otherwise.
- An attack in a field that the rule skips is seen only by those other rules: on `POST /resources`
  the text of a shell command in `metadata` was refused by Passbolt itself (`400`), not by the WAF.
- On `POST /resources` and `PUT /resources/<id>`, rules `931100`, `932130` and `934110` no longer
  read the address (`uri`), so an IP address or an IPv6 address there is not flagged. Passbolt only
  stores and shows it. Other rules still read the address, with one exception: on a `PUT` that
  meets the guard of rule `9884211`, that rule also removes the command-injection checks from it.
- Rule `942270` stays on for the `description` of a version 4 instance. A description with several
  SQL keywords is still blocked: 42 of 7,200 generated version 4 create and update requests, all
  `description`. In the extension, on a clear text description, the user sees "There was an
  unexpected error ... The server response could not be parsed", not the BunkerWeb page. The Note, a
  CSV import and the command line send the description encrypted, so they never meet this rule.
- The exceptions bind to the route and the method. The same encrypted text sent to any other path or
  method still answers `403` in the samples listed under [Validation](#validation). Do not widen
  them.
- The exceptions use the whole `OWASP_CRS/ATTACK-RCE` tag, not a list of ids, so they also cover
  tagged rules that only run at a higher paranoia level. Only paranoia level 1 was tested: nothing
  shows that the client flows pass at levels 2 to 4.

If a request is still blocked, read its rule id and argument in the BunkerWeb **Logs**, compare them
with the table, and open an issue before you add an exception of your own.

## Clients

| Client | Status |
| --- | --- |
| Browser extension 5.18.1 on Chromium | Tested on the one-file revision (same rules): sign-in, create, edit with and without a password change, folders, search, share to a user and a group, remove a share, group update, delete, import of 300 items, metadata key rotation. Tested on an earlier revision: setup, two-factor, recovery. |
| Browser extension 5.18.1 on Firefox 159 | Tested on an earlier revision: the same flows, with account recovery and a key rotation. |
| `go-passbolt-cli` v0.5.3 | Tested on the one-file revision (same rules): configure, list, create, get, update, share and delete. |
| Android, iOS and Windows apps | Not tested. Android 3.4.1, iOS 3.3.1 and the Windows app 2.16.0 were read in their source only. |

**Switching an organization to version 4.** The extension keeps the resource types of the
organization in its local storage. A profile that was signed in before the switch kept creating
version 5 resources until its user opened **Organisation Settings**, **Encrypted Metadata**, which
refreshes them (tested with the administrator's profile). After the switch, open that page in the
extension and check the type of the next resource you create.

**Key rotation.** After an administrator rotates the metadata key, the extension of another user can
ask once, on the first write: "The metadata key has changed", with a **Trust the new key** button.
The write waits until the user clicks it. Profiles set up after the previous rotation showed no
dialog, whatever the browser. Tell users before you rotate. A key rotation
also needs the [body limit](#settings) above.

**Command line.** Everything works, but `share` works only for an administrator whose own copy of the
metadata key was signed by that administrator. The extension signs it the first time that
administrator opens it after a key change. Otherwise `share` stops with `Key Pinned but the new one is
not trusted`. The other commands are not affected. The command line refuses an untrusted certificate
(unless started with `--tlsSkipVerify`), so use a trusted one.

**Mobile and Windows apps.** They need HTTPS with a trusted certificate (a self-signed one must be
installed on the device). The iOS app and the Windows app refuse redirects, and the command line
refuses a redirect to another host, so do not add a redirect in front of the API paths. Do not
require a client certificate either: only the command line can present one. The apps sign in
with `POST /auth/jwt/login`, which rule `9884260` covers (proven with synthetic challenges, not with
the apps). The app's account transfer polls `GET /mobile/transfers/<id>.json` two to three times a
second, which the request rate covers. From their source: the apps get a `401` when their short access
token expires, which counts toward a ban, and BunkerWeb's default Tor and DNS blocklists can list a
mobile carrier address.

## Files

- `template.json`: BunkerWeb template definition with the settings and the seven guided steps.
- `configs/modsec-crs/passbolt_resources_false_positives.conf`, `passbolt_keys_false_positives.conf`,
  `passbolt_signin_false_positives.conf` and `passbolt_v4_false_positives.conf`: the CRS exceptions
  above, one file per area, loaded before the CRS. Rules use the ids `9884100` to `9884500`.

## Validation

The rules changed several times during the work, so each claim names the revision it was measured
on. The **final revision** is the `template.json` and the four config files in this directory. The
**one-file revision** holds the same 18 rules in a single `passbolt_false_positives.conf`. The split
into four files moved every rule, comments included, byte for byte: a script compared the rule blocks
of both revisions and found the two sorted lists equal. It changed only the file headers,
`template.json` and this README.

**Run on the final revision**, on BunkerWeb 1.6.20 (OWASP CRS 4.30.0, ModSecurity 3.0.17, split
`bunkerweb` and `bunkerweb-scheduler` images) in `block` mode, with Passbolt CE 5.18.0
(`passbolt/passbolt:5.18.0-3-ce`, MariaDB 11):

- `jq . template.json` is valid, and `nginx -t` passes with the four files loaded. The four files in
  the BunkerWeb container have the same SHA-256 as the files of this folder.
- **160 route rows**, one per rule, CRS id, argument, method and route. Each ran against a real
  Passbolt: with only that rule removed the request answered `403` and the log named the row's CRS
  id on the row's argument (160 of 160), and with the shipped config the request succeeded (160 of
  160). "Succeeded" is not the same check everywhere. Each row did the check of its operation:

  | Rows | Green check |
  | --- | --- |
  | create `9884100`, `9884200`, `9884400`; edit `9884210`, `9884211`, `9884401` | `200`, then `GET /resources/<id>` returned the sent metadata, and the sent secret when the request carried one (the clear text `uri` and `description` for `9884400` and `9884401`) |
  | share, group update `9884101`, `9884211` | `200`, then the target user read the sent secret from `GET /secrets/resource/<id>` and the permission or the group member was listed; both were removed again |
  | setup and recovery `9884220` | `200`, then the new user signed in with JWT and `GET /users/me` answered `200` |
  | metadata keys `9884230` to `9884233` | `200`, then `GET /metadata/keys` listed the new key with its private key copy, showed the key expired, or returned the sent private key copy |
  | session keys `9884240`, `9884241` | `200`, then `GET /metadata/session-keys` returned the sent bundle |
  | rotation and upgrade `9884250` | `200`, then `GET /resources/<id>` returned the sent metadata under the active key |
  | mobile sign-in `9884260` | `200`, the returned challenge decrypted, and its access token opened `GET /users/me` |
  | extension sign-in `9884270` | for 1,800 tokens: 22 answered `403` without the rule, and with it all 1,800 answered `200` with `X-GPGAuth-Verify-Response` equal to the nonce and no ModSecurity line |

  The rows of `9884210` send an edit without an encrypted list, and the rows of `9884211` send
  one, so each rule is proven alone. The rows of the four all-argument rules send a list whose
  entries start with the OpenPGP marker, so they meet the guard.
- **Translation files**: without rule `9884500` all 17 languages failed the HTTP/2 stream (rule
  `953100`); with it all 17 arrived whole and equal to the file read directly from Passbolt.
- **Guard of the four all-argument rules** (`9884211`, `9884230`, `9884233`, `9884250`): 7 routes,
  5 requests each, sent with the shipped config and again with one guard link removed from all four
  rules (JSON body, no `json.` argument in the query string, OpenPGP text in the list), 140
  requests, all 140 as expected. The ids and keys in these requests are made up, so Passbolt
  answered `404` or `400` where the WAF let them through, and only the WAF verdict counts. With the
  shipped config, a body in the shape of the route with OpenPGP text that trips rule `932125`
  passed (7 of 7), and these answered `403` with a command-injection line (7 of 7 each): the entry
  name only in the query string with OpenPGP text and command text in another field of a body with
  no list; a list whose entries are plain text with command text in another field; the same names
  and values sent as `application/x-www-form-urlencoded`; a body in the shape of the route plus an
  unrelated `json.zz` argument in the query string. Without the JSON link only the
  form-encoded request got through (7 of 7); without the query string link only the query string
  request and the body with `json.zz` did (14 of 14); without the OpenPGP text link only the list of
  plain text did (7 of 7). Every other request stayed `403` in each variant.
- **One file removed at a time.** The route rows ran again with the conf of one file left out, which
  is what a service runs after you empty the editor of that file. The rows of the removed area
  answered `403` with their CRS id on their argument, and the rows of the other areas succeeded.
  The runs left out the six `9884270` rows and one `9884220` row (its public key was used up).

  | File removed | Rows of its area, `403` with the CRS id | Rows of the other areas, succeeded |
  | --- | --- | --- |
  | `resources` | 53 of 53 | 95 of 100, the 5 others are version 4 rows (below) |
  | `keys` | 71 of 71 | 82 of 82 |
  | `signin` | 21 of 21 | 132 of 132 |
  | `v4` | 8 of 8: `931100`, `932130` and `934110` on `uri`, `930120` on `description`, create and edit | 145 of 145, among them the version 4 description rows of `9884200` and `9884210` |

  No row of another area needed a rule of the version 4 file. The 5 version 4 rows that answered
  `403` without the `resources` file are the create rows, which send the encrypted `secrets` list
  that `9884100` covers, and the edit row whose description `9884210` covers (rule `932260`): they
  need the `resources` file as well as the version 4 file. In the three runs where the `signin`
  file stayed loaded, the 8 mobile sign-in rows (`9884260`) sent a challenge that an earlier run had
  used: the WAF let it through and Passbolt refused it with `400`, which is the check that run made.
  With the version 4 file removed, the 1,800 extension sign-in tokens of `9884270` all answered
  `200` and the 17 translation files arrived whole.
- **Web UI import and easy mode.** The final files, with another id and name, imported through a
  BunkerWeb 1.6.20 web UI whose own service runs the CRS in block mode (Templates, Create
  template, Raw, Missing Custom Configs for the four files, Done, Save): `POST /templates/create`
  answered `200` with no ModSecurity rule line, and the stored template equals the files byte for
  byte (7 steps, each configuration in the step the template names). The same files imported as `passbolt` (`200`, byte
  for byte). A service created in easy mode from it carries the four files, with the same SHA-256 as
  the files here. Emptying the editor of the step `CRS exclusions - resource type v4` and saving
  removed that file and kept the other three, and `nginx -t` passed.

**Run on the one-file revision** (the same rules in one file, not repeated on the final files), with
browser extension 5.18.1 on Chromium and `go-passbolt-cli` v0.5.3, in the same lab:

- **Controls, sampled and not run for every row.** With the shipped config loaded, the same
  armored text answered `403` with its CRS id in these samples: in a sibling field of the same
  route and method, with another method, and on another route, for `9884200`, `9884220`, `9884231`,
  `9884232`, `9884240`, `9884241` and `9884260` (21 requests, no other field or route was
  sampled); on the routes of `9884210` and `9884211` an extra field, the query string, another
  method and another route (19 cases, among them an edit, a share and a group update without an
  encrypted list, which avoid the all-argument exception of `9884211`, and the same requests that
  pass when the list is present); SQL injection in the same fields; eight server routes that carry
  encrypted text and are not in the template; and, for `9884270`, SQL injection and command text in
  `keyid` and in the query string. Command text in `metadata` on `POST /resources` and in
  `description` on a version 4 create or edit is not read by the command-injection rules, as the
  cost list says.
- **Settings.** Removing any one of `ALLOWED_METHODS`, `LIMIT_REQ_RATE`, `LIMIT_REQ_URL_1` with
  `LIMIT_REQ_RATE_1`, `MODSECURITY_REQ_BODY_NO_FILES_LIMIT`, `REVERSE_PROXY_INTERCEPT_ERRORS` or
  `COOKIE_FLAGS_1` broke the flow it is there for, and restoring it fixed the flow (6 of 6).
  `REFERRER_POLICY` was read on three paths: `same-origin`.
- **Version 4**: six IPv6 forms, sent as a create (`POST /resources`) and as an edit without an
  encrypted list (`PUT /resources/<id>`). Without the exceptions of `9884400` and `9884401` all six
  answered `403` on `POST` (6 of 6) and on `PUT` (6 of 6); with them all six answered `200` on both
  (6 of 6 each). A `PUT` that also carries an encrypted list passed too (6 of 6). Five of the six
  forms trip rule `932130`, `931100` or `934110` on the address. The form `[2001:db8::1]` trips
  nothing on the address: it was refused only because the test description also holds a file path
  (rule `930120`). The rows of those two rules, and the version 4 rows of `9884200` and `9884210`,
  passed (24 of 24 runs).
- **Clients**, bad behavior at its default of 10, no `403`, `405`, `413` or `429`, no ModSecurity
  denial and no ban in any run: Chromium with the extension ran a 16-step flow (sign-in, create,
  edit, edit with a new password, folder, search, share to a user, remove that user, group, share to
  the group, add a member to the group, delete, sign-out; all 16 passed on the first run), a
  resync, a 300-item CSV import (300 requests `POST /resources.json`, all `200`) and a metadata key
  rotation for 113 users (`POST /metadata/keys` with a body of 256,732 bytes, then
  `PUT /metadata/keys/<id>` and five `POST /metadata/rotate-key/resources`, all `200`, "The
  metadata key has been rotated"). `go-passbolt-cli` made 50 calls, all exit `0`: create, get, update, share
  to a user and a group, delete, and 20 create and get pairs. In those runs the extension sent the
  OpenPGP text at the start of every encrypted entry: `secrets[].data` on `PUT /resources/<id>`
  (once), `/share/resource/<id>` (twice) and `/groups/<id>` (once), `data` of 113 entries in
  `metadata_private_keys[]` and `metadata` of 87 entries in the rotation batches, so each request
  met the guard of its rule. No client sent `POST /metadata/keys/private` or
  `POST /metadata/upgrade/resources` in these runs: their rows use the body shape read in the API
  source.

**Run on an earlier revision of the rules**, not repeated on the final one:

- The first proof on BunkerWeb 1.6.17 (CRS 4.29.0, all-in-one image) and the web UI import on a
  clean 1.6.17.
- A corpus of 97,825 generated requests per pass, 48,420 of them encrypted: 2,754 were blocked when
  only the `secrets` name check (rule `930120`) was removed, and none with the exceptions. It ran at
  paranoia level 1.
- 12 browser runs through a service created in easy mode from the template on 1.6.20 (over 1,000
  requests: setup, invitation, sign-in, create, edit, share, group, delete, import of 300 items,
  two-factor enrolment and sign-in), and a README-only install on that layout.
- Firefox 159 flows, account recovery, and a key rotation with about 110 users (a body of 293 KB).
- Two minutes of mobile transfer polling, 7,200 generated version 4 create and update requests (the
  `942270` count under Known limits), and the extension and command line runs on version 4.

## Known limits

| Case | What happens | Why, and what to do |
| ---- | ------------ | ------------------- |
| A version 4 description with several SQL keywords | `403`, and the extension shows "There was an unexpected error ... The server response could not be parsed" | Kept on purpose (rule `942270`). Passbolt 5 encrypts the description, so only a clear text description on an instance still on version 4 meets it. |
| Encrypted text on a route that has no exception | `403` about 2 times in 100 fields | Passbolt 5.18.0, extension 5.18.1 and the mobile apps still send folders, comments and tags in clear text. A route that Passbolt later encrypts needs its own rule. |
| A script that posts faster than the limits | `429`, then a ban | Raise `LIMIT_REQ_RATE` or `LIMIT_REQ_RATE_1`, or space the calls. |
| A body larger than `MODSECURITY_REQ_BODY_NO_FILES_LIMIT`, such as a key rotation for more users than the limit fits | `400` with BunkerWeb's own page | The shipped `1m` should fit about 450 users with Ed25519 keys, an estimate from a measured 250 KB body for 108 users. Plan for about 200 users as a margin (RSA keys are larger, not measured) and raise the setting before the first rotation. |
| `go-passbolt-cli share` after a rotation | `Key Pinned but the new one is not trusted` | Open the administrator's extension once. |
| Sign-in with an RSA 4096 key in the extension | Not tested | The server side of the sign-in passed with the default proxy buffers. |
| Passbolt Pro and Cloud features | Not covered | Single sign-on, directory sync and the audit log have routes the template does not name. |
| Android, iOS and Windows apps, a public port other than `443`, the `-non-root` image | Not tested | See the Clients and Prerequisites sections. |

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

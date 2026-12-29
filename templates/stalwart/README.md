<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/stalwart.svg" alt="Stalwart logo" width="96" height="96" />
</p>

<h1 align="center">Stalwart</h1>

<p align="center">Mail server template with JMAP, calendar, contact and file sync and public page tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Stalwart-1.3.2-248651?labelColor=1d6f93&style=flat" alt="Stalwart 1.3.2" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-stalwart-for-the-proxy">Configure Stalwart</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#exchange-clients">Exchange clients</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, calendars, contacts and files cannot sync, long messages are refused, and
a few phones that start without a password get the address of a whole home banned. This template
lets the administration, the personal space, JMAP, CalDAV, CardDAV, WebDAV, OAuth and the public
pages through, and keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                         |
| ----------- | --------------------------------------------- |
| Template id | `stalwart`                                    |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Stalwart 1.3.2 |
| Requires    | `BunkerWeb >= 1.6.17`                         |
| Configs     | 3 (server-http, modsec-crs)                   |
| Rule ids    | `9894000` to `9894999`                        |
| Upstream    | `http://stalwart:8080`                        |

## Prerequisites

- Stalwart 1.3 already installed **and set up**, from its
  [Docker image](https://stalw.art/docs/install/platform/docker) for example. Do the first start
  without BunkerWeb: see [First start](#1-first-start-without-bunkerweb).
- A running BunkerWeb with its web UI, 1.6.17 or later: before that version, the rewrite that gives
  uploads their own entry would skip the bans, the rate limits and ModSecurity. Prefer 1.6.20, the
  only version tested. The [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/)
  covers the installation and the setup wizard.
- A hostname for Stalwart, such as `mail.example.com`. Mail applications also look for
  `autoconfig.`, `autodiscover.`, `ua-auto-config.` and, for other mail servers, `mta-sts.` in front
  of each mail domain.
- For public hostnames, port 80 open to the Internet, so Let's Encrypt can issue the certificate.

> [!NOTE]
> BunkerWeb only carries HTTP. SMTP, IMAP, POP3 and ManageSieve (ports 25, 465, 587, 143, 993, 110,
> 995 and 4190) do not go through it: keep publishing them from Stalwart, with its own certificate
> and protections.

## Configure Stalwart for the proxy

### 1. First start, without BunkerWeb

Until the setup wizard is finished, Stalwart builds the address of its sign-in from its own
connection, in plain HTTP. Behind an HTTPS proxy, the sign-in then stops with "The application's
registration details could not be verified". Run the wizard on port 8080 directly, for example
through an SSH tunnel, then restart Stalwart:

```bash
ssh -L 8080:127.0.0.1:8080 <server>      # then open http://127.0.0.1:8080/admin
docker logs <stalwart container>         # shows the temporary password
```

Recovery mode has the same limit.

### 2. Let Stalwart see the address of each visitor

> [!IMPORTANT]
> Do this before you open the service. Stalwart bans addresses, **without an end date**: after 100
> wrong passwords in a day, or at the first request for an address such as `/wp-login.php`. By
> default, it sees BunkerWeb as the only visitor: one robot is enough to get BunkerWeb banned, and
> everybody then gets a `502`.

In the administration, open **Settings > Network > HTTP > General** and set:

- **Client IP source** to **X-Forwarded-For header**;
- **Trusted proxy hops** to `1`, the number of proxies in front of Stalwart.

Save, then run **Reload: Server settings** in **Management > Actions**. Stalwart now bans the
visitor, and a forged `X-Forwarded-For` changes nothing.

In its logs, the lines `auth.success` keep showing the address of BunkerWeb, which opens the
connection. The bans use the address of the visitor.

Do not add the network of BunkerWeb to the trusted networks of the PROXY protocol: Stalwart would
wait for a header that BunkerWeb does not send, and close the connection.

**Ports.** Anyone who reaches port 8080 of Stalwart skips BunkerWeb, and can pretend to be any
address. Do not publish it.

### Getting out of a ban

- **Everybody gets a `502`:** Stalwart has banned BunkerWeb. Open the administration on port 8080
  directly, delete the entry in **Settings > Security > Blocked IPs**, then run **Reload: Blocked
  IPs list** in **Management > Actions**. Deleting the entry is not enough. Then do step 2 above.
- **One person gets a `403` in JSON, from Stalwart:** same thing for that person's address.
- **One person gets the `403` page of BunkerWeb on every address:** remove the ban on the **Bans**
  page of the BunkerWeb web UI, or with `docker exec <bunkerweb container> bwcli unban <address>`.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then upload the three files of `configs/` when the **Missing
   Custom Configs** dialog lists them.
2. Create a service in **Easy** mode and pick **Stalwart** in the **Templates** dropdown. Replace
   the example names with yours, separated by a space, the main one first, and remove those that you
   do not use. With several mail domains, add the names of each one. If the names are private, turn
   Let's Encrypt off, turn on `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If Stalwart has another address, replace `http://stalwart:8080` **twice**: `REVERSE_PROXY_HOST`
   in step 2 and `REVERSE_PROXY_HOST_1` in step 3. Keep `$request_uri` at the end of the second one.
   With only the first one changed, the interface works but attachments and synchronisation fail.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the
   hostname.

**One BunkerWeb service is enough for all the names.** Stalwart chooses its answer by name, and
BunkerWeb passes the name on.

**Certificates.** BunkerWeb answers `/.well-known/acme-challenge/` for its own certificates. For the
certificate of the mail ports, use a DNS challenge in Stalwart, or import a certificate.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use Stalwart as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit. `POST` below `/api/auth/` also still answers `404`.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and errors

- `REVERSE_PROXY_WS` is `yes`, for JMAP over WebSocket (`/jmap/ws`).
- `REVERSE_PROXY_READ_TIMEOUT` and `REVERSE_PROXY_SEND_TIMEOUT` are `3600s`. `/jmap/eventsource/`
  and `/jmap/ws` stay silent until a message arrives, and an ActiveSync phone waits up to 59
  minutes. The default of `60s` cuts them.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. Applications read the explanation in Stalwart's own
  errors.
- `PERMISSIONS_POLICY` is BunkerWeb's default, with passkeys allowed for the site
  (`publickey-credentials-create` and `publickey-credentials-get`). With the default, a browser
  refuses to create a passkey or to sign in with one.

### Uploads

ModSecurity loads the whole body of a request into memory before it checks it, and refuses the types
`text/calendar` and `text/vcard`. Uploads have their own reverse proxy entry instead, where it is
off. `configs/server-http/stalwart_uploads.conf` sends these requests there, and nothing else:

| Requests                                              | Used by                              |
| ----------------------------------------------------- | ------------------------------------ |
| `POST /jmap/upload/<account>/`                        | Attachments, photos, imported files  |
| `PUT`, `POST` and `PATCH` under `/dav/cal/`, `/card/` | An event or a contact that is saved  |
| `PUT`, `POST` and `PATCH` under `/dav/file/`          | A file that is sent                  |
| `POST` under `/dav/itip/`                             | Free/busy requests of Apple Calendar |

- `REVERSE_PROXY_URL_1` is an internal name. Clients never use it.
- `REVERSE_PROXY_MODSECURITY_1` is `no`.
- `REVERSE_PROXY_REQUEST_BUFFERING_1` is `no`: BunkerWeb passes the file on while it arrives.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_1` is `50m`, the largest JMAP upload of Stalwart. Raise it together
  with **Settings > Network > JMAP > Limits**. Stalwart stops a WebDAV file at 25 MB.
- `CLIENT_BODY_TIMEOUT` is `60s`, NGINX's own default: how long an upload may stand still.
- `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` is `2m`, for the requests that do go through ModSecurity.
  With the default of 128 KB, a draft with a long HTML text gets a `400`. Above 128 KB, only the
  texts that the CRS leaves unread are accepted (rule `9894155`). The rest gets a `413`, which
  keeps the load on BunkerWeb low.

> [!WARNING]
> The WAF reads nothing of these uploads: not the body, nor the address, the headers and
> the cookies of that request. BunkerWeb still applies the bans, the rate and connection limits and
> the allowed methods, and Stalwart still asks for an account before it reads the file.

The same file sets two values that BunkerWeb has no service setting for: `client_body_buffer_size`
at `1024k`, without which an upload over HTTP/2 is slow on a connection with latency, and
`send_timeout` at `60s`, how long a client may stop reading.

### Rates, connections and bans

BunkerWeb counts requests per client address and exact path. People behind one internet connection
share an address.

- `ALLOWED_METHODS` adds `PUT`, `PATCH`, `DELETE`, `OPTIONS` and the methods of WebDAV.
- `BAD_BEHAVIOR_STATUS_CODES` leaves out `400`, `401`, `404`, `405` and `429`:
  - `401`: calendars, contacts, files, JMAP and Exchange clients send their first request without a
    password.
  - `404`: a WebDAV client asks for a file before it creates it.
  - `405`: WebDAV answers it to a client that creates a folder that already exists. rclone does so
    before each file, and got its address banned while it copied 40 files.
  - `400`: a device that waits for its authorisation gets `400 authorization_pending` every few
    seconds.
  - `429`: Stalwart sends it after 100 requests in a minute without an account from one address,
    sign-in page and logo included.

  **Cost:** a scanner that only collects these answers is no longer banned by BunkerWeb. Stalwart
  bans most of them, once it sees their address
  ([step 2](#2-let-stalwart-see-the-address-of-each-visitor)).

- `LIMIT_REQ_RATE` is `30r/s`.
- `LIMIT_CONN_MAX_HTTP2` is `200` and `LIMIT_CONN_MAX_HTTP1`, which counts WebSocket connections, is
  `50`.

### Sign-in

Stalwart answers `200` to a wrong password on its sign-in page, so BunkerWeb's bans never see it.

- `LIMIT_REQ_RATE_1` is `120r/h` on `/api/auth`, the address that reads the password: 120 tries per
  hour and address, against 7,200 with BunkerWeb's defaults. Stalwart's own ban comes first, after
  100 wrong passwords in a day, once it sees the address of the visitor. For a large office behind
  one address, raise both.
- `configs/server-http/stalwart_sign_in.conf` closes the other addresses where Stalwart would read a
  password from that page, which BunkerWeb would count apart.
- Passwords can also be tried through JMAP, CalDAV, CardDAV and WebDAV, where Stalwart answers
  `401`. There, the protection is Stalwart's own ban, 100 wrong passwords in a day. It also needs
  [step 2](#2-let-stalwart-see-the-address-of-each-visitor).

## Exchange clients

Exchange Web Services, ActiveSync, MAPI and the offline address book are off by default in Stalwart
(**Settings > Network > Exchange**), and this template does not open them. Add this entry **only if
you turn them on**.

> [!WARNING]
> The WAF reads nothing on these four addresses: not the address, the headers or the body. Stalwart
> still asks for an account before it reads a request. So the entry is not part of the template. The
> autodiscovery of Exchange, open to everybody, stays behind the WAF and needs nothing more.

1. In the service, in **Advanced** mode, add:

   | Setting                             | Value                              |
   | ----------------------------------- | ---------------------------------- |
   | `REVERSE_PROXY_HOST_2`              | `http://stalwart:8080$request_uri` |
   | `REVERSE_PROXY_URL_2`               | `^/stalwart-exchange$`             |
   | `REVERSE_PROXY_MODSECURITY_2`       | `no`                               |
   | `REVERSE_PROXY_MAX_CLIENT_SIZE_2`   | `64m`                              |
   | `REVERSE_PROXY_REQUEST_BUFFERING_2` | `no`                               |
   | `REVERSE_PROXY_READ_TIMEOUT_2`      | `3600s`                            |
   | `REVERSE_PROXY_SEND_TIMEOUT_2`      | `3600s`                            |

   Each entry has its own timeouts. A phone waits for new mail up to 59 minutes, and the default of
   `60s` cuts it.

2. Add a custom configuration of type `SERVER_HTTP` to the same service, named `stalwart_exchange`:

   ```nginx
   # Exchange clients: EWS, ActiveSync, MAPI and offline address book. Without ModSecurity.
   # Clients cannot use the name of the entry: such requests go back to the WAF.
   if ($uri ~* ^/stalwart-exchange) {
       rewrite ^ /stalwart-exchange/;
   }

   # Only these four addresses, in any case, as Stalwart accepts them: no encoded character, no step
   # towards a parent folder.
   if ($request ~* "^(?:GET|HEAD|POST|OPTIONS) /(?:ews|microsoft-server-activesync|mapi|oab)(?:/[\w-][\w.-]*)*/?(?:\?[^ #]*)? HTTP/[\d.]+$") {
       rewrite ^ /stalwart-exchange;
   }
   ```

Tested as described in [Validation](#validation). The WAF refused 403 of 1,113 Exchange requests
without this entry, and none with it.

## WAF exceptions

`configs/modsec-crs/stalwart_false_positives.conf` holds every exception. JMAP uses one address,
`/jmap/`, for mail, calendars, contacts, files and the whole administration. Messages, signatures,
Sieve scripts, spam rules and routing expressions contain HTML, SQL and shell. The file does not
list the fields that hold text: it looks at those that do **not**.

1. If the names of the methods, the account and the identifiers of a JMAP request look plain, and so
   do the names, addresses and paths of an administration request, the CRS does not read its body.
2. If one of them holds a sign of an attack, such as a quote, a bracket, a word of SQL or shell or a
   system folder, the whole request goes through the CRS, text included.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the
> per-service `modsec-crs` files and the exceptions stop working.

| Rules                  | What was blocked                                                                                                                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `9894110` to `9894150` | Drafts, messages, signatures, vacation replies, notes, Sieve scripts, spam rules and expressions that contain HTML, code or an address                                                                              |
| `9894100`, `9894155`   | These two refuse: more than 10,000 fields (`413`, or `400` in JSON), and more than 128 KB for the CRS to read (`413`). They keep the load on BunkerWeb low                                                          |
| `9894152`              | Calendars and address books with more than about 1,000 entries: the list that a client asks for is over 128 KB                                                                                                      |
| `9894160` to `9894175` | Settings whose name looks like a file, such as `forwardedHops` (`930120`), answers on several lines to the questions of a booking (`921150`), and lists of addresses such as `[fd00::10]:9092` (`932130`, `934110`) |
| `9894200`, `9894210`   | Random passwords on the sign-in page and secrets of OAuth clients                                                                                                                                                   |
| `9894220` to `9894235` | Applications that sign in with an address of the device, such as `http://127.0.0.1:8400/callback` (`931100`)                                                                                                        |
| `9894300`              | Addresses that end with an account name, such as `/dav/cal/alice@example.com`: `.com` looks like a program (`920440`)                                                                                               |
| `9894310`              | Files and attachments with a name such as `config.php`, `.env` or `d'été (1).txt`                                                                                                                                   |
| `9894320`              | The settings of a web client that Stalwart serves, such as Bulwark: `/webmail/config.json` (`930130`)                                                                                                               |
| `9894400`              | The headers `If` and `Lock-Token`, which lock a file while it is open in an office suite (`920450`)                                                                                                                 |
| `9894410`              | The name and the description of a calendar or an address book that contain code                                                                                                                                     |
| `9894420`              | rclone sends its XML without a type (`920340`, `920640`). The WAF now reads it as XML                                                                                                                               |
| `9894430`              | Names such as `ansible` or `docker-compose` in the address of an account, a calendar, a contact or a folder (`932260`)                                                                                              |
| `9894440`, `9894441`   | The same names for an account or a server, in searches and on the public pages                                                                                                                                      |
| `9894500`              | Messages, files and events that quote a database error, PHP code or a stack trace: the connection was cut when they were read (`95xxxx`)                                                                            |

**Cost.** Besides uploads (see [Uploads](#uploads)), the CRS no longer checks:

- **The answers of JMAP, CalDAV, CardDAV and WebDAV**, for leaked error messages and web shells. The
  public pages keep these checks.
- **The text of JMAP requests.** Stalwart asks for an account before it reads them, stores them as
  text, and has no SQL query or shell command that uses them. The query string, the headers and the
  cookies are still checked.
- **The password of the sign-in page**, and the secret of an OAuth client on `/auth/token`. The other
  fields are still checked.
- **The return address of an application on the device**, such as `http://127.0.0.1:8400/callback`,
  for three rules (`931100`, `932130`, `934110`).
- **The names of files** under `/dav/file/` and `/jmap/download/`, for file names and shell
  commands. Steps towards a parent folder, variables and commands after a separator are still
  refused.
- **The name and the description of calendars, address books and folders**, sent with `PROPPATCH`,
  `MKCOL` and `MKCALENDAR`.
- **The name of a command** (`932260` only), on every address: in an address made of letters, digits and
  `_ . / : @ ~ + -`, and in the fields when none of them holds a character that chains commands, such as
  `;`, `|` or `$`.

Apart from these sign-in fields and the names of commands, the public pages, open to strangers, keep
the whole CRS: sign-in, device authorisation, answer to an invitation, booking, poll and contact form.
So a visitor who writes code there gets a `403`: see [Known limits](#known-limits).

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and
the ids of the rules that matched. A `413` is the size limit. A `429` in HTML comes from BunkerWeb,
in JSON from Stalwart.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/server-http/stalwart_uploads.conf`](configs/server-http/stalwart_uploads.conf): sends
  uploads, and nothing else, to the entry without ModSecurity, and sets the upload buffer and
  `send_timeout`.
- [`configs/server-http/stalwart_sign_in.conf`](configs/server-http/stalwart_sign_in.conf): closes
  the addresses that would escape the sign-in limit.
- [`configs/modsec-crs/stalwart_false_positives.conf`](configs/modsec-crs/stalwart_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode), in front
of Stalwart 1.3.2 (Docker image `stalwartlabs/stalwart:v1.3.2`), with its limits and bans on. What
failed was compared with Stalwart called directly. The machine had no access to the internet during
the tests.

The rows marked "WAF only" were measured on BunkerWeb alone, in front of a server that answers
everything, to judge many values of each field.

| Scenario                            | Result                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Every entry point                   | 1,181 addresses, WebDAV methods, JMAP methods and Exchange operations: 993 succeed. 143 get an error of Stalwart: 102 EWS operations (see Exchange below), the paid edition, and what Stalwart does not allow. 45 were not called: 25 for the paid edition, 9 for objects that only Stalwart creates, 11 others                                                           |
| Pages in Chromium                   | 217 screens of the administration and 42 of the personal space                                                                                                                                                                                                                                                                                                            |
| Actions in Chromium                 | Wrong password, sign-in, two-factor code, passkey created then used, vacation reply, mail rule, application password, API key, a device authorised, booking page, sign-out                                                                                                                                                                                                |
| Old tabs after a new password       | Six tabs reloaded three times: no ban                                                                                                                                                                                                                                                                                                                                     |
| Web client                          | Bulwark 1.25.1, served by Stalwart: sign-in, three messages read, a message with SQL and HTML written and sent, search, calendar, contacts, files                                                                                                                                                                                                                         |
| Five browsers at once, empty caches | 883 requests, up to 118 per second together, no `429`                                                                                                                                                                                                                                                                                                                     |
| Calendar and contact clients        | vdirsyncer 0.21.0: 167 objects read back, 100 of them sent by it; khal 0.14.1                                                                                                                                                                                                                                                                                             |
| File client                         | rclone 1.76.1: 42 files copied                                                                                                                                                                                                                                                                                                                                            |
| Command line client                 | stalwart-cli 2.0.2                                                                                                                                                                                                                                                                                                                                                        |
| iOS, macOS, DAVx⁵ and Thunderbird   | Their requests replayed, from their documentation and their code. The applications were not run                                                                                                                                                                                                                                                                           |
| Public pages                        | Booking with an e-mail code, moved and cancelled, poll, answer to an invitation, contact form                                                                                                                                                                                                                                                                             |
| Messages that quote errors or code  | 13 kinds, read as a message, an attachment and a file: 36 readings out of 65 were cut, none with `9894500`                                                                                                                                                                                                                                                                |
| Selection                           | 100, 300 and 500 messages changed in one request                                                                                                                                                                                                                                                                                                                          |
| Large files and pauses              | JMAP upload of 20 MB and WebDAV file of 24 MB with 20 seconds without data, the same pause in a download: complete. Above 50 MB: `413`                                                                                                                                                                                                                                    |
| Uploads without an account          | 12 at once: refused before the file is read, nothing stored by BunkerWeb or by Stalwart                                                                                                                                                                                                                                                                                   |
| Live updates                        | An event stream and a WebSocket stay open for 11 minutes and still report a change                                                                                                                                                                                                                                                                                        |
| Bans                                | 100 wrong passwords through JMAP or on the sign-in page: Stalwart bans that client only. A robot that asks for `/wp-login.php` with a forged `X-Forwarded-For` is banned under its real address                                                                                                                                                                           |
| Sign-in limit                       | The 121st request in an hour gets a `429`. Other spellings of the address share the limit or get a `404`, and the rest of Stalwart still works                                                                                                                                                                                                                            |
| Exchange, with the entry added      | 160 operations of EWS, ActiveSync, MAPI and the offline address book: none refused by BunkerWeb. 102 of the 111 EWS operations get an error of Stalwart, which does not support 46 of them and found no valid object in the others. `exchangelib`, with real objects: 19 actions succeed. ActiveSync `Ping` of 120 seconds: complete. Outlook and the phones were not run |
| Uploads and Exchange entries        | 5,426 requests written to reach the uploads entry with something else, 8,899 with the Exchange entry: none skipped the WAF (WAF only)                                                                                                                                                                                                                                     |
| Values of each field                | 35,733 requests on every address, JMAP method and administration object: 6,692 refused with BunkerWeb's defaults, 97 with the template. Those are code in a name or on a public page, paths under `/proc` and a draft of 3 MB (WAF only)                                                                                                                                  |
| Names of commands                   | Accounts, calendars, contacts, folders and files named `ansible` or `docker-1`: created, listed, renamed and read, none refused. 2,000 requests with such a name in each field and part of an address: 175 refused, 1,163 without these rules (WAF only)                                                                                                                  |

<details>
<summary>Attack requests sent through the template</summary>

SQL, shell commands, scripts, PHP and file names, written in the fields and in the addresses (WAF
only):

| Where the attack is                                                            | Requests | Blocked by the CRS alone | Blocked with the template |
| ------------------------------------------------------------------------------ | -------- | ------------------------ | ------------------------- |
| Identifiers, names, addresses and paths, query strings, other addresses        | 2,703    | 2,521                    | 2,512                     |
| Public pages: booking, poll, contact form                                      | 159      | 153                      | 153                       |
| Autodiscovery of Exchange                                                      | 106      | 104                      | 104                       |
| WebDAV requests without a content type                                         | 53       | 53                       | 51                        |
| Names of files and attachments                                                 | 106      | 74                       | 68                        |
| Text left to Stalwart: messages, events, files, searches, names of collections | 530      | 518                      | 0                         |
| Password of the sign-in page                                                   | 106      | 102                      | 0                         |

- **Text left to Stalwart** lets everything through: a message may quote an attack.
- **In the first row**, what passes in addition is an address of the machine, such as
  `http://localhost:2283/`, in the fields that take the address of a server, and two short texts in
  a calendar search.
- **Names of files**: what passes in addition is a name with brackets, such as `photos [2023]`.

</details>

Checks to run on your side:

```bash
# A calendar client gets a 401 from Stalwart, and this does not ban you
curl -s -o /dev/null -w '%{http_code}\n' -X PROPFIND https://mail.example.com/dav/cal/

# Autoconfiguration answers under its own name
curl -s 'https://autoconfig.example.com/mail/config-v1.1.xml?emailaddress=me@example.com' | head -n 3

# The WAF is on: 403
curl -s -o /dev/null -w '%{http_code}\n' 'https://mail.example.com/login?x=<script>alert(1)</script>'
```

## Known limits

- **Code on the public pages.** A visitor who writes HTML, SQL or a shell command in a booking note,
  a poll comment or the contact form gets a `403`. These pages are open to strangers, so the WAF
  stays on.
- **Code in a name, in the administration.** The text of a script, a rule or a message may contain
  code. A name, a subject prefix or an LDAP attribute may not. Paths under `/proc` are refused too.
- **A draft of several megabytes of text** gets a `400`: ModSecurity stops at 2 MB. Attachments do
  not count.
- **After an expired session, a large upload** may get a `502` instead of a `401`: Stalwart closes
  the connection while the file is still arriving.
- **Stalwart limits each account** to 1,000 files or 50 MB of JMAP uploads waiting to be used. A
  `429` in JSON during a series of attachments comes from there: **Settings > Network > JMAP >
  Limits**.
- **Stalwart limits each account to 4 requests at the same time**, and answers `400` beyond that.
  vdirsyncer and rclone reached it on large calendars and folders. Start them again, or raise the
  limit in **Settings > Network > JMAP > Limits**.
- **Webmail on another site.** Stalwart answers the preflight requests. Only the web client served
  by Stalwart was tested.
- **Not tested:** the paid edition, whose entry points were only called without a licence (SCIM,
  live metrics and tracing), LDAP, SQL and OpenID directories, clusters, a certificate that Stalwart
  requests itself, and the mobile and desktop applications listed above as replayed.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

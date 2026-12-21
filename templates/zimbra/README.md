<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/zimbra.svg">
    <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/zimbra.svg" alt="Zimbra logo" width="96" height="96" />
  </picture>
</p>

<h1 align="center">Zimbra</h1>

<p align="center">Mail and calendar template with web client, upload and CalDAV or CardDAV routes</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Zimbra-10.1.21_FOSS-248651?labelColor=1d6f93&style=flat" alt="Zimbra 10.1.21 FOSS" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-zimbra-for-the-proxy">Configure Zimbra</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

Zimbra's web client sends everything a user types as free text: HTML mail, quoted shell and SQL lines,
paths, stack traces, calendar descriptions, contact notes. It also sends JSON bodies labelled as XML,
attachments with no body type the CRS accepts, and calendar and contact sync with methods such as
`PROPFIND`. With BunkerWeb's defaults the web client answers `400` on almost every save, any HTML
mail is refused, attachments and CalDAV or CardDAV writes get `403`, and the login page answers `429`
above two requests a second for `/`.

This template puts the Zimbra proxy (port `443`) behind BunkerWeb with the CRS in blocking mode. It
makes ModSecurity read the web client's calls, lets text through only on the SOAP calls that carry
it, lets files through only on the upload, briefcase and sync routes, and sets the methods, body
limit, request rate and error handling that Zimbra needs. The admin console is not part of it.

## At a glance

| Fact        | Value                                                                          |
| ----------- | ------------------------------------------------------------------------------ |
| Template id | `zimbra`                                                                       |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Zimbra 10.1.21 FOSS                             |
| Configs     | 4 (modsec-crs, one per area)                                                   |
| Rule ids    | `9887000` to `9887999`                                                         |
| Upstream    | `https://zimbra.example.com:443`                                               |

## Prerequisites

- Zimbra Collaboration **10.1 FOSS**, tested on the community build 10.1.21.p2 (Ubuntu 22.04). The
  FOSS build has the Classic web client only: no Modern UI, ActiveSync, EWS or `/zx/` WebSocket, and
  the template has nothing for them.
- BunkerWeb on a network that reaches the Zimbra proxy on port `443`. Zimbra's own proxy serves the
  web client, SOAP, uploads, REST and DAV on that one port.
- A public host name that points at BunkerWeb, and a certificate that clients trust (Let's Encrypt in
  easy mode, or your own).
- CRS 4 and `USE_MODSECURITY_GLOBAL_CRS` left at `no`: the exceptions use the `OWASP_CRS/ATTACK-*`
  tags of CRS 4, and with `yes` BunkerWeb skips the per-service `modsec-crs` configs, so they do not
  load.
- The BunkerWeb web UI (easy mode), or the ability to edit multisite settings.

> [!WARNING]
> Keep Zimbra's ports off the host and off every network except the one BunkerWeb shares with it,
> and keep the admin console (`7071`) on an internal network or a VPN. Never publish it through this
> service. The template routes `/` to the Zimbra proxy, which answers `500` for `/zimbraAdmin/` on
> port `443`, and the exceptions assume that every request passes the WAF.

## Configure Zimbra for the proxy

- **Host name.** BunkerWeb sends the public name of the service as the `Host` header, and the web
  client checks that the `Referer` host equals it. The tested Zimbra (one domain, no
  `zimbraVirtualHostname`) also worked with a public name it did not know: sign in, mail, calendar
  and contacts all passed. If your Zimbra answers a different page or an error for your public name,
  use the name Zimbra knows as the service name, or add the public name to the domain with
  `zmprov md <domain> zimbraVirtualHostname <public name>` (the Zimbra documentation, not tested
  here).
- **Port 80.** The tested Zimbra answers only on `443` (`zimbraReverseProxyMailMode` `https`). Let
  BunkerWeb serve port `80` and redirect to HTTPS.
- **Certificate.** The Zimbra proxy uses a self-signed certificate until you replace it. BunkerWeb
  does not check the upstream certificate by default (`REVERSE_PROXY_SSL_VERIFY` is `no`), so the
  default works.
- **Client address.** The mailbox logs the address of the Zimbra proxy as the client, with or
  without an `X-Forwarded-For` header, so Zimbra's sign-in throttling and its logs see one address
  for every user. `zimbraMailTrustedIP` is empty by default. Whether adding the proxy address to it
  makes the mailbox read the forwarded address was not tested, and the template does not set it.

## Install

1. **Import the template**
   - Follow the repository's [installation guide](../../README.md#install) for the web UI or plugin
     bundle method. In the web UI, upload `template.json`, then the four files under
     `configs/modsec-crs/` when the **Missing Custom Configs** dialog lists them.
2. **Assign the template** to your Zimbra service: on the new service page, pick it in the
   **Templates** dropdown above the steps (the default is `Low`).
3. **Fill the first two steps**, "Web service - Domains and TLS" and "Web service - Upstream
   server". Replace `mail.example.com` with the public name and `https://zimbra.example.com:443`
   with the address of the Zimbra proxy, with its port: a host name or an IP address such as
   `https://10.0.0.5:443` both work (the IP address was tested).
   Let's Encrypt is on in the template. If the name is not public, turn it off after the first save:
   BunkerWeb 1.6.20 does not keep the value you set while creating the service, so open the service
   again (step "Web service - Domains and TLS"), turn **Automatic Let's Encrypt** off and save. Until
   then the scheduler tries to get a certificate for the name and the job fails in the logs, which
   is harmless.
4. **Leave the other steps as they are**, save the service and wait about 15 seconds while
   BunkerWeb reloads. The page can answer `502` for a few seconds meanwhile, the web UI too when
   BunkerWeb serves it: reload the page. Sign in at `https://<public name>/`.

## Settings

| Setting                               | Value        | Why                                                                |
| ------------------------------------- | ------------ | ------------------------------------------------------------------ |
| `REVERSE_PROXY_HOST`                  | `https://zimbra.example.com:443` | The Zimbra proxy, with the port that is also the `https` default. |
| `REVERSE_PROXY_INTERCEPT_ERRORS`      | `no`         | Zimbra answers an error such as a wrong password as a `500` with a JSON fault. With `yes` BunkerWeb replaces it by its own page and the client cannot read it. |
| `ALLOWED_METHODS`                     | `GET\|POST\|HEAD\|OPTIONS\|PUT\|DELETE\|PROPFIND\|PROPPATCH\|REPORT\|MKCALENDAR\|MKCOL\|COPY\|MOVE\|LOCK\|UNLOCK\|ACL` | CalDAV and CardDAV use these methods. With the default list `PROPFIND` answers `405`. |
| `MAX_CLIENT_SIZE`                     | `10m`        | Zimbra stops an upload at 10,240,000 bytes (the mail size limit). A file just above that gets Zimbra's own message, a file above `10m` gets BunkerWeb's `413`. |
| `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` | `4194304`    | A mail with a large HTML body is one JSON body. With the default `131072` a body of 273 KB answers `400`. |
| `LIMIT_REQ_RATE`                      | `20r/s`      | BunkerWeb counts requests per URL. A sign-in and a page load send up to 3 requests per second to `/` and to the batch call, a quick click through a mailbox sends 4 to the same call, and the default `2r/s` answers `429`. Users behind one address share the rate, so it has room for several. |

What stays at BunkerWeb's default, on purpose:

- **Cookies and headers.** Zimbra already sets `Secure` and `HttpOnly` on the session cookie and
  sends `X-Frame-Options: SAMEORIGIN`, which BunkerWeb keeps. BunkerWeb's cookie flags, content
  security policy and referrer policy let every flow of the test through.
- **Read timeout.** The Classic client polls with a short `NoOpRequest` every minute (it answers at
  once), so the default 60 s is enough. Raise `REVERSE_PROXY_READ_TIMEOUT` only if you run slow
  imports.
- **Bad behavior.** BunkerWeb counts `401` answers. A CalDAV or CardDAV client with a wrong password
  is banned after the default ten of them in a minute, which is what you want.

### Zimbra limits and BunkerWeb

Zimbra's defaults are `zimbraFileUploadMaxSize` `10485760` (the same as `10m`) and
`zimbraMtaMaxMessageSize` `10240000`. If you raise either, raise `MAX_CLIENT_SIZE` to at least the
same value, and keep it below the memory you can spend: ModSecurity holds a multipart upload in
memory while it reads it. Zimbra also caps a SOAP request at 15,360,000 bytes
(`zimbraSoapRequestMaxSize`).

## CRS exclusions

Rule ids use the block `9887000` to `9887999`. Every rule names its route. What else each file
checks is listed after the table.

| File, rule id                      | Route and method                                                       | What it lets through, and the CRS rules it answers |
| ---------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------- |
| `zimbra_soap_format`, `9887100`    | `POST /service/soap/*` with `application/soap+xml`                     | Reads the body as JSON. Without it BunkerWeb's rule `9800200` answers `400`. |
| `zimbra_soap_format`, `9887101`    | any request under `/service/soap/` whose body ModSecurity could not read | Accepts the web client's own XML calls (start-up metadata, free and busy times, preferences, signatures, mail identities, zimlet settings, filter lists, white and black lists, folder and calendar sharing with its share notes and its revoke, folder names, external POP3 and IMAP accounts) only when the whole body, from the first to the last character, has the shape of one of them. Numbers, addresses, ids, preference names and fixed words are short plain values; the text a user types is free. Any other body answers `400`. |
| `zimbra_soap_format`, `9887102`    | the same                                                               | Reads the typed text as a browser would, with the escapes undone, and refuses script markup with `403`: a script, frame, object, embed, svg, style or form tag, an event handler such as `onerror=`, a `javascript:` link, a `meta` or `link` tag that redirects or loads a page. |
| `zimbra_soap_format`, `9887103`    | the same                                                               | Reads the typed text with HTML, URL and script escapes undone and refuses expression and lookup syntax with `403`: a dollar sign, a hash, a percent sign or an asterisk followed by an opening brace. |
| `zimbra_text_false_positives`, `9887107` to `9887109` | `/service/soap/*`, any method                       | Only set a mark on the request: a field outside the listed calls, or a context value that is not short plain text. They never block. |
| `zimbra_text_false_positives`, `9887110` | `POST` on the call names `SendMsgRequest`, `SaveDraftRequest`, `SendInviteReplyRequest`, `CreateAppointmentRequest`, `ModifyAppointmentRequest`, `CreateContactRequest`, `ModifyContactRequest`, `ModifyFilterRulesRequest` | Text, HTML, code, paths and SQL in the fields: protocol attack `921110` to `921130`, LFI `930100` to `930120`, RCE `932125` to `932370`, PHP `933100` to `933160`, generic `934100` to `934130`, XSS `941100` to `941390`, SQL injection `942100` to `942550`, Java `944100` to `944150`. Only when the body is JSON, holds nothing but the fields of these calls and the client's usual context block, and there is no query string. |
| `zimbra_text_false_positives`, `9887120` | `POST /service/soap/SearchRequest`                                     | The same families on the `query` field and the raw body only, under the same conditions. Ordinary searches need nothing. |
| `zimbra_files_false_positives`, `9887130` | `POST /service/upload`                                              | Attachments of any type: `920420` and `920470` (the client puts a semicolon after the type). |
| `zimbra_files_false_positives`, `9887131` | `PUT` and `POST` under `/service/home/`                             | Briefcase files and calendar import: `920420`. |
| `zimbra_files_false_positives`, `9887140` | `PUT` under `/dav/` with `text/calendar`, `text/vcard` or `text/x-vcard` | CalDAV and CardDAV writes: `920420`. |
| `zimbra_files_false_positives`, `9887500` | `GET` and `HEAD` under `/service/home/`                             | Downloads of a file that quotes an error message: `950` to `956` on the response, then `959100`. |
| `zimbra_signin_false_positives`, `9887150` | `POST /` (login form)                                              | The fields `password`, `loginNewPassword` and `loginConfirmNewPassword`: SQL injection `942100`, `942190`, `942540`, RCE `932125`, `932130`, `932370`, XSS `941100` and PHP `933180`, on about 1 long random password in 100. |
| `zimbra_signin_false_positives`, `9887151` | `POST /h/changepass` (change password page of Preferences)          | The same three fields and the same families, with `skin` as the only query argument. |
| `zimbra_signin_false_positives`, `9887152` | `POST /service/soap/ChangePasswordRequest` with `text/plain`        | The page's check call before it posts the form: reads the JSON body, lets the content type through (`920420`) and switches the same families off on the fields `oldPassword` and `password` only. |

What each file checks, besides the route:

- **`zimbra_soap_format`.** Rule `9887100` checks the method (`POST`) and the content type
  (`application/soap+xml`). Rules `9887101` to `9887103` check the body: they act only when
  ModSecurity could not read it, whatever the method and the content type.
- **`zimbra_text_false_positives`.** The marks `9887107` to `9887109` check nothing else and never
  block. Rules `9887110` and `9887120` check the method (`POST`), the content type
  (`application/soap+xml`), the query string, the body format and the fields of the body. Zimbra
  runs the call named by the first element of the body and ignores the name at the end of the URL,
  so a rule bound to the URL alone would let any other call through (a preference change, a batch
  of calls) when it is posted to a URL of the list. These two rules therefore apply only when the
  body is JSON, there is no query string, every field of the body belongs to the listed calls and
  the web client's context block (user agent, session, account) holds only its usual fields with
  short plain values. A body with a second call, an extra field or an unusual context value keeps
  the full CRS. One accepted limit: an extra field whose name is the name of an allowed call
  followed by a dot, such as `SendMsgRequest.x`, passes the field check. Zimbra ignores such a
  field.
- **`zimbra_files_false_positives`.** Each rule checks the method: `POST` for `9887130`, `PUT` or
  `POST` for `9887131`, `PUT` for `9887140`, `GET` or `HEAD` for `9887500`. Only `9887140` checks the
  content type. None reads the body.
- **`zimbra_signin_false_positives`.** Each rule checks the method (`POST`), the content type (form
  for `9887150` and `9887151`, `text/plain` for `9887152`) and the query string (none, except for
  `9887151`, which accepts only a short `skin` argument). Rules `9887150` and `9887151` switch off
  the injection families only on the named password fields. Rule `9887152` does that on the two
  password fields of its JSON body too, and in addition lets that one request through rule `920420`
  (content type) for the whole request.

Besides the fields above, four rules switch off a content type check for the whole request on
their route: `9887130` (`920420` and `920470`), `9887131`, `9887140` and `9887152` (`920420`).
The injection families stay on for everything else in those requests. Cookies, other headers,
the query string and every other route keep the full CRS.

## Files

- `template.json` – BunkerWeb template definition with the settings, the configs and seven steps.
- `configs/modsec-crs/zimbra_soap_format.conf` – how ModSecurity reads the web client's SOAP bodies,
  and the checks on the text of its XML calls (signatures, out-of-office messages, share notes).
- `configs/modsec-crs/zimbra_text_false_positives.conf` – mail, calendar, contact, filter and
  search text.
- `configs/modsec-crs/zimbra_files_false_positives.conf` – uploads, briefcase, downloads, CalDAV and
  CardDAV.
- `configs/modsec-crs/zimbra_signin_false_positives.conf` – the password fields of the login form and
  of the change password page.

## Validation

Tested on BunkerWeb 1.6.20 (split stack with the web UI behind BunkerWeb), OWASP CRS 4.30 and Zimbra
10.1.21 FOSS (the Maldua build 10.1.21.p2, Ubuntu 22.04, one server). The template was imported
through the web UI, the service was created in easy mode, and the Classic web client was driven in a
real browser (Chromium) as two users.

- **Browser flows:** sign in and out, inbox, an HTML mail with formatting, a table, a link and a pasted
  block of shell, SQL, markup and path lines, a 5 MB attachment, reply with the quoted original,
  forward, save a draft and reopen it, search (`from:` with `has:attachment`, a quoted phrase),
  recipient completion and the address book, contact with notes and a later edit, appointment with
  an HTML description, an invitation accepted by the other user and a later edit, mail filter,
  a new HTML signature and a later edit of it, new folder, folder rename and delete, new tag,
  briefcase upload and download, saved preferences (general, out of office with a message), and a
  page left open for more than three minutes. Typed text with `% # = * $ | [ ] < > \ &` in an
  out-of-office message, a display name, the note of a share, the name of a shared folder and an
  external account's name and password. Sharing a folder and a calendar with a note, accepting the
  share as the other user, editing and revoking a share, external POP3 and IMAP accounts (test,
  create, edit, delete), the change password page, contact and calendar import, the contact and
  account export, and a calendar export by address.
- **CalDAV and CardDAV:** `OPTIONS`, `PROPFIND`, `REPORT`, `MKCALENDAR`, `PUT` of an `.ics` and a
  `.vcf`, `MOVE`, `DELETE`, and the `/.well-known/` redirects.
- **Each exclusion** was shown blocked with the other settings in place and then passing with the
  rule. Rule `9887110` was exercised in the browser or by replaying the client's body on
  `SendMsgRequest`, `SaveDraftRequest`, `SendInviteReplyRequest`, `CreateAppointmentRequest`,
  `ModifyAppointmentRequest`, `CreateContactRequest`, `ModifyContactRequest` and
  `ModifyFilterRulesRequest` (editing an existing contact and appointment included).
  An attack text in a field, route, method or part of the request that the rule does not cover
  still answers `403`.
- **Bypass attempts** that were let through before the body checks existed and are refused now: a
  preference change, an account query or a batch of calls with an attack text, posted to
  `/service/soap/SendMsgRequest` or `/service/soap/SearchRequest`; a body with the listed call and
  a second call; an extra top-level field; an attack text in the context block; an XML body with
  the web client's envelope and an attack text, for a sign-in, a preference change or a call the
  client never sends as XML; an XML call with an attack text in each value, one at a time, and
  with extra elements, comments, a second envelope or a document type declaration; script markup and
  each form of expression syntax (`${`, `#{`, `%{`, `*{`, URL, HTML and script escaped) in the text
  of an XML call.

## Known limits

- **XML calls are read by shape, not by the CRS.** The web client sends a few calls as XML (start-up
  metadata, free and busy times, preferences, signatures, mail identities, zimlet settings, filter
  lists, white and black lists, folder and calendar sharing and revoking, share notes, the name of a
  new folder, external POP3 and IMAP accounts) and the rest as JSON, both with the same content
  type, and ModSecurity reads one format per request. The template reads JSON. It lets an XML body
  through only when the whole body, from the first character to the last, has the shape of one of
  those calls. Numbers, e-mail addresses, ids, preference names and fixed words must be short plain
  values. The shapes were captured from the web client. Any other XML body on `/service/soap/`
  answers `400`.
- **Refused XML calls.** The Classic client builds a few more calls as XML that the template does
  not list, so they answer `400`: sharing a folder with an external guest (the grant carries a
  guest password) or with the public, personas and delegates (Preferences > Accounts, not
  exercised), and the calendar export of the web client (not captured in the test; a calendar
  export by address passes). Voice mail, mailbox backup and zimlet install answer `400` too: they
  are not in the FOSS build. A third party SOAP client that sends XML is refused too. To allow
  one, add its shape to rule `9887101` in `zimbra_soap_format.conf`.
- **Text in an XML call is free apart from two things.** What a user types in an out-of-office
  message, a display name, a signature, the note of a share, the name of a folder or of a shared
  folder, and the name, user name and password of an external account may hold any character
  (`% # = * $ | [ ] < > \ &` included). Two kinds of text answer `403`: script markup (rule `9887102`: a
  script, frame, object, embed, svg, style or form tag, an event handler such as `onerror=` or
  `onclick =`, a `javascript:` link, a `meta` or `link` tag that redirects or loads a page, after
  the escapes are undone), and expression or lookup syntax (rule `9887103`: a dollar sign, a hash,
  a percent sign or an asterisk followed by an opening brace, also in its URL, HTML and script
  escaped forms). The event handler test is a plain word test: any typed word that starts with
  `on` and is followed by an equals sign, such as `online=yes`, answers `403` in an XML call too.
  SQL, shell and path text in these fields is not checked: Zimbra stores it as text.
- **Change password.** Preferences > General > Change Password opens `/h/changepass` in a new window,
  a plain HTML form served by the Zimbra proxy, which works through BunkerWeb. Before it posts the
  form, the page sends a check call (`/service/soap/ChangePasswordRequest`, JSON with the content
  type `text/plain`). Without rule `9887152` that call answers `403` (`920420`) and the page cannot
  report a password that Zimbra's policy refuses.
- **Import and export are not SOAP calls.** Contact, calendar and account import post a file to
  `/home/<user>/...` and every export is a `GET` on the same path. They pass without a rule. The
  search filter of a mail export goes into the query string, which the CRS reads: a plain filter
  such as `has:attachment from:bob` passes and a filter that looks like SQL answers `403`.
- **The call names at the end of the URL decide nothing.** An XML call posted to any
  `/service/soap/` URL is checked by shape, and the text rules read the body, as explained above.
- **Free text is not checked on the listed calls.** A mail, an appointment or a contact can carry
  an attack text. Zimbra stores it as text and filters the HTML it shows.
- **Raw uploads are not read by the CRS.** An attachment or a CalDAV file is never scanned. Scan
  mail with Zimbra's own antivirus.
- `/zimbraAdmin/`, the admin SOAP routes and the admin console are not served, see the warning above.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

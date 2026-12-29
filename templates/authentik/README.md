<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/authentik.svg" alt="authentik logo" width="96" height="96" />
</p>

<h1 align="center">authentik</h1>

<p align="center">Identity provider template with flow and cookie-aware WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/authentik-2026.11.1-248651?labelColor=1d6f93&style=flat" alt="authentik 2026.11.1" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#sign-in-limit-and-bans">Sign-in limit and bans</a> ·
  <a href="#crs-exception-scope">CRS exceptions</a> ·
  <a href="#validation">Validation</a>
</p>

Expose an existing authentik server through BunkerWeb, including its API, admin editors and
WebSockets. This configures authentik itself; applications using its proxy provider need their
own forward-auth configuration.

## At a glance

| Fact        | Value                                              |
| ----------- | -------------------------------------------------- |
| Template id | `authentik`                                        |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, authentik 2026.11.1 |
| Configs     | 1 (modsec-crs)                                     |
| Rule ids    | `9851000` to `9851999`                             |
| Upstream    | `http://authentik:9000`                            |

## Prerequisites

- Run authentik with its database and worker (tested with authentik 2026.11.1). BunkerWeb must
  reach the server at `http://authentik:9000`; keep that HTTP upstream on a private network.
- Set the public address and the file storage of authentik as its
  [configuration documentation](https://docs.goauthentik.io/install-config/configuration/) says.
- Point your public hostname at BunkerWeb. For a public name, keep **Automatic Let's Encrypt** on:
  the default HTTP challenge needs inbound port 80. For a name that is not public, such as a lab
  host, switch it off. To use existing certificates, switch it off and save, then switch the service
  to **Advanced** mode, open the **Custom SSL certificate** plugin and set **Use custom certificate**
  (`USE_CUSTOM_SSL=yes`), **Certificate path** (`CUSTOM_SSL_CERT`) and **Key path**
  (`CUSTOM_SSL_KEY`). The guided steps do not show these fields. Mount the files where the scheduler
  can read them.
- Configure authentik's `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS` for the network/address from
  which BunkerWeb connects. Trust only actual proxies. See the upstream
  [reverse proxy guide](https://docs.goauthentik.io/install-config/reverse-proxy/).
- Let LDAP and RADIUS outposts reach authentik on its internal address, not through BunkerWeb: they
  sign people in through the same address as the browser, so all their users share one sign-in limit.

## Install

1. Follow the repository [installation guide](../../README.md#install).
   Import `template.json` and upload `configs/modsec-crs/authentik_false_positives.conf` when
   prompted, or use the documented plugin bundle layout.
2. Create the service: **Services**, **New**, then pick **Authentik** in the **Templates** list
   above the steps. Change `SERVER_NAME` in step 1 and **both** `REVERSE_PROXY_HOST` and
   `REVERSE_PROXY_HOST_1` in step 2 to your upstream, including port `9000`. Keep upstream URLs
   without a trailing slash or path. The WebSocket field of the `/ws/` entry
   (`REVERSE_PROXY_WS_1`) is a text box in easy mode: keep `yes`.
3. Review the guided steps and save the service: BunkerWeb applies it, and nothing else needs a
   reload. Test login, API writes, WebSockets and uploads. A new service starts in `block` mode. To
   start in detect mode, switch the service to **Advanced** mode, open **General** and set
   **Security mode** to `detect`. Inspect the BunkerWeb logs, then set it back to `block` after
   verifying your flows. Detect mode still enforces nginx upload limits.

## Settings

| Setting | Purpose |
| --- | --- |
| `REVERSE_PROXY_URL=/` | Serve authentik at the public hostname root. |
| `REVERSE_PROXY_URL_1=/ws/`, `REVERSE_PROXY_WS_1=yes` | Upgrade `/ws/client/` and `/ws/outpost/<id>/` on the same upstream; without this the historical test got `200` instead of `101`. |
| `REVERSE_PROXY_INTERCEPT_ERRORS=no` | Keep authentik's JSON API/OAuth errors; the default replaced `400`/`403` bodies with BunkerWeb HTML. |
| `ALLOWED_METHODS=GET\|POST\|HEAD\|OPTIONS\|PUT\|PATCH\|DELETE` | Permit API edits, deletes and preflights that otherwise get `405`. `QUERY` is omitted because no source flow used it. |
| `MAX_CLIENT_SIZE=64m` | Carry the source upload allowance; the default `10m` returns `413` above 10 MiB, even in detect mode. This template raises the limit for the whole service. |
| `LIMIT_REQ_RATE=50r/s` | Avoid the static/login burst `429` responses seen at the default `2r/s`; rate limiting remains enabled. |
| `LIMIT_CONN_MAX_HTTP1=200` | Every open authentik tab keeps one WebSocket, which uses HTTP/1.1. With the default of 10, the eleventh tab behind one address got `429` again and again, and the address was banned. Raise it if more than 200 tabs stay open behind one address. |
| `LIMIT_CONN_MAX_HTTP2=500`, `LIMIT_CONN_MAX_HTTP3=500` | One browser with an empty cache asks for more than 100 files at once. The default of 100 answered `429` to the rest, and those answers banned the visitor on the sign-in page. |
| `LIMIT_REQ_URL_1`, `LIMIT_REQ_RATE_1=300r/h` | Slow down password guessing. See [Sign-in limit and bans](#sign-in-limit-and-bans). |
| `LIMIT_REQ_URL_2=^/ws/client/$`, `LIMIT_REQ_RATE_2=1000r/s` | When authentik restarts, every open tab tries its WebSocket again up to twice a second. At `50r/s`, 30 tabs behind one address got `429` and the address was banned. This rate leaves room for 200 tabs. |
| `BAD_BEHAVIOR_STATUS_CODES`, `BAD_BEHAVIOR_THRESHOLD=30` | Do not ban an application for an expired code, or a person for old tabs. |
| `SERVE_FILES=no` | Route content to authentik rather than local files. |
| `COOKIE_FLAGS="* SameSite=Lax"` | Apply SameSite without making the JavaScript-readable CSRF cookie HttpOnly. |
| `CONTENT_SECURITY_POLICY=""` | Let authentik supply its own CSP, as recommended by the stack's integration documentation. |
| `PERMISSIONS_POLICY` | The default list of BunkerWeb 1.6.20, copied, with `publickey-credentials-create` and `publickey-credentials-get` allowed for this site: the default forbids passkeys. |

The [authentik browser API client](https://github.com/goauthentik/authentik/blob/version/2026.11.1/web/src/common/api/csrf.ts)
reads `authentik_csrf` to populate `X-authentik-CSRF`. Adding `HttpOnly` to that cookie prevents
that read. The template retains the stack's wildcard `SameSite=Lax` policy without adding
`HttpOnly`; authentik remains responsible for marking its sensitive cookies HttpOnly.
BunkerWeb's default `COOKIE_AUTO_SECURE_FLAG=yes` still adds `Secure` on HTTPS.
Clear cookies from any earlier proxy configuration before browser validation.

An empty BunkerWeb CSP avoids imposing its default `form-action 'self'` on flows that post to
another origin. BunkerWeb's default `KEEP_UPSTREAM_HEADERS` preserves upstream CSP, including
authentik's restrictions on uploaded content. If authentik sends no CSP, this template adds none;
check the response headers after import. See authentik's
[header guidance](https://docs.goauthentik.io/security/security-hardening/#http-headers).

The larger upload allowance increases potential request buffering and memory use. If only
`/api/v3/admin/file/` needs it, restore service `MAX_CLIENT_SIZE=10m` and add a separate proxy
entry for that path with the same upstream and `REVERSE_PROXY_MAX_CLIENT_SIZE_N=64m`.
Do not change the `/ws/` entry when doing so.

BunkerWeb cuts an upload or a download when the client stalls for 10 seconds (`CLIENT_BODY_TIMEOUT`
and `SEND_TIMEOUT`, its defaults): start it again.

## Sign-in limit and bans

authentik answers `200` to a wrong password, so BunkerWeb's bans never see password guessing. The
template limits the calls of a flow instead: `300r/h` on `/api/v3/flows/executor/`. BunkerWeb counts
each flow and each client address apart, and other spellings of the address count too. Measured on
the default flow, a sign-in takes six calls and a wrong password one: about 220 wrong passwords went
through before the first `429`. The address then waits up to an hour, and 30 of these
`429` in one minute ban it for 24 hours, together with everyone behind it.

- People who share one address share the limit: 50 sign-ins per hour, per address and per flow. For a
  larger office, set `LIMIT_REQ_RATE_1` to six calls for each sign-in of the busiest hour, plus a
  margin: 200 sign-ins need at least `1200r/h`, so `1500r/h` is a fair value.
- The limit does not stop guessing from many addresses. It does not cover
  `/application/o/token/`, which takes application secrets and the tokens of service accounts, nor
  passwords sent to an outpost.
- authentik can also block by account and address with a **reputation policy**. It is not bound to
  the default sign-in flow: create one and bind it to that flow. See the authentik
  [reputation policy documentation](https://docs.goauthentik.io/customize/policies/types/reputation/).

BunkerWeb counts refusals over one minute and bans an address for 24 hours: these are its defaults.
The template changes only the threshold, from 10 to 30, and the counted codes. It leaves `400` and
`401` out: authentik sends them to an application whose code or token has expired, and a ban would
cut sign-in for all users of that application. `403` still counts because the WAF answers it. Six
admin tabs with an expired session got more than ten `403` answers in ten seconds, enough for a ban
at the default threshold. Such a tab also opens the WebSocket `/ws/client/` again and again, about
once a second: in the test, one tab was enough to ban its address in 15 seconds. Rule `9851141`
turns this one refusal by authentik into `400`, which is not counted.

Wrong application secrets no longer count towards a ban either (`400`): only `LIMIT_REQ_RATE` applies, so
keep them long and random.

To list the bans and lift one, run these commands in the BunkerWeb container. Give the service name:
without `-service`, BunkerWeb 1.6.20 also lifts the bans of this address on your other services.

```bash
docker exec <bunkerweb-container> bwcli bans
docker exec <bunkerweb-container> bwcli unban 203.0.113.4 -service auth.example.com
```

## CRS exception scope

`configs/modsec-crs/authentik_false_positives.conf` is a service-scoped **modsec-crs** config. Do not
apply it globally. Keep `USE_MODSECURITY_GLOBAL_CRS` at `no`, its default: with `yes`, these exceptions
do not apply. Rule `949110` remains active, and other fields, paths and methods stay inspected.

The WAF does not see accounts: it applies an exception to every request to these addresses, and
authentik then refuses those without the right to do it.

Sign-in and applications, used without an account:

| Address | What the WAF no longer checks |
| --- | --- |
| `/api/v3/flows/executor/<flow>/` | The `password` and `password_repeat` fields. |
| `/application/o/token/`, `introspect/`, `revoke/` | `client_secret`, `password` and `device_code`, in the form or in the address. |
| OAuth, SAML, WS-Federation and `/if/flow/` | Rules `931100`, `932130` and `934110` on the return address, only when every copy of it is a plain `http(s)` address on localhost or an IP address. |
| Every address | `932260` on every parameter, and `932250` (short commands such as `ssh`, `df` or `sed`) on `search` and on seven JSON fields (`name`, `group`, `username`, `uid_field`, `app.name`, `app.group`, `provider.name`), so that names such as `docker-1` or `SSH users` pass. The `?name=` and `?username=` filters of the API are not covered: `?username=ssh admin` is refused. Neither is lifted from `search` or other fields if any value holds a character that chains commands, such as `;`, `\|` or `$`, nor from name fields if a name, slug or client id holds one. A command without such a character, such as `ssh root@10.0.0.5 id`, passes these rules. |

Administration and API (some addresses, such as `core/brands/current/`, are public):

| Address under `/api/v3/` | What the WAF no longer checks |
| --- | --- |
| `policies/expression/`, `propertymappings/`, `rbac/permission_checks/` | Injection rules on `expression` (Python). XSS rules stay, except `941390`. |
| `core/brands/` | `932235`, `932260`, `941100`, `941130`, `941160`, `941170` on `branding_custom_css`. |
| `stages/prompt/prompts/` | Shell, SQL and four XSS rules on `placeholder` and `initial_value`; `941100` and `941160` on `sub_text`. |
| `managed/blueprints/` | The `content` field. |
| `core/`, `endpoints/`, `providers/`, `sources/`, `stages/` | The fields for passwords and secrets. |
| Every JSON write | Six rules that refuse private addresses, paths and free text, on all fields; `932160` on login shells and remote access commands; `942100` (SQL) on free text such as names, descriptions, messages, attributes, `context` and `fixed_data`, unless another field matches it; `932120`, `932160`, `932260` and `942100` on the reports of the authentik agent. They apply again if a value holds a shell substitution, `/etc/passwd`, `/etc/shadow`, `/proc/`, the address of a cloud metadata service, or a host written as anything but four decimal numbers. |
| `providers/oauth2/`, `core/transactional/applications/` | `931120` on return address patterns that end with `?`. |
| Every JSON write (`POST`, `PUT`, `PATCH`), except `flows/executor/` | `932250` on `meta_description`, `app.meta_description`, `description` and `attributes.description`, so that `SSH access` or `DF report readers` pass. It stays on if one of them holds a character that chains commands; a line break does not count. |
| Every address | `942220` (large numbers); SQL rules, `931100` and `932160` on `search`. |
| File uploads and imports | `920120`, for the whole request: it refuses a file name with an apostrophe, an equals sign or a semicolon. |
| `core/users/<id>/`, `policies/bindings/<id>/` | Two read-only fields that authentik ignores. |
| `events/`, `tasks/`, `policies/`, `propertymappings/`, `managed/blueprints/` | Leaks in answers: the event log quotes error messages, and one was enough to cut the page. |

Some values are still refused with `403`: a `<script>` tag in a policy expression or prompt text, a
`javascript:` URL in brand CSS, HTML tags in a label or an error message, and SQL or paths in a text
field of a public enrolment form. A token of another service that contains such text is refused too,
and in rare cases the random key of an authentik agent: create another one. File fields in a flow
form are refused as well: the browser sends the file as a `data:` address inside the JSON, which the
WAF inspects and limits to 128 KiB. An application that registers itself is refused if its return
addresses mix IP addresses and names, or if more than three of them are on IP addresses. The path of
a shell passes only in the `loginShell` attribute, in remote access commands and in agent reports.

A text that starts with a short command word, such as `SSH` or `DF`, is refused (`932250`) in an
attribute other than `description`, and in a description that holds a character such as `;`, `|`,
`$` or a lone `&`: start it with another word, as in `Grants SSH access; ask IT`. A description or
attribute that starts with a word such as `ansible` is refused (`932260`) if any value holds such a
character or a line break, its own second line included.

To turn one exception off, open the last step of the service in easy mode and delete that rule block
in the editor. Seven rules only hold another one back, so never delete one of them alone: that would
let more through. They are `9851120` (for `9851121`), `9851131` (for `9851132`, `9851143` and
`9851144`), `9851139` (for `9851140`), `9851142` (for `9851143`), `9851150` (for `9851151`),
`9851152` (for `9851153`) and `9851155` (for `9851156`).

## Validation

On 2026-12-27 the template was imported through the web UI of BunkerWeb 1.6.20 (CRS 4.30) in front of
authentik 2026.11.1 with PostgreSQL 16, in `block` mode with limits and bans on. Sign-in, recovery,
enrolment, TOTP, a passkey, 73 pages, an OpenID Connect and a SAML application, inbound SCIM, a proxy
outpost, a 24 MiB upload and 966 of the 1,212 API operations worked. The others need a licence, a
third-party service or missing data, or fail in authentik itself. The WAF refused two calls of the test
script, which held the path of a shell or a command. Three expired tabs and an authentik restart with
200 WebSockets open caused no ban; 31 attacks did. The tabs ran in a Chromium where
`navigator.webdriver` is false, because authentik opens no WebSocket in an automated browser. A bench
without authentik sent about 36,000 ordinary requests, 11,000 attacks and agent reports written from
the API schema to the same rules.

On 2026-12-28 the rules for names and for administrator secrets changed. The same tests ran again with
the same results, except those on WebSockets and bans, which these rules do not touch. An application,
its provider and its user named `ansible` or `docker-1` worked from creation to sign-in.

On 2026-12-29 `932250` was lifted for names and the search box. The edited template was imported
again through the web UI in front of authentik 2026.11.1: names such as `SSH users` on groups, a user,
applications and providers, searches for groups, users and applications, and the sign-in of a user
named `ssh admin` worked, as did the initial setup and sign-out. Chained commands in names and
searches, and the WAF probes, stayed refused.

The same day `932250` was lifted for descriptions, and the template was imported again. API calls
saved descriptions such as `SSH access to the production servers`, on one line or two, on
applications, groups, tokens, a user and a scope mapping. In the browser, an application was created
with the wizard and then edited, and a group was created with a `description` attribute, all typed
in the admin forms. Commands chained with `;`, `|`, `$(`, backticks or `&&` in a description, in a
second or repeated field or in the address of the request, and the WAF probes, stayed refused.

On 2026-11-03, the packaged template was imported through a local test plugin into BunkerWeb
`:tests` (1.6.18-rc2, libmodsecurity 3.0.17, CRS 4.30.0). Applied defaults matched the JSON and
nginx/ModSecurity loading passed. Against an echo backend, Python policy and HTML prompt
requests passed while another path or field remained blocked. This does not revalidate all
exclusions, cookie/CSP browser behavior or authentik itself.

> [!NOTE]
> Check JSON locally with `jq . templates/authentik/template.json`, then validate the import
> and your flows on your own instance. JSON parsing is not runtime or browser proof.

Historical scripted tests: **authentik 2026.8.3**, PostgreSQL **16.15**, BunkerWeb **1.6.15**,
**2026-10-06**, using a self-signed certificate. They covered session login, bearer API calls,
CRUD/preflights, Python/CSS/HTML editors, both WebSocket routes, a 21 MiB upload using a
path-specific allowance, OIDC discovery/JWKS, authorization code, tokens, userinfo, refresh,
introspection and client credentials. Wrong-target and wrong-path exclusion controls returned
`403`.

On 2026-11-20 and 2026-11-23 the template was imported through the web UI of BunkerWeb 1.6.17
(all-in-one, CRS 4.29, the web UI protected by its own CRS), and a service was created in easy mode
for authentik 2026.8.3 with PostgreSQL 16. In Chrome, login, the admin interface, API writes with
Python, CSS and HTML in the documented fields, both WebSocket routes, a 21 MiB upload and the cookie
flags behaved as described. Uploads survived recreating the containers with a `/media` volume or
an empty host folder at `/data`, and did not survive with a named volume at `/data`.

Not verified: LDAP, RADIUS and RAC outposts, Enterprise features, WS-Federation, sign-in through an
external source, HTTP/3, Kubernetes, multiple instances and a custom certificate. Test those before
relying on them.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

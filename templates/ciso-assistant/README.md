<p align="center">
  <img src="https://raw.githubusercontent.com/intuitem/ciso-assistant-community/main/automation/n8n/n8n-nodes-ca/icons/cisoAssistant.svg" alt="CISO Assistant logo" width="96" height="96" />
</p>

<h1 align="center">CISO Assistant</h1>

<p align="center">Governance, risk and compliance template with security-text WAF tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4.30-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4.30" />
  <img src="https://img.shields.io/badge/CISO_Assistant-4.5.0-248651?labelColor=1d6f93&style=flat" alt="CISO Assistant 4.5.0" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-ciso-assistant-for-the-proxy">Configure CISO Assistant</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#optional-components">Optional components</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

CISO Assistant is a governance, risk and compliance tool, so its records are full of security
vocabulary: control texts quote shell commands, file paths, queries, script tags and error messages.
A WAF in blocking mode reads that text as an attack. This template puts the web interface, the REST
API and the optional MCP server and AI chat behind BunkerWeb with the OWASP CRS in blocking mode, and
lets the text through only where the application stores it: one route, one method and one field per
exception. It also sets the proxy, cookie, header and limit values that the application needs.

## At a glance

| Fact        | Value                                                                       |
| ----------- | --------------------------------------------------------------------------- |
| Template id | `ciso-assistant`                                                            |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4.30, CISO Assistant Community v4.5.0 (v4.4.1 for the rest, see Validation) |
| Configs     | 5 (modsec-crs)                                                              |
| Rule ids    | `9883000` to `9883999`                                                      |
| Upstream    | `http://frontend:3000` (web interface) and `http://backend:8000` (`/api/`)  |

## Prerequisites

- CISO Assistant Community v4.5.0 (or v4.4.1, see [Validation](#validation)) running with the `frontend`, `backend` and `huey` containers and a
  PostgreSQL database, as in the upstream Docker Compose file. The Enterprise edition, the Kafka
  dispatcher and the n8n node were not tested.
- BunkerWeb on the same Docker network as the `frontend` and `backend` containers (and `mcp`, if you
  run it), so that the names in the template resolve. Do not publish the application ports: a client
  that reaches them skips BunkerWeb.
- The BunkerWeb web UI (easy mode) or the ability to edit multisite settings.
- A public host name for the application.
- CRS 4, the default of BunkerWeb 1.6.20 (CRS 4.30), and `USE_MODSECURITY_GLOBAL_CRS` left at `no`: with `yes` the
  per-service `modsec-crs` configs are skipped and the exceptions do not load.

## Configure CISO Assistant for the proxy

Set these on the CISO Assistant containers. CISO Assistant builds its links, its single sign-on
addresses and its origin checks from them.

| Container | Variable                          | Value                                                                | Without it                                                                                                                   |
| --------- | --------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| backend   | `ALLOWED_HOSTS`                   | `backend,localhost,ciso.example.com`                                 | Django refuses the public host name (`400`).                                                                                  |
| backend   | `CISO_ASSISTANT_URL`              | the public address, `https://ciso.example.com` (add `:8443` for a non-443 port, never `:443`) | Mail links, the single sign-on return addresses and the OAuth issuer carry the wrong address.         |
| frontend  | `PUBLIC_BACKEND_API_URL`          | `http://backend:8000/api`                                            | The frontend cannot reach the backend.                                                                                        |
| frontend  | `PUBLIC_BACKEND_API_EXPOSED_URL`  | the public address plus `/api`, `https://ciso.example.com/api`       | The browser calls an address that BunkerWeb does not serve.                                                                    |
| frontend  | `PROTOCOL_HEADER`, `HOST_HEADER`, `ADDRESS_HEADER`, `XFF_DEPTH` | `x-forwarded-proto`, `x-forwarded-host`, `x-forwarded-for`, `1` | The origin check of the forms answers `403 Cross-site POST form submissions are forbidden`.        |
| frontend  | `BODY_SIZE_LIMIT`                 | leave the image default (`50000000`); raise it only for a restore above 55 MB (see below) | Files between 50 MB and 55 MB get a JSON `413` from the frontend.                                          |

On a public port other than 443 (for example `8443`), set the port in `CISO_ASSISTANT_URL` and
`PUBLIC_BACKEND_API_EXPOSED_URL`. The template sends the browser's `Host` header to `/api/`, so
Django builds the single sign-on addresses with the port. Without it, SAML answers `invalid_redirect_uri`
at the identity provider.

> [!WARNING]
> Keep the `frontend`, `backend` and `mcp` ports off the host and off every network except the one
> BunkerWeb shares with them. The exceptions below assume that every request passes the WAF.

## Single sign-on

CISO Assistant starts SAML and OpenID Connect sign-in itself: the browser posts a form to the
identity provider, and the provider sends it back to `/api/accounts/saml/0/acs/` (SAML) or
`/api/accounts/oidc/openid_connect/login/callback/` (OpenID Connect). The template keeps the
`form-action` directive out of the content security policy, because the default one stops that form.

1. **At the identity provider**, register CISO Assistant with the public address:
   - SAML: assertion consumer service `https://ciso.example.com/api/accounts/saml/0/acs/`, single
     logout service `https://ciso.example.com/api/accounts/saml/0/sls/` with the HTTP-Redirect binding
     only (clear a POST binding address: CISO Assistant answers a POST there with a plain page,
     `400 SAML LogoutRequest/LogoutResponse not found. Only supported HTTP_REDIRECT Binding`), and an
     entity ID of your choice (the same value goes into CISO Assistant). Make the provider send the
     user's e-mail address as the name ID (Keycloak: name ID format `email` with **Force name ID
     format** on) or in an attribute. Without it the sign-in ends on the login page with `User not
     declared, please contact your administrator`.
   - OpenID Connect: redirect URI `https://ciso.example.com/api/accounts/oidc/openid_connect/login/callback/`,
     with PKCE enabled when the provider requires it (then tick **OAuth PKCE enabled** in CISO
     Assistant, step 2: without it the provider answers `Missing parameter: code_challenge_method`).
2. **In CISO Assistant**, as an administrator, open **Settings**, the **SSO** tab, tick **Enable SSO**
   and pick the provider with the **Provider** switch (one provider is active at a time). For SAML give
   the metadata URL (or the sign-on URL, the logout URL and the signing certificate) and the entity ID.
   If the provider sends the e-mail address in an attribute and not as the name ID, put that
   attribute's name in **Email attribute mapping** in the advanced settings (the **UID attribute
   mapping** does not matter for sign-in). For OpenID Connect give the client ID, the secret and the
   discovery URL (`https://<provider>/.well-known/openid-configuration`). v4.4.1 has no metadata file
   upload. To end the provider session when a user signs out of CISO Assistant (SAML and OpenID
   Connect), tick **Enable service provider-initiated single logout**; it is off by default.
3. **Create the users** in **Organization**, **Users** with the e-mail address that the provider
   sends, unless your provider setup provisions users.
4. The backend fetches the provider's metadata, keys and tokens itself: it must resolve the provider's
   name and trust its certificate. The browser must use the same name, since the issuer is compared
   literally.

A provider that signs with SHA-1 is refused by default (`Deprecated signature algorithm` in the backend
log): clear **Reject deprecated algorithms** only for a test provider. Service accounts, SCIM and
`idp_groups` belong to the Enterprise edition and were not tested.

## Install

Import `template.json` and the five files under `configs/` using the repository
[installation guide](../../README.md#install), or its plugin bundle layout. In the web UI raw import,
the config dialog lists the files as `modsec_crs/ciso-assistant_<area>_false_positives.conf`
(`forms`, `signin`, `documents`, `api` and `responses`): upload each one under that name. Then
create the service with **Ciso-assistant** (the template id, shown with a capital) picked in the
**Templates** dropdown above the steps, and change only:

1. Step **Web service - Front service**: the host name, and your e-mail. Turn Let's Encrypt off for a
   name that is not public. If it is still on after you save, edit the service and turn it off again.
2. Step **Web service - Upstream server**: the host names of your `frontend` and `backend`
   containers, if they differ from `frontend` and `backend`.
3. Step **Web service - Optional AI assistants (MCP)**: leave it as it is when you do not run the MCP
   container (see [Optional components](#optional-components)).

Before you rely on blocking mode on your instance:

1. Open the saved service in **Advanced** mode, **General**, and set **Security mode** to `detect`.
2. Sign in, create records with the kind of text your team writes (code, queries, file paths), upload
   evidence, export a report, use the search boxes, and read the BunkerWeb logs.
3. Check that the ids in the logs match the exceptions below. Add a missing id to the rule of the
   field that needs it (see [Add a check id to a rule](#add-a-check-id-to-a-rule)).
4. Set **Security mode** back to `block` and repeat the workflows.

> [!IMPORTANT]
> A false positive answers `403` in block mode. The template removes `400` from the bad-behavior
> status list, but `401`, `403`, `404`, `405`, `429` and `444` still ban a client after ten answers in
> a minute (for one day), so the detect run matters. Lift a ban from the **Bans** page of the web UI.

On the first start, the CISO Assistant backend runs its migrations and loads the built-in libraries.
This took 10 to 15 minutes on a small VPS. Until it finishes, the front page answers `500` and the
frontend log shows `ECONNREFUSED`. Wait for the backend to log that gunicorn is listening, then reload.

## Settings

Each value below was measured on CISO Assistant v4.4.1 behind BunkerWeb 1.6.20 in blocking mode. The
headers of the MCP paths were measured again on v4.5.0.

### Upstream and proxy

| Setting                                                       | Value                                       | Why                                                                                                                                                                                                                                                                         |
| ------------------------------------------------------------- | ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `REVERSE_PROXY_URL` and `_HOST`                               | `/` to `http://frontend:3000`               | The SvelteKit web interface.                                                                                                                                                                                                                                                |
| `REVERSE_PROXY_URL_2`, `_HOST_2`, `_HEADERS_2`                 | `/api/` to `http://backend:8000`, `Host $http_host` | The REST API, single sign-on, OAuth and the hook addresses. `Host $http_host` keeps the public port in the addresses that Django builds: on a non-443 port the SAML return address lost the port without it and the provider answered `invalid_redirect_uri`. It is harmless on 443. |
| `REVERSE_PROXY_URL_3` and `_HOST_3`, `_BUFFERING_3`, `_READ_TIMEOUT_3` | `/fe-api/chat/`, `no`, `150s`        | The AI chat stream. Unbuffered, the first token reached the browser after 1.8 seconds and the rest followed; a default location delivered the whole answer as one block after 11.8 seconds. A stream that is silent for more than 150 seconds is cut by BunkerWeb. |
| `REVERSE_PROXY_READ_TIMEOUT`, `_2`                            | `120s`                                      | Loading the demo data takes 64 to 73 seconds. At the default `60s` the request answered `504` after 60 seconds. The backend's own limit is 100 seconds per request (gunicorn).                                                                                                  |
| `PROXY_BUFFER_SIZE`, `PROXY_BUFFERS`, `PROXY_BUSY_BUFFERS_SIZE` | `16k`, `8 16k`, `32k`                       | The values of the upstream Compose file for BunkerWeb. The three go together.                                                                                                                                                                                                  |
| `REVERSE_PROXY_INTERCEPT_ERRORS`                              | `no`                                        | Keeps the JSON errors of the API and the `401` of the MCP server with its `WWW-Authenticate` header. With `yes`, BunkerWeb replaces them with its HTML page and OAuth clients cannot read them.                                                                                  |
| `REVERSE_PROXY_HEADERS_CLIENT_4` and `_5`                       | `Content-Security-Policy sandbox always;X-Content-Type-Options nosniff always` | BunkerWeb adds both headers itself on the MCP paths (the upstream MCP guide asks the proxy to), so they do not depend on the MCP server. The MCP server sends the same two, and the client receives each of them twice with the same value. The web interface and the API do not get them: `sandbox` there would break the application. |

### Requests, uploads and limits

| Setting                                | Value                    | Why                                                                                                                                                                                                                                                                                                       |
| -------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ALLOWED_METHODS`                      | `GET\|POST\|PUT\|PATCH\|DELETE\|HEAD\|OPTIONS` | The API edits with `PUT` and `PATCH`, deletes with `DELETE`, and clients read field metadata with `OPTIONS`.                                                                                                                                                                                                |
| `MAX_CLIENT_SIZE`                      | `55m`                    | Room for a 50 MB evidence file plus the form. A 49,900,000-byte evidence uploaded in 3.3 seconds. A file between 50 MB and 55 MB is refused by the frontend (`BODY_SIZE_LIMIT`, `413` as JSON), a larger one by BunkerWeb (`413` as HTML).                                                                |
| `MODSECURITY_REQ_BODY_NO_FILES_LIMIT`  | `4194304` | The limit for every body that ModSecurity parses, files excluded. The default `131072` refused a 140 KB form with `400`. With 4 MiB a 140 KB form, a 2 MB form and a 2.3 MB library draft save (16 seconds of ModSecurity time) pass; a form of 4.3 MB answers `400` from BunkerWeb. The backend refuses a form or a JSON body above 2.5 MB anyway, and an escaped form text can grow up to three times when it is sent, so a very long description that uses many symbols may reach the limit first. Time grows faster than the size, which is why the limit is not higher. |
| `LIMIT_REQ_RATE`                       | `30r/s`                  | BunkerWeb counts per client and per exact path. The upstream end-to-end suite peaked at 11 requests per second on one path (`GET /select-options`), and one test seeds evidence through the API at 13 to 16 requests per second. At `15r/s` that seeding got a `429`; `30r/s` passes. `429` also feeds the bad-behavior ban. |
| `LIMIT_REQ_URL_1`, `LIMIT_REQ_RATE_1`  | `^/api/`, `100r/s`       | Scripts and connectors post to one API path. Four workers on one path reached 37 requests per second and got no `429` at `100r/s`; the page rate gave `429` at 22 per second.                                                                                                                             |
| `LIMIT_CONN_MAX_HTTP2`                 | `150`                    | A page load opens up to 123 requests per second from one browser. With five tabs, the default 100 concurrent streams was exceeded: 52 `429` answers followed by a one-day ban. 120, 150 and 200 passed. Five, ten and twenty tabs of one browser, reloaded three times, got no `429`; two browsers of one address with about 100 parallel requests each reached the limit.                                                                                                    |
| `BAD_BEHAVIOR_STATUS_CODES`            | `401 403 404 405 429 444` | A form answers `400` for an invalid field, and ten of them in a minute banned the user for a day under the default list. Without `400`, ten invalid submissions do not ban, and a series of `403` still does.                                                                                              |

To restore a backup above 55 MB, raise `MAX_CLIENT_SIZE` and the frontend `BODY_SIZE_LIMIT` together
to more than the file size, and give the backend more memory (the 60 MB test file restored with 3 GB). A restore above 55 MB
answered `413` from BunkerWeb, then `413` from the frontend after only `MAX_CLIENT_SIZE` was raised,
and succeeded once both were raised (96 seconds for a 60 MB file on a shared host; a 16.6 MB backup
took 75 seconds).

### Cookies, headers and exposure

| Setting                         | Value                                                                                       | Why                                                                                                                                                                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `COOKIE_FLAGS_1` to `_5`        | `csrftoken`, `LOCALE`, `show_first_login_modal`, `from_login`, `flash`, each `SameSite=Lax`  | The page JavaScript reads these five cookies, and BunkerWeb adds `HttpOnly` to every cookie by default. Without the `flash` entry no notification ever shows. The session cookies (`token`, `sessionid`, `allauth_session_token`) keep `HttpOnly`. |
| `CONTENT_SECURITY_POLICY`       | `object-src 'none'; frame-ancestors 'self';`                                                | No `form-action`: the single sign-on redirect is a form post to the identity provider, and the default `form-action 'self'` stops it. The template does not restrict `img-src`.                                       |

> [!NOTE]
> A Markdown description can hold an image whose address points to another server. The application keeps
> that image, so the browser of every reader requests it. To block that, add an `img-src` directive to
> `CONTENT_SECURITY_POLICY` that lists your own origin and the image hosts you use, for example
> `img-src 'self' data:;`.

## WAF exceptions

The CRS stays on for everything except the traffic below. The exceptions have four shapes, and the
tables say which one each rule is:

- **A named field.** Check ids are removed from one named argument of one route and method (most
  rules of the forms file, the sign-in file and the documents file).
- **Every argument of the body.** Rules `9883312` (framework save of the library editor), `9883380`
  (REST clients, which also covers the writes to the built-in metric samples routes that match its path
  test), `9883396` (hooks) and `9883400` (objects the AI chat creates) remove the ids from `ARGS`
  as a whole. The field names are not known in advance there (the nested requirement tree, the
  fields of every model, the payload of a hook, the fields of an object). The guard is the method, the
  path, the content type and the query string: a REST, hook or chat request with any query argument keeps
  every request check, and the framework save needs exactly one query argument in total, `framework_urn`, and a
  JSON body. A request to a workflow hook path that lacks the secret segment is not a hook: it falls
  outside `9883380` and `9883381` as well, and keeps every request check. Rule `9883501` still covers
  the responses of the matching workflow hooks.
- **The raw body.** Three or four ids that read the whole request body (`REQUEST_BODY`) are removed by
  the companion of most free text rules (`9883101`, `9883110`, `9883140`, `9883141`, `9883381`,
  `9883397`, `9883399`, `9883401` and the documents rules), on the same route and method. A body
  check cannot be limited to one field, so the whole body skips those ids on that route.
- **Other targets.** The content type of seven plain text saves, the file name of uploads, the request
  path of the built-in metric samples routes, and the response body on the `responses` rules.

The check ids were measured on the text of the 416 built-in libraries and on sets of security prose
(SQL, shell, script, file paths, PHP and Java code, error messages), one list per kind of field, and the
lists differ in size on purpose: 58 ids for the search box and the metric name hint (the ids that fired
on typed search text), 73 for the web forms, comments, metric fields and the evidence revision, new
document and data wizard rules (the union of the ids that fired on free text in any field), and 74 for
the REST, webhook, hook, chat, policy document, library draft, portal and evidence create and edit
rules, which add `920270`, the NUL byte check. The web forms, the comment box, the metric fields and
the three rules named above keep `920270` on. The formula rules remove four function checks only, and
the password, token, return address, upload and path rules a few ids each (see the table).

The rules sit in five files, one per area, and the template has one easy-mode step for each. Each
file opens with a comment that says which pages it covers and how to extend a rule. To switch off one
area, remove its file from the service (easy mode, the step named in the last column): the rules of
the other areas keep working, and the pages of that area get a `403` again when they hold security text.

| File (in `configs/modsec-crs/`)                | Rule ids                                | Covers                                                                     | Step                                           |
| ---------------------------------------------- | --------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------- |
| `ciso-assistant_forms_false_positives.conf`     | `9883100` to `9883143`                  | Create and edit forms, inline edits, search boxes, metric names, values and formulas, comments | `CRS exclusions - forms, comments and search`  |
| `ciso-assistant_signin_false_positives.conf`    | `9883261` to `9883267`                  | Passwords, single sign-on returns, the General settings page               | `CRS exclusions - sign in and settings`        |
| `ciso-assistant_documents_false_positives.conf` | `9883300` to `9883340`                  | Policy documents, library drafts, portal, evidence, documents, upload names | `CRS exclusions - documents, evidence and files` |
| `ciso-assistant_api_false_positives.conf`       | `9883380` to `9883403`                  | REST clients, MCP sign-in, workflow hooks, AI chat                         | `CRS exclusions - REST clients, assistants and chat` |
| `ciso-assistant_responses_false_positives.conf`   | `9883500`, `9883501`                    | Response checks on pages that repeat stored text                           | `CRS exclusions - response checks`             |

The first column of the table below gives the short name of the file of each rule (`forms` is `ciso-assistant_forms_false_positives.conf`).

| File | Rule ids                  | Route and method                                                                                          | Field                                  | Still checked                                                                             |
| ---- | ------------------------- | --------------------------------------------------------------------------------------------------------- | -------------------------------------- | ----------------------------------------------------------------------------------------- |
| `forms` | `9883100`, `9883101`      | `POST` to a web page other than Settings, no query copy of the argument                                                         | `__superform_json` (every create and edit form), plus three raw-body checks (`944100`, `944110`, `944130`) | Every other argument, the query string, other methods, `/api/`, `/fe-api/`, and a value that does not start with `[`. A NUL byte. |
| `forms` | `9883110`, `9883111`, `9883112` | `POST` to seven inline edit paths and `PATCH /fe-api/user-preferences`, content type `text/plain`          | content type (and the body checks of the seven inline edits; the preferences body is read as JSON and inspected) | Every other path and content type. See the limit below.                          |
| `forms` | `9883120`                 | `GET` of a list page or its autocomplete                                                                    | `search`                               | A second `search`, other arguments, paths with dots. `${jndi:` and a parent folder path after a slash (`a/../b`) are refused; see the limit "A search with `../`". |
| `forms` | `9883121` | `GET /fe-api/metrology/similar-definitions` | `name` | A second `name`, the `category`, the rest of the query string, other methods and other routes. `${jndi:` and a parent folder path after a slash (`a/../b`) are refused. |
| `forms` | `9883122`, `9883123` | `POST` multipart to `/terminologies/<list>` with `?/create` or `?/update` (v4.5.0) | `name` (create), `payload` (update, a JSON text) | On create: the colour, the `id`, every other field, the query string and other routes. On update the colour travels inside `payload`, so it is skipped with the rest of that text. The `reorder` and `delete` actions are not touched. |
| `forms` | `9883124` | `GET /reports/soa/results/export` (v4.5.0) | `organization`, `standard`, `scope`, `version`, `certificate`, `contact` | Every other argument, a parent folder path after a slash, other methods and other routes. |
| `forms` | `9883130`                 | `POST`, `PUT`, `PATCH` on `/fe-api/metrology/...`                                                           | `formula` (four function checks only)  | Every other field, and every other check on the formula.                                  |
| `forms` | `9883140`                 | `POST`, `PATCH` on `/fe-api/comments`                                                                       | `body`, plus four raw-body checks (`921110`, `944100`, `944110`, `944130`) | Every other field.                                                                        |
| `forms` | `9883141` | `POST` on `/fe-api/metrology/record-value` | `observation`, plus the same four raw-body checks as the comment box (the observation is free text in the body, as the comment is) | The value, the period and every other field. |
| `forms` | `9883142`, `9883143` | `POST`, `PUT` on `/fe-api/metrology/compose`, `/fe-api/metrology/composition/<id>` and (`9883143` only) `/fe-api/metrology/preview-formula` | `name` (`9883142`), `expression` (`9883143`, the function checks only) | Every other field and route. |
| `signin` | `9883261` | `POST /settings` with the `general` action | `__superform_json` of the General settings | Only check `934110` is off, and only when the object holds none of the cloud metadata, obfuscated loopback or container port addresses. Every other check stays on for the Settings pages. |
| `signin` | `9883262` to `9883267`    | Password pages, OpenID Connect callback (`GET`), SAML ACS (`POST`)                                           | `password`, `new_password`, `old_password`, `confirm_new_password`, `state`, `code`, `SAMLResponse` | Every other argument of those paths. The three token values must be made of token or base64 characters, and the request must carry one argument of that name (a second `state`, `code` or `SAMLResponse` keeps every check). |
| `documents` | `9883300`                 | `POST` on `/policies/<id>/document` (JSON)                                                                  | `content`, `change_summary`, plus three raw-body checks (`944100`, `944110`, `944130`) | The revision id and the other fields.                                                     |
| `documents` | `9883310`, `9883311`, `9883312` | The library drafts editor: details, objects, framework save (`PATCH`)                                      | description, copyright, annotation, object name; every argument of the body for the save (`9883312`); plus three raw-body checks on each | The framework save needs exactly one query argument in total (`framework_urn`, safe characters), a JSON body with the action `save-draft` and the JSON content type. |
| `documents` | `9883320`, `9883321`      | Portal editor `POST` `?/save` (v4.5.0, multipart) or `?/saveContent` (v4.4.1, form fields), and `?/updateMeta` (multipart or form fields) | `payload`, `name`, plus three raw-body checks | Every other field. |
| `documents` | `9883330` to `9883334`    | Evidence create and edit, evidence revision, new document, data wizard import (multipart `POST`)             | `name`, `description`, `observation`, `mapping`, plus three raw-body checks on each | Every other field, other routes, other methods and content types.                    |
| `documents` | `9883340`                 | `POST` multipart on the upload routes                                                                       | file name                              | Everything else, including a traversal sequence in the file name.                         |
| `api` | `9883380`, `9883381` | REST clients with a token: `POST`, `PUT`, `PATCH` on the model paths under `/api/` (this includes the writes to `/api/metrology/builtin-metric-samples/`) and on `/mcp`, JSON or form content type | every argument of the body (`9883380`), and four raw-body checks (`9883381`) | A request with a query string argument. The settings, sign-in, single sign-on, identity, backup, import, webhook, integration and workflow hook paths are left out of these two rules. |
| `api` | `9883382`, `9883383` | Webhook endpoints, audit sinks, integration settings and import mappings | `name`, `description` and `ref_id` only (`9883382`); the field names of the credentials path (`9883383`) | The address, secret, headers, credentials and mapping keep every check. |
| `api` | `9883396`, `9883397` | `POST` of JSON to a workflow hook (`/api/workflows/hooks/<id>/<node>/<secret>/`) or an integration hook (`/api/integrations/webhook/<id>/`), no query string | every argument of the body (`9883396`), and four raw-body checks (`9883397`) | Every other check, including `931100` on an address in a value. |
| `api` | `9883398`, `9883399` | `POST` of a question to an AI chat session | `json.content` only (`9883398`); raw-body checks of the whole request (`9883399`) | Every other field of the chat routes. |
| `api` | `9883403` | `POST` of a question to an AI chat session, the `widget_query` object (v4.5.0) | `json.widget_query.search`, `.linked_to`, `.domain` | The model name and every other field of the query and of the message, and a query string argument. |
| `api` | `9883400`, `9883401` | `POST` that creates or attaches an object from a chat answer | every argument of the body (`9883400`), and four raw-body checks (`9883401`) | A request with a query string argument. |
| `api` | `9883390` to `9883392`    | OAuth registration, sign-in and token steps of the MCP server                                               | `redirect_uri`, the first five addresses of `redirect_uris` | Other arguments and paths. A sixth address in `redirect_uris`, or an address in any other field, stays checked. |
| `api` | `9883394`, `9883395`      | `POST` of a file to the upload paths of the API                                                             | content type, content length           | Every other path.                                                                         |
| `api` | `9883402` | Any method on `/api/metrology/builtin-metric-samples/` | the request path | Only check `932260` is off, only for the path. CRS 4.30 reads the path for command names and the word `builtin` in the route name matched. For this rule the arguments keep every check; a write with a token on that path is also covered by `9883380`, as its row says. |
| `responses` | `9883500`, `9883501`      | Responses of the web interface (`GET`, `POST`, `PATCH`) and of the API                                         | the leak checks on the response body     | Everything else.                                                                          |

The password, token and SAML rules remove whole families of checks for one named argument. They differ
from the free text rules on purpose: a password is compared with a hash, a code or a state is looked
up, a SAML response is decoded and its signature checked. None of them is stored or shown as text.

### Add a check id to a rule

The lists of ids are finite. A text that trips an id outside the list answers `403` on that field. To
extend a rule:

1. Read the id in the BunkerWeb log (in the web UI, **Logs** or **Reports**): the line names the rule
   id and the argument, for example `[id "942130"]` on `ARGS:__superform_json`.
2. In the web UI open **Configs**, the config of your service (type `MODSEC_CRS`) whose file name
   matches the rule, as in the table above, find the rule of that route, and add one line with the same shape as its
   neighbours: `ctl:ruleRemoveTargetById=942130;ARGS:__superform_json,\`
3. Save, and repeat the request.

On BunkerWeb 1.6.20, a config that still comes from the template opens at an address with
`modsec-crs`, and Save answers `500`. Replace `modsec-crs` by `modsec_crs` in the address and save
from there. After that save the config belongs to the service and no longer follows updates of the
template.

### Cost of the exceptions

- The text in the covered fields can hold an attack sample, and the application stores it. The
  application shows stored text as text: the rich text, the comments, the policy editor and the public
  trust center rendered stored markup and script samples inert (no script ran, no dialog opened). The
  stored Markdown image is the exception above.
- The seven inline edit paths use a `text/plain` body that holds JSON. The WAF does not parse a
  `text/plain` body, so the text of those seven saves is not inspected. The user preferences
  (`PATCH /fe-api/user-preferences`) also use `text/plain`, but rule `9883111` selects the JSON body
  processor for them, so their values are inspected like any other JSON body (a probe with attack
  text in a preference was refused with a `403`).
- On the routes of the rules `9883101`, `9883110`, `9883140`, `9883141`, `9883381`, `9883397`,
  `9883399`, `9883401` and the documents rules, three or four checks that read the whole request body
  stay off for that route and method, so the text of the body is not read by those checks, whichever
  field holds it.
- The three sign-in token rules (`9883265` to `9883267`) need exactly one `state`, `code` or
  `SAMLResponse` argument: a request with a second argument of the same name keeps every check.
- On the pages and API routes of the `responses` file, the CRS no longer checks the response body for
  leaked errors, SQL messages or source code. Request checks stay on.
- A search that holds a `${jndi:` lookup, or a `../` after a slash, is refused on every list page. A search that starts with `../` is not, and the application reads it as plain text (see the known limits).
- The WAF cannot read inside a SAML response, and the SAML rule only skips the injection checks for a
  value that is base64 text.

## Optional components

### MCP (AI assistants)

The template carries the three paths of the MCP server in the step **Web service - Optional AI
assistants (MCP)**: `/mcp` and `/.well-known/oauth-protected-resource` go to `http://mcp:8001`, and
`/.well-known/oauth-authorization-server` goes to the backend. BunkerWeb strips the `Cookie` header
before it reaches the MCP container (the application cookies never arrive there), hides `Upgrade`,
`Set-Cookie` and `Service-Worker-Allowed` in the responses, and the MCP server sends `Content-Security-Policy:
sandbox` itself. BunkerWeb also adds `Content-Security-Policy: sandbox` and
`X-Content-Type-Options: nosniff` on both MCP paths (`REVERSE_PROXY_HEADERS_CLIENT_4` and `_5`), as the
upstream MCP guide asks, so a compromised MCP server cannot drop them.

- Without the `mcp` container, those two paths answer `502` and nothing else is affected. On 1.6.20
  the web UI cannot clear these template values (a cleared field saves nothing, and raw mode refuses
  it), so leave them.
- With it, start the container as in the upstream Compose file, run memcached next to the backend and
  set `ENABLE_MEMCACHED=True` and `MEMCACHED_LOCATION` (for example `memcached:11211`) on the backend:
  the `mcp` feature flag cannot be turned on without it. Also set `OAUTH_DCR_ENABLED=True` on the
  backend, turn on the `mcp` feature flag (and `mcp_write` for writes) in **Settings**, and give the
  users the right to connect apps (`can_connect_apps`). The loopback return addresses of desktop apps
  (`http://127.0.0.1:<port>/...`) are accepted by rules `9883390` to `9883392`.

### AI chat

The chat stream goes through `/fe-api/chat/`, which the template keeps unbuffered. Enable the chat on
the backend (`ENABLE_CHAT=True`, `QDRANT_URL=http://qdrant:6333`), run Qdrant, create its collection
once (`docker compose exec backend python manage.py init_qdrant`; without it the chat still answers
but its search finds nothing), turn on **Chat mode** in **Settings**, **Feature flags**, and set the
model in **Settings**, **General**, **Chat / AI assistant**. Size the backend memory with room to spare: it loads an
embedding model in each worker, sat at 2.0 to 2.4 GiB after the first questions, a 1.8 GB limit
killed `init_qdrant`, and with a 2.8 GB limit (the highest tested) one worker was killed once and its question
answered `500`. Measure it on your own data. A question with code or queries passes the WAF
(rules `9883398` to `9883401`). On a host without a GPU the model
can take longer than the 100 seconds that the backend allows per request: the request then fails with a
`500` before BunkerWeb's own timeout, and the browser gives up after 120 seconds without data. A local
model address such as `http://localhost:11434` needs `ALLOW_PRIVATE_NETWORK_REQUESTS=True` on the
backend.

## Files

- `template.json`: BunkerWeb template definition with the settings and the guided steps. Each of the five
  CRS exception files has its own step.
- `configs/modsec-crs/ciso-assistant_forms_false_positives.conf`: create and edit forms, inline edits,
  search boxes, the metric name hint, metric values, metric formulas and comments (`9883100` to `9883143`).
- `configs/modsec-crs/ciso-assistant_signin_false_positives.conf`: passwords, single sign-on returns and
  the General settings page (`9883261` to `9883267`).
- `configs/modsec-crs/ciso-assistant_documents_false_positives.conf`: policy documents, library drafts,
  the portal editor, evidence, documents and upload file names (`9883300` to `9883340`).
- `configs/modsec-crs/ciso-assistant_api_false_positives.conf`: REST clients, MCP sign-in, workflow hooks,
  AI chat and the built-in metric samples path (`9883380` to `9883402`).
- `configs/modsec-crs/ciso-assistant_responses_false_positives.conf`: response checks on pages that repeat stored text
  (`9883500`, `9883501`).

All five load before the CRS. The rules do not depend on each other (no variable, no marker), so the
order of the files does not matter and any file can be removed alone.

## Validation

Tested on CISO Assistant Community v4.4.1 and BunkerWeb 1.6.20 (OWASP CRS 4.30, paranoia level 1) in
the split layout (`bunkerweb`, `bunkerweb-scheduler` and `bunkerweb-ui` images, PostgreSQL) with
`SECURITY_MODE=block` and `MODSECURITY_SEC_RULE_ENGINE=On`, on a clean Docker Compose stack with
PostgreSQL, memcached, Keycloak and the MCP container. The service ran the template as imported
(`USE_TEMPLATE`), with the five files delivered by the scheduler.

- `jq . template.json` is valid, and `nginx -t` passes with the five files loaded. The files in the
  BunkerWeb container have the same SHA-256 as the files of this folder.
- The template and the five files import through the web UI of a BunkerWeb whose own service runs the CRS
  in block mode, and a service created from it in easy mode carries the five files. The 1.6.20 import
  checks the steps: a copy with a config in two steps, a config in no step, a config of an unsupported
  type or no step at all is refused, and this template is accepted.
- The upstream Playwright suite of CISO Assistant (37 community files, the enterprise files excluded) ran
  through BunkerWeb with the real limits, in a Playwright 1.65.2 runner container on the VPS next to
  the stack: 32 files pass, and the other five are not answers of a CRS rule except one. The follow-up
  runs listed below (the same files again, patched copies, the WAF off, a plain proxy) ran later from
  Playwright 1.65.2 on the workstation through an SSH tunnel, because the runner image had been removed
  from the VPS by then. Each of the five, with what was run:
  - `open-redirect` stops at the first encoded dot-dot sequence, which the CRS refuses (rules `930100`
    and `930110`). This is a WAF refusal of a dot-dot sequence after a slash (the limit "A search with
    `../`" documents what the search box refuses), and it was not run again without the WAF.
  - `domain-import` waits for a network idle state on its first line and fails at its time limit. A
    copy with that line replaced by a wait for the hydrated page (`body[data-hydrated="true"]`) passes
    (2 of 2 tests) through BunkerWeb with the shipped limits. It was not run with the WAF off or
    with a plain proxy.
  - `backup-restore` fails the same way (300 second limit on the same wait), through BunkerWeb and with
    BunkerWeb replaced by a plain nginx proxy. The patched copy passes through BunkerWeb. It was not run
    with the WAF off.
  - `user-route` fails at its 300 second limit on the same wait, through BunkerWeb, with the WAF off
    and with a plain proxy. The patched copy passes through BunkerWeb with the shipped limits.
  - `user-permissions` passes 138 of 140 cases and fails the same two (a `401` of the application on
    `/fe-api/notifications/unread-count` for the Reader and Approver groups) through BunkerWeb, with the
    WAF off and with a plain proxy.

  No CRS rule fired on any of these runs except the dot-dot sequence of `open-redirect`.
- Scripted flows ran for every module the suite does not cover (create and edit with security text on
  more than 20 modules, comments, metric formulas, library drafts, policies, portal, evidence, document
  and data wizard uploads, exports, backup export, REST calls with a token over 36 model paths and a read
  of every list and detail route, MCP sign-in and tools, sign-in with passwords made of symbols, TOTP, and
  SAML and OpenID Connect through Keycloak). No CRS rule fired on any of them after the exceptions.
- Each exception was probed with the attack text its rule exists for, on the same field and on the
  neighbouring fields, routes, methods and content types: 544 probe rows (252 plus 135 web interface
  and upload, 63 content, 48 API and chat, 46 sign-in), run on 2026-12-11, before rules `9883121`,
  `9883141` to `9883143` and the guards of 2026-12-14 were added. Those were proved by their own
  targeted runs (see the second and third rounds below). Most matched the expectation written before
  the run. The recorded differences:
  - the body of `PATCH /fe-api/user-preferences` is inspected (six rows expected it not to be, the
    attack text was refused with a `403`; see "Cost of the exceptions");
  - a search with `${jndi:` is refused, and so is a search on a route outside
    the list pages;
  - the formula of the live preview passes only for the four function checks, and an attack text in
    it is refused;
  - six content rows were expected to be refused and passed: a line feed (check `921120`) and a
    Windows loop command (`932140`) on the policy document, the portal editor and the framework save,
    and one script tag in the name of a new document next to a file name with a quote. The probes took
    those ids for ones the exception leaves on, but both ids are in the lists of the documents file,
    and the name of a new document is a field of rule `9883333`. They passed because the exceptions
    cover them, as documented;
  - one API row (a list answer with stored leak-style text, rule `9883501`, probed under the number
    `9883500` it had before the rules were renumbered) did not match until the leak text was stored
    (47 of 48, then 48 of 48);
  - four sign-in rows answered `302` or `200` where a `403` was expected: CRS 4.30 no longer flags
    the `~-5` tail of a value outside the covered arguments.
  The text of the excluded fields was also checked in the browser: stored markup and script samples
  show as text on lists, detail pages, the policy editor and the public trust center, and no script
  ran.
- The AI chat rules (`9883398` to `9883401`) were probed on 1.6.20, and the chat streamed 12 questions
  in a real browser (see the second round below). The model was an OpenAI-compatible stub, so that
  run proves the streaming through BunkerWeb and the rules, not the speed or the answers of a real model.
- CRS 4.30 also reads the request path for command names (rule `932260` and thirty other rules of the
  `932xxx` family). The one route of the application that holds such a word is
  `/api/metrology/builtin-metric-samples/`: rule `9883402` covers it.
- Ten invalid form submissions in a minute (`400`) do not ban a user, and ten `404` or a series of `403`
  answers do.

Second round, on 2026-12-14 on BunkerWeb 1.6.20 (split layout, CRS 4.30, `SECURITY_MODE=block`):

- A walkthrough that used only this README, in the web UI easy mode, imported the template through a
  CRS-protected UI, created the service and found the rendered files equal to the repository files.
  The flows that followed (comments, metric values with an observation, computed metrics, policy
  documents, library drafts, portal, backup export, preferences, MCP sign-in) found two refusals of
  normal actions, now covered by rules `9883141` to `9883143`. Rule `9883121` came from a third
  refusal, the name hint of a metric instance.
- Single sign-on in a real browser, through the template, against Keycloak 26.3.0 on a port other than
  443: 5 SAML and 5 OpenID Connect sign-ins, each with a new random 28-character password made of
  symbols, followed by a sign-out. No `403`, `429`, `444` or ban in those windows.
- The AI chat, against an OpenAI-compatible stub (not a real model), answered 12 questions of 150 to
  4,600 characters with shell, SQL, script, `${jndi:`, traversal and metadata text: 12 of 12
  `200 text/event-stream`, 389 to 511 chunks over about 31 seconds each, no response rule fired. The
  stub proves how a streamed answer crosses BunkerWeb. How fast a real model answers on your host is
  not tested here (see the known limits).
- A 16.8 MB backup restored through the UI in real Chrome (`200`, the data came back). Five, ten and
  twenty tabs of one browser, reloaded three times, got no `429` (601 requests per round at five tabs, 1,168 at
  ten, 2,336 at twenty).
- The upstream end-to-end failures listed above were run again as the list there says: with the WAF off
  (`user-permissions`, `user-route`) and with a plain nginx proxy in place of BunkerWeb
  (`user-permissions`, `user-route`, `backup-restore`). They failed the same way each time, so those
  three are not template answers. `domain-import` was not run without BunkerWeb, and `open-redirect`
  is a WAF refusal.

Third round, on 2026-12-14 on BunkerWeb 1.6.20 (split layout, CRS 4.30, `SECURITY_MODE=block`), after the
rules `9883312`, `9883380`, `9883381` and the three sign-in token rules were narrowed. Each was run red
(old template) and green (the new one, imported through the CRS-protected web UI, service created in easy
mode, rendered files equal to the repository files):

- Framework save of the library editor (`9883312`): a real save in the browser with shell, SQL and script
  text in a requirement answered `200`. The same request with one extra query argument, with a second
  `framework_urn`, or with a `text/plain` body answered `403` (check ids `930120`, `932160`, `941100`,
  `941110`, `941160`, `941390`, `942100`; `920420` for the content type). Before the change the extra argument
  was not refused by the WAF.
- REST writes (`9883380`): `POST /api/applied-controls/` with security text still passes the WAF, and so does
  a write of a workflow object under `/api/workflows/workflows/`. A workflow hook `POST` with attack text on
  the full path (secret segment present) passes through `9883396` (`201`); the same text on
  `/api/workflows/hooks/<id>/` or `/api/workflows/hooks/<id>/<node>/` without the secret segment is now
  refused (`403`, same check ids). Before the change those two paths answered `404` from the application.
- Sign-in tokens: a duplicate `state`, `code` or `SAMLResponse` argument holding attack text is refused
  (`403`, `930120`, `932160`, `942100`); a single safe value still reaches the application (`302`).
- The two probe runs counted as `403` also include the answers of the bad behavior ban after ten refusals in
  a minute; those rows were repeated after lifting the ban, paced at one request every 16 seconds.

Fourth round, on 2026-12-21 on BunkerWeb 1.6.20 (split layout, CRS 4.30, `SECURITY_MODE=block`) with CISO
Assistant Community v4.5.0. The template was imported through the CRS-protected web UI, the service was
created in easy mode, and the SHA-256 of the files of this folder was recorded before each round. The five
files in the BunkerWeb container, with the template loaded as a plugin from the CISO Assistant Compose files,
have the same SHA-256 as this folder. This round covered what changed between v4.4.1 and v4.5.0, with
scripted browser requests (the page's own `fetch` calls) that carried shell, SQL, script, `${jndi:` and path
text. It did not run the upstream Playwright suite on v4.5.0, so the file list of the first round above is
still the v4.4.1 one.

- On v4.5.0 the template needed four changes. Before each one the log named the checks (`403`), and after
  it the same request answered `200` (or the application's own answer) on a service created from the new import:
  - the portal page save (`?/save`, now multipart) and the rename (`?/updateMeta`, now multipart): rules
    `9883320` and `9883321` match both forms (v4.4.1 `?/saveContent`, `application/x-www-form-urlencoded`,
    still matches);
  - the lists of terms (`/terminologies/<list>`, create and rename): rules `9883122` and `9883123`;
  - the export window of the statement of applicability (six texts in the query string): rule `9883124`;
  - the widget query of the AI chat: rule `9883403`.
- Each new rule was also probed with attack text in the neighbouring places: another field of the same
  request, the colour of a new term, the `id`, the `delete` and `reorder` actions, a query string argument, the model
  name and the status of a widget query, and the same field on another route. All of them answered `403`.
  Stored names with script, SQL and `${jndi:` text show as text on the list page and no script ran.
- Not covered by a change: the portal documents page (`upload`, `publish`, `sync`, `setAccess`) passes
  with plain titles and versions. A command or a query in the title of a document typed in the portal
  page's own upload box, or in the title or version of a published document, answers `403` (see the
  known limits). The Word report of a quick form, the file route of the portal documents and the trust
  center links `/trust/access/<token>` and `/public/access/<token>` were requested without a record behind
  them: the WAF raised no check (`404` from the application on 100 random tokens per path), but the
  content of a real report, document or personal link was not read.
- `REVERSE_PROXY_HEADERS_CLIENT_4` and `_5` were added and proved on the UI-imported template: the two MCP
  paths answer with `Content-Security-Policy: sandbox` and `X-Content-Type-Options: nosniff` twice each
  (the MCP server and BunkerWeb), the other paths of the application carry neither `sandbox` nor a doubled header.
- MCP sign-in (dynamic client registration, consent, token) and calls of `get_security_advisories`
  (security text in the search), `create_security_advisory` and `record_metric_value` passed on v4.5.0
  through rules `9883380` and `9883381`.
- Single sign-on against Keycloak 26.3.0: SAML and OpenID Connect sign-in pass (rules `9883262` to
  `9883267` still match what the application posts). The new **Redirect to the identity provider
  automatically** option sends `/login?next=...` to the provider and leaves a plain `/login` on the form.
  The new SAML option **Use the NameID as the email address whatever its format** makes a provider that
  sends the e-mail address in a name ID of the `username` format work (Keycloak default); with the box clear
  the sign-in ended on the login page and the backend logged `User does not exist`.
- The backend sends `Cross-Origin-Opener-Policy: unsafe-none` on the pages under `/api/identity/o/`,
  `/api/iam/sso/`, `/api/accounts/oidc/` and `/api/accounts/saml/`, and BunkerWeb passes it to the browser
  unchanged; every other page keeps `same-origin`.
- The web interface never calls the `_allauth` password and account paths that the application answers with
  `404`; sign-in calls `/api/_allauth/app/v1/auth/login` only.
- The AI chat was not run with a model. The widget query rule was proved on the request side only
  (the application answered `400 Unknown model` to the probe model name, which is after the WAF).

## Known limits

Each of these was measured. A row marked "kept on purpose" is a check left active: the request is
refused by the WAF and the text above says how to work around it.

| Case | What happens | Why, and what to do |
| ---- | ------------ | ------------------- |
| A search with a JNDI lookup (`${jndi:`), or with `../` after a slash (`a/../etc`, `/../etc`, `see ../../etc/hosts`) | `403` | Kept on purpose: the checks of the whole address stay on, and so does the log4shell check. A search that starts with the dots (`../etc`, `..%2Fetc`, `%2e%2e%2fetc`, `..\etc`) or ends with them (`etc/..`) is not refused: the application matches it as text against its records and answers `200` with an empty list. Search for the words around a path. |
| A NUL byte in a form field, a comment or a metric field | `403` | Kept on purpose (rule `920270`). The rules for REST clients, hooks, the AI chat, policy documents, library drafts, the portal and evidence create and edit also remove `920270` on their fields (see the lists above). |
| An attack in the query string of a save | `403` | Kept on purpose. A query string argument switches the REST exceptions off for that request, so call the API without one. The framework save of the library editor needs exactly one query argument in total (`framework_urn`), a JSON body and the JSON content type; any other query argument keeps every check. |
| A raw CSV upload with the form content type | `403` | `curl --data-binary` sends `application/x-www-form-urlencoded`, which the CRS parses as arguments. Send `Content-Type: application/octet-stream`. |
| An address with an IP in a link field (for example a metadata address) | `403` | Kept on purpose: rule `931100` is not removed from the model fields. |
| A cloud metadata address written with non-ASCII digits in an LLM address field of the General settings | accepted for fullwidth digits, fullwidth dots and Arabic-Indic digits; `403` for the ideographic full stop and circled digits | CRS 4.30 does not match the accepted forms. Rule `9883261` keeps `934110` on for the others, as long as the form still holds the default `http://localhost:11434`. With the chat on, the backend fetches `<API base URL>/models`; it cannot request the non-ASCII forms (the HTTP client refuses them as invalid host names), but it does request `127.1` and private addresses, which the WAF accepts. |
| A system prompt or model name with a command, a query, a script tag or `../` in Settings, General | `403` | Kept on purpose: only check `934110` is off on that page. Write the prompt in words, or add the ids the log shows (see "Add a check id to a rule"). |
| A command or a query in the title of a document typed in the portal page's own upload box, or in the title or the version of a published portal document | `403` | Kept on purpose: those fields are not in any exception. Plain titles, colons, parentheses and quotes pass. Give the document a title in words. |
| Evidence above 50,000,000 bytes | `413` from the frontend | `BODY_SIZE_LIMIT` (see Settings). |
| Restore above 55 MB | `413` | Raise `MAX_CLIENT_SIZE` and `BODY_SIZE_LIMIT` together and give the backend more memory (the 60 MB test file restored with 3 GB). |
| Export of a populated instance | `500` | The backend ran out of memory: the export failed at a 1.6 GB limit, and again at 3 GB with 12 libraries and 6 audits loaded (the container was killed); the same button on a 16.8 MB dataset worked at 3 GB. Not the WAF. Memory needs grow with the data, so 3 GB is not a minimum or a promise: size the limit for your own export, and for restore as well. |
| Restore of a backup that takes more than 100 seconds | `500` | The backend's gunicorn timeout, not the WAF: a restore of a 16.6 MB backup took 75 seconds and passed, an 18.8 MB one was cut at 102 seconds on a busy host. Restore on a quiet host or raise the gunicorn timeout of the backend. |
| A library of 18,000 requirements | `500` after 100 seconds | The backend's gunicorn timeout, not the WAF. |
| A YAML library with an HTML tag in a description | refused by the backend | The backend checks the file type of the upload. |
| An AI chat answer on a host without a GPU | `500` after 100 seconds | The backend's gunicorn timeout. A turn needs a faster model. |
| Public trust center readers | `429`, then a ban | A reader who gets ten `404` answers in a minute (for example from a link to an unpublished snapshot) is banned for a day, as every client is. |
| A chat answer or a record with an image whose address does not exist | `404` on every view, then a ban | The browser requests the image. Ten `404` in a minute ban the reader for a day, and a reload requests it again. An answer that quotes `<img src=x onerror=...>` outside a code span did it in 3 seconds. Ask the model to put code in code spans, or remove `404` from **Bad behavior status codes** if your users write such text. |
| Attestation PDF export, with a slow client | `502` for a few seconds | The CISO Assistant frontend can crash while it streams the PDF (an assertion in its HTTP client, reproduced without BunkerWeb with a slow reader). Keep `restart: always` on the frontend and retry. |
| The seven inline edit routes | body not inspected | A plain text body is not parsed by the WAF (see above). The user preferences are not in this row: their body is parsed as JSON and inspected. |

Not tested: the Enterprise edition, service accounts, SCIM and `idp_groups` (Enterprise only), the Kafka
dispatcher and the n8n node, SAML sign-in on port 443 (it ran on a non-443 port), OpenID Connect single
logout, a SAML metadata file upload (v4.4.1 has none), user and group administration with the upstream
test (its fixture opens a page that the first version of the response rule blanked), the public trust
center documents and snapshot pages, and the integrations webhook with a real provider.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

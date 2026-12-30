<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/netbird.svg" alt="NetBird logo" width="96" height="96" />
</p>

<h1 align="center">NetBird</h1>

<p align="center">Self-hosted template with gRPC and websocket routing</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/NetBird-0.86.0-248651?labelColor=1d6f93&style=flat" alt="NetBird 0.86.0" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a>
</p>

Put a self-hosted [NetBird](https://netbird.io/) behind BunkerWeb. ModSecurity and OWASP CRS
inspect HTTP traffic to the dashboard, API, embedded identity provider, and relay and websocket
endpoints. Dedicated gRPC routes connect peers and NetBird’s built-in reverse proxy to the
combined server. The template includes long-lived timeouts, the relay’s `X-Real-Port` header,
limits sized for many peers behind one address, and CRS exceptions for sign-in, passwords, object
names, addresses and posture-check paths.

## At a glance

| Fact        | Value                                         |
| ----------- | --------------------------------------------- |
| Template id | `netbird`                                     |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, NetBird 0.86.0 |
| Requires    | `BunkerWeb >= 1.6.9~rc1`                      |
| Configs     | 2 (modsec-crs, server-http)                   |
| Rule ids    | `9862000` to `9862999`                        |
| Upstream    | `http://netbird-server`                       |

## Prerequisites

- BunkerWeb `>= 1.6.9~rc1` (gRPC proxy settings used by this template were
  introduced in that release line).
- A reachable `netbird-server` upstream: NetBird's combined server (`netbirdio/netbird-server`,
  tested with 0.86.0). It serves the REST API, gRPC (Management, Signal and Proxy), the relay and
  the embedded identity provider (`/oauth2/`) on one HTTP port, 80 here. Older multi-container
  setups (separate management, signal, relay and coturn containers) are not covered by these
  routes. An external provider such as Keycloak works when it is added in NetBird's **Identity
  Providers** settings. Replacing the embedded provider is not covered.
- A reachable `netbird-dashboard` upstream (`netbirdio/dashboard`, tested with 2.104.0) for the
  fallback `/` route.
- In NetBird's own configuration, `exposedAddress`, `auth.issuer`, the dashboard redirect URIs and
  the dashboard's API endpoints use the public HTTPS address that BunkerWeb serves.
- STUN does not go through BunkerWeb, because it is UDP: publish the STUN port of the NetBird host
  (`stunPorts`, 3478 by default) on the public address. Relaying over QUIC (UDP) is not proxied
  either: peers use the websocket relay through `/relay`.
- Access to the BunkerWeb web UI.

## Install

1. **Import the template** using the [installation guide](../../README.md#install). In the web UI,
   upload both custom configs when prompted. For a managed installation, let the scheduler install
   the template plugin before applying `USE_TEMPLATE=netbird`. If both were set on first startup,
   reapply the service after plugin installation. On 1.6.18, restarting the scheduler then loaded
   all three gRPC locations.
2. **Create the service.** Select `Netbird` in the Easy mode **Templates** dropdown.
3. **Set the domain and TLS** in step 1. Replace the example hostname and choose a certificate
   trusted by your peers, proxy and management server.
4. **Confirm the upstreams.** Step 2 holds `/relay`. Step 3 holds, in order, `/ws-proxy/`, `/api/`,
   `/oauth2/` and the dashboard `/`. Step 4 holds gRPC Signal, gRPC Management and gRPC Proxy. The gRPC
   Proxy upstream is **netbird-server**, even when the built-in proxy runs on another machine.
5. **Save the service** and check dashboard sign-in, peer registration and relay connectivity.

**Upgrading an existing service.** In the UI, update the installed template and upload the new
`modsec-crs/netbird_false_positives.conf` (and `server-http/netbird_idle.conf` if asked). For a managed
plugin, replace the bundle in place, reload the plugin and reapply the service once the scheduler has
loaded the updated template. In the service editor, check that the gRPC Proxy host in step 4 matches
your Management host, especially if you use custom names or ports. Step 4 should show
`/management.ProxyService/`, keepalive `on`, both gRPC timeouts at `1d`, and the `netbird_idle` config.
The update sets more fields than before, `SECURITY_MODE` and the ban time among them, and the template's
values win over your global settings. If you changed one of them globally, set it on this service after
the upgrade.

The snippet allows up to one day between request body reads on this entire virtual host,
including the dashboard and API. Keep connection limits appropriate for clients that send a
partial body and then stall. If you previously raised the global
`CLIENT_BODY_TIMEOUT` solely for NetBird, restore its previous value after the snippet takes
effect and an idle peer stays connected. Check other services that may rely on the global value.
On BunkerWeb 1.6.20, leave `CLIENT_BODY_TIMEOUT` of this service at the global value. A different
value renders the directive a second time in the same server block as the snippet, and nginx
rejects the whole configuration with `"client_body_timeout" directive is duplicate`. The web UI
still saves the value. BunkerWeb keeps running the previous configuration, and no other change,
for any service, is applied until you set the value back to the global one.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use NetBird as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

- Keep `REVERSE_PROXY_WS=yes` and `REVERSE_PROXY_WS_1=yes` for relay and websocket routes. The
  second one is a plain text box in easy mode: keep `yes`.
- Use `REVERSE_PROXY_HEADERS` to pass custom headers like `X-Real-Port` to upstreams (the relay needs to know the client's original port / address).
- If you run NetBird on non-default ports, update both HTTP and gRPC upstream
  hosts together.
- `LIMIT_REQ_RATE` (`15r/s`) counts requests per client address and per URL. It applies to the
  dashboard, the API and sign-in. `LIMIT_REQ_URL_1` and `LIMIT_REQ_RATE_1` (`1000r/s`) replace it
  on the three gRPC services and `/relay`, where all peers behind one public address share one
  count. In testing, 40 peers behind one address that reconnected after a NetBird restart sent up
  to 55 `ManagementService/GetServerKey` and 160 `SignalExchange/Send` calls in one second. At
  `15r/s` the Bad behavior plugin banned that address (`403` for every peer behind it, 24 hours
  by default). `Send` calls grow with the number of peers in the account. Cost: one address can
  send up to 1000 requests per second to each of these URLs.
- `LIMIT_REQ_URL_2` and `LIMIT_REQ_RATE_2` (`12r/m`) limit the sign-in pages of the embedded
  identity provider, because NetBird has no limit of its own on password and TOTP attempts.
  Opening and submitting a page both count, so about six people behind one address can sign in
  within the same minute, and the next ones get `429` until requests are a minute old.
- `BAD_BEHAVIOR_STATUS_CODES` leaves `400` and `429` out, and `BAD_BEHAVIOR_THRESHOLD` is `50`
  instead of `10`, because normal use of NetBird behind one public address produces these
  answers:
  - `400`: NGINX logs the open `/management.ManagementService/Job` stream that way when a peer
    disconnects, even with `netbird down`. A BunkerWeb reload ends the streams of all peers at
    once.
  - `404`: every dashboard sign-in gets one on `/nb-auth` from the dashboard itself.
  - `403`: NetBird answers six to a user who signs in while waiting for approval.
  - `429`: peers retry at once when they reach a limit, which kept the address banned in testing.

  Cost: malformed requests and requests over a limit no longer count towards a ban, although the
  limits still apply, and a scanner gets 50 refused requests within a minute instead of 10.

- `LIMIT_CONN_MAX_HTTP1` (`100`) and `LIMIT_CONN_MAX_HTTP2` (`400`) count connections and streams
  held by one client address. A connected peer holds one HTTP/1 connection (the websocket on
  `/relay`) and three HTTP/2 streams (two to Management, one to Signal), so these values leave
  room for about 100 idle peers behind one public address, plus the dashboard. Past the limit,
  peers get `429` and retry. For a larger site, raise both and keep three HTTP/2 streams for each
  HTTP/1 connection.
- If **Lazy connections** is off in the NetBird client settings, every peer contacts all the
  others at once and the burst can exceed `LIMIT_CONN_MAX_HTTP2`. In testing, 20 peers behind one
  address got 2,300 `429` answers and still connected to all 25 others within seven seconds. With
  `2000` they got none.
- `CONTENT_SECURITY_POLICY` leaves `form-action` out. BunkerWeb's default has
  `form-action 'self'`, and Chromium applies it to every redirect that follows a submitted form.
  NetBird's sign-in form ends on another origin for the NetBird client
  (`http://localhost:53000/`, or the addresses set in `cliRedirectURIs`), for an exposed service
  protected by SSO (the service's own hostname), and for a device code when an external identity
  provider is the only sign-in method. The default stops all three. The identity provider only
  redirects to the addresses registered for its clients. The dashboard sends its own policy,
  `form-action 'self'` included, and BunkerWeb keeps it.
- The gRPC routes (Management, Signal and Proxy) run without ModSecurity: BunkerWeb turns it off on gRPC
  locations because it cannot inspect gRPC traffic reliably. The CRS covers the dashboard, the
  REST API, `/oauth2/` and the relay paths.
- To turn off one of the CRS exceptions, open the **Security - ModSecurity** step of the service (or **Configs**,
  then the `netbird_false_positives` config) and delete the rule block that contains `ctl:`. Keep the rules
  that only set a `tx` variable, such as `9862204`: other exceptions read them.

## Using NetBird’s built-in proxy on a separate host

Point the management hostname (for example, `netbird.example.com`) at BunkerWeb. Point the
development-service wildcard (for example, `*.apps.example.com`) at the NetBird proxy. For
TLS-ALPN-01, TCP 443 on those service names must reach the proxy, which obtains and serves their
certificates. Persist its certificate directory across container recreation. Visitors reach the
exposed app through the proxy and peer tunnel. BunkerWeb inspects HTTP traffic sent to its own
hostnames. [NetBird reverse proxy setup](https://docs.netbird.io/selfhosted/external-reverse-proxy)

- In the combined server configuration, set `server.reverseProxy.trustedPeers` and
  `server.reverseProxy.trustedHTTPProxies` to BunkerWeb’s stable source address as seen by
  management (a `/32` for one IPv4 address). This controls which hop may supply forwarded client
  addresses. [NetBird upgrade guide](https://docs.netbird.io/selfhosted/maintenance/upgrade)
- Enable **Peer Expose** in **Settings → Clients** and select a group containing the publishing
  peer. NetBird rejects an empty publisher-group list. To restrict visitors to an existing SSO
  group named `engineering`, run `netbird expose 8080 --with-user-groups engineering`. Bare
  `netbird expose 8080` makes the HTTP service public. Ctrl+C removes the mapping. PIN, password
  and SSO flags apply to HTTP/HTTPS services. The proxy needs a server-wide token, from
  `netbird-server admin token create`: with a token created for one account, the command answers
  `no cluster domains available`. [NetBird CLI
  exposure](https://docs.netbird.io/manage/reverse-proxy/expose-from-cli)
- With private PKI, management must trust the certificate on its public issuer URL. If PIN works
  but SSO returns `502`, check the management log for certificate verification errors. When
  restricting the admin API, keep the exact `/api/reverse-proxy/callback` path reachable by
  visitors using SSO.
- Each logged request can generate a management RPC from the proxy’s egress address.
  `LIMIT_REQ_RATE_1` covers these calls. If BunkerWeb logs `429` on
  `/management.ProxyService/SendAccessLog`, raise it above the peak number of log calls per second
  from that address, then lift the ban in **Bans** if there is one.
- In jusec’s deployment, a missing gRPC route sent proxy requests to the dashboard fallback.
  ModSecurity flagged `application/grpc` (rule `920420`) and recorded the Authorization header
  in its audit log. Check the gRPC location and upstream if this happens. Rotate any exposed token and
  check retained container logs and forwarded copies. BunkerWeb 1.6.18's libModSecurity lacks
  field-level header sanitising. For operators who only need transaction metadata, Native audit
  parts `AZ` omit headers, bodies and detailed rule messages across the service.

### Optional MCP discovery

If MCP is enabled in management, `/api/mcp` and its nested discovery document already use the
API route. For clients that require discovery at the root, add three HTTP reverse proxy entries
pointing to the same upstream as `/api/`. Use these exact NGINX location values:

- `= /.well-known/oauth-protected-resource/api/mcp`
- `= /.well-known/oauth-authorization-server/api/mcp/auth`
- `= /.well-known/openid-configuration/api/mcp/auth`

Each should return JSON naming the public HTTPS origin. Exact locations leave the ACME challenge
path available for certificate issuance.
[NetBird MCP setup](https://docs.netbird.io/selfhosted/maintenance/mcp-server)

## Files

- `template.json` - Template definition with guided steps for TLS, proxy, and
  gRPC settings.
- `configs/server-http/netbird_idle.conf` - service-scoped request body timeout for idle gRPC streams.
- `configs/modsec-crs/netbird_false_positives.conf` - CRS exceptions for NetBird:
  - **Sign-in addresses** (`9862100` to `9862102`). Rules `931100` and `934110` (a URL with an IP
    address or `localhost`) are off for `/oauth2/auth`, `/oauth2/callback`, `/oauth2/logout` and
    the paths below them, for `POST /oauth2/token`, and for the MCP `register`, `authorize` and
    `token` endpoints.
  - **Proxy cluster address** (`9862103`). `DELETE /api/reverse-proxies/clusters/<address>` skips
    rule `920440`, which reads `.com` as a file extension.
  - **Passwords and secrets** (`9862110`, `9862111`). The CRS skips the password of the sign-in
    form and six named JSON fields (`password`, `old_password`, `new_password`, `client_secret`,
    `api_key` and `auth.password_auth.password`) on the routes that save them. JSON requests with
    500 arguments or more get no exception.
  - **Names, descriptions and addresses** (`9862200` to `9862204`). `SSH to prod servers`,
    `wget mirror`, `Delete old peers; update DNS`, `web.config.example` or `http://10.0.0.5` pass
    in any field and any list entry of `GET`, `POST` and `PUT` requests to the REST API, MCP and
    three dashboard search pages.
    Rules `930120`, `931100`, `932120`, `932250` and `932260` skip the arguments while none holds a
    pipe, backtick, dollar sign, angle bracket or line break. Rules `932370`, `942100` and `942350`
    need the arguments to be free of quotes, round brackets, equals signs and asterisks as well. The
    brackets of the Windows folders `Program Files (x86)` and `Program Files (Arm)` do not count.
    Password, secret, API key and service header values do not count in either condition, nor does
    a well-formed PEM certificate. Cookies and headers stay inspected.
  - **Posture-check paths** (`9862210` to `9862212`). `/usr/bin/python3` or
    `C:\Windows\System32\cmd.exe` pass for any number of processes, while every path is free of
    semicolons and double quotes, no other argument names a path such as `/etc/shadow` or
    `/bin/sh`, and no argument holds a pipe, backtick, dollar sign, angle bracket or line break.
    Rule `932160` then skips all arguments of the request.
  - **AI limits** (`9862220`). Rule `942220` is off for budget rules and AI policies, where a cap
    can be `2147483648`.
  - **IPv6 addresses** (`9862230`, `9862231`). Rule `932130` skips the issuer, or the upstream
    address, when that field is sent once and is a plain URL such as `https://[fd00::10]:8443/dex`.
    Global, private, link-local and loopback (`::1`) addresses pass. IPv4-mapped addresses
    (`::ffff:`) stay blocked, in any spelling.
  - **Access log search** (`9862240`). Searching the proxy and AI access logs for `/.env` or
    `/etc/passwd` skips the system file rules `930120` and `930130` and the command rule `932160`
    on `search` and `path`. Commands such as `; cat /etc/passwd` or `| nc -e /bin/sh` therefore
    pass in those two parameters.

Text that is an attack string stays refused in a name or description, for example `eval(1)`,
`$(prod)`, `../share`, `; wget` or `javascript:`. Rename the object if BunkerWeb answers `403`.

## Validation

- BunkerWeb 1.6.18, NetBird 0.84.1 and Dashboard 2.100.0: verified managed template import,
  proxy registration, idle peer connectivity, CLI PIN and group SSO, and service removal after
  Ctrl+C. A signed-in nonmember received `403`. The app ran behind a peer on a private test network.
- BunkerWeb 1.6.20, NetBird 0.86.0 and Dashboard 2.104.0, in Chromium, with 40 peers behind one
  address, a routing peer and two single peers:
  - first setup, every REST endpoint, all dashboard pages, and their creation forms
    filled in and sent;
  - sign-in with a password, TOTP, a device code, MCP and Keycloak, with user approval and
    rejection;
  - traffic between peers, direct and through `/relay` (300 MB, and a connection idle for 15
    minutes), a private subnet, an exit node, DNS zones and country posture checks;
  - exposed services (public, PIN, password, SSO, secret header, websocket and TCP),
    `netbird expose`, SSH and RDP from the browser, and a streamed answer through the AI gateway;
  - a BunkerWeb reload and restart, a NetBird restart, a two-minute network cut and a client
    update: all 40 peers came back each time without a ban;
  - import of the template through the web UI, then the service in Easy mode.
- Not covered: more than 40 peers, the desktop and mobile apps, a VNC session
  past the approval prompt on the peer, and NetBird used with an external identity provider only,
  without the embedded one.
- With a 14-second pause in the request body, the NetBird host reached its upstream. A second
  virtual host using the default timeout logged `408`.
- Earlier coverage on BunkerWeb 1.6.17, NetBird 0.83.1 and Dashboard 2.98.0 included the
  Easy mode wizard, two peers and the service-specific CRS exclusions.
- Test `/relay`, `/ws-proxy/`, `/api/`, `/oauth2/`, and dashboard `/` through
  BunkerWeb to confirm routing and timeout behavior.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

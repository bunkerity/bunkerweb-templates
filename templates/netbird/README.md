<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/netbird.svg" alt="NetBird logo" width="96" height="96" />
</p>

<h1 align="center">NetBird</h1>

<p align="center">Self-hosted template with gRPC and websocket routing</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.18-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.18" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/NetBird-0.84.1-248651?labelColor=1d6f93&style=flat" alt="NetBird 0.84.1" />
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
and CRS exceptions for sign-in, dashboard object names and posture-check paths.

## At a glance

| Fact        | Value                                         |
| ----------- | --------------------------------------------- |
| Template id | `netbird`                                     |
| Tested with | BunkerWeb 1.6.18, OWASP CRS 4, NetBird 0.84.1 |
| Requires    | `BunkerWeb >= 1.6.9~rc1`                      |
| Configs     | 2 (modsec-crs, server-http)                   |
| Rule ids    | `9862000` to `9862999`                        |
| Upstream    | `http://netbird-server`                       |

## Prerequisites

- BunkerWeb `>= 1.6.9~rc1` (gRPC proxy settings used by this template were
  introduced in that release line).
- A reachable `netbird-server` upstream: NetBird's combined server (`netbirdio/netbird-server`,
  tested with 0.84.1). It serves the REST API, gRPC (Management, Signal and Proxy), the relay and the
  embedded identity provider (`/oauth2/`) on one HTTP port, 80 here. Older multi-container setups
  (separate management, signal, relay and coturn containers) and external identity providers are
  not covered by these routes.
- A reachable `netbird-dashboard` upstream (`netbirdio/dashboard`, tested with 2.100.0) for the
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
4. **Confirm the upstreams** in step 2. The unlabeled boxes are, in order, `/relay`, `/ws-proxy/`,
   `/api/`, `/oauth2/`, gRPC Signal, gRPC Management, gRPC Proxy and dashboard `/`. The gRPC
   Proxy upstream is **netbird-server**, even when the built-in proxy runs on another machine.
5. **Save the service** and check dashboard sign-in, peer registration and relay connectivity.

**Upgrading an existing service.** In the UI, update the installed template and upload the new
`server-http/netbird_idle.conf` when prompted. For a managed plugin, replace the bundle in place,
reload the plugin and reapply the service once the scheduler has loaded the updated template.
In the service editor, check that the gRPC Proxy host in step 2 matches your Management host,
especially if you use custom names or ports. Step 4 should show `/management.ProxyService/`,
keepalive `on`, both gRPC timeouts at `1d`, and the `netbird_idle` config.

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

## Settings

- Keep `REVERSE_PROXY_WS=yes` and `REVERSE_PROXY_WS_1=yes` for relay and websocket routes. The
  second one is a plain text box in easy mode: keep `yes`.
- Use `REVERSE_PROXY_HEADERS` to pass custom headers like `X-Real-Port` to upstreams (the relay needs to know the client's original port / address).
- If you run NetBird on non-default ports, update both HTTP and gRPC upstream
  hosts together.
- `LIMIT_REQ_RATE` (`15r/s`) counts requests per client address and per URL. A peer that
  (re)connects sends about eight gRPC requests in a few seconds, three of them to
  `/management.ManagementService/GetServerKey`. Peers behind one public address that reconnect
  together (a NetBird restart, a network blip) multiply that: in testing, 8 peers at once got
  `429` answers, and 12 peers at once got the address banned by the Bad behavior plugin (`403` for
  every peer behind it, 24 hours by default). Set `LIMIT_REQ_RATE` to at least three times the
  number of peers behind one address, for example `60r/s` for 20 peers. Lift a ban in **Bans**.
- Lower `LIMIT_CONN_MAX_HTTP*` only after confirming your expected number of peers and API clients.
- The gRPC routes (Management, Signal and Proxy) run without ModSecurity: BunkerWeb turns it off on gRPC
  locations because it cannot inspect gRPC traffic reliably. The CRS covers the dashboard, the
  REST API, `/oauth2/` and the relay paths.
- To turn off one of the CRS exceptions, open step 5 of the service (or **Configs**, then the
  `netbird_false_positives` config) and delete its rule block.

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
  peer. NetBird 0.84.1 rejects an empty publisher-group list. To restrict visitors to an existing
  SSO group named `engineering`, run `netbird expose 8080 --with-user-groups engineering`.
  Bare `netbird expose 8080` makes the HTTP service public. Ctrl+C removes the mapping.
  PIN, password and SSO flags apply to HTTP/HTTPS services.
  [NetBird CLI exposure](https://docs.netbird.io/manage/reverse-proxy/expose-from-cli)
- With private PKI, management must trust the certificate on its public issuer URL. If PIN works
  but SSO returns `502`, check the management log for certificate verification errors. When
  restricting the admin API, keep the exact `/api/reverse-proxy/callback` path reachable by
  visitors using SSO.
- Each logged request can generate a management RPC from the proxy’s egress address. If
  BunkerWeb logs `429` on `/management.ProxyService/SendAccessLog`, add a paired
  `LIMIT_REQ_URL_1` and `LIMIT_REQ_RATE_1` on the NetBird service (use a free matching suffix).
  Set the URL to `^/management[.]ProxyService/SendAccessLog$` and size the rate from the peak
  log calls per second from that address. This keeps the existing limit on sibling methods.
  If Bad Behavior has already banned the address, lift the ban in **Bans** after tuning.
  A service-wide `WHITELIST_IP` grants broader trust to traffic sharing that source address.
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
  - **OAuth2 sign-in.** NetBird's embedded identity provider (Dex) serves `/oauth2/`. The file
    removes `931100` and `934110` (a redirect URI that holds an IP address or a URL) for `GET` and
    `POST` on `/oauth2/auth` and the connector paths below it (`/oauth2/auth/<connector>`,
    `/oauth2/auth/<connector>/login`), and for `POST /oauth2/token`. Other methods, names that only
    start the same way (`/oauth2/authx`, `/oauth2/tokens`) and the other `/oauth2/` paths stay
    under the full CRS. Both rules are removed for the whole request on those paths, so they do
    not check the other arguments of those requests either.
  - **Names typed in the dashboard.** A group, policy, setup key, network, DNS zone or device
    called `SSH to prod servers` or `wget mirror` looks like a shell command to rules `932250` and
    `932260`. They skip the `name`, `description` and `network_id` fields (and the first four
    rules of a policy) on `POST` and `PUT` under `/api/groups`, `/api/policies`,
    `/api/setup-keys`, `/api/networks`, `/api/posture-checks`, `/api/routes`, `/api/dns`,
    `/api/peers` and `/api/users`, and only while every one of those fields has no pipe, semicolon,
    backtick, dollar sign, angle bracket, backslash or line break.
  - **Posture-check paths.** Rule `930120` skips the Windows path of the first ten processes on
    `POST` and `PUT` under `/api/posture-checks`, while each path holds only letters, digits,
    spaces, dots, dashes, underscores, slashes, backslashes, colons and brackets.

## Validation

- BunkerWeb 1.6.18, NetBird 0.84.1 and Dashboard 2.100.0: verified managed template import,
  proxy registration, idle peer connectivity, CLI PIN and group SSO, and service removal after
  Ctrl+C. A signed-in nonmember received `403`. The app ran behind a peer on a private test network.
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

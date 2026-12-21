<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/redmine.svg" alt="Redmine logo" width="96" height="96" />
</p>

<h1 align="center">Redmine</h1>

<p align="center">Issue tracking and wiki template with browser and REST API uploads</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/Redmine-7.0.4-248651?labelColor=1d6f93&style=flat" alt="Redmine 7.0.4" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a>
</p>

Serve [Redmine](https://www.redmine.org/) at the root of a dedicated hostname. The template
lets the browser and REST clients upload attachments while keeping the usual CRS checks on
issue descriptions, comments and wiki text.

## At a glance

| Fact        | Value                                     |
| ----------- | ----------------------------------------- |
| Template id | `redmine`                                 |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, Redmine 7.0.4 |
| Configs     | 1 (modsec-crs)                            |
| Rule ids    | `9885000` to `9885999`                    |
| Upstream    | `http://redmine:3000`                     |

## Prerequisites

- A running Redmine server reachable from BunkerWeb. With the
  [official Docker image](https://hub.docker.com/_/redmine), put both containers on a shared
  network and keep port 3000 private. Publishing it would let clients bypass BunkerWeb.
- A hostname such as `redmine.example.com` pointing to BunkerWeb. The upload rule assumes
  Redmine is mounted at `/`. It does not cover a `/redmine` prefix.

## Configure Redmine

In **Administration → Settings → General**, set **Host name and path** to the public hostname
without a scheme and **Protocol** to **HTTPS**. Redmine uses these
[settings](https://www.redmine.org/projects/redmine/wiki/RedmineSettings) for generated links.

For [REST clients](https://www.redmine.org/projects/redmine/wiki/Rest_api), select
**Enable REST web service** under **Integrations** in Redmine 7.0.4. Send the user's API key in
the `X-Redmine-API-Key` header. Browser users can leave the REST web service off.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload
   `template.json` in **Raw** mode, then supply `redmine_false_positives.conf` when prompted.
2. Create a service in **Easy** mode and select **Redmine** under **Templates**. Replace
   `redmine.example.com` with your hostname. Turn off Let's Encrypt if the name is private or
   you manage certificates yourself.
3. Keep the proxy path at `/`. Adjust `http://redmine:3000` to match the server address as
   seen by BunkerWeb. Review the methods, rates and attachment limit, then save.
4. Once the service is online, sign in through its public URL. Attach a file to an issue,
   save the issue and download the file to check the full upload path.

## Settings

### Browser and REST clients

BunkerWeb forwards the hostname and scheme. The template replaces any incoming
`X-Forwarded-For` chain with `$remote_addr`. If a load balancer sits in front, configure
BunkerWeb to recover the real client IP from that trusted proxy first. Otherwise, clients
can share its rate limit and bans.

`ALLOWED_METHODS` permits `GET`, `HEAD`, `POST`, `PUT`, `PATCH` and `DELETE` for reads,
uploads, edits and deletions. Redmine still checks permissions. Removing `401`, `403` and
`404` from `INTERCEPTED_ERROR_CODES` lets Redmine return its own error responses to clients.

### Request limits

The limit is per client IP and request path. The default `2r/s` applies to sign-in and
other paths. A second rule allows `10r/s` on assets, issues, projects and uploads, including
wiki pages under projects. A client can read, edit and reread the same issue within one
second. Adjust `LIMIT_REQ_RATE_1` for busy integrations.

> [!WARNING]
> Repeated `401`, `403`, `404` and `429` responses count toward BunkerWeb's default
> bad behavior ban. Stop retrying an invalid API key or a missing resource. Back off on `429`.

### Attachments

Redmine [uploads the file first](https://www.redmine.org/projects/redmine/wiki/Rest_api#Attaching-files)
and uses the returned token when saving the issue or wiki page. Rule `9885100` skips the
CRS content type check (`920420`) only for `POST` with `Content-Type: application/octet-stream`
on `/uploads.js` (browser), `/uploads.json` or `/uploads.xml` (API). Send that type without
parameters. Other content types still face the CRS policy. The rule leaves request body
inspection enabled and does not provide a file scanner.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the
> per-service rule and the upload can return `403`.

The template's `MAX_CLIENT_SIZE=10m` limits each request. Redmine 7.0.4 defaults to 5 MiB
per file. For larger attachments, adjust **Administration → Settings → Files → Maximum
attachment size** in Redmine and keep the BunkerWeb limit at least as high. A `413` points
to the proxy limit. A `422` with a file size error comes from Redmine.

## Files

- [template.json](template.json) contains the five guided steps.
- [redmine_false_positives.conf](configs/modsec-crs/redmine_false_positives.conf) contains
  the upload rule.

## Validation

Tested with `bunkerity/bunkerweb-all-in-one:1.6.20` in blocking mode, OWASP CRS 4.30.0 and
`redmine:7.0.4-alpine` over HTTPS with a test certificate. Imported through the web UI,
walked all five Easy mode steps and checked the deployed rule's SHA-256 and `nginx -t`.

- In Chrome, signed in, created and edited an issue, edited a wiki page and checked the
  contents of files downloaded from both. Issue notes and wiki text included a SQL example.
- With an API key and no session cookie, created, updated, read back and deleted an issue
  and a wiki page. Uploaded and downloaded a JSON API attachment and checked that an XML
  upload returned a token. Five quick reads of one issue all succeeded. Three consecutive
  requests for the sign-in page returned `200`, `200` and `429`.
- A 5 MiB file uploaded successfully. Redmine returned `422` for one byte more. The CRS
  still returned `403` for a binary POST to another path, an extra path segment, a binary
  PUT and a plain-text POST to the JSON upload path.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

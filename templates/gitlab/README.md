<p align="center">
  <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/svg/gitlab.svg" alt="GitLab logo" width="96" height="96" />
</p>

<h1 align="center">GitLab</h1>

<p align="center">Git forge template with HTTPS, LFS, container registry, package and runner tuning</p>

<p align="center">
  <img src="https://img.shields.io/badge/BunkerWeb-1.6.20-0b5577?labelColor=1d6f93&style=flat" alt="BunkerWeb 1.6.20" />
  <img src="https://img.shields.io/badge/OWASP_CRS-4-0b5577?labelColor=1d6f93&style=flat" alt="OWASP CRS 4" />
  <img src="https://img.shields.io/badge/GitLab_CE-19.7.0-248651?labelColor=1d6f93&style=flat" alt="GitLab CE 19.7.0" />
</p>

<p align="center">
  <a href="../../README.md#templates">All templates</a> ·
  <a href="#prerequisites">Prerequisites</a> ·
  <a href="#configure-gitlab-for-the-proxy">Configure GitLab</a> ·
  <a href="#install">Install</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#waf-exceptions">WAF exceptions</a> ·
  <a href="#files">Files</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#known-limits">Known limits</a>
</p>

With BunkerWeb's defaults, `git clone` is refused, and twelve clones of a private project get the
address of a whole office banned for a day. This template lets the interface, the API, Git, LFS, the
container registry, the packages and the runners through, and keeps the OWASP CRS in blocking mode.

## At a glance

| Fact        | Value                                           |
| ----------- | ----------------------------------------------- |
| Template id | `gitlab`                                        |
| Tested with | BunkerWeb 1.6.20, OWASP CRS 4, GitLab CE 19.7.0 |
| Requires    | `BunkerWeb >= 1.6.17`                           |
| Configs     | 2 (server-http, modsec-crs)                     |
| Rule ids    | `9893000` to `9893999`                          |
| Upstream    | `http://gitlab:80`                              |

## Prerequisites

- GitLab CE 19 already installed, from the
  [Linux package or its Docker image](https://docs.gitlab.com/install/docker/). Only the CE edition was
  tested: the addresses of the paid features were not.
- A running BunkerWeb with its web UI, 1.6.17 or later: before that version, the rewrite that gives uploads
  their own entry would skip the bans, the rate limits and ModSecurity. Prefer 1.6.20, the only version
  tested. The [quickstart guide](https://docs.bunkerweb.io/latest/quickstart-guide/) covers the
  installation and the setup wizard.
- A hostname for GitLab, such as `gitlab.example.com`, and a second one for the container registry, such as
  `registry.example.com`, if you use it.
- For public hostnames, port 80 open to the Internet, so Let's Encrypt can issue the certificate. For
  private ones, a certificate for both names that your devices, runners and Docker hosts trust.

## Configure GitLab for the proxy

> [!IMPORTANT]
> Do this first. GitLab must know its public address, answer over plain HTTP to BunkerWeb, and read the
> address of each visitor from BunkerWeb. Otherwise, it sees everybody at one address.

1. Find the Docker network that BunkerWeb uses to reach GitLab:

   ```bash
   docker network inspect <network> --format '{{(index .IPAM.Config 0).Subnet}}'
   ```

2. In `/etc/gitlab/gitlab.rb`, with that network in place of `172.18.0.0/16`:

   ```ruby
   external_url 'https://gitlab.example.com'
   gitlab_rails['nginx']['listen_port'] = 80
   gitlab_rails['nginx']['listen_https'] = false
   gitlab_rails['nginx']['real_ip_trusted_addresses'] = ['172.18.0.0/16']
   gitlab_rails['nginx']['real_ip_header'] = 'X-Forwarded-For'
   gitlab_rails['nginx']['real_ip_recursive'] = 'on'
   letsencrypt['enable'] = false

   # Check the account before storing an upload: GitLab's default value, then clones, packages, attachments and imports
   gitlab_rails['nginx']['request_buffering_off_path_regex'] = '/api/v\d/jobs/\d+/artifacts$|/import/gitlab_(project|group)$|\.git/git-(receive|upload)-pack$|\.git/ssh-receive-pack$|\.git/ssh-upload-pack$|\.git/gitlab-lfs/objects|\.git/info/lfs/objects/batch$|/api/v\d/(projects/.+/)?packages/|/api/v\d/.+/(uploads|import|import-relation|secure_files|attachments)$|/uploads(/\w+)?$'

   # The container registry, if you use it
   registry_external_url 'https://registry.example.com'
   registry['nginx']['listen_port'] = 80
   registry['nginx']['listen_https'] = false
   registry['nginx']['real_ip_trusted_addresses'] = ['172.18.0.0/16']
   registry['nginx']['real_ip_header'] = 'X-Forwarded-For'
   registry['nginx']['real_ip_recursive'] = 'on'
   ```

3. Apply it with `docker exec <gitlab container> gitlab-ctl reconfigure`.

These names are the ones of GitLab 19. Older versions write `nginx['listen_port']` and
`registry_nginx['listen_port']`: see the
[NGINX settings](https://docs.gitlab.com/omnibus/settings/nginx/) of your version.

**Uploads.** By default, the NGINX of the package writes a whole package or attachment to its disk before GitLab
checks the account. This template accepts large files, so set `request_buffering_off_path_regex` as above: GitLab then
checks the account first.

**One BunkerWeb service is enough for both names.** The NGINX of the package serves GitLab and the registry
on the same port and chooses by name, and BunkerWeb passes the name on. Put both names in `SERVER_NAME`.

**Ports.** Anyone who reaches port 80 of GitLab skips BunkerWeb, and from the trusted network can
pretend to be any address. Do not publish it. Git over SSH does not go through BunkerWeb: publish
port 22 of GitLab yourself if you want it.

### Your address was banned during the installation

With BunkerWeb's defaults, ten `401`, `403` or `404` within a minute ban your address for a day, and a few
`git fetch` are enough. A ban taken before the template stays. Remove it on the **Bans** page of the BunkerWeb
web UI, or with `docker exec <bunkerweb container> bwcli unban <your address>`.

## Install

1. Follow the [installation guide](../../README.md#install). For a web UI import, upload `template.json` in
   **Raw** mode, then upload `configs/server-http/gitlab_uploads.conf` and
   `configs/modsec-crs/gitlab_false_positives.conf` when the **Missing Custom Configs** dialog lists them.
2. Create a service in **Easy** mode and pick **GitLab** in the **Templates** dropdown. Replace the two
   example names with yours, separated by a space, or keep only the first one. If they are private, turn Let's
   Encrypt off, turn on `USE_CUSTOM_SSL` in the same step and enter your certificate and key.
3. If GitLab has another address, replace `http://gitlab:80` **three times**: `REVERSE_PROXY_HOST` in step 2,
   `REVERSE_PROXY_HOST_1` and `REVERSE_PROXY_HOST_2` in step 3. Keep `$request_uri` at the end of the last two. With
   only the first one changed, the interface works but `git push` fails.
4. Walk the other steps, save, wait until BunkerWeb has applied them, then sign in through the hostname.

### Start in detect mode

For a first try, set **Security mode** to `detect` in the first step. Use GitLab as usual, then read the
**Reports** page of the web UI for what BunkerWeb would have refused, and set the mode back to `block`.
In detect mode BunkerWeb blocks nothing: no ban, limit, blacklist or ModSecurity refusal. NGINX
still refuses a body over the size limit.

The values of the template win over your global settings, so change them on the service. The template
sets no country list, blacklist source, DNSBL, antibot, basic authentication, reverse scan, SSL protocol
or CRS plugin: add those on the service or globally, and check that the clients of the app still work.

## Settings

### Upstream and errors

- `REVERSE_PROXY_WS` is `yes`: comments, job status and merge requests update live over the WebSocket
  `/-/cable`.
- `REVERSE_PROXY_READ_TIMEOUT` is `3600s`, the value of GitLab's own NGINX. GitLab can stay silent while it
  prepares a large clone.
- `REVERSE_PROXY_INTERCEPT_ERRORS` is `no`. Git, Docker and the API clients read the explanation, and the
  sign-in address, in GitLab's own errors.
- `ALLOWED_METHODS` adds `PUT`, `PATCH`, `DELETE` and `OPTIONS` for the API, LFS, the packages and
  the registry. GitLab locks a Terraform state with `POST` and `DELETE`, and refuses `LOCK` and
  `UNLOCK`.

### Uploads

ModSecurity loads the whole body of a request into memory before it checks it. Uploads have their own reverse
proxy entries instead, where it is off. `configs/server-http/gitlab_uploads.conf` sends these requests there:

| Entry                        | Requests                                                                                                                 | Largest body |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------ |
| `REVERSE_PROXY_URL_1`, files | `git push`, `clone` and `fetch`, LFS, container images, packages, job artifacts, attachments, project imports            | `50000m`     |
| `REVERSE_PROXY_URL_2`, text  | Job logs, Terraform states, files written in a repository by the web editor or the API, wiki attachments through the API | `50m`        |

- The two addresses are internal names. Clients never use them.
- The first entry only takes requests that GitLab or its registry authorizes before storing them. Everything
  else stays behind the WAF, such as secure files and the small requests of the package clients.
- Image layers reach it on any name of the service except the first one. Keep both names in one service,
  with GitLab's first: on GitLab's own name, `/v2/` stays behind the WAF.
- `/v2` uploads skip the WAF on every name but the first of `SERVER_NAME`, so keep `MULTISITE=yes` and do not
  put a wildcard first.
- `REVERSE_PROXY_MODSECURITY_1` and `_2` are `no`.
- `REVERSE_PROXY_REQUEST_BUFFERING_1` is `no`: BunkerWeb passes the file on while it arrives.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_1` leaves the choice to GitLab, which has its own limits in **Admin > Settings**: 100 MB
  for the artifacts of a job, by default.
- `REVERSE_PROXY_MAX_CLIENT_SIZE_2` is lower, because GitLab can store these bodies before it checks the account. Raise it
  if the API sends commits or wiki attachments of more than 50 MB, or use Git. The rest of the site keeps
  BunkerWeb's default of `10m`.
- `CLIENT_BODY_TIMEOUT` is `60s`, NGINX's own default: how long an upload may stand still.
- `MODSECURITY_REQ_BODY_NO_FILES_LIMIT` is `2m`, for the requests that do go through ModSecurity. A
  description or a comment can have a million characters, and with the default of 128 KB a long one
  gets a `400`. Above 128 KB, only the texts that the CRS leaves unread are accepted (rule
  `9893145`). The rest gets a `413`, which keeps the load on BunkerWeb low.

> [!WARNING]
> The WAF reads nothing of these uploads: not the body, nor the address, the headers and the cookies of that
> request. BunkerWeb still applies the bans, the rate and connection limits and the allowed methods. Files need
> an account or a token before they are stored; what goes to the second entry can be stored before that check.

GitLab refuses a file sent without an account before it stores it: with `request_buffering_off_path_regex` set as in
[Configure GitLab](#configure-gitlab-for-the-proxy), 400 MB sent without an account as a push, a clone, an LFS file, an image layer, a package, an artifact, an attachment or an
import were refused, and none of it was stored. Through the second entry, each such request can hold up to 50 MB until
GitLab answers.

The same file sets two values that BunkerWeb has no service setting for:

- `client_body_buffer_size` is `1024k`: over HTTP/2 a client may only have that much on its way, and a push over
  a connection with latency is slow without it.
- `send_timeout` is `60s`: how long a client may stop reading. BunkerWeb's 10 seconds would cut a clone when a
  laptop loses its network for a moment.

### Rates, connections and bans

BunkerWeb counts requests per client address and exact path. People behind one internet connection share an
address.

- `BAD_BEHAVIOR_STATUS_CODES` leaves out `400`, `401` and `404`:
  - `401`: Git sends its first request without credentials, and GitLab answers `401` when the project is private. With
    the defaults, twelve clones got the address banned for a day, interface included. Docker does the same on `/v2/`.
  - `404`: Docker, npm and Maven ask for files that do not exist yet before they send them.
  - `400`: the API answers it to a wrong or missing value. A script that creates objects collected ten in a minute.

  **Cost:** a scanner that only collects these three answers is no longer banned.

  `403` still counts: the CRS answers with it. GitLab uses it too, for a token without the right
  scope or a write in an archived project: a script that repeats such a request ten times in a
  minute gets its address banned. So does a host with several runners whose tokens have been
  revoked: remove them with `gitlab-runner verify --delete`.

- `LIMIT_REQ_RATE` is `30r/s`.
- `LIMIT_REQ_RATE_3` is `100r/s` on `/api/graphql`, which every page of the interface uses. Five browsers that open
  pages at the same time from one connection sent 32 requests in one second.
- `LIMIT_REQ_RATE_1` is `300r/s` on the scripts and images of the interface, the registry and the packages:
  Docker, npm and Maven ask for many files at once.
- `LIMIT_CONN_MAX_HTTP2` is `400` and `LIMIT_CONN_MAX_HTTP1`, which counts WebSocket connections, is `50`.

Those five browsers sent up to 180 requests in one second, all addresses together, with empty caches. Runners behind one
address share the `30r/s` of `/api/v4/jobs/request`, where each of them asks for work every few seconds.

### Sign-in

GitLab answers `200` to a wrong password, so BunkerWeb's bans never see it.

- `LIMIT_REQ_RATE_2` is `120r/h` on the sign-in, password reset and LDAP pages: 120 pages or tries per hour and
  address, against 7,200 with BunkerWeb's defaults. The same page under `/o/default/`, the address of the default
  organization, counts apart. For a large office behind one address, raise it.
- `BLACKLIST_URI` makes these pages answer at their usual address only, the one the limit counts. No page or client
  uses another.
- GitLab also locks an account for 10 minutes after 10 wrong passwords.

Passwords can also be tried through Git and the API, where GitLab answers `401`. Turn on GitLab's own ban for them,
which is off by default, in `/etc/gitlab/gitlab.rb`:

```ruby
gitlab_rails['rack_attack_git_basic_auth'] = {
  'enabled' => true,
  'ip_whitelist' => ['127.0.0.1'],
  'maxretry' => 10,
  'findtime' => 60,
  'bantime' => 3600
}
```

Runners and scripts with an expired token count too: a whole office shares that ban. To lift it, see
[Git and container registry failed authentication ban](https://docs.gitlab.com/security/rate_limits/#git-and-container-registry-failed-authentication-ban).
Never put the network of BunkerWeb in that list instead of trusting it as described in
[Configure GitLab](#configure-gitlab-for-the-proxy): the ban would hit everybody.

### Headers and cookies

- `COOKIE_FLAGS_1` and `COOKIE_FLAGS_2` leave `HttpOnly` out for `preferred_language` and `event_filter`. The
  interface changes them from the browser, when you pick a language on the sign-in page or a filter on the activity
  page.
- GitLab sends its own `Content-Security-Policy` and `Permissions-Policy`, and BunkerWeb keeps them.

## WAF exceptions

`configs/modsec-crs/gitlab_false_positives.conf` holds every exception. Issues, comments, wikis,
snippets and CI/CD settings contain shell, SQL, HTML and PHP, and GitLab has hundreds of forms. The
file does not list them one by one: it looks at the fields that are **not** text.

1. A request that writes has text fields, whose names end in `title`, `description`, `content`, `value`, `path` and
   so on, and plain fields: numbers, dates, choices, addresses.
2. If every plain field looks plain, the CRS does not read the body.
3. If one of them holds a quote, a bracket, a word of SQL or shell or a system folder, the whole request goes through
   the CRS, text included.

> [!IMPORTANT]
> Keep `USE_MODSECURITY_GLOBAL_CRS=no` (the default). With `yes`, BunkerWeb skips the per-service `modsec-crs` files and
> the exceptions stop working.

| Rules                  | What was blocked                                                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `9893110` to `9893140` | Issues, comments, wiki pages, snippets, CI/CD variables, commit messages and settings that quote code or an error message, and random passwords                                      |
| `9893125`              | Webhooks whose address has a masked part, such as `https://hooks.example.com/{token}`, and abuse reports with a link that contains an apostrophe                                     |
| `9893100`, `9893145`   | These two refuse: more than 10,000 fields (`413`, or `400` in JSON), and more than 128 KB for the CRS to read (`413`). They keep the load on BunkerWeb low                           |
| `9893150`              | The message of a commit that deletes a file                                                                                                                                          |
| `9893160`              | The administration settings and the coverage of a commit status, sent through the API: their names look like files (`930120`)                                                        |
| `9893170` to `9893190` | The queries of the interface: GraphQL variables look like MongoDB operators (`942290`), and a size of exactly 2 or 4 GiB like an attack (`942220`)                                   |
| `9893200`              | Projects, groups and users with a name such as `example.com` or `site.conf`: the CRS refuses addresses that end like some files (`920440`)                                           |
| `9893210` to `9893230` | Pages and API addresses of files such as `.env`, `wp-config.php`, `id_rsa`, `web.config` or `src/app/[slug]/page.tsx`, attachments and help pages, and invitations by e-mail address |
| `9893240`              | Every script, style and request of a page whose address contains code, such as a code search: the browser sends that address in `Referer` (`942100`)                                 |
| `9893250`              | A script of the interface, `pages.user_settings.profiles.show.js`: every visit to the profile page counted towards a ban (`930130`). The logos of Docker (`932260`)                  |
| `9893260`              | Every `git clone`, `fetch` and `push`, and Git LFS: the address contains `.git/` (`930130`, `920420`)                                                                                |
| `9893270`              | Every `docker push`: the content types of the manifests (`920420`)                                                                                                                   |
| `9893280`              | Searches for code, commands and error messages, and searches in issues, merge requests and commits                                                                                   |
| `9893290` to `9893320` | In the other lists: filters by name, label or milestone, and pages that take a path, a branch or a revision                                                                          |
| `9893330`              | NuGet clients of version 2: the parameter `$filter` (`942290`)                                                                                                                       |
| `9893340`              | Applications that sign in with GitLab, badges, mirrors, links and the commands of a Mattermost server, at an address such as `http://192.168.1.20:3000/callback` (`931100`)          |
| `9893350`              | The custom domains of GitLab Pages: the names of the fields (`934100`)                                                                                                               |
| `9893360`              | Attachments whose file name has an apostrophe, such as `Capture d'écran.png` (`920120`)                                                                                              |
| `9893370`              | Pages and job logs that show code or an error message: the connection was cut (`95xxxx`)                                                                                             |
| `9893380`              | The Web IDE saves its settings as `text/plain` (`920420`)                                                                                                                            |
| `9893390`              | `npm audit` against the package registry, which sends its body compressed (`920450`, `9800200`)                                                                                      |
| `9893400` to `9893430` | Names such as `ansible`, `docker-compose` or `python3-tools` for a project, a group, a user or an image, in addresses, forms and searches: they look like commands (`932260`)        |

**Cost.** Besides uploads (see [Uploads](#uploads)), the CRS no longer checks:

- **Text and code in requests that write.** GitLab stores them as text and cleans the HTML when it displays them.
  The names of the fields, the headers and the cookies are still checked. In the query string of these requests, a text
  field such as `path` or `title` is not checked when the string only holds letters, digits and simple punctuation.
- **The plain fields of these requests**, which a rule of the template checks in place of the CRS. With a sign of SQL,
  shell or HTML, or a system folder, in one of them, the CRS reads the whole request. A file name such as `.git/config`
  or `wp-config.php` is no such sign.
- **The text of GraphQL queries.** GitLab only accepts its own schema.
- **The path of the addresses that end in a file, a branch or a tag**, for file names, shell commands and PHP. Steps
  towards a parent folder are still refused.
- **The name of a command** (`932260` only), in an address made of letters, digits and `_ . / : @ ~ + -`, and in the fields
  when none of them holds a character that chains commands, such as `;`, `|` or `$`.
- **The words of a search**, and in the other lists the filters and paths, for shell commands, file names and PHP, and for
  SQL when no path or revision is asked. HTML and scripts still are checked in those lists.
- **An address on `localhost` in a plain field**, the usual callback of tools such as `glab`. GitLab
  refuses webhooks to its own network unless an administrator allows them.
- **The `Referer` header, when it is an address of the same site.** GitLab only takes a path from it, to bring the user
  back to the previous page.
- **The names of attached files**, for quotes, `;` and `=` (`9893360`): the rule is off for every request that sends a
  file, on every address.
- **The body of `npm audit`** (`9893390`): npm sends it compressed and ModSecurity does not unpack it, so nothing
  reads the body of these two requests. The other request headers that `920450` restricts, such as `Proxy` or
  `X-HTTP-Method-Override`, are not refused on them either.
- **Error messages in the answers**, except on the sign-in, password reset and OAuth pages. In production GitLab shows its
  own error page, without details.

To turn an exception off, open the service in easy mode, go to the last step and delete the rule.

**Finding out what refused a request.** In `error.log`, a `403` from the CRS shows rule `949110` and the ids of the rules
that matched. A `413` is the size limit, a `429` the rate or connection limit.

## Files

- [`template.json`](template.json): template definition with settings and steps.
- [`configs/server-http/gitlab_uploads.conf`](configs/server-http/gitlab_uploads.conf): sends uploads, and
  nothing else, to the two entries without ModSecurity, and sets the upload buffer and `send_timeout`.
- [`configs/modsec-crs/gitlab_false_positives.conf`](configs/modsec-crs/gitlab_false_positives.conf):
  ModSecurity exclusions, loaded before the CRS.

## Validation

Tested on BunkerWeb 1.6.20, imported through the web UI (**Raw** mode, then **Easy** mode), in front
of GitLab CE 19.7.0 (Docker image `gitlab/gitlab-ce:19.7.0-ce.0`), on Docker 26.1.5 (Compose
2.26.1), with its limits and bans on. What failed was compared with GitLab called directly.

The rows marked "WAF only" were measured on BunkerWeb alone, in front of a server that answers everything, to judge many
values of each field.

| Scenario                               | Result                                                                                                                                                                                                                                                                                                                   |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| First start                            | Wrong password, first sign-in of `root`, new password, sign-out, 12 old tabs reloaded, sign-up of a visitor: no ban                                                                                                                                                                                                      |
| Every entry point                      | 3,845 addresses of the interface, the API, Git, the packages and the registry: 2,481 succeed; 1,359 get an error of GitLab, for an object or a feature the test instance does not have. The 5 others: two addresses of Geo that the WAF refuses, two that the registry refuses, and one that opens a page of gitlab.com  |
| Every GraphQL request of the interface | 820 queries and mutations: 404 succeed, 416 get an error of GitLab, most of them because the object does not exist. None refused by the WAF                                                                                                                                                                              |
| Pages in Chromium                      | 168 pages. Three need the internet or do not exist in this edition, called directly too                                                                                                                                                                                                                                  |
| Actions in Chromium                    | Issue, comment, pasted image, comment on a diff, `.env` file edited, wiki page, snippet, CI/CD variable with a PEM key, pipeline editor, Web IDE, code search, access token, two-factor sign-in with a code and a WebAuthn key                                                                                           |
| Five browsers at once, empty caches    | About 340 requests each, up to 180 per second together, 32 of them on `/api/graphql`                                                                                                                                                                                                                                     |
| Git over HTTPS                         | Private and public projects, `--depth 1`, wiki, branches, tags, 10 clones at once, 40 `git fetch` in a row: no ban. The address copied from the browser, without `.git`, works too                                                                                                                                       |
| Large repositories                     | `push` and `clone` of 300 MB in 1,200 files and of one file of 1.15 GB, identical afterwards                                                                                                                                                                                                                             |
| Git LFS                                | `push` and `clone` of one file of 700 MB and 40 small ones, identical afterwards; lock, list, verify and unlock                                                                                                                                                                                                          |
| Container registry                     | `docker push` and `pull` of 1.2 GB in 6 layers and of one layer of 1.1 GB, 12 pulls in a row                                                                                                                                                                                                                             |
| GitLab Runner 19.7.0                   | Job logs with errors, SQL and HTML, a long log, an artifact of 400 MB, the cache, a test report and a job that fails                                                                                                                                                                                                     |
| Package clients                        | npm, twine and pip, Maven files, Composer, a generic package of 300 MB, `glab`, python-gitlab                                                                                                                                                                                                                            |
| Terraform state                        | Write, read, lock and unlock over HTTP                                                                                                                                                                                                                                                                                   |
| Long pages and texts                   | Merge request of 302 files with one file of 5,000 lines, a conflict solved, 1,000 issues imported and listed, 100 changed at once (GitLab's maximum), descriptions of 100 and 900 KB                                                                                                                                     |
| Project export and import              | Exported, downloaded, then imported under another name                                                                                                                                                                                                                                                                   |
| Pauses                                 | 20 seconds without data in an upload and in a download of 300 MB: both complete                                                                                                                                                                                                                                          |
| Live updates                           | The WebSocket stays open for 11 minutes without activity; a change of title reaches the page in one second                                                                                                                                                                                                               |
| Forged `X-Forwarded-For`               | GitLab records the real address of the client                                                                                                                                                                                                                                                                            |
| Sign-in limit                          | After 120 requests, the sign-in page answers `429` and the rest of GitLab still works. Other spellings of its address share the limit or get a `403`, and the page under `/o/default/` has a limit of its own                                                                                                            |
| Uploads entries                        | 828 requests written to reach them with something else than an upload, and 2,213 addresses with an empty, `.` or `..` segment, encoded or not: none skipped the WAF (WAF only)                                                                                                                                           |
| Files of the interface                 | 7,204 files (WAF only)                                                                                                                                                                                                                                                                                                   |
| Values of each field                   | 69,071 requests on every address of the interface and the API, 18,441 of them refused by the CRS without these exceptions and 741 with them: text such as `<script>` or `../` in the filter of a list, and values that no client sends. 1,185 complete forms, texts and code of the interface: 701, then none (WAF only) |
| Names that are also commands           | Groups and projects named `ansible`, `docker-compose` or `python3-tools`: created, renamed, cloned, pushed, with an image and issues, 13 pages in Chromium. None refused. Of 5,384 addresses of a project named `ansible`, the name got 1,887 refused, now 33: they hold an accent, a space or a sign (WAF only)         |

<details>
<summary>GitLab on a small machine</summary>

The test machine had 4 cores and 8 GB of memory, shared with BunkerWeb and the clients. GitLab used about 4 GB with these
settings, taken from
[Running GitLab in a memory-constrained environment](https://docs.gitlab.com/omnibus/settings/memory_constrained_envs/):

```ruby
puma['worker_processes'] = 0
sidekiq['concurrency'] = 10
prometheus_monitoring['enable'] = false
gitlab_kas['enable'] = false
gitlab_rails['env'] = { 'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000' }
gitaly['env'] = {
  'MALLOC_CONF' => 'dirty_decay_ms:1000,muzzy_decay_ms:1000',
  'GITALY_COMMAND_SPAWN_MAX_PARALLEL' => '2'
}
```

</details>

<details>
<summary>Attack requests sent through the template</summary>

SQL, shell commands, scripts, PHP and file names, written in the fields and in the addresses (WAF only):

| Where the attack is                                                            | Requests | Blocked by the CRS alone | Blocked with the template |
| ------------------------------------------------------------------------------ | -------- | ------------------------ | ------------------------- |
| Plain fields: numbers, dates, choices, addresses, user name                    | 954      | 918                      | 903                       |
| Fields left to GitLab: text, code, names, branches, passwords, searches, paths | 742      | 714                      | 51                        |
| Another parameter or field of the same address                                 | 1,113    | 1,071                    | 1,053                     |
| The same field with another method                                             | 583      | 561                      | 550                       |
| A form field that imitates a JSON field                                        | 583      | 561                      | 251                       |
| Another address                                                                | 1,060    | 1,020                    | 1,020                     |
| The address itself, where it ends in a file, a branch or an e-mail address     | 528      | 401                      | 209                       |
| The address itself, elsewhere                                                  | 528      | 382                      | 370                       |

- **Fields left to GitLab** let nearly everything through: an issue may quote an attack.
- **A form field that imitates a JSON field** is named `json.description`, for example. GitLab ignores it.
- **The address itself.** What passes in addition is the name of a file, a shell command or PHP code. Steps towards a parent folder
  such as `../` stay refused.
- **Elsewhere**, only `http://localhost`, `dump.sql` and `backup.bak` pass in addition.

</details>

Checks to run on your side:

```bash
# A private project asks for credentials, and this does not ban you
git ls-remote https://gitlab.example.com/group/private-project.git

# The registry answers 401 and names GitLab as the place to sign in
curl -sI https://registry.example.com/v2/ | grep -i www-authenticate

# The WAF is on: 403
curl -s -o /dev/null -w '%{http_code}\n' 'https://gitlab.example.com/help?x=<script>alert(1)</script>'
```

## Known limits

- **Still refused.** In the filters of the lists (projects, branches, members, labels), a search
  that contains `<script>`, `document.cookie` or `../` gets a `403`. Searches for code, issues,
  merge requests and commits accept them, except `../` in the middle of a list address. A wiki page
  whose title contains `<script>` cannot be opened, nor a project or a group whose name contains the
  name of a protected file, such as `compose.yml` or `dockerfiles`. When the name of a project or a
  group ends in `.config`, `openvpn`, `anaconda3` or `miniconda3`, as `app.config` does, its first page
  opens, but the pages below it are refused, issues for example.
- **Text next to an unusual plain field.** When a plain field holds a quote, a bracket or a word of SQL, the CRS reads the
  whole request again, and a text that quotes code can then be refused. Example: a webhook whose address contains brackets,
  such as `https://ci.example.com/hook?x[]=1`, next to a description or a custom template that quotes SQL. Above 128 KB,
  such a request always gets a `413`.
- **The source of a web shell** shown on a page can cut the connection: the CRS has rules for the title of known ones
  (`955xxx`).
- **Signing in with SAML.** BunkerWeb adds `SameSite=Lax` to the session cookie, and the answer of a SAML provider comes as
  a `POST` from another site. If the sign-in loops, add `COOKIE_FLAGS_3` with the value `_gitlab_session HttpOnly
SameSite=None`. Not tested.
- **Passwords tried through Git, the registry or the API** do not count in the sign-in limit: see [Sign-in](#sign-in).
- **One large text.** GitLab accepts snippets of up to 50 MB, but the interface sends them through
  ModSecurity, which stops at 2 MB. Push larger ones with Git.
- **GitLab Pages, the agent for Kubernetes and Git over SSH** do not go through this service. They were not tested.
- **Not tested:** the paid editions, Geo, the AI features, LDAP, SAML and other external sign-in providers, incoming
  e-mail, the Helm chart and the operator, and importers that need an account on another service.

---

<p align="center">
  <a href="../../README.md#templates">All templates</a>
</p>

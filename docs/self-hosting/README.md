# Self-hosting Impressipes

Impressipes is one household's recipe book and shared shopping lists. You run one server. People join only when an admin invites them. These guides start from an empty account and finish with HTTPS, Postgres, and a disk that keeps recipe photos across deploys.

Every guide uses the same container. The root [`Dockerfile`](../../Dockerfile) builds the web app, embeds it in the Go API, and copies that binary onto `gcr.io/distroless/static-debian12:nonroot`. The process is `/api`. It listens on `$PORT`, which defaults to **8080**.

| Path | What answers |
| --- | --- |
| `/` and client routes | The web app |
| `/api/*` | The API (`/api` is stripped, then the route is handled) |
| `/healthz` | `GET` returns `{"status":"ok"}` |
| `/mcp`, `/oauth/*`, `/.well-known/*` | MCP and its OAuth server, on the site root |

Configuration is entirely runtime environment variables. The image build has no arguments, and the web app calls `/api` on the same origin, so changing a domain does not require a rebuild. It does require a restart.

Run **one** app process. A Fly volume and a Railway volume each attach to a single replica, and the sign-in rate limiter lives in that process's memory. Postgres `LISTEN/NOTIFY` is what pushes live list updates, so the database URL has to be a direct connection. A transaction-mode pooler (PgBouncer and the pooled URL on Fly Managed Postgres) will not keep that listener.

## Which guide to follow

| Guide | Choose it when |
| --- | --- |
| [Docker Compose](docker-compose.md) | You already have a Linux machine with a public IP, or you want the stack the other VM guide is built from. |
| [Hetzner Cloud](hetzner.md) | You want a small VPS and are fine SSHing to it. This is Compose plus the server, firewall, and disk. |
| [Coolify](coolify.md) | You already run Coolify, or you want a web UI on a VPS instead of a Compose file. |
| [Railway](railway.md) | You want git-push deploys and a hosted Postgres, and you do not want a VM. |
| [Fly.io](fly-io.md) | You want a hosted app, managed Postgres, and a volume, driven by `fly.toml` and the `fly` CLI. |

Compose and Hetzner keep the database on the same machine as the app. Coolify usually does too. Railway and Fly run Postgres as a separate service. All five store photos on a volume mounted at `/data` inside the app container.

A home server works with the Compose guide when ports 80 and 443 are forwarded to it. Passkeys need a real hostname in `APP_URL`, so an IP address is a poor long-term origin.

## What a running instance is

- **App container.** Distroless, user `nonroot` (uid **65532**, gid **65532**). No shell, no curl, no package manager. `docker exec` and `fly ssh console` have nothing to run. Read stdout.
- **Postgres 17.** The schema needs Postgres 14 or newer (`EXECUTE FUNCTION` in the triggers, and `gen_random_uuid()` with no extension). Development and the test suite use 17. Migrations are embedded and applied on every boot. The log line is `database migrated`.
- **Photo volume** at `/data`. The image sets `IMAGE_DIR=/data/images`.
- **HTTPS in front.** Caddy, Coolify's proxy, Railway, or Fly's proxy. The app itself speaks plain HTTP on 8080 and trusts `X-Forwarded-Proto` when it has to guess the public origin.

`GET /healthz` does not ping Postgres. A green check with no `database migrated` line means the process is up and **not** using a database: lists and recipes then answer 503, and anything you type is gone on restart. Read the log after the first boot.

## Environment variables

Set these on the app process. Names the app does not read do nothing.

| Variable | When to set it | What the process does with it |
| --- | --- | --- |
| `DATABASE_URL` | Always, for a real install | Postgres URL (`postgres://` or `postgresql://`). On boot the app pings, runs goose migrations, and keeps a dedicated `LISTEN` connection. Empty or unset: in-memory store, no persistence. Use a direct connection, in the same region as the app. |
| `APP_URL` | Always | Public origin, no path and no trailing slash: `https://recipes.example.com`. Emailed links are appended to it. Passkeys bind to its hostname. Unset, passkeys bind to `localhost` and links default toward `http://localhost:4200`. |
| `PUBLIC_URL` | Always | Same origin as `APP_URL`. MCP OAuth metadata advertises this value. Unset, that metadata is built from `X-Forwarded-Proto` and `X-Forwarded-Host` (or `http://` and `Host`). It is also the fallback origin for mail when `APP_URL` is empty. Passkeys do not read it. |
| `PORT` | Leave the image default, unless the platform injects it | Listen address is `:$PORT`. The image sets `8080`. Railway replaces it; the proxy and the process must agree. |
| `IMAGE_DIR` | Leave the image default | Directory for photo files. The image sets `/data/images`. Point it somewhere else only if you mount the volume somewhere else. |
| `RESEND_API_KEY` | Real email | Sends mail through Resend's HTTPS API. |
| `MAIL_FROM` | Required if `RESEND_API_KEY` is set | From header, for example `Impressipes <noreply@example.com>`. The domain has to be verified at Resend. The process exits on startup if the key is set and this is empty. |
| `BOOTSTRAP_ADMIN_EMAIL` | Before the first boot, if mail is configured | Inbox that receives the first admin invite. Unset, that mail goes to `admin@impressipes.com`. The invite URL is also written to the log. |
| `SMTP_ADDR` | Instead of Resend | `host:port` of a server that accepts mail with **no username and no password**. `net/smtp` may use STARTTLS when the server offers it. If this is set, Resend is not used. |
| `APPLE_TEAM_ID` | iOS app, passkeys in iCloud, universal links | 10-character Team ID. Serves `/.well-known/apple-app-site-association`. |
| `APPLE_WEB_CLIENT_ID` | "Sign in with Apple" button on the web | Services ID. The iOS app does not need it. |
| `WEBAUTHN_RP_ID` | Rarely | Passkey domain. Defaults to the host of `APP_URL`. Changing it orphans every passkey already registered. |
| `WEBAUTHN_ORIGINS` | Rarely | Comma-separated extra origins allowed to use a passkey. `APP_URL` is always included. |

Generate the database password with `openssl rand -hex 24`. Hex avoids characters that have to be escaped inside a URL. There is no app secret to generate: session tokens are random strings stored in Postgres.

The session cookie is `impressipies_session`, HttpOnly, SameSite=Lax, one year. The app has no setting for the Secure flag, the cookie domain, or a signing key.

## Recipe photos

Uploads are stored only on the local disk. The API has no S3, R2, MinIO, or other object-storage client, so a bucket will not receive photos no matter which host you pick.

A signed-in member uploads a JPEG, PNG, GIF, or WebP, at most 10 MB and 25 megapixels. The server writes two lossless WebP files:

```text
$IMAGE_DIR/<image-uuid>/thumb.webp    # longest edge 360 px
$IMAGE_DIR/<image-uuid>/large.webp    # longest edge 1280 px
```

In the container that directory is `/data/images`. Mount a persistent volume at **`/data`**. A named Docker volume mounted there the first time starts with the image's `/data/images` directory, owned by uid 65532, because Docker copies the image contents into an empty named volume. A bind mount, a Fly volume, and a Railway volume start empty and owned by root. The process runs as uid 65532 and cannot create files until that directory is writable. Each guide has the platform's fix. A missing volume looks like success until the next deploy, when every photo 404s. The database rows remain.

Files are served only to a signed-in member, at `GET /api/images/<id>/thumb` and `.../large`, with `Cache-Control: private, max-age=31536000, immutable`. A recipe holds at most 12 photos.

Back up `/data/images` and the database from the same moment. The table `recipe_images` stores the uuid and the recipe, and the bytes live only in those files. Restoring one without the other leaves broken pictures or files nothing points at.

## Email

Members sign in with an email and password, or with a link and a six-digit code. New addresses are confirmed the same way. Links and codes work once, expire after 15 minutes, and a code locks after five wrong tries. Passwords are argon2id and must be at least 10 characters. An address can be used to sign in only after it is confirmed.

For a household, set `RESEND_API_KEY` and `MAIL_FROM` before the first boot. Without a mailer the API still runs, and it writes each link and code to the log (`mail not configured; ...`). That is workable for a private trial and a poor fit for phones that are not SSH'd to the server.

`SMTP_ADDR` is the other mail path. It exists for something like [Mailpit](https://mailpit.axllent.org/) on the private network: no username, no password, no separate TLS setting. There is no `SMTP_USER` or `SMTP_PASSWORD`. If both `SMTP_ADDR` and `RESEND_API_KEY` are set, SMTP wins.

Sign-in is rate limited per address and per client IP (the last `X-Forwarded-For` entry, which is the hop the reverse proxy appended). One proxy in front of the app is the layout these guides use.

## First run

On every boot, while the `users` table is empty, the app creates an admin invite (valid 7 days) and logs:

```text
first run: open /invite/<token> to create the admin account
```

Open `https://recipes.example.com/invite/<token>` (your `APP_URL` plus that path). The form asks for a display name, a color, an email, and a password of at least 10 characters. Submitting it signs that browser in and makes that person the admin, because they are the first user. Confirm the email from the message the app sends (the same link and code are logged when mail is not configured). Until the address is confirmed, another browser cannot sign in with the password.

Restarting before anyone has an account logs a new invite. Older unused invites keep working until they expire or are used.

Admins invite everyone else from **Family** (`/admin`). Those invites also last 7 days. A re-invite (lost phone) removes that member's passkeys. An admin can disable a non-admin member. Nobody joins from a public sign-up page. `/signin` is for people who already have an account.

Treat the app log as secret until that first invite has been used. It contains a live admin token.

## Health checks

`GET /healthz` returns 200 and `{"status":"ok"}`. The same handler is also mounted at `/api/healthz`.

The image cannot run a shell health check. Coolify's dashboard check and a Compose `healthcheck` both execute **inside** the container, and this image has neither curl nor wget. Use an HTTP check performed by the platform from outside the container (Railway, Fly) or no check (Compose, Coolify). Do not add `curl` to the check command.

Live list updates are `GET /api/events` (server-sent events). The handler sends `X-Accel-Buffering: no`, a comment every 25 seconds, and tells the client to retry after 3 seconds. The proxy has to stream that response. If updates only appear on refresh, something in front is buffering. Clients catch up with `GET /api/sync` either way.

## Optional: passkeys, Sign in with Apple, and the iOS app

Skip this for a web-only household using email and a password.

Passkeys are WebAuthn credentials bound to the hostname of `APP_URL`. Members add them from Account on the web, or Settings → Sign-in & security on iOS. Decide the public origin before anyone registers one. `WEBAUTHN_RP_ID` overrides that hostname; setting it later orphans existing passkeys.

`APPLE_TEAM_ID` makes the app serve `/.well-known/apple-app-site-association` for the app id `{APPLE_TEAM_ID}.ca.brianbancroft.impressipies`. That file is what lets the iOS app open emailed links (`/auth/verify`) and use this site's passkeys. The bundle ID is compiled into the API as `ca.brianbancroft.impressipies`. There is no environment variable for a different bundle ID, and the watch app's id is separate (`ca.brianbancroft.impressipies.watchkitapp`) and is not in that file.

In the Apple Developer portal, with a paid account:

1. Register an App ID with bundle ID `ca.brianbancroft.impressipies` and enable **Sign in with Apple** and **Associated Domains**. If Apple will not register that bundle ID on your team, the iOS app cannot be pointed at a different id without changing the API. Web passkeys still work.
2. Set `DEVELOPMENT_TEAM` in [`apps/ios/project.yml`](../../apps/ios/project.yml) to your team, and build the app in Xcode. The first launch asks for the server URL. See [the iOS README](../../apps/ios/README.md).
3. For the web button only: create a Services ID, register the host of `APP_URL` and a return URL equal to `APP_URL`, and set `APPLE_WEB_CLIENT_ID` to that Services ID.

Joining still requires an invite. Sign in with Apple links an Apple ID that is already connected from Account, or one whose verified email matches the member's confirmed email. Private-relay addresses do not match, so those members connect Apple from Account. A member cannot remove their last way to sign in.

## Settings the app does not have

These are absent from the server, so a guide cannot tell you to set them:

- Object storage for photos (S3, R2, MinIO, Hetzner Object Storage, Fly object storage).
- SMTP username, password, or a TLS mode. `SMTP_ADDR` is an open relay address.
- A session secret, cookie domain, or Secure-cookie flag.
- A database pool size, a trusted-proxy hop count, or a separate migrate command. The container's only binary is `/api`, and it migrates on startup.
- A configurable iOS bundle ID.
- A health response that fails when Postgres is down. Startup fails closed if `DATABASE_URL` is set and the database is unreachable. If `DATABASE_URL` is missing, the process stays up.

MCP, for assistants that edit lists, is [documented separately](../mcp.md). Set `PUBLIC_URL` so its OAuth metadata names the public origin. The web app also has an AI page that shows the `/mcp` URL.

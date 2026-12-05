# Docker Compose

One Compose file runs Impressipes, Postgres 17, and Caddy. Caddy gets a Let's Encrypt certificate and proxies HTTPS to the app. Photos sit on a Docker volume. Nothing in the app container is published except through Caddy.

This is the stack to use on a machine you already have. [Hetzner Cloud](hetzner.md) is the same stack on a new VPS. Shared behavior (environment variables, photos, first run, passkeys) is in the [index](README.md).

## Prerequisites

- A Linux host with Docker Engine and the Compose plugin (`docker compose version`). The host needs enough RAM to build the image; 4 GB plus a little swap is comfortable, 2 GB often needs swap during `go build`.
- A DNS name you control. These steps use `recipes.example.com`.
- Ports **80/tcp**, **443/tcp**, and **443/udp** reachable from the internet. On a home router, forward those three to the host. Let's Encrypt's HTTP-01 challenge uses port 80.
- `git`, `curl`, and `openssl`.
- For real email, a [Resend](https://resend.com) API key and a verified sending domain. You can start without them; links are then written to the log.

The image is built from this repository. There is no prebuilt image to pull.

## Create the deployment files

Clone the repository and work in that directory. `.env` and `Caddyfile` stay untracked. `chmod 600 .env`, and do not commit it.

```bash
git clone https://github.com/brianbancroft/impressipes.git
cd impressipes
openssl rand -hex 24
```

Put the hex string into `.env`:

```bash
# .env — local only, mode 600
POSTGRES_PASSWORD=paste-the-hex-string
APP_HOST=recipes.example.com
APP_URL=https://recipes.example.com
PUBLIC_URL=https://recipes.example.com
BOOTSTRAP_ADMIN_EMAIL=you@example.com
RESEND_API_KEY=re_your_key
MAIL_FROM="Impressipes <noreply@example.com>"
```

`APP_HOST` is the bare hostname Caddy serves. `APP_URL` and `PUBLIC_URL` are that origin with `https://`. They must be the name people type. `MAIL_FROM` has to use a domain verified in Resend. Leave `RESEND_API_KEY` and `MAIL_FROM` empty only for the Mailpit trial below.

Create `Caddyfile` in the same directory:

```caddy
{$APP_HOST} {
	@events path /api/events
	handle @events {
		reverse_proxy app:8080 {
			flush_interval -1
		}
	}
	handle {
		encode gzip
		reverse_proxy app:8080
	}
}
```

Caddy sets `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host`. The event stream is its own handler so gzip does not buffer it. The app also sends `X-Accel-Buffering: no` and a comment every 25 seconds.

## The Compose file

Save this as `compose.yaml` next to the `Dockerfile`. The `name:` pins the volume names (`impressipes_photos`, `impressipes_pgdata`, and the two Caddy volumes) so the backup commands below match a checkout in any directory.

```yaml
name: impressipes

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: impressipes
    restart: unless-stopped
    environment:
      DATABASE_URL: postgres://impressipes:${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}@db:5432/impressipes?sslmode=disable
      APP_URL: ${APP_URL:?set APP_URL in .env}
      PUBLIC_URL: ${PUBLIC_URL:?set PUBLIC_URL in .env}
      BOOTSTRAP_ADMIN_EMAIL: ${BOOTSTRAP_ADMIN_EMAIL:?set BOOTSTRAP_ADMIN_EMAIL in .env}
      RESEND_API_KEY: ${RESEND_API_KEY:-}
      MAIL_FROM: ${MAIL_FROM:-}
      SMTP_ADDR: ${SMTP_ADDR:-}
      PORT: "8080"
      IMAGE_DIR: /data/images
    volumes:
      - photos:/data
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: impressipes
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: impressipes
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U impressipes -d impressipes"]
      interval: 5s
      timeout: 5s
      retries: 20

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    environment:
      APP_HOST: ${APP_HOST:?set APP_HOST in .env}
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    depends_on:
      - app

  mailpit:
    image: axllent/mailpit
    profiles: ["mailpit"]
    restart: unless-stopped
    ports:
      - "127.0.0.1:8025:8025"

volumes:
  photos:
  pgdata:
  caddy_data:
  caddy_config:
```

What this does, and what it deliberately skips:

- The app container has **no** `healthcheck`. Compose would run that command inside the distroless image, which has no shell and no curl. Check from the host with curl, against the public URL.
- Postgres is not published. The app reaches it as `db:5432` on the Compose network. `sslmode=disable` matches that private network; the password still belongs in `.env`.
- The app is not published either. Caddy is the only listener on 80 and 443.
- Caddy's own `/data` volume (`caddy_data`) stores certificates. Recipe photos are the `photos` volume, mounted on the **app** at `/data`. They are different volumes.
- `IMAGE_DIR` and `PORT` match the Dockerfile (`/data/images`, `8080`).

Point DNS at the host before the first start. An `A` record and, if the host has IPv6, an `AAAA` record:

```text
recipes.example.com.   A      <host ipv4>
recipes.example.com.   AAAA   <host ipv6>
```

```bash
dig +short recipes.example.com
docker compose up -d --build
```

The first build compiles the web app and the Go binary and can take several minutes. Then:

```bash
docker compose logs -f app
```

Wait until the log contains both of these lines:

```text
database migrated
listening on :8080
```

From another terminal:

```bash
curl -fsS https://recipes.example.com/healthz
curl -fsS -o /dev/null -w '%{http_code}\n' https://recipes.example.com/
```

The health body is `{"status":"ok"}`. The second command prints `200`. A certificate warning means Caddy has not finished HTTP-01 yet; `docker compose logs caddy` shows the ACME error. `/healthz` does not prove the database is connected. The `database migrated` line does.

## First run and invites

While no member exists, every boot logs:

```text
first run: open /invite/<token> to create the admin account
```

If Resend is configured you also get `bootstrap invite emailed to you@example.com`, and the same URL in that inbox. Open `https://recipes.example.com` plus the path from the log. Create the account with a display name, a color, your email, and a password of at least 10 characters. That first account is the admin. Confirm the email from the message (or from the log line `mail not configured; verify for ...` if you skipped Resend). The browser that accepted the invite is already signed in.

In the app, open **Family** (`/admin`) and create an invite for each person. The link lasts 7 days. They set a name, color, email, and password, then confirm the email. `/signin` is only for people who already have an account.

The log contains a live admin token until someone uses an invite. Keep it private.

Restarting before any account exists logs a new invite. Older unused invites remain valid for 7 days.

## Recipe photos

The `photos` volume is mounted at `/data`. On first use Docker fills an empty named volume with the image's `/data` directory, which is owned by uid 65532, the user the process runs as. Uploads then create:

```text
/data/images/<uuid>/thumb.webp
/data/images/<uuid>/large.webp
```

Do not replace `photos:/data` with a bind mount of an empty host directory. That directory is root-owned and hides the image's copy, and uploads fail with `permission denied` in the app log. If you need a bind mount, create the directory and fix the owner before starting the app:

```bash
sudo mkdir -p /srv/impressipes/data/images
sudo chown -R 65532:65532 /srv/impressipes/data
```

Then use `/srv/impressipes/data:/data` instead of `photos:/data`.

Back up this volume with the database. The bytes are not in Postgres.

## Email

The `.env` above is the production path: Resend over HTTPS. Verify the domain in Resend before relying on invites.

To watch mail in a browser instead, add one line to `.env` and leave the Resend lines empty:

```bash
SMTP_ADDR=mailpit:1025
```

```bash
docker compose --profile mailpit up -d
```

Open `http://127.0.0.1:8025` on the host. Mailpit accepts unauthenticated SMTP, which is the only SMTP the app supports. When you are ready for real mail, remove `SMTP_ADDR`, set `RESEND_API_KEY` and `MAIL_FROM`, and restart the app. If both are set, SMTP is what the process uses.

## Passkeys and the iOS app

Set `APP_URL` to the final origin before anyone registers a passkey. The optional Apple Developer steps, and the hardcoded bundle ID `ca.brianbancroft.impressipies`, are in the [index](README.md#optional-passkeys-sign-in-with-apple-and-the-ios-app). Add `APPLE_TEAM_ID` and, for the web button, `APPLE_WEB_CLIENT_ID` to the `environment:` block (and to `.env`) and recreate the app container.

## Upgrades

Migrations run on startup. Take a backup first, then:

```bash
git pull
docker compose up -d --build
docker compose logs -f app
```

Stop when you see `database migrated` and `listening on :8080`. The goose version table is `goose_db_version`. A failed migration exits the process and Compose restarts it; fix the database before expecting a healthy boot. There is no migrate binary in the image.

Changing `.env` needs a recreate, not only a restart of the old process environment:

```bash
docker compose up -d
```

## Backup and restore

Create `backup.sh` next to `compose.yaml`:

```bash
#!/usr/bin/env bash
# Dump Postgres and the photo volume. Run from the directory that holds compose.yaml.
set -euo pipefail
cd "$(dirname "$0")"
mkdir -p backups
stamp=$(date -u +%Y%m%dT%H%M%SZ)
docker compose exec -T db \
  pg_dump -U impressipes -d impressipes -Fc --no-owner --no-acl \
  > "backups/impressipes-$stamp.dump"
docker run --rm \
  -v impressipes_photos:/data:ro \
  -v "$PWD/backups":/backup \
  alpine:3.21 \
  tar czf "/backup/photos-$stamp.tgz" -C /data images
find backups -type f -mtime +14 -delete
echo "wrote backups/impressipes-$stamp.dump and backups/photos-$stamp.tgz"
```

```bash
chmod +x backup.sh
./backup.sh
tar tzf backups/photos-*.tgz | head
docker run --rm -i postgres:17-alpine pg_restore -l < backups/impressipes-*.dump | head
```

A copy that lives only on this disk is not a backup. `rsync` the `backups/` directory to another machine:

```bash
rsync -a --delete backups/ user@backup-host.example.com:impressipes-backups/
```

Restore onto a stack that has booted at least once (so the volumes and the empty database exist). Stop the app so nothing writes during the restore. Use a dump and a photo archive from the same moment.

```bash
docker compose stop app
docker compose exec -T db \
  pg_restore -U impressipes -d impressipes --clean --if-exists --no-owner --no-acl \
  < backups/impressipes-STAMP.dump
docker run --rm \
  -v impressipes_photos:/data \
  -v "$PWD/backups":/backup \
  alpine:3.21 \
  sh -c 'rm -rf /data/images && tar xzf /backup/photos-STAMP.tgz -C /data && chown -R 65532:65532 /data'
docker compose start app
docker compose logs -f app
```

`pg_restore` can exit non-zero when `--clean` mentions an object that was not there. Read the output before assuming the restore failed. After `database migrated`, sign in and open a recipe that has a photo.

Schedule the script with cron, from the directory that holds it. The Hetzner guide has a crontab line; the same line works here.

## Troubleshooting

| What you see | What it means |
| --- | --- |
| `set POSTGRES_PASSWORD in .env` from Compose | A required variable is missing. Compose refuses to start rather than boot the app with the localhost default. |
| Caddy logs an ACME or connection error | Port 80 is closed, or `APP_HOST` does not resolve to this host. `dig +short` and the firewall should agree. |
| `listening on :8080` and no `database migrated` | `DATABASE_URL` was empty. The process is the in-memory store. Recipes and lists return 503. |
| `database: ping:` or `database: connect:` and the process exits | The URL is wrong, or `db` was not healthy yet. `docker compose ps` and `docker compose logs db`. |
| `RESEND_API_KEY is set but MAIL_FROM is not` | Set `MAIL_FROM` and recreate the app. |
| `bootstrap invite email to ... failed` | Resend rejected the message. The domain on `MAIL_FROM` has to be verified, and the invite URL is still in the log. |
| Upload returns 500, log says `permission denied` | The `/data` mount is not writable by uid 65532. Named volume: `docker run --rm -v impressipes_photos:/data alpine:3.21 chown -R 65532:65532 /data`. Bind mount: `chown` the host path. |
| Photos vanish after a deploy | The volume was not mounted. `docker volume ls` should list `impressipes_photos`, and `docker compose config` should show `photos:/data` on `app`. |
| List changes show up only after a refresh | Something in front of Caddy is buffering `GET /api/events`. |
| `events: listener stopped` | Postgres dropped the `LISTEN` connection. A pooler in front of `db` will do this. This Compose file connects directly. |
| `too many attempts; try again later` | The sign-in limiter. Wait 15 minutes. Everyone behind one NAT shares the proxy's view of that IP. |
| Build is killed | The kernel OOM-killed the compiler. Add swap (`fallocate` a 2 GB `/swapfile`) or build on a larger machine and load the image. |

Useful commands:

```bash
docker compose ps
docker compose logs --tail=200 app
docker compose exec db psql -U impressipes -d impressipes -c 'select count(*) from users'
```

`docker compose exec app sh` fails. The app image has no shell.

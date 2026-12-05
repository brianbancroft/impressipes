# Coolify

Coolify builds the root [`Dockerfile`](../../Dockerfile), terminates HTTPS, and runs Postgres beside the app. You click through a project you already operate. The container is the same distroless image as the other guides: one process on port 8080, photos on a volume at `/data`, schema migrated on boot.

[docs/deploy.md](../deploy.md) is the short note for an instance that is already running, including a command-line deploy against your own Coolify API. This page starts from an empty project. Behavior shared by every host (the full variable list, photo layout, passkeys) is in the [index](README.md).

## Prerequisites

- Coolify v4 on a server you control, with its proxy already serving HTTPS for the hostnames you add.
- A DNS name pointed at that proxy. These steps use `recipes.example.com`. Create the record before the first deploy so certificate issuance succeeds.
- A [Resend](https://resend.com) API key and a verified domain, for invites and sign-in mail.
- The Git source: `https://github.com/brianbancroft/impressipes`, branch `main`, or your fork. A private fork needs a deploy key on the Coolify source. The public repository does not.

## Database

In your project, add a resource: **PostgreSQL**, version **17**. Start it. On its page, copy **Postgres URL (internal)**.

That hostname exists on Coolify's Docker network. Use it as `DATABASE_URL`. The public URL puts Postgres on the internet and is the wrong string for the app. If the internal URL has no `sslmode` and the log later reports a TLS error, append `?sslmode=disable`. The internal listener is plain Postgres; pgx otherwise tries TLS first.

The app needs a **direct** connection. Coolify's Postgres container is direct, and the app holds a `LISTEN` on it for live list updates. Do not put PgBouncer in transaction mode between them.

Leave this database for Impressipes alone. On boot, goose creates the schema and records versions in `goose_db_version`.

## Application

Add a resource from a public Git repository:

| Setting | Value |
| --- | --- |
| Repository | `https://github.com/brianbancroft/impressipes` |
| Branch | `main` |
| Build pack | Dockerfile |
| Base directory | `/` (the Dockerfile is at the repository root) |
| Port | `8080` |

Set the domain to `https://recipes.example.com`. Coolify's proxy requests the certificate and should send `X-Forwarded-Proto: https` and `X-Forwarded-For`.

Do not set a start command. The image entrypoint is `/api`. Do not set `PORT` unless the log shows a listen port other than 8080; the Dockerfile sets `PORT=8080`, and Coolify's port field has to be that same number.

### Health check

Open **Healthcheck** and turn it off.

Coolify runs a dashboard health check inside the container. An HTTP check is implemented with curl or wget, and a command check needs a shell. This image is distroless and has neither, so the container is marked unhealthy and the deploy rolls back even when the app is fine. There is no `HEALTHCHECK` in the Dockerfile to fall back on.

`GET /healthz` is for a monitor **outside** the container. After the deploy:

```bash
curl -fsS https://recipes.example.com/healthz
```

The body is `{"status":"ok"}`. That request does not ping Postgres. The deploy log line `database migrated` is the database check.

### Persistent storage

Open **Persistent Storage** (older Coolify versions label this Storages). Add a **Volume Mount**. Leave the source empty so Docker creates a named volume. Set the destination path to `/data`. Save, then redeploy so the container starts with the mount.

The image sets `IMAGE_DIR=/data/images` and creates that directory owned by uid 65532. A Docker named volume mounted at `/data` on first use keeps that ownership, so the process can write. A directory mount of an empty host path is root-owned and uploads fail. If you use a directory mount:

```bash
mkdir -p /srv/impressipes/data/images
chown -R 65532:65532 /srv/impressipes/data
```

Run that on the Coolify server, and use that host path as the mount source. The destination inside the container stays `/data`.

Without this mount, photos disappear on every deploy. The database rows stay, and the image URLs 404.

### Environment variables

Add these as **runtime** variables on the application. The image does not read them at build time. A build-only variable is invisible to `/api`.

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | The internal Postgres URL from the database page |
| `APP_URL` | `https://recipes.example.com` |
| `PUBLIC_URL` | `https://recipes.example.com` |
| `BOOTSTRAP_ADMIN_EMAIL` | Your email, the inbox for the first admin invite |
| `RESEND_API_KEY` | The Resend key |
| `MAIL_FROM` | `Impressipes <noreply@example.com>` on a domain verified in Resend |

Leave `IMAGE_DIR` and `PORT` unset so the image defaults apply (`/data/images` and `8080`). Optional Apple variables are in the [index](README.md#optional-passkeys-sign-in-with-apple-and-the-ios-app).

`APP_URL` is the origin for emailed links and for passkeys. `PUBLIC_URL` is the origin MCP OAuth metadata advertises. Set both to the same value before the first boot. Changing `APP_URL` later does not require a rebuild; it does orphan passkeys if anyone has registered one.

## Deploy and create the admin

Deploy the application. In the deployment log, wait for:

```text
database migrated
listening on :8080
first run: open /invite/<token> to create the admin account
```

With Resend working, the log also says `bootstrap invite emailed to <your address>`. Open `https://recipes.example.com/invite/<token>`. The form asks for a display name, a color, an email, and a password of at least 10 characters. The first account is the admin. Confirm the email from the message so a second browser can sign in with the password. The browser that accepted the invite is already signed in.

Invite everyone else from **Family** (`/admin`). Those links last 7 days. There is no open sign-up.

The deploy log holds a valid admin invite until someone uses one. Restrict who can read Coolify logs until the account exists.

Auto-deploy on push is optional. Turn it on if you want commits on `main` to roll out, or leave it off and deploy from the Coolify button. The command-line helper in [docs/deploy.md](../deploy.md) (`mise run deploy`) pushes the current branch and calls your Coolify API. It reads `COOLIFY_URL`, `COOLIFY_TOKEN` (an API token with deploy access), and `COOLIFY_APP_UUID`. Set the UUID to your application. The script's fallback UUID is the upstream project, so a fork that leaves it unset will not deploy the app you just created.

## Photos, mail, and live updates

Photos are files under `/data/images`, not objects in a bucket. Back them up with the database; the [backup section](#backup-and-restore) does both.

`SMTP_ADDR` is an alternative to Resend for a private relay that accepts mail with no authentication. If it is set, Resend is ignored. There is no SMTP username variable. For a household, prefer Resend.

Live list updates are `GET /api/events`. Coolify's proxy (Traefik) streams that response by default. The app sets `X-Accel-Buffering: no` and writes a comment every 25 seconds. If you put another proxy in front, it has to stream that path. Clients that miss an event catch up with `GET /api/sync`.

### A tunnel or a CDN in front

If TLS ends at Cloudflare, a Cloudflare Tunnel, or another proxy, and Coolify only sees that hop:

- `APP_URL` and `PUBLIC_URL` stay the public `https://` origin people use.
- The hop that talks to Coolify must send `X-Forwarded-Proto: https`. OAuth metadata uses `PUBLIC_URL` when you set it, so a missing header does not change the issuer. Passkeys still depend on `APP_URL`.
- Stream `/api/events`. The 25 second heartbeat is shorter than Cloudflare's usual idle timeout, as long as the tunnel does not buffer the body until the response ends.
- The app treats the **last** `X-Forwarded-For` entry as the client. Two proxies in a row mean the rate limiter sees the inner proxy's hop. A household sharing one address mostly notices this as a shared lockout after many failed sign-ins.

## Upgrades

Back up first. Redeploy. The new container runs pending migrations before it logs `database migrated`. Watch that line and `listening on :8080` before you call the rollout done.

One replica. A second container would not share the volume, and the sign-in rate limiter is per process.

Changing environment variables or the volume requires a redeploy so the process starts with them.

## Backup and restore

Coolify can schedule backups of the Postgres resource and of an eligible volume mount. Turn those on, and also keep a portable copy you can restore without Coolify. On the Coolify server, with the Docker socket:

```bash
mkdir -p /root/impressipes-backups
stamp=$(date -u +%Y%m%dT%H%M%SZ)
# The database container name is on the resource's page. The user and database
# are whatever that URL contains; Coolify's generated user is not always "impressipes".
docker exec -i <postgres-container> \
  pg_dump -U <user> -d <database> -Fc --no-owner --no-acl \
  > "/root/impressipes-backups/impressipes-$stamp.dump"
docker run --rm \
  -v <photos-volume-name>:/data:ro \
  -v /root/impressipes-backups:/backup \
  alpine:3.21 \
  tar czf "/backup/photos-$stamp.tgz" -C /data images
```

The volume name is on the Persistent Storage page, or in `docker volume ls`. Copy `/root/impressipes-backups` off the server (`rsync` to another host). A backup that only exists on the Coolify disk dies with that disk.

Restore with the app stopped or undeployed so nothing writes mid-restore. `pg_restore --clean --if-exists --no-owner --no-acl` into the same database, then unpack the photo archive onto the volume and return ownership to the process user:

```bash
docker run --rm \
  -v <photos-volume-name>:/data \
  -v /root/impressipes-backups:/backup \
  alpine:3.21 \
  sh -c 'rm -rf /data/images && tar xzf /backup/photos-STAMP.tgz -C /data && chown -R 65532:65532 /data'
```

Start the app and confirm `database migrated`, then open a recipe that has a picture. The dump and the tarball need to be from the same moment: `recipe_images` stores the uuid, and the files are named by that uuid.

## Troubleshooting

| What you see | What it means |
| --- | --- |
| Deploy flips to unhealthy and rolls back | The dashboard health check is on. Turn it off. The image cannot run curl. |
| `listening on :8080` without `database migrated` | `DATABASE_URL` is empty at runtime. It was left as a build-time variable, or it was not saved. Recipes return 503. |
| `database: ping` / `database: connect` and the process exits | The internal hostname is wrong, or the app is not on the Docker network that can resolve it. Use the internal URL from the database page. |
| `RESEND_API_KEY is set but MAIL_FROM is not` | Add `MAIL_FROM` and redeploy. The process refuses to start. |
| `bootstrap invite email ... failed` | Resend rejected the from-address. The invite path is still in the deploy log. |
| Upload returns 500 and the log says `permission denied` | `/data` is not writable by uid 65532. `chown -R 65532:65532` on the mounted directory, as in the storage section. |
| Photos 404 after a redeploy | The volume destination is not `/data`, or the mount was added after files were written into the container filesystem. Those files are gone. New uploads stick once the mount is in place. |
| Live checks never arrive | A proxy in front is buffering `/api/events`. |
| `events: listener stopped` | The database connection cannot `LISTEN`. Use the direct internal URL. |
| Certificate never issues | DNS for `recipes.example.com` does not point at the Coolify proxy, or port 80 does not reach it. |

The app container has no shell, so Coolify's terminal on that resource cannot run `ls`. Use the deployment log, and run `psql` or `tar` from the database container or a short-lived `alpine` container with the volume mounted.

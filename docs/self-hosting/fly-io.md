# Fly.io

A Fly Machine runs the distroless image, Fly's proxy terminates HTTPS, and a volume at `/data` holds recipe photos. Postgres is Fly Managed Postgres in the same organization, reached over the private network with the **direct** connection string. The pooled string is PgBouncer, and this app keeps a `LISTEN` connection open, so the pooler is the wrong URL.

Fly app names are global. `impressipes` may already be taken; pick a name and use it in every command below. These steps use `impressipes` and region `fra`. List regions with `fly platform regions` and pick one near the household. The app, the volume, and the database should share that region.

The [index](README.md) covers environment variables, the photo file layout, and Apple sign-in. This page is the Fly-specific path.

## Prerequisites

- [flyctl](https://fly.io/docs/flyctl/install/) logged in (`fly auth login`).
- A domain. These steps use `recipes.example.com`. The `*.fly.dev` hostname works as soon as the app is deployed; move `APP_URL` to the custom domain before anyone registers a passkey.
- A [Resend](https://resend.com) API key and a verified domain.
- This repository cloned locally. `fly deploy` builds the root `Dockerfile` on Fly's builders.

```bash
git clone https://github.com/brianbancroft/impressipes.git
cd impressipes
```

## Create the app and the volume

```bash
fly launch --no-deploy --dockerfile Dockerfile --name impressipes --region fra
```

`--no-deploy` avoids a first boot before the volume is writable and before `DATABASE_URL` exists. Decline the offer to add a database or Redis in the launch wizard. Postgres is created in the next section, on purpose, so you can choose the direct URL.

Replace the generated `fly.toml` with:

```toml
app = "impressipes"
primary_region = "fra"

[build]
  dockerfile = "Dockerfile"

[env]
  PORT = "8080"
  IMAGE_DIR = "/data/images"

[http_service]
  internal_port = 8080
  force_https = true
  auto_stop_machines = "off"
  auto_start_machines = true
  min_machines_running = 1

  [[http_service.checks]]
    grace_period = "30s"
    interval = "30s"
    method = "GET"
    timeout = "5s"
    path = "/healthz"

[mounts]
  source = "impressipes_data"
  destination = "/data"
  snapshot_retention = 14

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory = "1gb"
```

Why these values:

- `internal_port` and `PORT` are both 8080, matching the Dockerfile. Fly's HTTP check calls the machine directly, not through the public HTTPS redirect, and the app does not redirect HTTP itself, so the check gets 200 from `GET /healthz`. A check that only saw a redirect would fail. The check does not use curl inside the image.
- `auto_stop_machines = "off"` keeps the machine up. The process holds a Postgres `LISTEN` and serves `GET /api/events` for as long as a browser is open. Stopping on idle makes the next visit wait for a cold start.
- One shared CPU and 1 GB of RAM. A photo is decoded in memory, up to 25 megapixels.
- The volume name `impressipes_data` mounts at `/data`. `IMAGE_DIR` is `/data/images`. Snapshots are kept 14 days (the platform default is 5).
- One machine. A volume attaches to a single machine, and the sign-in rate limiter is in-process.

Create the volume, then hand it to a short-lived Alpine machine so uid 65532 can write it. Fly volumes mount as root. The app image's user is `nonroot` (65532) and the image has no shell, so it cannot `chown` itself.

```bash
fly volumes create impressipes_data --size 1 --region fra -a impressipes --snapshot-retention 14
fly machine run alpine:3.21 -a impressipes --region fra \
  --volume impressipes_data:/data \
  --restart no \
  -- sh -c "mkdir -p /data/images && chown -R 65532:65532 /data"
```

Wait until that machine has exited (`fly machine list -a impressipes`), then destroy it so the volume is free:

```bash
fly machine destroy <alpine-machine-id> -a impressipes --force
fly volumes list -a impressipes
```

The volume should show no attached machine. If you deploy while Alpine still holds it, Fly cannot mount that volume on the app and may create a second empty one.

Grow the disk later with `fly volumes extend <volume-id> --size 3` when `df` inside a backup Alpine machine says it is filling up. Household WebP files are small; 1 GB is a lot of recipes.

## Postgres

Managed Postgres 17, same region, same organization as the app. The default user `fly-user` is a schema admin, which is required: the app creates tables and functions on startup. A writer role cannot apply migrations.

```bash
fly mpg create --name impressipes-db --region fra --pg-major-version 17 --plan basic
```

A smaller plan is enough for one household. `--plan dev-256` has no pooler at all. On plans that include PgBouncer, the dashboard's Connection tab shows a **direct** string and a **pooled** string.

Use the **direct** string as `DATABASE_URL`. `fly mpg attach` writes the pooled URL, so skip attach and set the secret yourself when the dashboard gives you both. The direct string is the one that is not labeled pooled. Keep every TLS parameter it includes (`sslmode` is not `disable` on Managed Postgres).

The connection string from `fly mpg create` is private to the organization's network. Apps in the org can open it. Your laptop cannot, except through `fly mpg proxy`, which is for dumps.

## Secrets and the domain

Decide the public origin first. Add the certificate, then set secrets, so the first boot emails a link on the final URL.

```bash
fly certs add recipes.example.com -a impressipes
fly ips list -a impressipes
```

Create the `A` and `AAAA` records `fly certs` and `fly ips list` print. `fly certs show recipes.example.com -a impressipes` reports when the certificate is issued.

```bash
fly secrets set -a impressipes \
  DATABASE_URL='paste-the-direct-connection-string' \
  APP_URL='https://recipes.example.com' \
  PUBLIC_URL='https://recipes.example.com' \
  BOOTSTRAP_ADMIN_EMAIL='you@example.com' \
  RESEND_API_KEY='re_your_key' \
  MAIL_FROM='Impressipes <noreply@example.com>'
```

`fly secrets set` redeploys. With `fly.toml` saved and the volume released, that deploy is the first real boot. If it races the certificate, the app still comes up on `https://impressipes.fly.dev`; fix DNS and set `APP_URL` again before inviting anyone.

Do not set a pooled URL and a direct URL under two names. The process reads `DATABASE_URL` only.

## First run

```bash
fly logs -a impressipes
```

Wait for:

```text
database migrated
listening on :8080
first run: open /invite/<token> to create the admin account
```

Resend adds `bootstrap invite emailed to you@example.com`. Open `https://recipes.example.com/invite/<token>`. The first account (name, color, email, password of at least 10 characters) is the admin. Confirm the email. Invite the household from **Family** (`/admin`).

```bash
curl -fsS https://recipes.example.com/healthz
curl -fsS -o /dev/null -w '%{http_code}\n' https://YOUR_APP.fly.dev/healthz
```

Both return `{"status":"ok"}` once the certificate and the machine are up. The health check does not query Postgres. `database migrated` does. `fly status -a impressipes` should show one started machine and a passing check.

`fly ssh console` against the app machine fails for practical purposes: the image has no shell. Use `fly logs`.

## Photos

Files are `/data/images/<uuid>/thumb.webp` and `large.webp` on `impressipes_data`. There is no Fly object-storage client in the app. The Alpine `chown` before the first deploy is what makes the first upload succeed. If you skipped it, uploads log `permission denied`. Stop the app machine, run the Alpine `chown` again, destroy Alpine, start the app machine.

Daily volume snapshots are on, retained 14 days. They are not a copy of Postgres. The database has its own backup below.

## Passkeys and the iOS app

`APP_URL` is the passkey domain. Add `APPLE_TEAM_ID` and `APPLE_WEB_CLIENT_ID` with `fly secrets set` when you want them. The bundle ID the API will advertise is `ca.brianbancroft.impressipies`; details are in the [index](README.md#optional-passkeys-sign-in-with-apple-and-the-ios-app).

## Upgrades

```bash
fly deploy -a impressipes
fly logs -a impressipes
```

Take a database dump and a volume snapshot first (next section). The new machine mounts the same volume. Pending goose migrations run before `listening on :8080`. Stay at one machine: `fly scale count 1 -a impressipes`.

`fly deploy` builds from the current directory's `Dockerfile`. A machine that was created by hand and is not part of the release is easy to strand; `fly status` should list a single app machine after a deploy.

## Backup and restore

**Database.** Proxy to Managed Postgres and dump with a local `pg_dump` (install the PostgreSQL 17 client tools). Use the URL `fly mpg proxy` prints. That URL is for your laptop, not for `DATABASE_URL`.

```bash
fly mpg proxy <cluster-id>
# in another terminal, using the printed local URL:
pg_dump 'postgres://...@127.0.0.1:...' -Fc --no-owner --no-acl \
  -f "impressipes-$(date -u +%Y%m%dT%H%M%SZ).dump"
pg_restore -l impressipes-*.dump | head
```

Find the cluster id with `fly mpg list`.

**Photos, on Fly.** Snapshots stay on Fly and cover the gap if the host disk fails. They lag by up to a day unless you take one now:

```bash
fly volumes list -a impressipes
fly volumes snapshots create <volume-id>
fly volumes snapshots list <volume-id>
```

**Photos, off Fly.** SFTP against the app machine is a poor bet on a distroless image. Mount the volume on Alpine, which has a filesystem Fly's SFTP server can read. The volume can attach to only one machine, so the app machine has to be stopped first. The site is down while you copy.

```bash
fly machine list -a impressipes
fly machine stop <app-machine-id> -a impressipes
fly machine run alpine:3.21 -a impressipes --region fra \
  --volume impressipes_data:/data \
  --restart no \
  -- sleep 600
```

When Alpine is started (`fly machine list`):

```bash
rm -rf photos
fly ssh sftp get --recursive /data/images ./photos -a impressipes --machine <alpine-machine-id>
```

`--recursive` refuses to overwrite an existing local directory, which is why `photos` must not already exist. Then release the volume and start the app:

```bash
fly machine destroy <alpine-machine-id> -a impressipes --force
fly machine start <app-machine-id> -a impressipes
```

Keep the dump and `./photos` together, off Fly. A snapshot and a dump taken hours apart will disagree about which recipe owns which file.

**Restore the database** through the proxy, with the app stopped so it does not write:

```bash
fly machine stop <app-machine-id> -a impressipes
fly mpg proxy <cluster-id>
pg_restore --clean --if-exists --no-owner --no-acl \
  -d 'postgres://...@127.0.0.1:...' impressipes-STAMP.dump
```

**Restore photos from a snapshot** into a new volume and a new machine. Destroy the app machine first so it is not still holding the old volume (destroying the machine does not destroy the volume):

```bash
fly machine destroy <app-machine-id> -a impressipes --force
fly scale count --with-new-volumes --from-snapshot <snapshot-id> -a impressipes 1
fly volumes list -a impressipes
fly status -a impressipes
```

Confirm a recipe photo loads, then `fly volumes destroy` the old volume. `fly scale count` with `--with-new-volumes` creates a volume instead of reusing the empty or stale one.

**Restore photos from the SFTP copy** onto an Alpine machine that has the volume mounted. `./photos` is the directory you downloaded, so its children are the image uuids. Put it back, then check the layout before you chown:

```bash
fly ssh sftp put --recursive ./photos /data/images -a impressipes --machine <alpine-machine-id>
fly ssh sftp find /data/images -a impressipes --machine <alpine-machine-id>
fly ssh console -a impressipes --machine <alpine-machine-id> -C "chown -R 65532:65532 /data"
```

`find` should show `<uuid>/thumb.webp` directly under `/data/images`. If the put nested an extra `photos/` or `images/` directory, move the uuid directories up before the `chown`. Destroy Alpine and deploy so the app machine mounts the volume.

Start the app and read `database migrated` before calling the restore done.

## Troubleshooting

| What you see | What it means |
| --- | --- |
| Health check failing, logs show `listening on :8080` | `internal_port` is not 8080, or `PORT` was changed. The proxy and the process have to use the same port. The app does not need `X-Forwarded-Proto` on the health check. |
| Check passes, no `database migrated` | `DATABASE_URL` is unset. The in-memory store is running. `fly secrets list -a impressipes` should include the name (values stay hidden). |
| `database: connect` / `database: ping`, restart loop | The URL is pooled, points at the wrong org, or still has the laptop proxy host (`127.0.0.1`). Use the direct private string. |
| Migration errors about permission or `CREATE` | The database user is not a schema admin. Use `fly-user`, or a user you created with the schema admin role. |
| `events: listener stopped` on a loop | `LISTEN` cannot run on this connection. That is the pooled URL. Switch to direct. |
| `permission denied` while uploading | The volume is still root-owned. Repeat the Alpine `chown` with the app machine stopped. |
| Deploy created a second volume | The named volume was busy (Alpine or an old machine still attached) or the name did not match `[mounts].source`. `fly volumes list` shows which machine holds which volume. |
| `fly ssh console` exits immediately | Expected on the app image. SSH to the Alpine helper, or use `fly logs`. |
| Certificate stuck | DNS does not match `fly ips list`. `APP_URL` should be a name that already has a working certificate. |
| `RESEND_API_KEY is set but MAIL_FROM is not` | `fly secrets set MAIL_FROM='Impressipes <noreply@example.com>'`. The process exits until you do. |

```bash
fly status -a impressipes
fly logs -a impressipes
curl -fsS https://recipes.example.com/healthz
```

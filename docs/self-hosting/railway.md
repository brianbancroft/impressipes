# Railway

Railway builds the root Dockerfile from Git, runs Postgres as a second service, and serves HTTPS on a domain it certificates. The app container is distroless and listens on the `PORT` Railway injects. Photos go on a Railway volume mounted at `/data`. There is no object-storage path in the app.

New Railway services do not read a committed `railway.toml` (config-as-code is on the way out, and services created after 28 August 2026 ignore it). Set the health check, the builder, and the volume in the service settings. The commands below are the Railway CLI for the volume and for backups; the first-time clicks are in the dashboard.

Shared details (every variable, the photo layout, passkeys) are in the [index](README.md).

## Prerequisites

- A Railway account and the [Railway CLI](https://docs.railway.com/cli), logged in (`railway login`).
- The GitHub repository `https://github.com/brianbancroft/impressipes` connected to Railway, or your fork.
- A domain you can add a CNAME for. These steps use `recipes.example.com`. You can also start on the `*.up.railway.app` hostname Railway generates, and move `APP_URL` before anyone registers a passkey.
- A [Resend](https://resend.com) API key and a verified domain.

## Project and Postgres

Create a project. Add a **PostgreSQL** service. If the database form lets you pick a major version, pick **17**. The schema needs 14 or newer; 17 is what development runs. Leave the database on the private network. Do not enable the public TCP proxy for day-to-day use.

Railway's `DATABASE_URL` for that service is a direct connection on the private network, which is what the app needs. The process opens a long-lived `LISTEN` for live updates and runs `CREATE` statements on startup. A transaction pooler would drop the listener, and a role that cannot change the schema would fail the migration.

Note the database service's name. The variable reference below assumes it is `Postgres`. Use the name Railway actually shows.

## Application service

Add a service from the GitHub repository, branch `main`, root directory `/`.

| Setting | Value |
| --- | --- |
| Builder | Dockerfile. Railway finds `/Dockerfile`. |
| Start command | Empty. The image entrypoint is `/api`. |
| Pre-deploy command | Empty. Migrations run when `/api` starts. A pre-deploy command would also miss the volume: Railway mounts volumes at runtime, not during pre-deploy. |
| Healthcheck path | `/healthz` |
| Healthcheck timeout | The default (300 seconds) is plenty. The app is serving as soon as Postgres answers and the embedded migrations finish. |
| Replicas | 1 |

Railway's health check is an HTTP request from the platform to `PORT`, with `Host: healthcheck.railway.app`. The app does not filter on `Host`, and it returns 200 from `GET /healthz` with `{"status":"ok"}`. The check does not run inside the container, so the missing curl binary does not matter. Railway only calls this path to decide when a deploy is ready. It does not keep probing afterward, and it does not prove Postgres is still up. Read the deploy log for `database migrated`.

A volume forces a short gap on each redeploy: Railway will not run two deployments against one volume. That gap is expected.

### Volume and the process user

Add a volume and set the mount path to `/data`.

```bash
railway link
railway service
railway volume add --mount-path /data
```

`railway service` is where you pick the app service, not Postgres.

Railway mounts volumes as root. The image runs as uid 65532 (`nonroot` in the distroless base). Writes to `/data/images` then fail with `permission denied`. Railway's fix is to run the container as root:

| Variable | Value |
| --- | --- |
| `RAILWAY_RUN_UID` | `0` |

`RAILWAY_RUN_UID` is read by Railway, not by Impressipes. It is the supported way to make this volume writable. The process then creates `/data/images/<uuid>/{thumb,large}.webp` as root. Backups still copy that tree. Do not switch the uid later without `chown`ing the files, or the next user will not be able to replace them.

One volume means one replica. Leave the replica count at 1.

### Variables

On the **app** service, set runtime variables. Do not set `PORT`. Railway injects it, the process listens on it, and the proxy health-checks it. Setting `PORT` yourself is how the health check ends up on the wrong port.

| Variable | Value |
| --- | --- |
| `DATABASE_URL` | Variable reference: `${{Postgres.DATABASE_URL}}`, using your database service's name. The private URL, not a public proxy URL. |
| `APP_URL` | `https://recipes.example.com` |
| `PUBLIC_URL` | `https://recipes.example.com` |
| `BOOTSTRAP_ADMIN_EMAIL` | Your email |
| `RESEND_API_KEY` | The Resend key |
| `MAIL_FROM` | `Impressipes <noreply@example.com>` |
| `IMAGE_DIR` | `/data/images` |
| `RAILWAY_RUN_UID` | `0` |

`IMAGE_DIR` matches the Dockerfile. Setting it in the dashboard makes the path obvious next to the volume mount.

In the variable UI, `DATABASE_URL` is a reference to the Postgres service, not a pasted string, so the password can rotate with the database. Add the reference, save, and deploy.

## Domain

**Settings → Networking → Custom Domain.** Add `recipes.example.com` and create the CNAME Railway shows. Railway provisions the certificate. Until DNS is in place, the generated `*.up.railway.app` hostname is a valid `APP_URL` for a first look. Change `APP_URL` and `PUBLIC_URL` to the custom origin, and redeploy, before anyone registers a passkey. Passkeys are bound to the host of `APP_URL`.

Generate a public domain for the app service if the project does not have one yet. The database service stays private.

## First run and invites

Deploy. In the deploy log:

```text
database migrated
listening on :<port>
first run: open /invite/<token> to create the admin account
```

The port is whatever Railway injected. With Resend set, the log also includes `bootstrap invite emailed to <your address>`. Open `https://recipes.example.com/invite/<token>` (your real origin plus the path). Create the admin account: display name, color, email, password of at least 10 characters. Confirm the email from the message. Invite the household from **Family** (`/admin`). Invites last 7 days.

```bash
curl -fsS https://recipes.example.com/healthz
```

The body is `{"status":"ok"}`. A successful health check without `database migrated` means `DATABASE_URL` was empty and the process is the in-memory store. Lists and recipes return 503, and a restart drops them.

The deploy log contains the admin invite token until it is used.

## Photos and email

Photos are local files on the volume. The app has no S3 client, so a Railway bucket will not receive them. The on-disk layout is `/data/images/<uuid>/thumb.webp` and `large.webp`. The volume root is `/data`, so in `railway volume` commands the tree is `/images`.

Resend is the mail path. `SMTP_ADDR` would target an open relay by host and port, with no username. Leave it unset. If both are set, SMTP wins and Resend is not called.

## Passkeys and the iOS app

The Apple variables and the hardcoded bundle ID are in the [index](README.md#optional-passkeys-sign-in-with-apple-and-the-ios-app). Add them on the app service and redeploy. Set the final `APP_URL` first.

## Upgrades

Railway redeploys when the connected branch moves, if auto-deploy is on. Back up before a deploy you care about. The new process migrates on startup. With a volume attached, the previous container stops before the new one mounts the disk, so the site is briefly down. Watch the new log for `database migrated` and `listening on`.

One service, one volume, one replica. The in-memory rate limiter is another reason to stay at one process.

## Backup and restore

You want two files from the same moment: a Postgres custom-format dump, and a copy of `images/`.

**Database.** From a machine with the PostgreSQL client tools, enable the database's TCP proxy for the length of the dump. Railway shows a public connection string while the proxy is on. Then turn the proxy off.

```bash
pg_dump "$PUBLIC_DATABASE_URL" -Fc --no-owner --no-acl -f "impressipes-$(date -u +%Y%m%dT%H%M%SZ).dump"
pg_restore -l impressipes-*.dump | head
```

Do not put that public URL in the app's `DATABASE_URL`. The running app uses the private reference. Disable the proxy when the dump is finished so Postgres is not reachable from the internet.

**Photos.** The app image has no shell, so you cannot `tar` inside it. The CLI talks to the volume directly. The volume root corresponds to `/data` in the container:

```bash
railway volume files list /images
railway volume browse /
```

`browse` is the interactive way to download the `images` directory. `railway volume files download <remote> <local>` copies one file. Download `images/` and keep it next to the dump. Railway's own volume backups, if your plan includes them, are a second copy that stays inside Railway. Keep the dump and the directory off Railway as well.

**Restore.** Stop writes by undeploying or scaling the app to zero if the dashboard allows it, or accept that you will restore and then redeploy. Load the database through the temporary public URL:

```bash
pg_restore --clean --if-exists --no-owner --no-acl -d "$PUBLIC_DATABASE_URL" impressipes-STAMP.dump
```

Upload photos back onto the volume, preserving `<uuid>/thumb.webp` and `<uuid>/large.webp` under `/images`:

```bash
railway volume files upload ./thumb.webp /images/<uuid>/thumb.webp
```

A directory upload from `browse` is faster than one invocation per file. Redeploy, disable the database proxy, and open a recipe photo. `RAILWAY_RUN_UID=0` means restored files should be readable by root, which they are if the upload preserves the bytes. If a later upload fails with `permission denied`, the volume's top directory is not writable by the process user; with uid 0 that is rare, and the log line is the signal.

Restore the dump and the files from the same backup. The database does not contain the image bytes.

## Troubleshooting

| What you see | What it means |
| --- | --- |
| Health check failed, service unavailable | The process is not listening on Railway's `PORT`. Clear a custom start command and any `PORT` you set. The Dockerfile default is 8080 only when `PORT` is unset; Railway sets `PORT`. |
| Health check passed, recipes return 503 | `DATABASE_URL` is missing. The health URL does not touch Postgres. Look for `database migrated`. |
| `database: connect` and a restart loop | The reference points at the wrong service, or the database is still starting. The private URL has to be reachable from the app service in the same project. |
| `permission denied` on upload | `RAILWAY_RUN_UID` is not `0`, or the volume is not mounted at `/data`. |
| Photos gone after deploy | The mount path is wrong, or files were written before the volume existed. The container disk is wiped on deploy. |
| `events: listener stopped` repeating | `DATABASE_URL` is a pooler. Use the private direct URL from the Postgres service. |
| `RESEND_API_KEY is set but MAIL_FROM is not` | The process exits. Set `MAIL_FROM` and redeploy. |
| Custom domain stays pending | The CNAME does not match what Networking shows. `APP_URL` should change only after HTTPS on the new name works. |

```bash
railway logs
curl -fsS https://recipes.example.com/healthz
```

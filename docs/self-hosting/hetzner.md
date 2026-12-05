# Hetzner Cloud

A small Cloud server in a region near the household, running the [Docker Compose](docker-compose.md) stack: Impressipes, Postgres 17, and Caddy for HTTPS. Photos and the database live on the server disk. Hetzner Object Storage is not used; the app only writes photos to local disk.

The Compose file, Caddyfile, and `.env` in this guide are the same as in the Compose guide. This page adds the server, the firewall, DNS, and off-site copies.

## Prerequisites

- A Hetzner Cloud account and an SSH public key uploaded under **Security → SSH keys**.
- A domain you control. These steps use `recipes.example.com`.
- `openssl` on your laptop (to make the database password) or on the server after it exists.
- For real email, a [Resend](https://resend.com) API key and a verified domain.

The server shape: 2 vCPU and 4 GB of RAM is enough to build the image and to decode a photo (uploads are resized in memory, up to 25 megapixels). In the console that is the CX22 class, or the current shared-CPU type with those specs. 2 GB can build if you add swap, and it is tighter while a large photo is processed. Pick the location closest to the people who cook.

## Firewall

In **Security → Firewalls**, create a firewall named `impressipes` before you create the server. Inbound:

| Protocol | Port | Source |
| --- | --- | --- |
| TCP | 22 | Your own IP, as a `/32` |
| TCP | 80 | Anywhere (`0.0.0.0/0` and `::/0`) |
| TCP | 443 | Anywhere |
| UDP | 443 | Anywhere (HTTP/3) |

Leave outbound as the default allow. Do not add 5432 or 8080. Postgres and the app listen on the Docker network; Caddy is the only public HTTP listener.

The Cloud Firewall sits in front of the VM. You do not need ufw on the host. Docker's iptables rules bypass ufw, so a host firewall is easy to get wrong and adds nothing the Cloud Firewall already does.

## Create the server

**Add server**:

- Location: closest to the household.
- Image: Ubuntu 24.04.
- Type: shared vCPU, 2 vCPU, 4 GB RAM.
- SSH key: yours. Leave password login off.
- Firewall: `impressipes`.
- Name: `impressipes`.
- Backups: turn the Backups option on if you want a daily disk snapshot as a coarse extra. It does not replace the logical dump below. A snapshot of a live Postgres disk is crash-consistent, not a clean `pg_dump`.

Copy the public IPv4 and IPv6. Create DNS records at your DNS host:

```text
recipes.example.com.   A      <ipv4>
recipes.example.com.   AAAA   <ipv6>
```

Wait until `dig +short recipes.example.com` prints that IPv4. Caddy cannot get a certificate before this works.

## Install Docker

SSH in as root, using the key you attached (`ssh root@<ipv4>`). Install Docker Engine from Docker's Ubuntu repository, plus git:

```bash
apt-get update
apt-get install -y ca-certificates curl git
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  > /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
docker compose version
```

Cap Docker's json logs so a chatty boot cannot fill the disk:

```bash
cat > /etc/docker/daemon.json <<'EOF'
{
  "log-driver": "json-file",
  "log-opts": { "max-size": "10m", "max-file": "3" }
}
EOF
systemctl restart docker
```

Confirm the clock is synced (`timedatectl`). Invite links and sign-in codes expire in real time; a drifted clock makes them fail early.

On a 2 GB type, add swap before the image build:

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
grep -q '/swapfile' /etc/fstab || echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

## Application files

```bash
git clone https://github.com/brianbancroft/impressipes.git /opt/impressipes
cd /opt/impressipes
openssl rand -hex 24
```

Create `/opt/impressipes/.env` (mode 600). Use your hex string, your address, and your Resend key:

```bash
umask 077
cat > /opt/impressipes/.env <<'EOF'
POSTGRES_PASSWORD=paste-the-hex-string
APP_HOST=recipes.example.com
APP_URL=https://recipes.example.com
PUBLIC_URL=https://recipes.example.com
BOOTSTRAP_ADMIN_EMAIL=you@example.com
RESEND_API_KEY=re_your_key
MAIL_FROM="Impressipes <noreply@example.com>"
EOF
```

Create `/opt/impressipes/Caddyfile`:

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

Create `/opt/impressipes/compose.yaml`:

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

The app image has no shell, so it has no container health check. Postgres uses `pg_isready`, which exists in `postgres:17-alpine`. `sslmode=disable` is the private Docker network; the database port is not on the public interface. Caddy's `caddy_data` volume holds certificates. The `photos` volume, mounted on the app at `/data`, holds recipe photos. `IMAGE_DIR` stays `/data/images`, which is what the Dockerfile sets.

`.env`, `Caddyfile`, and `compose.yaml` are yours. `git pull` leaves untracked files in place. Do not commit `.env`.

## Start

```bash
cd /opt/impressipes
docker compose up -d --build
docker compose logs -f app
```

The first build takes several minutes. The boot log must include:

```text
database migrated
listening on :8080
```

Then:

```bash
curl -fsS https://recipes.example.com/healthz
curl -fsS -o /dev/null -w '%{http_code}\n' https://recipes.example.com/
```

Expect `{"status":"ok"}` and `200`. `/healthz` does not check Postgres; `database migrated` does.

## First run and invites

The same log prints:

```text
first run: open /invite/<token> to create the admin account
```

With Resend configured, that URL is also mailed to `BOOTSTRAP_ADMIN_EMAIL` (`bootstrap invite emailed to ...`). Open `https://recipes.example.com/invite/<token>`. The first person to create an account (name, color, email, password of at least 10 characters) is the admin and is signed in. Confirm the email from the message so other browsers can use the password.

Invite the rest of the household from **Family** (`/admin`). Invites last 7 days. There is no public registration.

The admin token is in the server log until it is used. `docker compose logs` on this VM is sensitive until then.

A Mailpit trial, instead of Resend, is the same as in the [Compose guide](docker-compose.md#email): set `SMTP_ADDR=mailpit:1025`, leave the Resend variables empty, and start with `docker compose --profile mailpit up -d`. The inbox is on the server at `http://127.0.0.1:8025` (SSH tunnel: `ssh -L 8025:127.0.0.1:8025 root@<ipv4>`).

## Recipe photos

Uploads land on the `impressipes_photos` volume at `/data/images/<uuid>/{thumb,large}.webp`. The first time Docker creates that named volume it copies `/data` from the image, owned by uid 65532, which is the distroless `nonroot` user. Leave the volume as a named volume.

A separate Hetzner Volume is optional. Attach it, format it, and mount it on the host (for example `/mnt/impressipes`). Then chown it before switching the compose mount, because a bind mount does not copy the image directory:

```bash
mkdir -p /mnt/impressipes/images
chown -R 65532:65532 /mnt/impressipes
```

Change the app service volume to `/mnt/impressipes:/data` and recreate the app. Stay on the named volume unless you have a reason to move the disk.

## Passkeys and the iOS app

Keep `APP_URL` on the hostname you just issued a certificate for, before anyone adds a passkey. Apple setup is in the [index](README.md#optional-passkeys-sign-in-with-apple-and-the-ios-app). Extra variables go in `.env` and in the app `environment:` list, then `docker compose up -d`.

## Upgrades

```bash
cd /opt/impressipes
./backup.sh
git pull
docker compose up -d --build
docker compose logs -f app
```

`backup.sh` is created in the next section; take some dump before the first upgrade even if the script is not scheduled yet. The new process applies pending goose migrations and logs `database migrated`. Schema changes are forward-only from the app's point of view: the image does not run down migrations.

`apt-get update && apt-get upgrade` on the host is independent of app upgrades. Reboot when the kernel changes, then `docker compose up -d` if the daemon did not restart the stack.

## Backup and restore

Logical backups are the ones you can restore onto a new server. Disk snapshots are the extra copy.

Save `/opt/impressipes/backup.sh`:

```bash
#!/usr/bin/env bash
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
chmod 700 /opt/impressipes/backup.sh
/opt/impressipes/backup.sh
```

Check that both files have content:

```bash
tar tzf /opt/impressipes/backups/photos-*.tgz | head
docker run --rm -i postgres:17-alpine pg_restore -l \
  < /opt/impressipes/backups/impressipes-*.dump | head
```

Run it every night and copy it off the VM. A Hetzner Storage Box, or any other SSH host, is enough:

```bash
crontab -e
```

```cron
15 3 * * * /opt/impressipes/backup.sh && rsync -a /opt/impressipes/backups/ user@backup-host.example.com:impressipes-backups/
```

Restore on a machine that already has the stack running (empty database and volumes). Stop the app, load a matching pair of files, fix ownership, start the app:

```bash
cd /opt/impressipes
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

Sign in and open a recipe photo before you delete the old server. To move to a new VM: create it with this guide, copy `backups/` across, restore, then move the DNS records.

Hetzner Backups, if you enabled them, restore the whole disk from the Cloud Console. Use them when the VM will not boot. Prefer `pg_restore` plus the photo tarball when the database is corrupt and the VM is fine.

## Troubleshooting

| What you see | What it means |
| --- | --- |
| SSH times out | The firewall source for port 22 is not your current IP, or you are on the wrong address. The Cloud Console web console still works. |
| `curl` to the site hangs or Caddy logs ACME failures | Port 80 or 443 is missing from the firewall, DNS points elsewhere, or `APP_HOST` does not match the record. |
| Build dies with `Killed` | Add the swap file above and run `docker compose build` again. |
| `database migrated` never appears | `DATABASE_URL` did not reach the container. `docker compose exec app` will not work (no shell); `docker compose config` shows the rendered environment. |
| `permission denied` on upload | The photo volume is root-owned. `docker run --rm -v impressipes_photos:/data alpine:3.21 chown -R 65532:65532 /data`, then retry the upload. |
| Disk full | `docker system df` and `df -h`. Log rotation is capped; old images remain until `docker image prune`. The `backups/` directory is on this disk too, which is why rsync matters. |
| Everyone is rate-limited together | Expected if they share an IP. The limiter keys off the last `X-Forwarded-For` value. Wait 15 minutes. |

```bash
docker compose ps
docker compose logs --tail=200 app
docker compose exec db psql -U impressipes -d impressipes -c '\dt'
```

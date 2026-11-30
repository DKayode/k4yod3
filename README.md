# k4yod3

VPS configuration for apps served under `*.k4yod3.com`.

**Model.** Host-installed nginx terminates TLS (Let's Encrypt via certbot) and reverse-proxies each `<sub>.k4yod3.com` to a per-app container bound to a loopback port. Each app's repo owns its own compose overlay that publishes its upstream port; this repo owns the nginx site config and the scripts to install it.

## Layout

```
nginx/sites-available/   one .conf per subdomain
scripts/
  bootstrap-vps.sh       one-time per VPS — install nginx, certbot, docker, ufw rules
  enable-site.sh         per-app — issue cert (first run) + symlink + reload
```

## First-time VPS setup

```sh
sudo git clone git@github.com:DKayode/k4yod3.git /root/k4yod3
sudo /root/k4yod3/scripts/bootstrap-vps.sh
```

The clone path matters: `enable-site.sh` symlinks from wherever the repo sits
into `sites-enabled`, so moving the repo later breaks every enabled site. On the
current VPS it lives at `/root/k4yod3`.

Tested on Debian/Ubuntu. Re-running is safe.

## Adding an app

1. Add the site config at `nginx/sites-available/<sub>.k4yod3.com.conf` (model it on `nook.k4yod3.com.conf`).
2. Point DNS `<sub>.k4yod3.com` at the VPS and wait for it to resolve.
3. Start the app stack on the VPS so its loopback upstream is live (see per-app section below).
4. Enable the nginx site:
   ```sh
   sudo /root/k4yod3/scripts/enable-site.sh <sub> --email you@example.com
   # apex of another domain, e.g. mineor.bj:
   sudo /root/k4yod3/scripts/enable-site.sh @ --domain mineor.bj
   ```
   `--email` is required only on first issuance. Subsequent runs skip certbot and just refresh the symlink + reload.

## Apps

| Subdomain | Upstream | Source repo | Compose file |
|---|---|---|---|
| `nook.k4yod3.com` | `127.0.0.1:3001` (Next.js, `web` container) | [DKayode/Nook](https://github.com/DKayode/Nook) | `deploy/docker-compose.host-nginx.yml` |
| `stride.k4yod3.com` | `127.0.0.1:3002` (static PWA, Vite build) | — | — |
| `btp.k4yod3.com` | `127.0.0.1:3003` (Next.js, `web` container) | ChantierPro (`daadjibi/btp`) | `deploy/docker-compose.yml` |
| `medurgiax.k4yod3.com` | `127.0.0.1:3004` (FastAPI, `api`) for `/api/`, `/docs`, `/healthz`; `127.0.0.1:3005` (static web app) for the rest | [DKayode/medurgiax-backend](https://github.com/DKayode/medurgiax-backend) | `deploy/docker-compose.yml` |
| `mineor.k4yod3.com` | `127.0.0.1:3006` (Laravel API: stack nginx + PHP-FPM) for everything; `127.0.0.1:3007` (Laravel Reverb) for `/app/` WebSockets | [DKayode/mineor-gaz](https://github.com/DKayode/mineor-gaz) | `infra/` (production overlay to come, GAZ-110) |
| `mineor.bj` | same as `mineor.k4yod3.com` (shared routing in `nginx/snippets/mineor-app.conf`) — production domain of Mineor Gaz | [DKayode/mineor-gaz](https://github.com/DKayode/mineor-gaz) | `infra/compose.prod.yaml` |
| `api.pro.mineor.bj` | `127.0.0.1:3010` (Mineor Pro Laravel API, `app` container: Apache + PHP) | mineor-backend | `infra/compose.prod.yaml` |
| `admin.pro.mineor.bj` | `127.0.0.1:3011` (Mineor Pro admin, Angular SPA in nginx-unprivileged) | mineor-frontend | `infra/compose.prod.yaml` |
| `pro.mineor.bj` | none: redirects only (`/points-de-vente` → 301 to `api.pro.mineor.bj/points-de-vente`, anything else → 302 to the same path on the API) | — | — |

### nook deploy (host-nginx mode)

Use the `host-nginx` overlay *instead of* `prod.yml` so the bundled Caddy service is skipped and `web` is republished on `127.0.0.1:3001`:

```sh
cd /srv/nook
docker compose -f docker-compose.yml -f deploy/docker-compose.host-nginx.yml pull
docker compose -f docker-compose.yml -f deploy/docker-compose.host-nginx.yml up -d
sudo /root/k4yod3/scripts/enable-site.sh nook --email you@example.com
```

`.env` must set `NEXTAUTH_URL=https://nook.k4yod3.com` and `AUTH_TRUST_HOST=true` — nginx terminates TLS, so Next sees plain HTTP from the proxy and Auth.js otherwise rejects the cookie.

### btp deploy (ChantierPro)

Gestion de chantier for Beninese BTP firms. A single compose file — unlike nook
there is no bundled proxy to switch off, so the container binds `127.0.0.1:3003`
directly and nginx does the rest.

```sh
cd /srv/btp
cp deploy/.env.example deploy/.env   # first time only, then fill it in
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --build
sudo /root/k4yod3/scripts/enable-site.sh btp --email you@example.com
```

Two things about this app are easy to get wrong:

**The Supabase URL and anon key are baked into the image at build time.** Next
inlines every `NEXT_PUBLIC_*` value into the client bundle, so changing the
Supabase project means `up -d --build`, not a restart. They are also passed as
run-time environment because the server half reads them from the process.

**`NEXT_PUBLIC_APP_URL` must be `https://btp.k4yod3.com`.** It is what the weekly
share links are built from, and those links go to owners abroad over WhatsApp —
get it wrong and every one of them points nowhere.

The site config adds two rules beyond the usual pattern: `/r/` (the public report
links) carries `X-Robots-Tag: noindex`, since those URLs get forwarded into group
chats and must not end up in a search index; and `/api/jobs/rapport-hebdo` is
restricted to loopback, so the weekly cron endpoint is not reachable from outside
the VPS at all.

Schedule the weekly run from the VPS itself — from outside, nginx will refuse it:

```sh
# /etc/cron.d/chantierpro — Sunday 20:00
0 20 * * 0 root curl -fsS -X POST http://127.0.0.1:3003/api/jobs/rapport-hebdo \
  -H "Authorization: Bearer $CRON_SECRET" >/dev/null
```

### medurgiax deploy (test server)

Backend of the MedUrgiaX triage / telemedicine app: FastAPI + Postgres, the API
bound to `127.0.0.1:3004`. The VPS has no GitHub key for this repo, so the code
is copied from a dev machine.

```sh
rsync -a --delete --exclude .venv --exclude .git --exclude deploy/.env \
  medurgiax-backend/ root@217.160.9.92:/srv/medurgiax-backend/
cd /srv/medurgiax-backend/deploy
./setup.sh medurgiax.k4yod3.com      # first time only: writes .env with fresh secrets
docker compose up -d --build         # migrations run when the API starts
cd /srv/medurgiax-frontend/deploy   # web app, copied the same way
API_BASE_URL=https://medurgiax.k4yod3.com docker compose up -d --build
sudo /root/k4yod3/scripts/enable-site.sh medurgiax --email you@example.com
```

**Test data only.** It handles health data and this VPS is not HDS-certified.
**Back up `deploy/.env`** off the server: losing `DATA_ENCRYPTION_KEY` makes the
encrypted columns unreadable.

### mineor deploy (Mineor Gaz API)

Laravel API for the gas-delivery platform (Bénin). Working domain until
`mineor.bj` is wired in. The stack publishes two loopback ports:

- `127.0.0.1:3006` — the stack's nginx in front of PHP-FPM (API, public pages
  such as account deletion for Google Play);
- `127.0.0.1:3007` — Laravel Reverb. Clients connect to
  `wss://mineor.k4yod3.com/app/<REVERB_APP_KEY>` on 443.

The stack lives in the mineor-gaz repo (`infra/compose.prod.yaml`); the VPS has
no GitHub key for it, so it is deployed from a dev machine with
`infra/deploy/deploy.sh` (rsync to `/srv/mineor-gaz`, build on the VPS,
migrations, health check). Secrets are in `/srv/mineor-gaz/infra/.env.production`,
created once by `infra/deploy/setup-env.sh` — **back it up off the server**:
`APP_KEY` encrypts stored ID documents.

```sh
# from a mineor-gaz checkout on a dev machine
infra/deploy/deploy.sh
# first time only, on the VPS (cert issued 2026-11-13 on the existing certbot account)
sudo /root/k4yod3/scripts/enable-site.sh mineor --email you@example.com
```

It runs as `APP_ENV=staging` until real SMS (Infobip) is configured: the API
refuses the `log` SMS driver in production. Laravel trusts the private Docker
ranges via `TRUSTED_PROXIES`, so it sees HTTPS and the client IP from the
headers nginx sets. `/horizon` is loopback only: open it through
`ssh -L 3006:127.0.0.1:3006 root@217.160.9.92`.

### mineor.bj (production domain)

`nginx/sites-available/mineor.bj.conf` serves the same stack as `mineor.k4yod3.com`;
both include `nginx/snippets/mineor-app.conf`, so routing changes go in the snippet
once. Only the apex resolves (no `www.`). HSTS is sent **without** `includeSubDomains`
on the apex: other `*.mineor.bj` hosts (mail provider, webmail) are not ours to force
onto HTTPS. Enabled with `enable-site.sh @ --domain mineor.bj` (certbot reuses the
VPS account; no email was registered).

### Mineor Pro (api.pro.mineor.bj + admin.pro.mineor.bj)

Two repos, two stacks, two sites. Ports 3008/3009 are already held on the VPS by the
`mineor-gaz-production` stack (`/srv/mineor-gaz-production`: web on 3008, Reverb on 3009), hence 3010/3011. Both default to other ports (8000 / 8081); on this VPS
set them in each repo's `infra/.env.production`:

| Repo | Variable | Value |
|---|---|---|
| mineor-backend | `APP_PORT` | `3010` |
| mineor-backend | `APP_URL` | `https://api.pro.mineor.bj` |
| mineor-backend | `FRONTEND_URL`, `CORS_ALLOWED_ORIGINS` | `https://admin.pro.mineor.bj` |
| mineor-backend | `HEALTHCHECK_URL` | `https://api.pro.mineor.bj/up` |
| mineor-frontend | `WEB_PORT` | `3011` |
| mineor-frontend | `API_URL` | `https://api.pro.mineor.bj/api` (baked in at build: changing it means a rebuild) |
| mineor-frontend | `API_ORIGIN` | `https://api.pro.mineor.bj` |
| mineor-frontend | `HEALTHCHECK_URL` | `https://admin.pro.mineor.bj/healthz` |

Skip the `deploy/nginx/*.conf` + `certbot --nginx` steps of the apps' own `infra/README.md`:
the sites live here. Once DNS for both names points at the VPS and the stacks are up:

```sh
sudo /root/k4yod3/scripts/enable-site.sh api.pro --domain mineor.bj
sudo /root/k4yod3/scripts/enable-site.sh admin.pro --domain mineor.bj
```

Deployed 2026-11-17 as user `mineor` in `/opt/mineor/mineor-{backend,frontend}` (read-only
GitHub deploy keys in `/home/mineor/.ssh`, aliases `github-mineor-backend|frontend`). Redeploy:

```sh
sudo -iu mineor /opt/mineor/mineor-backend/infra/deploy/deploy.sh main
sudo -iu mineor /opt/mineor/mineor-frontend/infra/deploy/deploy.sh main
```

`mineor`'s crontab runs the daily DB backup (`/var/backups/mineor-backend`) and both
healthchecks; logs in `/var/log/mineor/`. **Back up `infra/.env.production` off the server**:
`APP_KEY` and the DB password were generated there. Don't run the apps' `setup-server.sh` on
this VPS: it enables ufw with deny-incoming, which would cut LiveKit (host network, 3478/udp,
7881/tcp, media UDP) for medurgiax.

`pro.mineor.bj` is a redirect-only host for the public map of points of sale. It needs DNS
`pro.mineor.bj A 217.160.9.92` first, then `sudo /root/k4yod3/scripts/enable-site.sh pro --domain mineor.bj`.

The API site rate-limits `/api/auth/(login|request-code|verify-code|forgot-password|reset-password)`
to 30 req/min/IP and everything else to 20 req/s/IP, and hides `/docs/` (open it through
`ssh -L 3010:127.0.0.1:3010 root@217.160.9.92`). The FedaPay webhook is
`https://api.pro.mineor.bj/api/webhooks/fedapay`. Security headers of the admin (CSP…) come from
its container; the host only adds HSTS. An IP allow-list for the admin is ready to uncomment
in `admin.pro.mineor.bj.conf`.

## Renewal

certbot installs a systemd timer (`certbot.timer`) that runs `renew` twice daily. Verify with `sudo systemctl list-timers | grep certbot`; dry-run with `sudo certbot renew --dry-run`. Renewed certs are picked up by nginx automatically via certbot's deploy hook.

# k4yod3

Small VPS infrastructure repo: bash scripts + nginx site configs for hosting per-app Docker containers behind a TLS-terminating host nginx. No application code; no package manager.

## Stack

- Host nginx terminates TLS via Let's Encrypt / certbot.
- Each app runs in its own Docker container bound to a loopback port; nginx reverse-proxies to it.
- Two helper scripts in `scripts/` glue it together.

## Layout

- `nginx/sites-available/` — per-site nginx config, one `.conf` per hostname.
- `nginx/snippets/` — routing shared by several hostnames of one app (included by absolute path `/root/k4yod3/...`).
- `scripts/bootstrap-vps.sh` — one-time VPS setup.
- `scripts/enable-site.sh` — per-app cert issuance + symlink into `sites-enabled` + nginx reload. Uses the ACME stub trick so cert issuance works before the real config is enabled.

## Workflows

- Validate nginx config: `sudo nginx -t`
- Lint scripts: `shellcheck scripts/*.sh`
- Test cert renewal: `sudo certbot renew --dry-run`
- Deploy on the VPS: `git pull` in `/root/k4yod3` (that is where it is cloned — the nginx symlinks point there), then re-run `enable-site.sh` for any affected site.

## Conventions

- Upstreams are loopback-only (`127.0.0.1:<port>`). Never expose app containers directly.
- Each site uses the two-server-block pattern (port 80 redirect → port 443 TLS).
- Scripts are idempotent — safe to re-run.
- TLS settings follow the Mozilla intermediate profile.

## Current apps

| Host | Upstream |
| --- | --- |
| nook.k4yod3.com | loopback Docker container (see site conf) |
| stride.k4yod3.com | `127.0.0.1:3002` — static PWA (Vite build) in Docker container |
| btp.k4yod3.com | `127.0.0.1:3003` — ChantierPro, Next.js SSR in Docker container |
| medurgiax.k4yod3.com | `127.0.0.1:3004` — MedUrgiaX FastAPI backend + Postgres for `/api/`, `/docs`, `/healthz`; `127.0.0.1:3005` — static web app for the rest (test data only) |
| mineor.k4yod3.com | `127.0.0.1:3006` — Mineor Gaz Laravel API (stack nginx + PHP-FPM); `127.0.0.1:3007` — Laravel Reverb for `/app/` WebSockets |
| mineor.bj | same upstreams as mineor.k4yod3.com, via `nginx/snippets/mineor-app.conf` (production domain; HSTS without includeSubDomains on the apex) |
| api.pro.mineor.bj | `127.0.0.1:3010` — Mineor Pro Laravel API (mineor-backend; Apache + PHP); rate limits on `/api/auth/*`, `/docs/` hidden |
| admin.pro.mineor.bj | `127.0.0.1:3011` — Mineor Pro admin, Angular SPA (mineor-frontend); CSP set by the container, host adds HSTS only |
| pro.mineor.bj | redirects only: `/points-de-vente` → 301 `api.pro.mineor.bj/points-de-vente`, rest → 302 same path on the API (needs DNS A record first) |

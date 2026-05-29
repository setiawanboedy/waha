# WAHA Production Setup

This project is configured for a production-oriented Docker deployment based on the official WAHA Docker, Security, Configuration, Storage, HTTPS, and Update documentation.

## What Is Set Up

- Local development uses `docker-compose.local.yaml` with `.env.local`.
- WAHA runs from `docker-compose.prod.yaml`.
- The Docker image uses the official `devlikeapro/waha:latest-2026.4.3` release.
- WAHA is available only on the internal Docker network and is not published to the host.
- Nginx runs as a separate Docker container and listens on `127.0.0.1:4444`.
- Cloudflare Zero Trust / Tunnel should forward `waha.yubee.id` to `http://127.0.0.1:4444`.
- API access requires `X-Api-Key` (integrations send the header themselves).
- `.env.production` stores `WAHA_API_KEY` as a SHA512 hash and `WAHA_API_KEY_PLAIN` for nginx dashboard proxying.
- Dashboard is enabled with a strong generated password.
- Swagger is disabled by default for production and uses a separate password.
- Session data persists in `./sessions`.
- Media data persists in `./media`.
- Logs use JSON format and Docker log rotation.
- QR codes are not printed to logs.
- `/ping` and `/health` are excluded from API key auth for health checks.
- Active Nginx config is in `deploy/nginx/waha.conf`.
- Local Nginx config is in `deploy/nginx/waha.local.conf`.
- Nginx applies basic rate limiting to `/api/` and `/dashboard/`.

## Local

Start the local stack:

```bash
docker compose -f docker-compose.local.yaml up -d
```

Local URLs:

```bash
http://localhost:4444/
http://localhost:4444/dashboard/
```

Production dashboard URL (use HTTPS and the trailing slash):

```bash
https://waha.yubee.id/dashboard/
```

Do not use `http://waha.yubee.id/dashboard` without the trailing slash in production. WAHA may redirect to port `4444`, which is only bound on the server host and is not reachable through Cloudflare.

Local mode uses `.env.local` and injects the plain API key in `deploy/nginx/waha.local.conf`. Production injects it from `WAHA_API_KEY_PLAIN` via `deploy/nginx/waha.conf.template`.

## First Deploy

Set the public URL in `.env.production`:

```bash
WAHA_BASE_URL=https://waha.yubee.id
```

Start the stack:

```bash
docker compose -f docker-compose.prod.yaml up -d
```

Check status:

```bash
docker compose -f docker-compose.prod.yaml ps
docker compose -f docker-compose.prod.yaml logs --since 1h
```

Configure Cloudflare Zero Trust / Tunnel to send `waha.yubee.id` to:

```bash
http://127.0.0.1:4444
```

Send the configured plain API key as:

```bash
X-Api-Key: <plain-api-key>
```

Nginx proxies traffic to `http://waha:3000` over the internal Docker network, while Cloudflare handles public TLS at the edge.

## Dashboard API key (nginx injection)

Dashboard login (`WAHA_DASHBOARD_USERNAME` / `WAHA_DASHBOARD_PASSWORD`) is separate from API auth. The browser calls `/api/...` without sending `X-Api-Key` unless you configure it in the dashboard UI.

Production nginx injects the plain key on `/api/` and `/ws` (same idea as local) using `WAHA_API_KEY_PLAIN` from `.env.production`. Add it next to the hashed `WAHA_API_KEY`:

```bash
WAHA_API_KEY=sha512:<hash>
WAHA_API_KEY_PLAIN=<same-plain-key-used-for-curl>
```

Recreate nginx after changing the key:

```bash
docker compose -f docker-compose.prod.yaml up -d nginx
```

Verify (should be 200 without sending a header yourself; nginx adds it):

```bash
curl -i https://waha.yubee.id/api/version
```

If you still see `401`, `WAHA_API_KEY_PLAIN` is missing, wrong, or nginx was not recreated. Anyone who can reach `/api/` through your edge receives full API access via this header injection, so keep Cloudflare Access / firewall restrictions in place.

## Security Checks

The API should reject missing or wrong API keys:

```bash
curl -i https://waha.yubee.id/api/sessions
curl -i -H 'X-Api-Key: wrong' https://waha.yubee.id/api/sessions
```

The API should accept the generated key:

```bash
curl -i -H 'X-Api-Key: <plain-api-key>' https://waha.yubee.id/api/sessions
```

Health endpoints should work without an API key:

```bash
curl -i https://waha.yubee.id/ping
curl -i https://waha.yubee.id/health
```

## Updates

Pull the pinned image again:

```bash
docker compose -f docker-compose.prod.yaml pull
docker compose -f docker-compose.prod.yaml up -d
```

## Optional Hardening

- Put firewall rules in front of Nginx and allow only ports `80` and `443`.
- Keep WAHA unpublished from the host and reachable only through the Docker network.
- Keep Nginx bound to `127.0.0.1:4444` unless another local service such as `cloudflared` needs a different bind.
- Keep Swagger disabled unless actively needed.
- Rotate the API key, dashboard password, and Swagger password periodically.
- Use session-scoped API keys from Dashboard/Keys API for integrations instead of sharing the admin API key.
- Tighten the Nginx `limit_req` values and add IP allowlisting if only a few systems should call the API.
- For larger WAHA Plus deployments, prefer PostgreSQL session storage and S3-compatible media storage.

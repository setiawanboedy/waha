# WAHA Production Setup

This project is configured for a production-oriented Docker deployment based on the official WAHA Docker, Security, Configuration, Storage, HTTPS, and Update documentation.

## What Is Set Up

- Local development uses `docker-compose.local.yaml` with `.env.local`.
- WAHA runs from `docker-compose.prod.yaml`.
- The Docker image uses the official `devlikeapro/waha:latest-2026.4.3` release.
- WAHA is available only on the internal Docker network and is not published to the host.
- Nginx runs as a separate Docker container and listens on `127.0.0.1:4444`.
- Cloudflare Zero Trust / Tunnel should forward `waha.yubee.id` to `http://127.0.0.1:4444`.
- API access requires `X-Api-Key`.
- `.env.production` stores `WAHA_API_KEY` as a SHA512 hash.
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

Local mode uses `.env.local` and injects the plain API key only for localhost dashboard/API convenience.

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

Nginx proxies traffic to `http://waha:3000` over the internal Docker network, while Cloudflare handles public TLS at the edge. Production does not inject the API key at the proxy layer.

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

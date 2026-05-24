# WAHA Production Setup

This project is configured for a production-oriented Docker deployment based on the official WAHA Docker, Security, Configuration, Storage, HTTPS, and Update documentation.

## What Is Set Up

- WAHA runs from `docker-compose.prod.yaml`.
- The Docker image uses the official `devlikeapro/waha:2026.4.3` release.
- WAHA is available only on the internal Docker network and is not published to the host.
- Nginx runs as a separate Docker container and is the only public entrypoint on ports `80` and `443`.
- API access requires `X-Api-Key`.
- `.env` stores `WAHA_API_KEY` as a SHA512 hash.
- Dashboard is enabled with a strong generated password.
- Swagger is disabled by default for production.
- Session data persists in `./sessions`.
- Media data persists in `./media`.
- Logs use JSON format and Docker log rotation.
- QR codes are not printed to logs.
- `/ping` and `/health` are excluded from API key auth for health checks.
- Active Nginx config is in `deploy/nginx/waha.conf`.
- Nginx applies basic rate limiting to `/api/` and `/dashboard/`.

## First Deploy

Set the public URL in `.env`:

```bash
WAHA_BASE_URL=https://waha.yubee.id
```

Before starting, update `deploy/nginx/waha.conf`:

- place your TLS files under:
  - `deploy/nginx/certs/live/waha.yubee.id/fullchain.pem`
  - `deploy/nginx/certs/live/waha.yubee.id/privkey.pem`
- if you use ACME webroot validation, serve the challenge files from `deploy/nginx/www`

Start the stack:

```bash
docker compose -f docker-compose.prod.yaml up -d
```

Check status:

```bash
docker compose -f docker-compose.prod.yaml ps
docker compose -f docker-compose.prod.yaml logs --since 1h
```

Send the configured plain API key as:

```bash
X-Api-Key: <plain-api-key>
```

Nginx proxies traffic to `http://waha:3000` over the internal Docker network, so WAHA itself is not exposed on a host port.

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
- Keep Swagger disabled unless actively needed.
- Rotate the API key, dashboard password, and Swagger password periodically.
- Use session-scoped API keys from Dashboard/Keys API for integrations instead of sharing the admin API key.
- Tighten the Nginx `limit_req` values and add IP allowlisting if only a few systems should call the API.
- For larger WAHA Plus deployments, prefer PostgreSQL session storage and S3-compatible media storage.

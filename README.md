# Breeze RMM — Self-Hosted Deployment

Versioned Docker Compose deployment for a self-hosted [Breeze RMM](https://docs.breezermm.com) instance. This repository holds the deployment configuration only — no application source, no secrets.

## Current configuration

| Setting | Value |
|---|---|
| Breeze version | **0.131.0** (digest-pinned) |
| Hostname | `localhost` (self-signed Caddy certificate) |
| Reverse proxy | Bundled Caddy — HTTPS on `443`, HTTP on `8088` |
| Storage | Docker named volumes |
| Database | Postgres 16 (`pgvector/pgvector:pg16`), host-side port `5434` |
| Cache / queue | Redis 8 (internal only) |
| Mode | Self-hosted (`IS_HOSTED=false`) |
| Registration | Disabled (`ENABLE_REGISTRATION=false`) |
| Integrations | Email, S3, TURN, M365, AI — all disabled |

### Why Caddy is on port 8088

This host already runs another Docker service on port 80. Caddy is therefore published on **host port 8088 → container port 80** for HTTP, while **HTTPS remains on 443**. Caddy redirects all HTTP traffic to HTTPS automatically, so the dashboard is always reached at `https://localhost` — the port mapping only affects plain HTTP.

## Prerequisites

- Docker Engine 24+ with the Compose v2 plugin
- `openssl`, `curl`, `awk`, `sed`, `df` (only for the guided installer)
- 4 CPU cores, **≥ 8 GB RAM**, 50+ GB free disk (this host has 7.8 GB — Breeze runs but warns)

## First-time setup

1. **Create the environment file:**

   ```bash
   cp .env.example .env
   ```

2. **Fill in secrets.** Two supported paths:

   - **Guided installer (recommended)** — downloads templates, generates every secret in the right format, verifies the signed image inventory, and starts the stack:

     ```bash
     bash guided-setup.sh
     ```

   - **Manual** — generate secrets yourself using the commands in `.env.example`. At minimum you must set: `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `JWT_SECRET`, `SESSION_SECRET`, `APP_ENCRYPTION_KEY`, `MFA_ENCRYPTION_KEY`, `AGENT_ENROLLMENT_SECRET`, `PARTNER_API_CURSOR_SIGNING_KEY`, `ENROLLMENT_KEY_PEPPER`, `MFA_RECOVERY_CODE_PEPPER`, `METRICS_SCRAPE_TOKEN`. The authoritative list is in the [Breeze environment variables reference](https://docs.breezermm.com/deploy/environment/).

3. **Start the stack:**

   ```bash
   docker compose up -d
   ```

   The API performs migrations and seeds the bootstrap admin user on first boot. Allow ~60 seconds for all services to become healthy.

## Accessing the dashboard

| Endpoint | URL |
|---|---|
| Dashboard | `https://localhost` — accept the self-signed certificate warning |
| Health check | `https://localhost/health` |
| HTTP → HTTPS redirect | `http://localhost:8088` returns 308 to `https://localhost` |

**Bootstrap admin credentials** are in `.env` on the first run:

```ini
BREEZE_BOOTSTRAP_ADMIN_EMAIL=admin@example.com
BREEZE_BOOTSTRAP_ADMIN_PASSWORD=<generated>
```

> After the first successful sign-in, remove `BREEZE_BOOTSTRAP_ADMIN_EMAIL`, `BREEZE_BOOTSTRAP_ADMIN_PASSWORD`, and `BREEZE_BOOTSTRAP_ADMIN_NAME` from `.env`, then run `docker compose up -d api` to recreate the API container. The one-time credentials should not remain in the running environment.

## Common operations

```bash
# Service status
docker compose ps

# Follow API logs
docker compose logs -f api

# Follow Caddy (TLS / routing) logs
docker compose logs -f caddy

# Stop the stack (keeps data volumes)
docker compose down

# Restart a single service after an .env change
docker compose up -d api
```

## Upgrading

Breeze images are **digest-pinned**. Editing `BREEZE_VERSION` alone will not change what runs — `docker compose pull` will simply re-fetch the digest you already have.

Use the guided installer's upgrade path:

```bash
bash guided-setup.sh --upgrade <version>
```

This verifies the signed image inventory for the target release and rewrites `BREEZE_VERSION` plus all four `BREEZE_*_IMAGE_REF` digests in a single atomic update. See the [Breeze upgrade guide](https://docs.breezermm.com/deploy/upgrades/) for details.

## Repository layout

```
.
├── docker/
│   ├── Caddyfile.prod        # Reverse-proxy routing (read-only mount)
│   └── secrets/              # Runtime secret mounts (placeholder only)
├── release-manifest/         # Signed image inventory for the pinned release
├── scripts/
│   └── release/
│       └── verify-release-images.sh
├── docker-compose.yml        # Stack definition
├── .env.example              # Template — no real secrets
├── guided-setup.sh           # Installer / upgrader
└── README.md                 # This file
```

## What is **not** in this repository

- **`.env`** — contains every runtime secret. Excluded by `.gitignore`. Never commit it.
- **`docker/secrets/*`** — runtime secret mounts, also excluded.
- **`*.bak.*`** — timestamped backups created by `guided-setup.sh`, excluded.
- **Runtime data** — held in Docker named volumes (`breeze_postgres_data`, `breeze_redis_data`, `breeze_caddy_data`, `breeze_api_data`, `breeze_binaries`). These are not part of the repo and survive `docker compose down`.

If `.env` ever appears in this repository's history, treat every secret in it as compromised: rotate `POSTGRES_PASSWORD`, `REDIS_PASSWORD`, `JWT_SECRET`, `SESSION_SECRET`, `APP_ENCRYPTION_KEY`, `MFA_ENCRYPTION_KEY`, `AGENT_ENROLLMENT_SECRET`, `PARTNER_API_CURSOR_SIGNING_KEY`, `ENROLLMENT_KEY_PEPPER`, `MFA_RECOVERY_CODE_PEPPER`, `METRICS_SCRAPE_TOKEN`, `GRAFANA_ADMIN_PASSWORD`, and `BREEZE_BOOTSTRAP_ADMIN_PASSWORD`, then purge history with `git filter-repo`.

## Configuration notes

- **`POSTGRES_PORT=5434`** — reserved for host-side tooling (e.g. `psql`, a GUI client, backup scripts). The bundled Compose file does not publish the Postgres port to the host by default, so this value is used only if you explicitly expose the port for local access.
- **Self-signed certificate** — Caddy generates it for `localhost` automatically. Browsers warn on every visit until you trust it. There is no public CA in use, so no Let's Encrypt dependencies and no port-80 reachability requirement.
- **Trusted proxy** — the API trusts `X-Forwarded-For` only from the bundled Caddy at `172.31.0.10/32` on the `breeze` Docker network. If you ever front the API with a different proxy, update `TRUSTED_PROXY_CIDRS` in `.env` to match the new peer.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Bind for 0.0.0.0:80 failed: port is already allocated` | Another container is publishing port 80 | Confirm the `caddy` service maps `'8088:80'` (not `'80:80'`) in `docker-compose.yml`; recreate with `docker compose up -d --force-recreate caddy` |
| API container unhealthy, logs show `CONFIGURATION VALIDATION FAILED` | A required env var is missing or malformed | The API log names the exact variable; fix it in `.env` and run `docker compose up -d api` |
| Signed in but immediately bounced back to login with “session expired” | Browser origin does not match `PUBLIC_APP_URL` or `CORS_ALLOWED_ORIGINS` | Browse to exactly the address in `PUBLIC_APP_URL`, or add your actual origin to `CORS_ALLOWED_ORIGINS` in `.env` and restart `docker compose up -d api` |
| Browser shows `ERR_SSL_PROTOCOL_ERROR` | Caddy has no certificate for the requested hostname | For `localhost` this should not happen; verify `BREEZE_DOMAIN=localhost` in `.env` and recreate Caddy |
| `curl -k https://localhost/health` returns connection refused | Caddy container is not running or not listening on 443 | Run `docker compose ps` — Caddy should show `healthy` with `0.0.0.0:443->443/tcp` |

For anything not covered above, see the [Breeze deployment documentation](https://docs.breezermm.com).

## License

Deployment configuration in this repository is provided as-is. The Breeze RMM application itself is licensed separately — see the [Breeze repository](https://github.com/LanternOps/breeze).
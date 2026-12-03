# DoorKing Gate Manager — Build-from-Source Docker Stack (`doorking-docker-dev`)

Build-from-source Docker Compose deployment stack for DoorKing Gate Manager. It tracks [`doorking-api`](https://github.com/rouing/doorking-api), [`doorking-webui`](https://github.com/rouing/doorking-webui), and [`doorking-mcp`](https://github.com/rouing/doorking-mcp) as Git submodules and builds their container images locally alongside PostgreSQL 18 (`postgres:18-alpine`) and Caddy 2.10+ (`caddy:2-alpine`).

## Choosing the right deployment repo

| Repository | How it runs | When to use |
|------------|-------------|-------------|
| **[`rouing/doorking-docker`](https://github.com/rouing/doorking-docker)** | Pulls prebuilt multi-arch images (`linux/amd64`, `linux/arm64`) from GitHub Container Registry (`ghcr.io`) | Fast production deployment and one-command upgrades (`docker compose pull && docker compose up -d`) without compiling TypeScript or bundling frontend assets on the host. |
| **[`rouing/doorking-docker-dev`](https://github.com/rouing/doorking-docker-dev)** *(this repo)* | Clones `api`, `web-ui`, and `mcp` as Git submodules and builds images from source | Building custom `web-ui` bundles with your own `VITE_FIREBASE_*` build arguments, testing unreleased submodule commits, or developing local patches across the stack. |

## Architecture & same-origin routing

All public traffic enters through the `proxy` container running **Caddy 2.10+**, which provides:

- Automatic Let's Encrypt HTTPS certificate provisioning (`cert_issuer acme`), plus zero-restart On-Demand TLS (`https:// { tls { on_demand } }`) gated by `http://api:8080/internal/caddy/ask` (`INTERNAL_HOSTS=api:8080`) for verified per-gate custom domains.
- **TLS 1.3 with NIST FIPS 203 post-quantum hybrid key exchange (`X25519MLKEM768`)** and **HTTP/3 (QUIC)** enabled automatically when serving HTTPS.
- Security response headers (`Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: same-origin`, and `Server` header removal).
- Unbuffered streaming (`flush_interval -1`) on `/api` and `/mcp` routes for Server-Sent Events (SSE) live updates, MJPEG camera streams, and Streamable HTTP MCP transport.

```text
Internet (HTTPS :443 TCP/UDP, HTTP :80)
  │
  ▼
proxy (caddy:2-alpine)
  ├── /api, /api/*, /.well-known/assetlinks.json, /download, /help, /privacy ──► api:8080 (built from ./api)
  │                                                                                └──► db:5432 (postgres:18-alpine)
  ├── /mcp, /mcp/*, /.well-known/oauth-*, /authorize, /token, /register,
  │   /revoke, /oauth/*                                                      ──► mcp:8081 (built from ./mcp)
  │                                                                                └──► http://api:8080
  └── /* (all other paths)                                                   ──► web-ui:8080 (built from ./web-ui)
```

| Service | Source / Image | Internal Port | Role |
|---------|----------------|---------------|------|
| `proxy` | `caddy:2-alpine` | `80`, `443/tcp`, `443/udp` | Same-origin edge reverse proxy, automatic HTTPS, PQC TLS, HTTP/3 |
| `api` | Built from `./api` submodule | `8080` | Headless Fastify REST API, DKS Cloud sync/transfer worker, camera capture, and `/download`, `/help`, `/privacy` pages (`stop_grace_period: 330s`) |
| `web-ui` | Built from `./web-ui` submodule | `8080` | Static React 19 + Material UI v9 Progressive Web App served by unprivileged nginx |
| `mcp` | Built from `./mcp` submodule | `8081` | Remote Streamable HTTP Model Context Protocol (MCP) server with OAuth 2.1 |
| `db` | `postgres:18-alpine` | `5432` | PostgreSQL 18 database (`doorking`) |

## Quick start

### Prerequisites

- Docker Engine 24+ with Docker Compose v2 (`docker compose`)
- Git (for cloning with submodules)
- A DNS `A` / `AAAA` record pointing your hostname (e.g., `gate.example.com`) to your host's public IP (e.g., `203.0.113.10`) if using automatic Let's Encrypt HTTPS

### 1. Clone with submodules

```bash
git clone --recurse-submodules https://github.com/rouing/doorking-docker-dev.git
cd doorking-docker-dev
```

*(If you already cloned without `--recurse-submodules`, run `git submodule update --init --recursive`.)*

### 2. Configure `.env`

```bash
cp .env.example .env && chmod 600 .env
```

Edit `.env` and set at minimum `POSTGRES_PASSWORD`, `PUBLIC_HOST`, and optionally `PUBLIC_IP` (for apex `A`/`AAAA` custom domain verification):

```dotenv
POSTGRES_PASSWORD=replace-with-a-strong-random-password
PUBLIC_HOST=gate.example.com
PUBLIC_IP=203.0.113.10
TZ=America/Chicago
```

### 3. Build and start the stack

```bash
docker compose up -d --build
```

Verify that all five services are running and healthy:

```bash
docker compose ps
```

Once running, sign in to the web UI at `https://gate.example.com` (or configure initial settings via the API / setup wizard).

## Configuration reference (`.env`)

All environment variables supported in `.env.example`:

| Variable | Default in `docker-compose.yml` | Description |
|----------|---------------------------------|-------------|
| `POSTGRES_PASSWORD` | *(required)* | Password for the PostgreSQL `doorking` role (passed to `api` via discrete `PGHOST`/`PGPORT`/`PGDATABASE`/`PGUSER`/`PGPASSWORD` variables so any special characters work without URL-encoding; `DATABASE_URL` remains supported for external/managed PostgreSQL). `docker compose` exits with an error if unset. |
| `PUBLIC_HOST` | `localhost` | Primary public hostname (without scheme) used for HTTPS certificates, WebAuthn RP ID, OIDC SSO callbacks, and MCP OAuth URLs (`MCP_PUBLIC_URL=https://${PUBLIC_HOST}`). |
| `PUBLIC_IP` | *(empty)* | Public IPv4/IPv6 address of this host (e.g., `203.0.113.10`); automatically populates `server.customDomains.aTargets` for single-host apex `A`/`AAAA` custom domain DNS verification. |
| `CUSTOM_DOMAINS_ENABLED` | `true` | Enable per-gate custom domain bindings (`gate_domains`) and **System Settings → Custom Domain** (`true` / `false`). |
| `CUSTOM_DOMAIN_CNAME_TARGET` | *(defaults to `PUBLIC_HOST`)* | Optional override for the expected CNAME target hostname checked during per-gate custom domain DNS verification (defaults to `PUBLIC_HOST`). |
| `CUSTOM_DOMAIN_A_TARGETS` | *(defaults to `PUBLIC_IP`)* | Optional comma-separated IPv4/IPv6 addresses allowed for apex/A/AAAA custom domain DNS verification on multi-IP or load-balanced deployments (overrides `PUBLIC_IP` when set). |
| `CUSTOM_DOMAIN_REQUIRE_TXT` | `true` | Require `_doorking-verify.<domain>` DNS TXT ownership verification (`doorking-verify=<token>`) before promoting a custom domain to `verified`. |
| `CADDY_SITE` | `${PUBLIC_HOST:-localhost}` | Optional override for the site address block in `Caddyfile` (defaults to `PUBLIC_HOST` for automatic Let's Encrypt HTTPS). Set to `:80` when running behind an upstream TLS-terminating reverse proxy. |
| `MCP_PUBLIC_URL` | `https://${PUBLIC_HOST:-localhost}` | Explicit external HTTPS issuer URL advertised by the `mcp` service in `/.well-known/oauth-*` metadata. |
| `EDGE_BIND_IP` | `0.0.0.0` | Host IP address where the `proxy` container binds HTTP/HTTPS ports (e.g., `0.0.0.0` or `127.0.0.1`). |
| `EDGE_HTTP_PORT` | `80` | Host TCP port mapped to container port `80` on `proxy`. |
| `EDGE_HTTPS_PORT` | `443` | Host TCP and UDP port mapped to container port `443` on `proxy` (TCP for HTTPS, UDP for HTTP/3). |
| `TZ` | `UTC` (`.env.example` sets `America/Chicago`) | IANA timezone passed to `db`, `api`, `mcp`, and `proxy` for scheduled transfers, holiday rules, and camera logs. |
| `DOORKING_ALLOW_WRITES` | `false` | Enables database write tools (`doorking_residents_write`, `doorking_codes_write`, `doorking_schedules_write`) on the `mcp` server when set to `true`. |
| `DOORKING_ALLOW_PHYSICAL` | `false` | Enables live DKS Cloud hardware sync/transfer and physical relay trigger tools (`doorking_sync_execute`, `doorking_relay_control`) on the `mcp` server when set to `true`. |
| `VITE_FIREBASE_API_KEY` | *(empty)* | Optional Firebase Web API key baked into `web-ui` at image build time. Leave empty for a zero-telemetry build. |
| `VITE_FIREBASE_AUTH_DOMAIN` | *(empty)* | Optional Firebase Auth domain build arg for `web-ui`. |
| `VITE_FIREBASE_PROJECT_ID` | *(empty)* | Optional Firebase project ID build arg for `web-ui`. |
| `VITE_FIREBASE_STORAGE_BUCKET` | *(empty)* | Optional Firebase storage bucket build arg for `web-ui`. |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | *(empty)* | Optional Firebase Cloud Messaging sender ID build arg for `web-ui`. |
| `VITE_FIREBASE_APP_ID` | *(empty)* | Optional Firebase Web App ID build arg for `web-ui`. |
| `VITE_FIREBASE_MEASUREMENT_ID` | *(empty)* | Optional Google Analytics / Firebase Measurement ID build arg for `web-ui`. |

## Host overrides & persistent volumes

### Persistent volumes

Docker Compose manages five named volumes so database state, uploaded files, OAuth registrations, and TLS certificates survive container rebuilds:

| Volume | Mounted in | Mount path | Contents |
|--------|------------|------------|----------|
| `pgdata` | `db` | `/var/lib/postgresql` | PostgreSQL 18 database cluster files |
| `doorking-data` | `api` | `/data` | API runtime data (captures, backups, APK downloads, optional `config.json`) |
| `mcp-data` | `mcp` | `/data` | Dynamic OAuth 2.1 client registrations (`/data/oauth-clients.json`) |
| `caddy-data` | `proxy` | `/data` | Automatic ACME / Let's Encrypt TLS certificates and keys |
| `caddy-config` | `proxy` | `/config` | Caddy runtime state |

### Customizing with `docker-compose.override.yml`

To add local volume mounts, environment variables, or port bindings without dirtying tracked files, create a `docker-compose.override.yml` file (Docker Compose merges it automatically):

```yaml
services:
  api:
    environment:
      DOORKING_CONFIG: /data/config.json
    volumes:
      - ./config.json:/data/config.json:ro
```

### Mounting a custom `config.json`

`doorking-api` stores operational configuration in PostgreSQL (`app_config`) and accepts environment variables, or you can supply a seed/override JSON file inside the `api` container by mounting it and setting `DOORKING_CONFIG=/data/config.json` as shown above.

### Running behind an external reverse proxy

If you already terminate TLS upstream (for example, on an existing Caddy, nginx, HAProxy, or Cloudflare Tunnel instance on the host):

1. In `.env`, set Caddy to listen on plain HTTP and bind only to localhost:
   ```dotenv
   PUBLIC_HOST=gate.example.com
   CADDY_SITE=:80
   EDGE_BIND_IP=127.0.0.1
   EDGE_HTTP_PORT=8088
   ```
2. Point your upstream reverse proxy for `gate.example.com` to `http://127.0.0.1:8088` with response buffering disabled for `/api/*` and `/mcp*`.

## Day-2 operations

### Updating submodules and rebuilding

To pull the latest tracked branch commits across `api/`, `web-ui/`, and `mcp/` and rebuild the containers:

```bash
git submodule update --remote --merge && docker compose up -d --build
```

Note: `api` sets `stop_grace_period: 330s` so any in-progress DoorKing modem transfer can finish cleanly before the container stops.

### Viewing logs

```bash
# Follow logs across all services
docker compose logs -f

# Follow logs for a single service
docker compose logs -f api
docker compose logs -f mcp
docker compose logs -f proxy
```

### Database backups and restores (`pg_dump`)

Create a compressed PostgreSQL backup from the running `db` container:

```bash
docker compose exec -T db pg_dump -U doorking -d doorking -Fc > "doorking-$(date +%F).dump"
```

Plain-SQL dump:

```bash
docker compose exec -T db pg_dump -U doorking -d doorking > "doorking-$(date +%F).sql"
```

Restore a custom-format `.dump` archive:

```bash
docker compose exec -T db pg_restore -U doorking -d doorking --clean --if-exists < "doorking-2026-12-03.dump"
```

## Related DoorKing repositories

- **[`rouing/doorking-docker`](https://github.com/rouing/doorking-docker)** — Prebuilt multi-arch GHCR Docker Compose stack (`ghcr.io/rouing/*`) for fast production deployment
- **[`rouing/doorking-api`](https://github.com/rouing/doorking-api)** (`./api`) — Headless Fastify + TypeScript REST API, DKS Cloud sync engine, and camera/relay worker
- **[`rouing/doorking-webui`](https://github.com/rouing/doorking-webui)** (`./web-ui`) — React 19 + Material UI v9 Progressive Web App
- **[`rouing/doorking-mcp`](https://github.com/rouing/doorking-mcp)** (`./mcp`) — Remote Streamable HTTP Model Context Protocol (MCP) server with OAuth 2.1
- **[`rouing/doorking-android`](https://github.com/rouing/doorking-android)** — Native Kotlin + Jetpack Compose Material 3 Expressive Android app & Wear OS companion
- **[`rouing/doorking-win`](https://github.com/rouing/doorking-win)** — Native Windows 11 WinUI 3 + WebView2 desktop app

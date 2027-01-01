<div align="center">
  <img src="docs/icon.png" alt="DoorKing Gate Manager" width="96" />
  <h1>DoorKing Gate Manager — Docker Stack (Build from Source)</h1>
  <p><em>Build-from-source Docker Compose stack tracking <code>api</code>, <code>web-ui</code>, and <code>mcp</code> as Git submodules with PostgreSQL 18 and Caddy 2 (Post-Quantum TLS 1.3).</em></p>
  <p>
    <a href="https://github.com/rouing/doorking-docker-dev/tags"><img src="https://img.shields.io/github/v/tag/rouing/doorking-docker-dev?style=flat-square&label=version&color=0078D4" alt="Version" /></a>
    <a href="#architecture--same-origin-routing"><img src="https://img.shields.io/badge/submodules-api%20%C2%B7%20web--ui%20%C2%B7%20mcp-0078D4?style=flat-square&logo=git&logoColor=white" alt="Submodules" /></a>
    <a href="https://github.com/rouing/doorking-docker-dev/commits/main"><img src="https://img.shields.io/github/last-commit/rouing/doorking-docker-dev?style=flat-square&color=2EA44F" alt="Last Commit" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/rouing/doorking-docker-dev?style=flat-square&color=blue" alt="License: MIT" /></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Docker%20Compose-v2-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose v2" />
    <img src="https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 18" />
    <img src="https://img.shields.io/badge/Caddy-2%20%C2%B7%20PQ%20TLS%201.3-1F88C0?style=flat-square&logo=caddy&logoColor=white" alt="Caddy 2 PQ TLS 1.3" />
    <img src="https://img.shields.io/badge/Build-From%20Source-555555?style=flat-square" alt="Build From Source" />
    <img src="https://img.shields.io/badge/Arch-ARM64%20%C2%B7%20x64-0078D4?style=flat-square" alt="Arch ARM64 · x64" />
  </p>
</div>

---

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

The optional `doorking-cloud` submodule (Compose profile `cloud`) is a private repository and is skipped by these commands; the stack runs without it. If you have access, fetch it with `git submodule update --init --checkout doorking-cloud`.

### 2. Configure `.env`

```bash
cp .env.example .env && chmod 600 .env
```

Edit `.env` and set at minimum `POSTGRES_PASSWORD`, `PUBLIC_HOST`, and optionally `PUBLIC_IP` (for apex `A`/`AAAA` custom domain verification):

```dotenv
POSTGRES_PASSWORD=change-me-to-a-long-random-password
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
| `PUBLIC_HOST` | `localhost` | Primary public hostname (without scheme) used for outgoing email links, HTTPS certificates, WebAuthn RP ID, OIDC SSO callbacks, and MCP OAuth URLs (`MCP_PUBLIC_URL=https://${PUBLIC_HOST}`). |
| `CADDY_SITE` | `${PUBLIC_HOST:-localhost}` | Optional override for the site address block in `Caddyfile` (defaults to `PUBLIC_HOST` for automatic Let's Encrypt HTTPS). Set to `:80` when running behind an upstream TLS-terminating reverse proxy. |
| `MCP_PUBLIC_URL` | `https://${PUBLIC_HOST:-localhost}` | Optional explicit external HTTPS issuer URL advertised by the `mcp` service in `/.well-known/oauth-*` metadata. |
| `CUSTOM_DOMAINS_ENABLED` | `true` | Enable per-gate custom domain bindings (`gate_domains`) and **System Settings → Custom Domain** (`true` / `false`). |
| `PUBLIC_IP` | *(empty)* | Public IPv4/IPv6 address of this host (e.g., `203.0.113.10`); automatically populates `server.customDomains.aTargets` for single-host apex `A`/`AAAA` custom domain DNS verification. |
| `CUSTOM_DOMAIN_CNAME_TARGET` | *(defaults to `PUBLIC_HOST`)* | Optional override for the expected CNAME target hostname checked during per-gate custom domain DNS verification (defaults to `PUBLIC_HOST`). |
| `CUSTOM_DOMAIN_A_TARGETS` | *(defaults to `PUBLIC_IP`)* | Optional comma-separated IPv4/IPv6 addresses allowed for apex `A`/`AAAA` custom domain DNS verification on multi-IP or load-balanced deployments (overrides `PUBLIC_IP` when set). |
| `CUSTOM_DOMAIN_REQUIRE_TXT` | `true` | Require `_doorking-verify.<domain>` DNS TXT ownership verification (`doorking-verify=<token>`) before promoting a custom domain to `verified`. Set to `false` only on single-operator servers to skip TXT checks. |
| `EDGE_BIND_IP` | `0.0.0.0` | Host IP address where the `proxy` container binds HTTP/HTTPS ports (e.g., `0.0.0.0` or `127.0.0.1`). |
| `EDGE_HTTP_PORT` | `80` | Host TCP port mapped to container port `80` on `proxy`. |
| `EDGE_HTTPS_PORT` | `443` | Host TCP and UDP port mapped to container port `443` on `proxy` (TCP for HTTPS, UDP for HTTP/3). |
| `TZ` | `UTC` (`.env.example` sets `America/Chicago`) | IANA timezone passed to `db`, `api`, `mcp`, and `proxy` for scheduled transfers, holiday rules, and camera logs. |
| `DOORKING_ALLOW_WRITES` | `false` | Enables working-copy staging and gate pull tools (`upsert_directory_entry`, `delete_directory_entry`, `update_board_setting_draft`, `discard_working_copy_changes`, `start_gate_pull`, `review_portal_request`) on the `mcp` server when set to `true`. |
| `DOORKING_ALLOW_PHYSICAL` | `false` | Enables physical gate hardware tools (`send_to_gate`, `pulse_gate_relay`) on the `mcp` server when set to `true`. |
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

`doorking-api` reads optional platform-level settings (`email`, `android`, `push`) from `config.json` (plus environment variable overrides), while per-gate settings (custom domains, branding, OIDC SSO, per-gate outbound email, cameras, schedules, etc.) live in PostgreSQL. You can mount `config.json` into the `api` container and set `DOORKING_CONFIG=/data/config.json` via `docker-compose.override.yml` as shown above.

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
git submodule update --remote --merge api web-ui mcp && docker compose up -d --build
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
- **[`rouing/doorking-win`](https://github.com/rouing/doorking-win)** — Native Windows 11 desktop app built with WinUI 3, Windows App SDK, and .NET 10

## Contributing

Issues and pull requests for Compose configuration, Caddy routing, and build orchestration are welcome in this repository. For application changes, open issues or pull requests in the respective submodule repository ([`doorking-api`](https://github.com/rouing/doorking-api), [`doorking-webui`](https://github.com/rouing/doorking-webui), or [`doorking-mcp`](https://github.com/rouing/doorking-mcp)).

## Disclaimer

DoorKing Gate Manager is an independent, unofficial open-source project and is not affiliated with, endorsed by, or sponsored by DoorKing, Inc. (DKS). All product and company names are trademarks or registered trademarks of their respective holders.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

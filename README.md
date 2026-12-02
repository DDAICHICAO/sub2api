<div align="center">

<img src="assets/logo.svg" alt="Sub2API Logo" width="128" />

# Sub2API (DDAICHICAO Fork)

[![Go](https://img.shields.io/badge/Go-1.27.4-00ADD8.svg)](https://golang.org/)
[![Vue](https://img.shields.io/badge/Vue-3.4+-4FC08D.svg)](https://vuejs.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-336791.svg)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7+-DC382D.svg)](https://redis.io/)
[![Docker](https://img.shields.io/badge/GHCR-ddaichicao%2Fsub2api-2496ED.svg)](https://github.com/DDAICHICAO/sub2api/pkgs/container/sub2api)

**AI API Gateway Platform for Subscription Quota Distribution — Self-Hosted Fork Edition**

English | [中文](README_CN.md) | [日本語](README_JA.md)

</div>

---

## Overview

This repository is a self-maintained fork of [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api), continuously tracking upstream releases with enhancements tailored for self-hosted operations, OpenAI / Codex protocol compatibility, and timely security updates.

Sub2API aggregates and distributes subscription quotas and API keys across upstream AI providers (OpenAI / Codex, Claude, Gemini, Antigravity, Grok, TypeSafe, etc.) with unified authentication, token-level billing, sticky-session scheduling, concurrency/rate limits, and a web admin console.

### Fork Highlights

- **Independent Release & Image Pipeline**: Versioned container images published to `ghcr.io/ddaichicao/sub2api` (`latest` and pinned tags such as `0.2.29`) alongside GitHub Releases.
- **One-Click Docker Online Upgrades**: Host-owned updater daemon ([`deploy/docker-updater`](deploy/docker-updater/README.md)) enables in-panel Docker upgrades without mounting `docker.sock` into the app container, with image verification, `pg_dump` backups, in-place switching, and automatic rollback on failure.
- **OpenAI / Codex Protocol Enhancements**:
  - Preserves supported official Codex client protocol & session correlation and keeps fallback Codex versions up to date;
  - Properly declares `web_search` for Responses Lite and OAuth conversation history replays;
  - Neutral outbound identifiers and clarified Fast / Ultra Fast service-tier options.
- **Security & Dependency Maintenance**: Upgraded to Go 1.27.4 and patched frontend dependencies (`vue-i18n`, `follow-redirects`, etc.).

## ⚠️ Important Notice

Please read carefully before using this project:

- **Terms of Service Risk**: Using this project may violate the terms of service of upstream providers (Anthropic, OpenAI, etc.). All risks are borne solely by the user.
- **Compliant Use**: Use this project only in compliance with applicable laws and regulations in your jurisdiction.
- **Disclaimer**: Provided for technical research, learning, and personal/internal self-hosting only. The maintainers assume no liability for account bans, service interruptions, data loss, or any resulting damages.

---

## Key Features

- **Multi-Account Management**: Supports OAuth, Setup Token, and API Key credentials with group isolation.
- **API Key Distribution & Access Control**: Per-user, per-group, and per-key quotas, multipliers, and model routing.
- **Token-Level Billing & Built-in Payments**: Accurate usage/cost tracking with built-in Alipay, WeChat Pay, EasyPay, and Stripe support (see [`docs/PAYMENT_CN.md`](docs/PAYMENT_CN.md)).
- **Smart Scheduling & High Availability**: Sticky sessions, per-account/per-user concurrency limits, automatic failover, and Responses WebSocket v2 support.
- **Observability & Data Management**: Request/upstream error diagnostics, live QPS/latency metrics, and optional host data management daemon ([`deploy/DATAMANAGEMENTD_CN.md`](deploy/DATAMANAGEMENTD_CN.md)).
- **Simple Mode**: Set `RUN_MODE=simple` to hide SaaS billing features for lightweight personal or team use.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Go 1.27.4, Gin, Ent, Wire |
| Frontend | Vue 3.4+, Vite 5+, TailwindCSS |
| Database | PostgreSQL 15+ (`postgres:18-alpine` in Docker Compose) |
| Cache / Queue | Redis 7+ (`redis:8-alpine` in Docker Compose) |

---

## Deployment

### Option 1: Docker Compose (Recommended)

Deploys Sub2API together with PostgreSQL and Redis with automatic first-run initialization.

#### Prerequisites

- Docker 20.10+
- Docker Compose v2+

#### 1. Quick Start Script

```bash
mkdir -p sub2api-deploy && cd sub2api-deploy

# Download docker-compose.local.yml and generate secure secrets into .env
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/docker-deploy.sh | bash

# Start services
docker compose up -d

# Inspect logs (auto-generated admin credentials appear here if left blank in .env)
docker compose logs -f sub2api
```

#### 2. Manual Setup

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api/deploy

cp .env.example .env
chmod 600 .env
nano .env
```

Recommended `.env` variables (generate secrets with `openssl rand -hex 32`):

```env
# Required: PostgreSQL password
POSTGRES_PASSWORD=your_secure_password_here

# Strongly recommended: keep fixed across restarts to preserve sessions & 2FA
JWT_SECRET=your_jwt_secret_here
TOTP_ENCRYPTION_KEY=your_totp_key_here

# Optional: initial admin credentials (leave empty to auto-generate and print in logs)
ADMIN_EMAIL=
ADMIN_PASSWORD=

# Optional: exposed HTTP port (default: 8080)
SERVER_PORT=8080
```

Start the stack:

```bash
# Recommended: local bind mounts (./data, ./postgres_data, ./redis_data) for easy backup & migration
mkdir -p data postgres_data redis_data
docker compose -f docker-compose.local.yml up -d

# Or: named Docker volumes
docker compose up -d
```

Open `http://<server-ip>:8080`. To retrieve auto-generated admin credentials:

```bash
docker compose -f docker-compose.local.yml logs sub2api | grep "Generated admin"
```

#### 3. Upgrading & Migration

**Manual upgrade:**

```bash
docker compose -f docker-compose.local.yml pull
docker compose -f docker-compose.local.yml up -d
```

**In-panel Docker online upgrade (Fork feature):**

Install the host-side updater service once as `root` on the Docker host. Afterwards, admins can trigger verified image upgrades (`ghcr.io/ddaichicao/sub2api:<version>`) with automatic PostgreSQL backup and rollback directly from the web UI:

```bash
python3 deploy/docker-updater/install.py
systemctl status sub2api-updater
```

See [`deploy/docker-updater/README.md`](deploy/docker-updater/README.md) for details.

**Full-directory migration (`docker-compose.local.yml`):**

```bash
# Source host
docker compose -f docker-compose.local.yml down
cd .. && tar czf sub2api-backup.tar.gz sub2api-deploy/

# Target host
tar xzf sub2api-backup.tar.gz && cd sub2api-deploy/
docker compose -f docker-compose.local.yml up -d
```

---

### Option 2: Linux Binary Install Script (systemd)

For Linux hosts (`amd64` / `arm64`) with existing PostgreSQL 15+ and Redis 7+:

```bash
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/install.sh | sudo bash
```

Start the service and complete initialization via the web setup wizard:

```bash
sudo systemctl enable --now sub2api
sudo systemctl status sub2api
# Open http://<server-ip>:8080 in your browser
```

Uninstall:

```bash
curl -sSL https://raw.githubusercontent.com/DDAICHICAO/sub2api/codex/my-feature/deploy/install.sh | sudo bash -s -- uninstall -y
```

---

### Option 3: Apple Container (macOS)

On Apple Silicon Macs running macOS 26 with Apple `container` 1.1.0+:

```bash
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api/deploy
./apple-container.sh init
./apple-container.sh up
./apple-container.sh status
```

See [`deploy/APPLE_CONTAINER.md`](deploy/APPLE_CONTAINER.md) for lifecycle details.

---

### Option 4: Build from Source & Local Development

#### Prerequisites

- Go 1.27+
- Node.js 20+ and pnpm
- PostgreSQL 15+
- Redis 7+

#### Production Single-Binary Build (Embedded Frontend)

```bash
# 1. Clone this fork
git clone -b codex/my-feature https://github.com/DDAICHICAO/sub2api.git
cd sub2api

# 2. Build frontend assets (outputs to backend/internal/web/dist/)
cd frontend
pnpm install
pnpm run build

# 3. Build backend with embedded frontend
cd ../backend
VERSION="$(./scripts/resolve-version.sh)"
go build -tags embed -ldflags="-X main.Version=${VERSION}" -o sub2api ./cmd/server

# 4. First run (do NOT pre-create config.yaml so the browser Setup Wizard runs and creates the admin account)
./sub2api
```

> **Note**: Do not copy `config.example.yaml` before the first run. Running `./sub2api` without `config.yaml` launches the Setup Wizard at `http://localhost:8080`, creates the initial admin user, and writes `config.yaml` automatically.

#### Development Mode (Hot Reload)

```bash
# Terminal 1: Backend
cd backend
go run ./cmd/server

# Terminal 2: Frontend
cd frontend
pnpm install
pnpm run dev
```

After modifying `backend/ent/schema`, regenerate Ent and Wire code:

```bash
cd backend
go generate ./ent
go generate ./cmd/server
```

---

## Reverse Proxy & Operations Notes

### 1. Nginx Underscore Headers

When proxying through Nginx (especially for Codex CLI), enable the following inside your `http` block:

```nginx
underscores_in_headers on;
```

Without it, Nginx drops headers containing underscores (such as `session_id`), breaking sticky sessions across multiple accounts.

### 2. Caddy h2c Upstream Example

The backend supports `h2c` on its plaintext port with automatic HTTP/1.1 fallback (including WebSockets):

```caddyfile
reverse_proxy 127.0.0.1:8080 {
    transport http {
        versions h2c h1
    }
}
```

### 3. Simple Mode

Set `RUN_MODE=simple` to disable SaaS billing flows for personal or internal team usage. In production, also set `SIMPLE_MODE_CONFIRM=true`.

### 4. Security & Edge Proxy Hardening

- Serve behind HTTPS in production and explicitly set `SECURITY_URL_ALLOWLIST_ALLOW_INSECURE_HTTP=false`.
- For CDN / multi-hop proxy client IP trust boundaries, see [`deploy/EDGE_SECURITY.md`](deploy/EDGE_SECURITY.md).
- To enable the admin Data Management module, deploy `datamanagementd` as documented in [`deploy/DATAMANAGEMENTD_CN.md`](deploy/DATAMANAGEMENTD_CN.md).

---

## Feature Notes

- **OpenAI Fast / Ultra Fast Policy**: Configure `service_tier` handling (`pass` / `filter` / `block` / `force_priority`) in Admin Settings or per group.
- **OpenAI Native Image Models**: Supports `gpt-image-1.5` / `2` / `2.5` / `2.6` (`flare` / `sunburst`) via `/v1/images/generations` and `/v1/images/edits`.
- **Antigravity Accounts**: Dedicated `/antigravity/v1/messages` (Claude) and `/antigravity/v1beta/` (Gemini) endpoints with optional mixed scheduling (isolate from native Anthropic accounts via groups).
- **TypeSafe / Jev**: Supports `POST /v1/systemone` (`jev-latest`).

---

## Project Structure

```text
sub2api/
├── backend/                  # Go backend service (Gin + Ent + Wire)
│   ├── cmd/server/           # Entry point
│   ├── ent/                  # Ent schema & generated code
│   └── internal/             # config / handler / service / repository / pkg
├── frontend/                 # Vue 3 + Vite + TailwindCSS admin UI
├── deploy/                   # Deployment & ops assets
│   ├── docker-compose.yml        # Docker Compose (named volumes)
│   ├── docker-compose.local.yml  # Docker Compose (local bind mounts)
│   ├── docker-deploy.sh          # One-click Docker setup script
│   ├── docker-updater/           # Host-owned Docker online updater
│   ├── install.sh                # Linux systemd installer
│   ├── .env.example              # Docker environment template
│   └── config.example.yaml       # Binary deployment config template
└── docs/                     # Feature & payment documentation
```

---

## Credits & License

- Upstream project: [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api)
- License: [GNU Lesser General Public License v3.0](LICENSE) (LGPL-3.0-or-later)

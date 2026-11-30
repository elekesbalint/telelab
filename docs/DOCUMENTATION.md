# TeleLab documentation

**Originally co-developed by Bálint Elekes and Tamás Gál. Currently maintained by Bálint Elekes.**

This document describes the public project architecture and local development workflow. It intentionally excludes production infrastructure details, private endpoints, server addresses, deployment credentials, and operational access instructions.

## 1. Overview

TeleLab receives telemetry from EA SPORTS F1 25 "2026 Season Pack" using UDP Format 2026. The Go backend decodes incoming packets, maintains live state, records sessions and laps, and exposes live and historical data to a browser-based engineering interface.

The project was originally built for a sim-racing team. The hosted instance may be restricted to that team; self-hosting requires your own infrastructure and credentials.

## 2. Features

- Live driver view with speed, throttle, brake, gears, lap and sector timing, tyres, ERS, fuel, and race-control data.
- Customizable Workbench / pit-wall dashboard.
- Session history, lap review, and telemetry comparison.
- Track views, lap and stint leaderboards, and team database.
- Discord OAuth authentication and role-based team access.
- Raw telemetry recording and replay.
- Fake-game generator for development and testing.

## 3. Technology

| Area | Technology |
| --- | --- |
| Backend | Go 1.24 |
| Frontend | Vanilla JavaScript ES modules |
| HTTP and realtime | Go net/http, WebSockets |
| Database | PostgreSQL 16; TimescaleDB features are optional |
| Deployment | Docker Compose, Caddy |
| Charting | uPlot (vendored; see its license file) |

## 4. Data flow

1. The game sends UDP telemetry packets to a configured receiver and port.
2. The Go server validates and decodes packets.
3. Per-feed live state is updated and selected data is persisted asynchronously.
4. The browser receives live snapshots over WebSockets.
5. Historical views query stored sessions, laps, and telemetry samples.

The UDP receive path is deliberately separated from database writes so a slow database does not directly block packet ingestion.

## 5. Repository layout

```text
cmd/                    server, ingest/debug, replay, fake-game tools
internal/f1udp/         UDP packet types and decoder
internal/feed/          packet processing and persistence queue
internal/live/          live state and dashboard documents
internal/record/        raw recording format and replay
internal/store/         PostgreSQL schema and queries
internal/auth/          Discord OAuth and session handling
internal/web/           HTTP API, WebSockets, embedded web app
internal/web/static/    frontend assets
docs/                   project documentation
```

## 6. Local development

Requirements:
- Go 1.24 or newer
- Git
- Node.js only if you want to run JavaScript syntax checks
- Docker only for database-backed development

Run the server locally without authentication or a database:

```bash
TELELAB_AUTH=off go run ./cmd/telelab-server
```

On PowerShell:

```powershell
$env:TELELAB_AUTH="off"
go run ./cmd/telelab-server
```

In another terminal, run synthetic telemetry:

```bash
FAKE_LAP_SECONDS=30 go run ./cmd/telelab-fakegame 127.0.0.1:31600
```

Then open http://localhost:8080.

Run tests and static checks:

```bash
gofmt -w .
go build ./...
go vet ./...
go test ./...
```

For changed frontend files:

```bash
node --check internal/web/static/<file>.js
```

## 7. Database-backed development

A local PostgreSQL-compatible database can be started with Docker:

```bash
docker run -d --name telelab-devdb \
  -e POSTGRES_USER=telelab \
  -e POSTGRES_PASSWORD=dev-only-change-this \
  -e POSTGRES_DB=telelab \
  -p 5432:5432 \
  timescale/timescaledb:latest-pg16
```

Set a local-only connection string before starting the server:

```bash
DATABASE_URL='postgres://telelab:dev-only-change-this@localhost:5432/telelab?sslmode=disable' \
TELELAB_AUTH=off \
go run ./cmd/telelab-server
```

Never use a production database password or production database in local development or automated tests.

## 8. Discord authentication

The application supports Discord OAuth2. To test it in your own deployment:

1. Create your own application in the Discord Developer Portal.
2. Configure an OAuth2 redirect URI for your own host, using the callback route `/auth/discord/callback`.
3. Configure the client ID, client secret, and optional server/guild ID through environment variables.
4. Keep secrets in an untracked `.env` file or a secrets manager.

Do not reuse credentials from another installation. Do not publish OAuth client secrets, signing keys, session tokens, or server identifiers.

## 9. Self-hosting notes

The repository includes Docker Compose and a Caddy configuration as starting points. A self-hosted deployment requires you to provide your own domain, DNS, server, firewall policy, TLS configuration, Discord application, database credentials, backups, and monitoring.

Before exposing an instance to the internet:

- Run the application as a non-root user wherever practical.
- Restrict inbound network access to only the required services.
- Keep the operating system, Docker images, Go toolchain, and dependencies updated.
- Use unique, strong secrets and restrict access to environment files.
- Configure tested database backups and a restore procedure.
- Review authentication, authorization, rate limits, and logging.
- Do not expose database ports publicly.
- Avoid storing personal data or telemetry recordings longer than necessary.

No production server address, IP, SSH command, private path, deploy key location, or infrastructure inventory is documented here.

## 10. Telemetry format and third-party material

The decoder targets the publicly documented EA SPORTS F1 25 "2026 Season Pack" UDP Format 2026. Consult the official EA documentation for the protocol definition. Do not add EA-owned specification PDFs, game binaries, textures, logos, or other proprietary game assets to this repository unless you have permission.

The repository vendors uPlot. Its license notice is kept alongside the vendored files. Third-party dependencies retain their own licenses.

## 11. Known scope and limitations

TeleLab was initially designed around one sim-racing team's workflow. Features, authentication assumptions, and team-management behavior may need adaptation before use by other teams. The project does not claim to be a general-purpose hosted service or a drop-in replacement for every telemetry product.

## 12. Trademarks and disclaimer

EA SPORTS, F1, Formula 1, and related marks are the property of their respective owners. TeleLab is an independent community project and is not affiliated with, endorsed by, or sponsored by Electronic Arts, Formula One, or the FIA.

# AGENTS.md — TeleLab

Instructions for AI coding agents working in this repository.

## Project overview

TeleLab is a real-time telemetry collection and analysis platform for EA SPORTS F1 25 "2026 Season Pack" (UDP Format 2026). It receives UDP packets, decodes telemetry, records sessions and laps, and serves a browser UI with live WebSocket updates.

Originally co-developed by Bálint Elekes and Tamás Gál. Bálint Elekes is the current maintainer.

## Communication and conventions

- Reply to the maintainer in Hungarian when they write in Hungarian.
- UI text, code, comments, identifiers, and commit messages should be in English.
- Do not claim the project is affiliated with or endorsed by EA, Formula 1, or the FIA.
- Do not add proprietary EA specification files or game assets to the repository.
- Do not add production hosts, IP addresses, internal infrastructure details, credentials, tokens, private keys, or personal data to source files or documentation.
- Never ask the maintainer to paste secrets into chat or commit them. Use local environment variables or an untracked `.env` file.
- Do not deploy, publish releases, change repository visibility, or rewrite Git history unless the maintainer explicitly requests that action.

## Checks

Run these before proposing a code change:

```bash
gofmt -w .
go build ./...
go vet ./...
go test ./...
```

For changed JavaScript files:

```bash
node --check path/to/changed-file.js
```

## Architecture

- `internal/f1udp`: packed little-endian UDP packet structures and decoder.
- `internal/feed`: per-feed packet handling, recording, lap extraction, and asynchronous database writer.
- `internal/live`: mutex-protected live state and documents for Live and Workbench views.
- `internal/store`: PostgreSQL schema and persistence.
- `internal/auth`: Discord OAuth and session handling.
- `internal/web`: HTTP routes, APIs, WebSockets, and embedded frontend.
- `internal/web/static`: vanilla JavaScript frontend and vendored assets.
- `cmd/`: server, ingest/debug, replay, and fake-game commands.

Important invariants:
- The UDP receive path must not block on database writes.
- SQL schema changes must remain safe to apply on startup.
- Escape user-controlled and game-provided strings before inserting them into HTML.
- Keep vendored dependencies and their license notices intact.

## Local development

Run without authentication or a database:

```bash
TELELAB_AUTH=off go run ./cmd/telelab-server
```

In a second terminal:

```bash
FAKE_LAP_SECONDS=30 go run ./cmd/telelab-fakegame 127.0.0.1:31600
```

See [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) for the public development and configuration guide.

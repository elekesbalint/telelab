# TeleLab

**Originally co-developed by Bálint Elekes and Tamás Gál. Currently maintained by Bálint Elekes.**

TeleLab is a real-time telemetry collection and analysis platform for the EA SPORTS F1 25 "2026 Season Pack" (UDP Format 2026). It receives game telemetry over UDP, decodes packets, records sessions and laps, and presents live engineering views and post-session analysis in a browser.

The project was first built for a sim-racing team. It is now published as an open-source codebase for learning, experimentation, and community contributions. The hosted instance may remain team-specific.

## Features

- Live driver telemetry and engineering dashboard
- Customizable Workbench / pit-wall views
- Session, lap, and stint history
- Lap comparison with telemetry traces
- Track and team leaderboards
- Discord OAuth sign-in and team roles
- UDP packet recording and replay
- Synthetic telemetry generator for local development

## Architecture

- **Backend:** Go 1.24
- **Frontend:** Vanilla JavaScript ES modules, embedded with `go:embed`
- **Storage:** PostgreSQL 16 with optional TimescaleDB features
- **Realtime:** UDP ingestion and WebSockets
- **Deployment:** Docker Compose and Caddy

## Quick start

Requirements: Go 1.24+, Git. Docker is optional for database-backed features.

```bash
git clone https://github.com/elekesbalint/telelab.git
cd telelab
go test ./...
TELELAB_AUTH=off go run ./cmd/telelab-server
```

In a second terminal, start the synthetic telemetry sender:

```bash
FAKE_LAP_SECONDS=30 go run ./cmd/telelab-fakegame 127.0.0.1:31600
```

Open http://localhost:8080.

For database-backed features and a self-hosted deployment, see [the documentation](docs/DOCUMENTATION.md). Never reuse production credentials or configuration from another installation.

## Contributors

- **Bálint Elekes** — original co-developer and current maintainer
- **Tamás Gál** — original co-developer

## License

TeleLab is distributed under the [MIT License](LICENSE). Third-party components retain their own licenses; see the relevant license files, including `internal/web/static/vendor/uPlot.LICENSE`.

## Third-party names and compatibility

EA SPORTS, F1, Formula 1, and related marks are the property of their respective owners. TeleLab is an independent community project and is not affiliated with, endorsed by, or sponsored by Electronic Arts, Formula One, or the FIA. The project uses publicly documented game telemetry formats for compatibility.

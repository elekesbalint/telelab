# Contributing

Thanks for your interest in TeleLab.

## Before opening a pull request

1. Open an issue or discussion for larger changes so the scope can be agreed first.
2. Keep changes focused and explain the user-visible or technical reason.
3. Do not commit credentials, private keys, production configuration, personal data, raw telemetry recordings, or proprietary EA game/specification files.
4. Preserve third-party license notices. Vendored dependencies must include their license files.
5. Avoid adding dependencies unless they provide clear value.

## Development checks

```bash
gofmt -w .
go build ./...
go vet ./...
go test ./...
```

For changed JavaScript files, run:

```bash
node --check path/to/changed-file.js
```

## Pull requests

- Use a clear, imperative English title.
- Describe the problem, the approach, and any relevant trade-offs.
- Include screenshots for meaningful UI changes when possible.
- State which checks you ran and whether any checks could not be run.

## Scope

TeleLab began as a tool for a sim-racing team. Contributions that improve correctness, reliability, documentation, accessibility, and safe self-hosting are especially welcome.

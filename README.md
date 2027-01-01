# photobooth-os

Photobooth operating system — frontend, backend, and client portal (application source pending in this repository).

## QA reliability loop

Run repeated full-stack validation (minimum **10 passes**) before release:

```bash
./scripts/qa-reliability-bootstrap-check.sh
```

Then in Cursor, run the command defined in [`.cursor/commands/qa-reliability-10-pass.md`](.cursor/commands/qa-reliability-10-pass.md). Record issues in [`docs/`](docs/) using the defect schema in that command.

See [`AGENTS.md`](AGENTS.md) for agent bootstrap expectations once services exist.

## Bootstrap (once application code lands)

Document here:

- Install steps (`npm`/`pnpm`, Node version)
- Environment variables and secrets (never commit values)
- Start commands for **frontend**, **backend**, and **portal** (ports and health URLs)
- Test credentials or seed script for portal login (Pass 4)

Until those exist, the bootstrap check exits non-zero by design; agents still complete all 10 QA passes and log gaps.
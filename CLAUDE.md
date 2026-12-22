# CLAUDE.md

Slopscale is a fork of headscale, the Tailscale control server in Go, with an admin console. It runs on other people's production servers: upgrades must be safe in place, on SQLite and PostgreSQL, and clients must see the hosted control plane's wire behaviour.

- Migrations run on users' databases. Never reorder, edit or renumber one, never rename a column a later one references; add at the end. A change to `schema.sql` is mirrored in `schema_postgres.sql` and its golden file.
- Never hand-edit `gen/` or `CHANGELOG.md`.
- A node is tagged or user-owned, never both: `node.IsTagged()` decides, not a valid `UserID()`.
- Every authenticated API operation declares its scope. The console holds no privilege of its own.
- Never bypass `State` (`hscontrol/state/`) with a direct database write across subsystems.
- Measure before changing `NodeStore` or `hscontrol/mapper/`: both are on the MapRequest hot path.
- `--no-verify` only for WIP commits on feature branches.

Read the matching section of [docs/agent-notes.md](docs/agent-notes.md) before touching a subsystem, running an integration test, committing or releasing. `hscontrol/api/v2/` has its own [README](hscontrol/api/v2/README.md). The console uses only Kumo components and semantic tokens (`web/README.md`).

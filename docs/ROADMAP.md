# Roadmap

Narrow on purpose. Snag is a durable observation outbox, not an "agent
observability platform". The roadmap stays small until the core job is proven
in the wild.

## v0.1 — durable local capture (shipped)

- Hash-chained, append-only local store with crash safety and read purity.
- Automatic git context; versioned `SNAG_CONTEXT_FILE` context protocol.
- Deterministic JSONL export with partial-window support (`--after-sequence`).
- Full recovery chain: backup → restore (non-destructive) → rebuild from
  export; `verify --full` over the whole chain.
- 71-test certified surface, three hard gates, CI on macOS + Linux.

## v0.2 — agent integrations & installation polish (shipped)

- Agent integrations under [examples/agents/](../examples/agents/) plus `snag init` setup.
- Release/checksum installer (`install.sh`) and export/context contract tooling; stability and schema compatibility in [docs/STABILITY.md](STABILITY.md) and [docs/SCHEMAS.md](SCHEMAS.md).

## v0.3 — mandatory capture ownership & remediation protocol (shipped; see CHANGELOG.md)

- Mandatory `--owner <id|alias|path|current>` / `--unowned` ownership on every `snag report` and JSON intake v2.
- Full review/remediation lifecycle (`claim`, `release`, `heartbeat`, `assign-owner`, `disposition`, `reopen`, `relate`, `unrelate`, `promote`, `attach-task`, `attach-fix`, `attach-verification`, `mark-handled`, `reopen-remediation`, `verify-report`; post-`v0.3.0` on `main` adds fail-closed `doctor` and reducer-derived `allowed_actions` in `--format agent`).
- Optional downstream sink integrations continue to consume the deterministic `snag export` JSONL stream rather than an in-binary push daemon.

## Explicitly not planned

Snag will not become: an issue tracker, an agent orchestrator, an analytics
system, a tracing platform, a telemetry collector, an automatic bug detector,
or an LLM-based deduplicator. Those jobs belong to downstream tools that
consume the export stream.

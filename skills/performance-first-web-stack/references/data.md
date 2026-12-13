# Data & Services

Load only the section matching the database or service your project actually uses.

## PostgreSQL + SQLx (default multi-node)

- Use explicit, reviewed SQL migrations (`sqlx::migrate!` or `sqlx-cli`) and parameterized queries (`query!` / `query_as!` or bound `query`). Keep `SQLX_OFFLINE=true` metadata synced when compile-time macro checks are enabled in CI.
- **PgBouncer gotcha:** Transaction pooling breaks session-level prepared statements, advisory locks, and `SET` state—configure SQLx (`statement_cache_capacity(0)` where required) and verify under the actual pooler.
- Bound `PgPoolOptions` (`max_connections`, `acquire_timeout`, `idle_timeout`) and set statement timeouts so slow queries cannot exhaust connections.
- For zero-config disposable local dev/test Postgres, `pgboxdb` or rootless Podman Postgres works cleanly.

## SQLite / Turso (single-node, local, or per-tenant)

- For single-owner or embedded Rust apps, SQLx + SQLite (`journal_mode = WAL`, `PRAGMA foreign_keys = ON`, `busy_timeout`) avoids running a separate DB daemon while keeping checked SQL migrations.
- With Turso/libSQL, distinguish embedded replicas (writes forward to primary) from Turso Sync (local writes + explicit push/pull with last-push-wins conflict handling) and verify driver concurrency before adopting.

## Caching, queues, & object storage

- **Caching:** Start with safe HTTP/CDN cache headers (`Cache-Control: private, no-store` for authenticated responses). Add **Valkey** only for measured hot reads or cross-instance coordination.
- **Durable events/jobs:** Core NATS is at-most-once; **NATS JetStream** is at-least-once and requires idempotent consumers, explicit acks, bounded in-flight work, and dead-letter handling.
- **Object storage (R2 / S3-compatible):** Validate upload size and magic bytes in Rust, store under opaque keys, and serve private files through authorized checks or short-lived signed URLs.

## Managed applications

For Supabase, generate types from the migrated schema, enforce row and private storage policies, test denied cross-account access, and keep privileged keys server-side. Scope caches to the user and workspace and clear them on account changes. Verify migration recovery, backup coverage (including objects), regional requirements and free-tier limits before relying on the service.

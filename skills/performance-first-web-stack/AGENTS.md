# Performance-First Web Stack

Solid and Rust web development focused on low user-visible latency, predictable resource use, visual fidelity, and measured verification.

## Visual & product fidelity first

- **Never substitute, simplify, or redesign user-specified UI, reference components, animations, or existing look-and-feel to hit a JS-size, bundle, or Lighthouse target without asking first.** Explicit user requirements always override stack preferences.
- When rewriting or optimizing an existing app, preserve its visual identity, layout, copy, and user-facing flows before optimizing internals.
- Do not migrate, rewrite, or broadly upgrade an existing compatible codebase unless asked.

## Simplest-first architecture ladder

Pick the smallest architecture that satisfies actual requirements:

1. **Static content / marketing / docs:** **Astro** (pre-rendered, minimal islands) or plain HTML/CSS. No server, no database.
2. **Interactive client:** Solid 2 + Vite SPA. For a single host, one Rust/Axum binary can serve the assets and an API with SQLite. For a managed backend, consider Supabase when its auth, storage and data policies cover the product.
3. **Custom API or real-time app:** Serve the SPA with Axum + Tokio. For live sessions keep state authoritative on the server and use WebSockets when bidirectional updates matter. Use PostgreSQL + SQLx for shared durable state.
4. **Request-time HTML:** Add Solid SSR only for routes that need it. Verify the entire peer set and deployment adapter first.
5. **Conditional additions:** Workers + D1/R2 for edge constraints, Turso for sync, Valkey or NATS for measured caching or durable messaging needs.

## Defaults

- **Companions:** Follow [task routing](SKILL.md) before UI work. Keep the design system, prefer suitable native controls, then evaluate UI SDK for custom behavior or Kobalte for ready primitives. Check peer compatibility and beta risk.
- **Web UI:** Prefer Solid 2 + Vite for compatible new SPAs. Retain Solid 1 for existing apps and SolidStart 2 dependencies. Check [peer compatibility](references/gotchas.md) before choosing.
- **Styling & browser validation:** Tailwind CSS v4 (`@tailwindcss/vite`) or CSS Modules / native CSS; **Valibot** for browser validation (the backend remains authoritative).
- **Backend:** When a custom backend is needed, **Rust + Axum + Tokio + Tower** owns domain logic, validation, and resource authorization. Browser API calls go directly to Rust unless a BFF has a concrete session/composition/hosting purpose.
- **Contracts & data:** **OpenAPI** (`utoipa` or `aide` + `openapi-fetch` / `@hey-api/openapi-ts`) when a separate TS client talks to Rust; **PostgreSQL + SQLx** (checked SQL migrations) for multi-node state, or embedded **SQLite + SQLx** for single-node/local apps.
- **Tooling:** Prefer Bun for JS, rootless Podman for containers and uv for Python.
- **Checks:** Cargo fmt, Clippy, nextest and audit for Rust. Prefer Oxlint `--type-aware --type-check` + Oxfmt, Knip, unit tests and Playwright + axe. Verify diagnostic and file coverage before replacing a checker. Keep required framework, project-reference and declaration checks.

## Core invariants

- Validate all untrusted input at runtime and authorize every action against its resource/tenant in the authoritative backend. Never trust forwarded BFF headers/IDs without verified cryptographic assertions or direct credentials.
- Keep public DTOs distinct from persistence models; parameterize SQL; never expose secrets in browser code, logs, or prompts.
- Bound request bodies, Tokio tasks, DB pools, buffers, retries, and concurrency; propagate cancellation and use durable idempotency for retried mutations/consumers.
- Preserve tenant/request isolation across SSR, caches, and private file downloads; protect cookie-authenticated writes against CSRF.
- Follow existing delivery authorization for commits, pushes and releases. Respect local-only requests. Confirm unapproved costs, destructive operations, breaking migrations or load tests against shared hosts.

## Verification bar

- Expose one non-mutating `verify` command covering applicable Rust (`fmt`, `clippy`, tests) and frontend (typecheck, lint/format, Knip, unit tests).
- Verify the **actual production build** (frontend production bundle and `cargo build --release` when using Rust) and start/smoke the built artifact.
- For UI work follow the [frontend checks](references/frontend-quality.md) on the actual target devices or closest available browsers. Report gaps.
- Back any performance claim with comparable affected-path measurements (methodology, sample size, hardware, and limits)—never guess.

## Task references

Load only what matches your current task:

| Task | Reference |
| --- | --- |
| Solid 1 vs 2, forms, Axum/Tokio/SQLx, benchmarking & build speed | [Gotchas](references/gotchas.md) |
| Supabase, PostgreSQL/SQLx, SQLite/Turso, Valkey, NATS JetStream, R2 | [Data & services](references/data.md) |
| Accessibility, browser platform, images, SEO, audits | [Frontend & quality](references/frontend-quality.md) |
| On-demand design, browser, component, or security skills | [Companion skills](references/agent-skills.md) |

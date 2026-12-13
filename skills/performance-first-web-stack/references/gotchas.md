# Performance-First — Practical Gotchas

Only non-obvious, version-specific footguns worth checking before editing the affected boundary.

## Solid & frontend

- **Solid peers:** Pair Solid 2 with `@solidjs/web` 2, `@solidjs/vite-plugin` 3 and compatible Router 2, Kobalte 2, Astro Solid integration 8 or UI SDK Solid. For SSR evaluate plugin Start mode. SolidStart 2.2 uses Solid 1.9 and Router <2. TanStack Solid Query 5, TanStack Solid Router 1 and Unpic Solid 1 still declare Solid 1 peers. Check exact versions, JSX imports, effect timing, dev bundling and production hydration before migrating.
- **SolidStart 2 config:** Uses `vite.config.ts` and Vite's Environment API—never copy legacy v1 Vinxi/`app.config.ts` snippets. Pair `solidStart()` with one deployment adapter (e.g., `nitro()`).
- **Astro 7:** Defaults to Vite 8 and the Sätteri Markdown pipeline. Verify remark/rehype plugins or keep `@astrojs/markdown-remark`.
- **Pre-hydration forms:** Plain `onSubmit` + `preventDefault()` allows native `GET` submission leaking form inputs into the URL before hydration or if JS fails. Use working native form actions (`POST`) or gate/disable interactive submit controls cleanly, and preserve keyboard focus across pending/error/retry transitions.
- **Type checking:** `--type-aware` alone runs lint rules. Add `--type-check` with compatible `oxlint-tsgolint` for TS diagnostics. Verify included projects and a known failing type fixture. Keep required checks such as `astro check` and use a dedicated checker for uncovered code.

## Rust, Axum, & Tokio

- **Never block the Tokio runtime:** Offload CPU-heavy work (Argon2id, image/audio encoding, sync file I/O) via `tokio::task::spawn_blocking` or a bounded worker pool/semaphore.
- **BFF identity boundary:** If a Bun or Cloudflare Worker sits in front of Rust, strip untrusted client headers at the edge and pass a signed/verified assertion (e.g., short-lived HMAC/JWT or mTLS); Rust must verify it rather than trusting raw `X-User-Id` headers.
- **Keep Rust dev loops fast:** Use `cargo check` for quick iterations, `cargo nextest run` for tests, and `mold` + `sccache` when available on the host. Keep `--release` builds on LLVM (never Cranelift).
- **Avoid pointless network hops:** Same-process Rust calls need no HTTP loopback; a separate Bun BFF needs a concrete reason (SSR, session/OAuth broker, or hosting constraint).

## Benchmarking & performance claims

- Measure **comparable affected paths** with identical fixtures, warmup rounds, alternating runs, release builds (`cargo build --release`), and validation outside the timing loop.
- Report p50/p95/p99, error count, concurrency, hardware, and limits. Install speed, hello-world benchmarks, and local Lighthouse runs do **not** prove production capacity or field Core Web Vitals.
- Never kill unrelated processes or exhaust host RAM/CPU/connections during local tests or benchmarks.

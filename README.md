# Performance-First Web Stack

[![Release](https://img.shields.io/github/v/release/rayan6ms/performance-first-web-stack)](https://github.com/rayan6ms/performance-first-web-stack/releases/latest)
[![CI](https://github.com/rayan6ms/performance-first-web-stack/actions/workflows/check.yml/badge.svg)](https://github.com/rayan6ms/performance-first-web-stack/actions/workflows/check.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A web stack built around Solid and Rust for low latency, high throughput, and predictable resource use—bundled with modular coding-agent skills that scaffold new projects and enforce measured performance as they grow.

A good fit for latency-sensitive APIs, high-traffic websites, and applications with demanding backend workloads.

## The stack

Start with Astro or plain HTML for content and Solid 2 + Vite for a compatible interactive SPA. Add [Supabase](https://supabase.com/docs) for managed authentication, private storage and Postgres when its policies fit, or Rust/Axum for custom server logic. For real-time work keep the server authoritative and test reconnects. Choose Solid SSR when routes benefit from request-time HTML.

| Layer | Recommendation |
| --- | --- |
| Web UI | [Solid 2](https://docs.solidjs.com/) + [Vite](https://vite.dev/) for compatible SPAs. Keep Solid 1 for SolidStart 2. |
| Backend | [Rust](https://www.rust-lang.org/) + [Axum](https://docs.rs/axum/latest/axum/) + [Tokio](https://tokio.rs/) + Tower |
| API contract | [OpenAPI](https://www.openapis.org/) (`utoipa` / `aide`) with generated clients ([openapi-typescript](https://openapi-ts.dev/)) |
| Database | [PostgreSQL](https://www.postgresql.org/) + [SQLx](https://github.com/launchbadge/sqlx) |
| Browser validation | [Valibot](https://valibot.dev/) |
| Styling | [Tailwind CSS](https://tailwindcss.com/) v4 or CSS Modules/native CSS; [StyleX](https://stylexjs.com/) for shared token design systems |
| Tooling | Cargo (`cargo-nextest`), [Bun](https://bun.com/), [Vite](https://vite.dev/), [Oxlint + Oxfmt](https://oxc.rs/) |
| Hosting | Regional VMs or managed containers near the database, with CDN delivery |

Also includes dedicated profiles for **Astro** (content sites), **Turso** (embedded/tenant data), **Marko** (streaming/resumability), **Leptos** (full-stack Rust UI), and **HTMX** (Axum server-rendered HTML). Add caches (Valkey), queues (NATS JetStream), and distributed services when measured workloads justify them. The [stack guide](docs/stack.md) covers data ownership, images, authentication, deployment, quality checks, and performance measurement.

## How the skills work

- **Project kickoff (`performance-first-web-stack-kickoff`):** Set up and verify the smallest viable foundation. Keep project rules in `AGENTS.md` and decisions in `docs/decisions.md`.
- **Compact ongoing guidance (`performance-first-web-stack`):** Uses a concise `AGENTS.md` enforcing visual/product fidelity first and measured performance, paired with four focused reference cards (gotchas, data/services, frontend/quality, companion skills).
- **Companions:** Ask your agent to “Use performance-first-web-stack to redesign this interface.” The profile directs it to Modern Web Guidance for browser behavior, Impeccable for design and the UI SDK skill for component evaluation. Missing companions install project-locally by default. Package selection remains separate.
- **Offline-capable CLI:** Bundles both skills, guards local customizations on updates, supports global or `--local` installs, and removes cleanly.

## Use with your agent

With [Bun](https://bun.com/docs/installation) and [Git](https://git-scm.com/downloads), run:

```sh
bun x --bun github:rayan6ms/performance-first-web-stack#v0.2.0
```

<details>
<summary>curl, npm or pnpm</summary>

With curl and either Bun or Node.js 22+ (Linux/macOS):

```sh
curl -fsSL https://raw.githubusercontent.com/rayan6ms/performance-first-web-stack/v0.2.0/install.sh | sh
```

With Node.js 22+ and Git:

```sh
npx --yes github:rayan6ms/performance-first-web-stack#v0.2.0
```

With pnpm, Node.js 22+ and Git:

```sh
pnpm dlx github:rayan6ms/performance-first-web-stack#v0.2.0
```

</details>

Setup installs the CLI and both skills globally. Works with **Antigravity, Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, Windsurf**, plus Amp, Cline, Kilo Code, Roo Code, Zed, and Universal `.agents/skills` (pass `--agent <id>` to skip the picker, or run `performance-stack init --local` for project-local skills).

Then open your website directory in your agent and ask:

```text
Use the performance-first-web-stack-kickoff skill to set up this directory.
It will be [describe your website and its main features].
```

Use `performance-first-web-stack` for ongoing development once the foundation is ready.

## Documentation

[Stack guide](docs/stack.md) · [Installation and updates](docs/installation.md) · [Example projects](examples/README.md) · [Assessment](assessment/REPORT.md) · [Changelog](CHANGELOG.md)

## License

[MIT](LICENSE).

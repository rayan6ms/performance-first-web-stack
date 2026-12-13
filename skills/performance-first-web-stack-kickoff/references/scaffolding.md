# Minimal scaffolding

Create only the files and dependencies required to run and verify the selected v1 foundation.

## Before writing

- Check official docs/registry peers for the versions you install. Prefer stable releases; evaluate beta UI packages for concrete benefits, peer support and risk before adopting them. Reading a skill alone does not select a dependency.
- If a generator expects an empty directory, run it in a temporary directory and merge only what is needed—never wipe existing user files, Git history, or instructions.
- When product behavior is still undecided, build a neutral runnable shell/health route instead of inventing throwaway business logic.

## What every foundation needs

- **Minimal runnable app:** Framework config, manifests, lockfile, and only the routes/endpoints required now. Omit showcase pages, unused abstractions, and speculative folders.
- **One `verify` command:** Wire a single non-mutating `verify` script (e.g., `bun run verify` or `./scripts/verify.sh`) covering typecheck, lint/format, Knip (and `cargo fmt --check`, `cargo clippy --all-targets -D warnings`, `cargo nextest run` / `cargo test` for Rust), plus meaningful unit tests. Keep builds, codegen, migrations, and deploys explicit.
- **Environment examples:** Document required env var names in `.env.example` with non-secret placeholders and verify `.gitignore` excludes `.env*` (except `.env.example`).
- **One JS package manager per workspace:** Prefer Bun (`bun.lock`); keep Cargo's `Cargo.lock` separate. Do not introduce workspaces or Turborepo unless there are genuinely multiple packages/deployables.

If an installation or peer dependency fails, inspect and resolve the specific issue rather than loosening strictness, deleting lockfiles blindly, or swapping the whole stack.

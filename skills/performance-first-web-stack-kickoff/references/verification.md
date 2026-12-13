# Verification and delivery

Verify what you actually built before handing it off.

## Required checks

1. **Dependencies & config:** Confirm lockfile consistency (`bun install --frozen-lockfile` once created) and `.env.example` / `.gitignore` hygiene.
2. **Static checks:** Run the project's `verify` command (type diagnostics (combined with lint when supported), lint/format, Knip, unit tests, and Rust checks when applicable).
3. **Production build & startup:** Build the actual production artifact (`bun run build`, `cargo build --release`, or Wrangler dry-run), start it on a task-owned port, and verify real HTTP responses and logs—`dev` alone is not enough.
4. **Browser & visual checks (for UI):** Exercise built routes in a real browser at desktop and mobile widths (~390px and ~1280px). Check console errors, failed network calls, interactive/form flows, keyboard navigation/focus, and automated accessibility (`axe`). Apply the profile’s frontend checks for target devices, installed PWAs and real-time flows where applicable. For rewrites or reference-based designs, visually compare against the target before concluding.
5. **Cleanup:** Stop every server/process you started for testing; never kill unrelated host processes.

## Honest reporting

- Fix defects you introduced and re-run affected checks.
- Report exact commands run, pass/fail outcomes, and anything unverified (e.g., missing OAuth credentials, live deploy, or target browsers not available locally).
- Never claim production readiness, field Web Vitals, or security compliance from local starter checks.

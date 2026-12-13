---
name: performance-first-web-stack-kickoff
description: Initialize and verify a minimal website foundation using the Performance-First Web Stack profile. Gather material requirements, choose the simplest viable architecture, scaffold and verify the project, and write a concise AGENTS.md and docs/decisions.md handoff.
---

# Performance-First Kickoff

Prepare the smallest verified foundation that fits the user's requirements and visual goals. Keep defaults boring and battle-tested unless a concrete requirement, constraint, or user choice justifies departing.

## Bundled profile

Invoking this product's kickoff selects **performance-first-web-stack**. Read the bundled [profile entrypoint](../performance-first-web-stack/SKILL.md) and apply its companion routing before UI decisions. Keep this profile unless the user explicitly changes the selection; missing guidance leaves affected work pending.

## Establish scope and the selected profile

Use the profile explicitly selected by the user or established in the project. If missing or conflicting, ask which profile to use before scaffolding. Follow the profile's `SKILL.md` and `AGENTS.md`, including automatic companion selection for the requested work. During planning use available guidance without installing anything.

Confirm the target directory and inspect existing files before writing. Do not run kickoff for routine feature work. If the request is a rewrite of an existing app, capture its visual design, layout, copy, and key flows **before** touching the stack so visual fidelity is never lost.

## Gather material requirements

Read the brief first. Ask concise, grouped questions **only** for missing details that materially change the initial architecture:

- What the site/app does, who uses it, and what is required for v1 vs. later.
- Public SEO/content vs. authenticated/interactive workflows, persistence, uploads, or integrations.
- Hosting, budget ($0 free tier vs. VM/managed DB), regional, or visual/design-system requirements.

Accept "undecided," skip ritual questionnaires when the brief is already clear, and never ask the user to pick routine libraries or paste secrets.

## Choose the simplest viable foundation

1. Choose the simplest fitting profile option. Decide whether a SPA needs managed services or a custom API independently of whether routes require server-rendered HTML.
2. **Visual & product fidelity come first:** honor explicit UI libraries, visual references, and existing designs—never drop them to chase a JS-size or Lighthouse number.
3. Add only services needed for v1; keep undecided choices (e.g., payments, hosting, OAuth secrets) deferred without building speculative abstractions.
4. For planning-only requests, return a concise plan (brief, selected foundation, deferred decisions, verification plan) without writing project files unless asked.

## Scaffold, verify, and hand off

For an authorized setup request:

1. Read [Scaffolding](references/scaffolding.md) and create the minimal runnable foundation plus one non-mutating `verify` command.
2. Read [Verification](references/verification.md), run real checks (install, types, lint/format, production build, startup/browser check), and fix defects you introduced.
3. Read [Project handoff](references/handoff.md) and write a short root `AGENTS.md` plus a bullet-based `docs/decisions.md` (or update `docs/stack-decisions.md` if the repo already uses that name). Do **not** copy the stack's reference tree into `docs/stack/` unless the user explicitly asks for an offline repo snapshot.

Deliver a concise summary: what was built, exact commands to run/verify, what passed, and what remains deferred or unverified.

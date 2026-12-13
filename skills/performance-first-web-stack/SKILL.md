---
name: performance-first-web-stack
description: Build, extend, optimize, or review low-latency Solid and Rust web apps and sites using the Performance-First Web Stack profile.
---

# Performance-First Web Stack

Read [AGENTS.md](AGENTS.md) for the stack defaults, visual fidelity rule, invariants, and verification bar. Resolve links relative to this skill directory.

## Choose companions before implementation or review

Apply every matching rule even when only this profile was named. Read the matching skill entrypoints and follow their relevant guidance. For read-only tasks use available copies without installing anything. Otherwise resolve missing skills with the [companion helper](references/agent-skills.md). If unavailable, disclose the gap and continue with project conventions and the checks you can run.

- For HTML, CSS and browser behavior, start with **modern-web-guidance** and use its relevant guides. For design, redesign, visual polish or critique, use **impeccable** and the [frontend checks](references/frontend-quality.md).
- For new interfaces or custom interactive controls, consult **ui-sdk** to evaluate behaviors. Use it for work on existing `@ui-sdk/*` components. During evaluation, skip its package installation steps. Prefer existing components or native controls when they fit. Adopt compatible packages only for a concrete benefit within scope. For React shadcn projects also use **shadcn** when editing those components.
- For a security review use **security-audit** within the requested scope. Skip UI skills for backend-only, tooling and plain copy changes.

Respect user references and existing architecture. Read other cards only for affected boundaries. Reuse loaded guidance during the same task.

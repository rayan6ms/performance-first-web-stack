# {{PROJECT_NAME}} — Agent Instructions

{{ONE_LINE_PROJECT_GOAL_AND_AUDIENCE}}

## Stack & decisions

- **Profile:** Use `{{PROFILE_NAME}}` and follow its companion selection for UI work.
- **Decisions, commands, and open blockers:** [docs/decisions.md](docs/decisions.md)
- Keep settled choices unless new requirements or concrete evidence justify changing the affected boundary.
- When a task hits a deferred decision in `docs/decisions.md`, ask its question before implementing the blocked part and proceed with independent work.

## Visual & product invariants

- **Never substitute, simplify, or redesign user-specified UI, reference components, or existing look-and-feel to hit a bundle or Lighthouse number without asking first.**
- {{PROJECT_SPECIFIC_CONSTRAINTS_LOCALE_BUDGET_OR_REMOVE}}

## Verification

- Run `{{VERIFY_COMMAND}}` after code changes, plus production build and browser/visual checks for UI changes.
- Update [docs/decisions.md](docs/decisions.md) only when a material decision, command, or blocker changes (replace the verification line in place).

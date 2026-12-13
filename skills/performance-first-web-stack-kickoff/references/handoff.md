# Project handoff

Write a lightweight, durable handoff so future agents know the project's constraints, commands, visual invariants, and open blockers without dragging 100 KB of stack policy into every repo.

## Files to write

```text
AGENTS.md            # ~20–30 lines: project goal, visual/product invariants, profile name, commands pointer
docs/decisions.md    # concise bullets: foundation, commands, key constraints, open blockers, latest verification
```

If the repository already has `docs/stack-decisions.md`, update that file in place instead of creating a second decision file. Merge into an existing `AGENTS.md` without overwriting user rules.

Templates: [project instructions](../assets/project-instructions.md) and [decision record](../assets/stack-decisions.md).

## Rules for keeping handoffs useful (and small)

- **Do not vendor `docs/stack/` by default.** Only copy the profile's `AGENTS.md` and `references/` into `docs/stack/` if the user explicitly asks for an offline/self-contained policy snapshot inside the repo.
- **Let manifests own exact versions.** Don't repeat `package.json` / `Cargo.toml` version lists in prose.
- **Store each fact once.** Keep `AGENTS.md` to stable project rules and pointers; keep `docs/decisions.md` to concise bullets covering stack choices, constraints/visual invariants, exact project-relative commands, and open blockers.
- **Replace obsolete verification blocks in place.** Never append dated troubleshooting logs or grow `docs/decisions.md` into an essay.
- **Skip word-counting and ID bureaucracy.** Do not run `wc -w`, log word counts, or maintain formal decision-ID lifecycles—just keep the files short, accurate, and easy to scan.
- **Keep commands portable.** Use paths relative to the project root, never machine-local absolute paths, and never store secrets or tokens.

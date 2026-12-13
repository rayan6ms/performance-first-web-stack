# On-demand companion skills

Install only the companion skill needed for the current task. Setup installs none of them. Plain copy edits and routine backend/tooling work need no design skill.

## Catalog

| Skill | Role and trigger |
| --- | --- |
| `impeccable` | **Primary design skill:** Use for design, visual polish, redesign and critique. Preserve the product’s visual direction. |
| `frontend-design` | **Optional design alternative:** Use when explicitly selected instead of Impeccable. |
| `modern-web-guidance` | **Browser platform companion:** HTML/CSS/client JavaScript, native interactions, browser support, accessibility, loading, images, or lifecycle. Use its relevant guides; it complements design and component skills rather than choosing the visual style. |
| `shadcn` | **Component implementation companion:** React work using shadcn/ui, its registry, presets, or components.json. Skip for Solid, Marko, Leptos, HTMX, and unrelated React projects. |
| `ui-sdk` | **UI SDK behavior and accessibility skill:** Consult for new UI, custom controls and existing @ui-sdk/* components. Evaluation alone never selects a dependency. |
| `security-audit` | **Security review companion:** Security questions, focused vulnerability review, or an explicitly requested codebase audit. Guidance is the default; full audits add independent verification, coverage records, and reporting. Ordinary auth implementation alone does not trigger an audit. |

Combine matching browser, design and component skills. Use one primary design skill. Honor the user's explicit choice and visual references.

## Locate or install

Read the matching entrypoint if exposed by the host. Reuse guidance already loaded. For read-only reviews use installed copies or `--check` only. Otherwise run the bundled [helper](../scripts/ensure-skill.mjs) from the project directory (use `node` 22+ if `bun` is unavailable):

```sh
bun <skill-directory>/scripts/ensure-skill.mjs <skill-id> --agent <current-agent-id>
```

- With no scope flag, the helper reuses any existing local or global copy; if missing, it installs **project-locally** so one project's companion never pollutes unrelated sessions.
- Pass `--global` to install globally, `--local` to restrict lookup/install to the project, `--check` for an offline check (exit 2 when missing), `--dry-run` to preview, or `--update` for explicit pin updates on unchanged managed copies.
- Supply the actual current agent ID (run `list` to inspect skills/agents). Read the returned `entrypoint` and resolve links relative to its directory.

A managed copy with `pinStatus: different` differs from the catalog. Review the reported revisions before updating. External copies follow their own updater.

## Runtime notes

- **impeccable:** The launcher fetches a checksum-verified engine on first use. Hooks and live mode are opt-in. For requested live sessions set IMPECCABLE_LIVE_COPY_AGENT=chat or off.
- **frontend-design:** Text-only guidance; no separate engine. Reuse the existing brief and keep the change scoped.
- **modern-web-guidance:** Catalog release 1.0.4. Follow the loaded skill’s search and retrieval syntax and skill-version token. Bundled guides work offline.
- **shadcn:** Use the selected React workspace and its configured shadcn CLI. Registry access may need network; do not initialize or change components during skill installation.
- **ui-sdk:** Read the installed adapter’s docs/llms.txt for its API. Beta adapters require compatible peers (Solid 2 + @solidjs/web or React 19). Skip installation during evaluation. Exposing createAgent or WebMCP actions requires explicit authorization.
- **security-audit:** Focused questions use guidance mode. Full audits require independent agents; target-code execution additionally requires the skill's restricted OS sandbox. File installation establishes neither capability.

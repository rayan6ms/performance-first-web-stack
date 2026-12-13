# Frontend, Accessibility, Images, & Quality

## Visual fidelity & browser platform

- Honor the user's explicit visual references, component libraries, and pre-rewrite UI. Do not silently strip shaders, animations, or third-party components to chase synthetic scores.
- Prefer Baseline Widely Available HTML/CSS/JS features (`<dialog>`, Popover API, `<details>`, native form validation, container queries, `dvh`, `light-dark()`) with graceful fallbacks when supporting older browsers.
- Respect `prefers-reduced-motion`, test 320px mobile reflow and 200% text scaling without horizontal overflow, and ensure keyboard reachability + visible focus rings on every interactive control.

## Product review

- Start with the audience, primary action, input devices and existing screenshots. Keep one clear path to the main action. Remove filler labels, unexplained decoration and repeated navigation when redesigning. Reuse spacing, icons and control styles.
- Distinguish selection, keyboard focus, success, correctness and errors using more than color. Style focus with product tokens. Check touch and programmatic focus separately from keyboard and D-pad navigation. Preserve visible focus for keyboard and remote users. Documentation examples are illustrative.
- Exercise the affected journey with realistic long content, empty, loading, populated, denied, failure and retry states as relevant. Compare before and after at matching widths. Record reproducible defects, impact and expected behavior. Recheck changed screens and shared controls. Separate taste and unrelated issues from blockers. Finish when agreed criteria pass. If requested scores stall, explain disagreements and remaining evidence without widening scope.

## Special environments

- **Installed PWA:** Check install, icons, standalone mode, safe areas, keyboard, offline recovery and update from a cached build. Keep private data out of shared caches. Distinguish real iOS/Android checks from viewport emulation.
- **Live sessions:** Use multiple clients. Check reconnect, expired rooms, duplicate actions, host departure, timing and convergence with authoritative state. Test each input device the product supports.

## Images & media

- Use framework image components (e.g., `astro:assets`) or Sharp/Unpic for responsive sizing, explicit `width`/`height` (preventing CLS), and modern formats (AVIF/WebP with fallbacks).
- Preload **only** the true LCP resource per route—do not globally preload fonts or hero assets that compete with another route's LCP image.
- Keep third-party fonts self-hosted and subsetted where practical; exclude unused assets and verify alt text (empty `alt=""` for decorative visuals).

## Quality & verification checks

- **Code hygiene:** Run lint, format and type diagnostics + `knip` (unused files/exports/deps) + dependency audit (`bun audit`) in `verify` / CI.
- **Browser & a11y checks:** Run Playwright + `@axe-core/playwright` against the **built production output** across representative desktop and mobile viewports (e.g., 360–390px and 1280–1440px), checking console errors, failed network requests, interactive journeys, and keyboard/focus transitions.
- **Performance & SEO:** Run Lighthouse CI against built routes when performance/SEO matters; confirm canonical URLs, `<title>`/meta descriptions, Open Graph tags, `robots.txt`, sitemap, and `noindex` on private/demo/staging routes. Never claim field Core Web Vitals compliance from local Lighthouse runs alone.

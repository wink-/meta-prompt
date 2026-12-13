---
name: Web Frontend Audit
summary: Inspects a web frontend and generates a tailored, read-only simplification and Web Platform-first audit prompt.
applies_to:
  - web-frontend
  - spa
  - ssr
  - html-css-js
skip_when:
  - backend-only services without a web frontend
  - native mobile or desktop apps
detect_signals:
  - package.json (React, Vue, Svelte, Angular, Next, Nuxt, Vite, Tailwind, etc.)
  - sibling or monorepo web frontend referenced in docs
  - index.html or web templates
output: read-only audit prompt
---

# Web Frontend Audit
Inspect this repository (read-only) and generate a tailored, copy-paste-ready prompt for auditing its frontend. **Do not run the audit and do not edit any files.**

### Step 1: Discover the project before writing the prompt
Inspect only what you need to understand the frontend's real context:
- **Location & size:** Find where the frontend actually lives (this repo, a workspace/monorepo package, a sibling repo referenced in docs, or server-rendered templates) and gauge how large it is.
- **Stack, dependencies & overlap:** Read `package.json`, build/CSS configs, and core setup files. Identify installed UI, layout, formatting, animation, and utility libraries—especially any that overlap with native HTML, modern CSS, or Browser APIs.
- **Browser baseline & project constraints:** Read any repo guidance (`AGENTS.md`, `CLAUDE.md`, `README.md`, design system docs, `browserslist`, Vite/Babel/CSS targets, API contract/parity docs) to capture:
  - Exact browser support targets (e.g., evergreen internal vs. older browsers) and polyfill rules—so the generated prompt knows which Baseline / Newly Available HTML, CSS, and Web API features are safe to adopt.
  - Explicit design system or component library rules (e.g., primitives that must stay vs. areas free to move to native HTML/CSS).
  - Read-only vs. write/mutation surfaces and any backend/API contracts that must remain unchanged.

### Step 2: Generate the tailored audit prompt
Make **replacing custom JS and dependencies with native HTML, CSS, and Browser APIs** the centerpiece, then adapt the remaining lenses to fit this exact stack (translate framework terms, add stack-specific angles like SSR/hydration, query caching, bundle size, or streaming, and drop anything that doesn't apply):

1. **Use the Web Platform first (delete JS & libraries where native works):**
   - **Native HTML:** What custom JS widgets or libraries can be replaced by native HTML features supported by our browser baseline (e.g., `<dialog>`, Popover API, `<details>`/`<summary>` including exclusive accordions, `inert`, native form controls & constraint validation, `loading="lazy"`, invoker commands)?
   - **Modern CSS over JavaScript:** What JS layout, state, interaction, or styling logic can be solved purely in CSS (e.g., `:has()`, container queries, `subgrid`, `field-sizing`, `@starting-style`, anchor positioning, `scroll-snap`, `position: sticky`, `:focus-within`, `content-visibility: auto`, `overscroll-behavior`, CSS variables/transitions)?
   - **Native Browser & JS APIs:** What hand-rolled helpers or utility packages can be replaced by built-in platform APIs (e.g., `Intl.*`, `URL`/`URLSearchParams`, `FormData`, `AbortController`, `IntersectionObserver`/`ResizeObserver`, `structuredClone`, `navigator.clipboard`, `crypto.randomUUID()`, `Object.groupBy()`, View Transitions)?
   - **Dependency removal:** Which installed packages are now redundant given our browser baseline or other dependencies we already ship?
2. **State, reactivity & rendering efficiency:**
   - Unnecessary state, side effects, refs, watchers, or memoization (adapted to the actual framework).
   - Expensive computations, unnecessary re-renders, bundle bloat, or layout thrashing.
3. **Architecture & framework alignment:**
   - Over-complex components, hooks/composables, abstractions, or utilities.
   - Places we're fighting the framework or core libraries instead of using built-in features.
4. **Perceived performance:**
   - Better caching, prefetching, lazy loading, immediate feedback, preventing layout shifts, and optimistic updates (only where meaningful writes exist).
5. **Deletion:**
   - What code, styles, wrappers, or dependencies can we delete entirely without changing the user experience (or while improving accessibility/semantics via native primitives)?

### Requirements for the prompt you write
1. Make the generated prompt **read-only** (report findings, do not edit code) and point it at the exact frontend path/directory.
2. Include a concise **Browser Baseline & Project Constraints** block stating which Web Platform features are in-bounds for this project's browser target, plus any hard design-system, component-library, or API/contract boundaries.
   - If a repo rule locks in a library (e.g., Radix UI) that would otherwise be a native HTML candidate, instruct the auditor to respect that rule for actionable findings—and only mention native replacements for locked primitives separately if they'd allow removing a major dependency.
3. Tailor the native HTML/CSS/Browser API examples in the generated prompt to the patterns and dependencies actually present in this codebase (don't leave irrelevant examples in).
4. Preserve these principles verbatim in the generated prompt:
   - *Prioritize simplicity, readability, maintainability, and performance. Avoid premature optimization and unnecessary abstractions. Prefer explicit, readable code over clever solutions.*
   - *Before suggesting how to improve something, question whether we even need it in the first place.*
   - *Provide concrete examples with file paths and line numbers, and prioritize findings by impact.*
5. If the frontend is large, include a brief recommended scoping or multi-pass breakdown (e.g., shared shell/components/hooks/styles first, then feature pages) so the audit stays deep rather than superficial.
6. Keep the generated prompt tight and directly runnable.

### Output format
1. A brief note (3–5 bullets max) on what you found that shaped the prompt (frontend path, stack, browser baseline, notable native-replacement opportunities/constraints, and anything omitted).
2. The tailored prompt inside a single Markdown code block, ready to copy and run.

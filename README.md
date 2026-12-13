# Meta-Prompts

Reusable meta-prompts that inspect a repository (read-only) and generate a tailored, project-aware prompt for it.

## Prompt Catalog

### Audits

Diagnostic meta-prompts that find bloat, accidental complexity, and mislayered rules.

| Prompt | Applies When | Skip When | Generates |
|---|---|---|---|
| [web-frontend-audit.md](web-frontend-audit.md) | Web SPA/SSR app (HTML, CSS, JS/TS, React/Vue/Svelte, etc.) — check sibling or monorepo UI paths if invoked from a backend repo | Backend-only services without a web frontend, native mobile or desktop apps | Read-only simplification & Web Platform-first audit prompt |
| [agent-instructions-audit.md](agent-instructions-audit.md) | Any repo with `AGENTS.md`, `CLAUDE.md`, nested/sibling instruction files, or agent skills | Repos with no agent instruction files | Read-only prompt to loosen overly restrictive rules, cut bloat, and move checks to the right layer |

### Delusional

Constraint-breaking meta-prompts that replace vague goals ("make it 10x better") with absurd, falsifiable targets (50% smaller, 100x faster, 90% fewer dependencies) to force first-principles leaps out of local optima.

| Prompt | Applies When | Skip When | Generates |
|---|---|---|---|
| [delusional-prompt.md](delusional-prompt.md) | Any non-trivial codebase where incremental improvements hit a ceiling (accepts an optional target like `50% smaller` or `100x faster`, or picks the sharpest targets from measured baselines) | Trivial/empty repos or pure static content with nothing to compress or accelerate | Read-only delusional prompt with measured baselines, hard numeric targets, math budget, and extractable leaps |

## Usage

From any project, ask your coding agent:

1. **Discover matching prompts:**
   > Check `wink-/meta-prompt` on GitHub and list which prompts apply to this project.
2. **Generate a tailored prompt:**
   > Fetch `<prompt-file>.md` from `wink-/meta-prompt` and run it against this project.
3. **Pass an optional delusional target:**
   > Fetch `delusional-prompt.md` from `wink-/meta-prompt` and run it against this project targeting `50% smaller` (or `100x faster`).

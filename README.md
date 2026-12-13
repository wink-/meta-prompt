# Meta-Prompts

Reusable meta-prompts that inspect a repository (read-only) and generate a tailored, project-aware prompt for it.

## Prompt Catalog

| Prompt | Applies When | Skip When | Generates |
|---|---|---|---|
| [web-frontend-audit.md](web-frontend-audit.md) | Web SPA/SSR app (HTML, CSS, JS/TS, React/Vue/Svelte, etc.) — check sibling or monorepo UI paths if invoked from a backend repo | Backend-only services without a web frontend, native mobile or desktop apps | Read-only simplification & Web Platform-first audit prompt |
| [agent-instructions-audit.md](agent-instructions-audit.md) | Any repo with `AGENTS.md`, `CLAUDE.md`, nested/sibling instruction files, or agent skills | Repos with no agent instruction files | Read-only prompt to loosen overly restrictive rules, cut bloat, and move checks to the right layer |

## Usage

From any project, ask your coding agent:

1. **Discover matching prompts:**
   > Check `wink-/meta-prompt` on GitHub and list which prompts apply to this project.
2. **Generate a tailored prompt:**
   > Fetch `<prompt-file>.md` from `wink-/meta-prompt` and run it against this project.

# Meta-Prompts

Reusable meta-prompts that inspect a repository (read-only) and generate a tailored, project-aware prompt for it.

## Prompt Catalog

| Prompt | Applies When | Skip When | Generates |
|---|---|---|---|
| [web-frontend-audit.md](web-frontend-audit.md) | Web SPA/SSR app (HTML, CSS, JS/TS, React/Vue/Svelte, etc.) — check sibling or monorepo UI paths if invoked from a backend repo | Backend-only services without a web frontend, native mobile or desktop apps | Read-only simplification & Web Platform-first audit prompt |

## Usage

From any project, ask your coding agent:

1. **Discover matching prompts:**
   > Check `wink-/meta-prompt` on GitHub and list which prompts apply to this project.
2. **Generate a tailored prompt:**
   > Fetch `<prompt-file>.md` from `wink-/meta-prompt` and run it against this project.

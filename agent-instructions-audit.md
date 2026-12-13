---
name: Agent Instructions Audit
summary: Inspects a repo's AGENTS.md, CLAUDE.md, and related agent instruction files and generates a tailored, read-only audit prompt to cut bloat, loosen overly restrictive rules, and move checks to the right layer.
applies_to:
  - any-repo
  - agents-md
  - claude-md
  - agent-skills
skip_when:
  - repositories with no agent instruction files (AGENTS.md, CLAUDE.md, GEMINI.md, .cursor/rules, copilot-instructions.md, or agent skills)
detect_signals:
  - AGENTS.md or CLAUDE.md (root, nested, or sibling repos)
  - .agents/skills/, .claude/, .cursor/rules/, .github/copilot-instructions.md
  - linter/formatter/typecheck configs to cross-check redundant rules
output: read-only audit prompt
---

# Agent Instructions Audit

Inspect this repository (read-only) and generate a tailored, copy-paste-ready prompt for auditing its `AGENTS.md`, `CLAUDE.md`, and related agent instruction files. **Default mode:** output the tailored prompt only—do not run the audit and do not edit any files. If the user explicitly asks you to run or try the audit too, execute the tailored audit read-only right after generating it (still do not edit any files).

### Step 1: Discover the project's instruction surface
Inspect only what you need to understand how instructions are organized and enforced:
- **Instruction inventory & size:** Locate all agent instruction files—root and nested `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/*`, `.github/copilot-instructions.md`, and local skill indexes (`.agents/`, `.claude/`, `.ai/`), plus sibling repo `AGENTS.md` files if referenced. Note line/token counts and whether `AGENTS.md` and `CLAUDE.md` are symlinked, shared, or duplicated.
- **Deterministic enforcement already in place:** Check linters, formatters, typecheckers, pre-commit hooks, and contract/architecture tests (e.g., `tsconfig.json`, ESLint/Prettier/Biome, Pint/PHPStan, Clippy/rustfmt, Pest/Vitest contract tests) so the audit can spot rules written in prose that tooling already enforces (or should enforce).
- **Real safety & contract boundaries:** Identify which rules protect genuine, high-risk invariants (e.g., read-only production databases, migration safety, security/auth boundaries, shared multi-repo API contracts) versus style preferences, workflow micromanagement, or historical defensive bans.

### Step 2: Generate the tailored audit prompt
Make **loosening overly restrictive rules and cutting always-loaded context bloat** the centerpiece, then adapt the remaining lenses to fit this repo's exact instruction layout:

1. **Loosen overly restrictive & calcified rules (keep agents effective, not handcuffed):**
   - **Hard bans vs. defaults:** Where are "NEVER / DO NOT / ALWAYS" rules blocking good engineering judgment when a softer default + brief rationale (*"Prefer X because Y; explain before deviating"*) would work better?
   - **Excessive approval gates:** Which rules force the agent to stop and ask permission for low-risk, reversible actions (adding a small helper, removing dead packages, reorganizing code) instead of reserving gates for genuinely risky or irreversible changes?
   - **Defensive workarounds that outlived their cause:** Which bans were written to stop one past model mistake or conflict with a generic skill, and now block legitimate simplification, native platform features, or cleanup?
   - **Missing "why":** Which constraints state a rigid rule without explaining the underlying reason—causing agents to over-apply the rule blindly or miss the actual risk?
2. **Separate real invariants from soft preferences:**
   - Explicitly distinguish **true non-negotiable guardrails** (data safety, destructive commands, production boundaries, external contracts—keep crisp and prominent) from **conventions and preferences** (soften, shorten, or drop).
3. **Move rules to the right layer (get prose out of always-loaded root files):**
   - **Move to deterministic tooling/tests:** Which code-style, formatting, import, typing, or structural rules are already enforced by linters/formatters/typecheckers/tests—or should be enforced there instead of repeated in every prompt?
   - **Move to on-demand docs, skills, or scoped nested files:** Which subsystem-specific procedures, long checklists, or edge-case rules only matter occasionally and should be linked on demand (or moved into a subdirectory `AGENTS.md` / skill) instead of sitting in the root file on every turn?
4. **Eliminate duplication, drift, staleness & generic filler:**
   - **Cross-file sync (`AGENTS.md` vs. `CLAUDE.md` vs. sibling/nested files):** Where are instructions duplicated, subtly contradicting each other, or maintaining two copies where a symlink or single source of truth would suffice?
   - **Stale references:** Verify every referenced file path, script, command, package version, and workflow in the instruction files against the actual repository.
   - **Generic boilerplate & context dilution:** Which lines give vague advice models already follow (*"write clean, readable code"*, *"be thorough"*) or dilute attention away from the rules that genuinely matter?
5. **Check for high-leverage gaps:**
   - Are any non-obvious, frequently needed facts missing (exact build/test/dev commands, quirky local runtime setup, hidden repo boundaries)? Only flag genuine high-impact omissions—never invent rules to fill space.

### Requirements for the prompt you write
1. Make the generated prompt **read-only** (report findings and concrete rewrites; do not edit files) and name the exact instruction files discovered in Step 1.
2. Require every finding to assign a clear verdict: **Keep (hard guardrail)**, **Loosen (ban → default + rationale)**, **Relocate (to linter/test/skill/nested doc)**, **Deduplicate**, or **Delete**.
3. Require **concrete before → after rewrites** for rules recommended to be loosened or tightened, plus an estimated line/size reduction summary.
4. Preserve these principles verbatim in the generated prompt:
   - *Prioritize clarity, agent autonomy, and signal-to-noise ratio. Every line in an always-loaded instruction file competes for attention with genuine safety rules.*
   - *Before rewriting a rule, question whether the rule is even needed in the first place—or whether a linter, test, or brief rationale would do a better job.*
   - *Provide concrete examples with exact file paths, quoted rules, and line numbers, and prioritize findings by impact.*
5. Keep the generated prompt tight and directly runnable.

### Output format
1. A brief note (3–5 bullets max) on what you found that shaped the prompt (discovered instruction files and sizes, `AGENTS.md`/`CLAUDE.md` relationship, existing linters/contract tests, and obvious tension points).
2. The tailored prompt inside a single Markdown code block, ready to copy and run.

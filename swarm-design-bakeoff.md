---
name: Swarm Design Bake-Off
category: swarms
summary: Inspects a repository and generates a tailored Antigravity /swarm prompt where a frontier coordinator (e.g., Gemini Neon) dispatches parallel workers (e.g., Gemini Helium) in isolated workspaces to implement and evaluate 5 genuinely distinct, mutually comparable designs, pick the winner on measured evidence, and open a clean PR.
applies_to:
  - any-repo
  - architecture
  - performance
  - implementation
  - benchmarking
  - multi-design
skip_when:
  - trivial single-file edits, one-line bug fixes, or style/copy tweaks where one obvious design exists
  - tasks with no runnable correctness check and no objective comparison axis (runtime/resource metrics, contract/eval suites, visual/UX rubric, or complexity trade-offs)
  - pure external-tool or third-party stack evaluations with no competing in-repo code architectures to implement
  - empty or pure static prose/content repos with nothing to implement or evaluate
detect_signals:
  - user-specified engineering problem, feature, refactor, or bottleneck with multiple viable architectural approaches
  - existing test suites, build scripts, or benchmark harnesses (Vitest, Jest, pytest, unittest, go test -bench, cargo bench, hyperfine, or custom perf/eval scripts)
  - hot paths, algorithms, queries, state/caching layers, UI/rendering pipelines, or complex subsystems with clear trade-off frontiers
output: Antigravity /swarm design bake-off & PR prompt
---

# Swarm Design Bake-Off

Inspect this repository (read-only) and generate a tailored, copy-paste-ready **swarm design bake-off prompt** that dispatches parallel workers in isolated workspaces to implement and evaluate 5 genuinely distinct designs for a concrete problem, picks the winner on measured evidence, and opens a clean PR. **Default mode:** output the tailored prompt only—do not spawn a swarm, do not edit any files, and do not open a PR. Because a multi-worker implementation swarm consumes substantial quota and mutates branches/PRs, wait for the user to paste the generated `/swarm` prompt into a fresh coordinator thread (e.g., **Gemini Neon**) or explicitly confirm before launching it.

> Why a parallel design bake-off instead of picking one approach up front? A single agent commits to the first plausible design and rationalizes its trade-offs in prose. Pinning fast, high-efficiency workers (such as **Gemini Helium**) in isolated workspaces to build **5 orthogonal implementations** and testing them under one frozen evaluation harness replaces armchair debate with measured evidence—while a frontier coordinator (such as **Gemini Neon**) judges the results and ships only the winner.

### Step 1: Discover the problem, harness & constraints before writing the prompt
Inspect only what you need to ground the bake-off in **this repo's real code, tests, and constraints** (never leave generic `INSERT_PROBLEM` placeholders):
- **Lock problem scope, separate compound asks & pick model pairing:**
  - If the user specified a problem, feature, refactor, or bottleneck, lock onto it and map the exact owning files, entrypoints, callers, and public contracts.
  - **Compound-request & external-tool gate:** If the user bundled multiple goals—especially *evaluating an external tool/library against the current stack* alongside *building or redesigning an in-repo feature*—do **not** mash them into one confused swarm. Scope the generated `/swarm` prompt to the **single sharpest in-repo implementation bake-off** (where 5 workers implement competing architectures against one contract), and note any separate external-tool evaluation or planning track in the brief summary rather than forcing it into the 5-design code race.
  - If the user did **not** specify a problem, inspect the codebase to surface the **3 highest-leverage, objectively comparable engineering problems** (e.g., a hot-path bottleneck, a brittle subsystem with competing architectures, a build/test/bundle/query hotspot, or a pending architectural choice) and build the generated prompt around the **#1 candidate** (listing the 2 alternates in the brief note).
  - Default to **5 distinct designs**—trim to **3–4** only if the problem's real design space genuinely has fewer non-overlapping architectural axes (never pad with filler variants).
  - Default to **Antigravity `/swarm`** with **Gemini Neon** as the main-thread coordinator/judge and **Gemini Helium** (state the explicit thinking level, e.g., `High` or `Extra`, suited to task complexity) pinned for implementation workers. If the user names another harness (e.g., git worktree subagents) or model pairing, adapt the orchestration syntax and model names cleanly.
- **Inspect existing tests, harnesses & git/PR state:**
  - Record exact, verified commands for **build, typecheck, lint, test, and benchmark/eval** from repo manifests/scripts (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, CI configs).
  - Check `git status` and the active branch. If the working tree has **uncommitted edits** or sits on an active feature branch, note it explicitly so the generated prompt runs from a **clean committed base ref or isolated worktree** without mutating or accidentally committing unrelated dirty changes.
  - Check whether a realistic test/benchmark harness or fixture set already exists. If not, define the exact inputs/scenarios and measurement method the coordinator must create and **freeze** before workers diverge—and explicitly mark unmeasured baselines as **unmeasured** until Phase 0 runs on the base commit.
  - Check the default base branch, branch/commit conventions, and any PR template (`.github/pull_request_template.md`) so the final PR matches repo norms.
- **Capture hard invariants & pick the real evaluation mode:**
  - Read `AGENTS.md`, `CLAUDE.md`, `README.md`, and core contract/schema docs to lock down **hard invariants** (public APIs, wire/schema compatibility, auth/security boundaries, behavioral parity, browser/runtime targets, dependency/license rules).
  - Choose the **evaluation mode that actually decides the winner**—never invent synthetic timing micro-benchmarks when speed is not a real bottleneck:
    - **Perf / resource mode** (when latency, throughput, peak memory, cold start, gzipped bundle/binary size, or query/hop count genuinely matters): warm-up + repeated iterations reporting median, p95/variance, and resource footprint.
    - **Contract / UX / ergonomics mode** (for UI tabs, schemas, APIs, or workflows where all reasonable implementations run in single-digit ms): automated contract/edge-case/persistence tests, realistic end-to-end workflow checks (plus visual/browser verification when UI changes), API/schema clarity, and maintenance risk.
    - *(Combine both only when performance and UX/contract design both genuinely constrain the solution.)*
  - Always pair primary metrics with **engineering footprint metrics** (net diff LOC, files touched, added dependencies, readability/maintainability).

### Step 2: Generate the tailored swarm bake-off prompt
Structure the generated prompt so the coordinator runs a disciplined, ungameable 5-phase design tournament (**Phases 0–4**):

1. **Enter `/swarm` with explicit model pinning & workspace isolation:**
   - Start the generated prompt with `/swarm` (when targeting Antigravity) so the session activates Swarm coordinator mode cleanly.
   - Pin roles to right-sized models: main-thread coordinator/judge on **Gemini Neon** (never writes feature code directly during the race), parallel implementation workers (`@design-1` .. `@design-5`) pinned to **Gemini Helium** (with an explicit thinking level such as `High` or `Extra`), and an independent `@verifier` to audit diffs and run official evaluations.
   - **Mandatory workspace isolation:** Spawn every implementation worker in its own isolated working copy (`workspace: "share"`—or explicit `git worktree` / isolated branch per worker if `share` workspaces are unavailable). Never let parallel implementation workers edit the shared (`inherit`) working directory.
   - **Verifier access without mutating main:** Require every design worker to commit its solution inside its isolated workspace and post its **exact working-copy path and commit SHA/branch** on the board when ready. Have `@verifier` inspect and run checks/benchmarks **directly inside each candidate's isolated working copy** (read-only) or inside its own isolated verification worktree checking out each candidate SHA one by one—never switching branches or touching files in the coordinator's main working directory.
   - **Quota & lifecycle discipline:** Keep the live roster compact (e.g., 5 design workers + 1 verifier = 6 workers, well under the 20-worker cap), cap failed-candidate fix retries to **at most 1 targeted round**, and **never `kill` the winning worker before its branch is safely landed** (killing a worker permanently deletes its isolated workspace).

2. **Assign 5 genuinely orthogonal, mutually comparable designs (prevent mode collapse & axis mismatch):**
   - Never tell 5 fresh workers *"implement a design for X"* without differentiation—they will converge on near-clones and waste 5x quota.
   - **Enforce apples-to-apples axes:** Every candidate must implement the **exact same problem scope and acceptance contract** so all 5 designs compete head-to-head on the same decision axis. Never scramble unrelated layers across slots (e.g., 3 storage formats in slots 1–3 alongside an unrelated concurrency pipeline in slot 4 and a folder reorganization in slot 5).
   - Assign each worker a **named, mutually distinct architectural thesis** tailored to this repo's actual problem and evaluation mode (drop any archetype that does not fit):
     - *Perf / systems axes (examples):* minimal/native zero-dep, algorithmic or data-structure shift, caching/indexing/precomputation, concurrency/streaming/batching, clean-sheet boundary simplification.
     - *Product / UI / schema / API axes (examples):* minimal extension of existing primitives, normalized relational/schema-first design, file/artifact-first or declarative config design, strict state-machine/typed-contract design, clean-sheet domain + UI architecture.
   - Require every worker brief to be self-contained: exact base/harness commit SHA (or external harness path), assigned thesis, owned files, hard invariants, forbidden edits (never modify the frozen evaluation harness), and concrete "done" criteria.

3. **Freeze the shared harness & run ungameable official evaluation:**
   - **Phase 0 — Frozen baseline & harness (before spawning design workers):** Start from a **clean committed base ref** (if the repo working tree is dirty, do not commit or overwrite unrelated edits—use a clean base worktree or ask the user to commit/stash first). Create and lock one **shared correctness + evaluation harness** matched to the evaluation mode from Step 1, run it on the unmodified base code, and record the **Baseline** numbers. For **greenfield or new-interface features**, also freeze the **exact external interface contract** (HTTP routes/JSON schemas, CLI flags, or public function signatures) in every worker brief—while leaving internal architecture, storage, module layout, and UI free—so all 5 candidates plug into the frozen harness without naming mismatches. Deliver the frozen harness cleanly to all `workspace: "share"` workers via either a dedicated temporary **bake-off base commit SHA** (passed to every worker) or an **external read-only scratch path** outside the repo so workers can run it locally without modifying it.
   - **Phase 1 — Parallel implementation:** All 5 workers implement their assigned design in isolated workspaces, pass unit tests + frozen correctness checks locally, commit inside their workspace, and post their working-copy path, commit SHA, and concise diff summary on the board.
   - **Phase 2 — Adversarial verification & official evaluation (`@verifier`):** For each candidate, audit `git diff` against the base commit to confirm the frozen harness/tests were not weakened or gamed, hard invariants hold, and the full repo test/lint/typecheck suite passes. Run the frozen evaluation harness against each candidate's isolated workspace:
     - When runtime/resource performance is a real decision axis, execute timing/resource benchmarks **sequentially (one candidate at a time)** on the same machine—with warm-up and multiple iterations reporting **median, p95/variance, and exact commands**—so concurrent builds never skew timings via CPU/I/O contention.
     - When the problem is primarily UI, schema, API, or workflow design, evaluate every candidate against the same frozen contract/scenario suite (plus visual/browser verification where UI changes) without inventing synthetic timing loops.
     - Record static engineering metrics for every candidate (net diff LOC, files touched, new dependencies, bundle/binary delta if applicable).

4. **Judge transparently on total engineering value:**
   - **Phase 3 — Coordinator scorecard & selection:** Synthesize a single **Baseline vs. Design 1–5 Scorecard** covering correctness/invariants (pass/fail), primary evaluation metrics (and delta vs. baseline), engineering footprint, and failure/maintenance risks.
   - Pick the **single strongest overall design** balancing measured gains against simplicity, maintainability, and operational risk (e.g., reject a 3% micro-win that adds 600 LOC of fragile complexity over a clean 2x win in 60 LOC). Do not frankenstein incompatible designs—only fold in one small, orthogonal insight from a runner-up if the coordinator explicitly re-runs the full test suite and official evaluation harness on the final branch and proves it strictly dominates.

5. **Land cleanly, purge losers & open an evidence-backed PR:**
   - **Phase 4 — Clean landing, worker cleanup & PR:** Create a clean feature branch off the original base branch (never push directly to `main` and never disturb unrelated dirty work), merge or cherry-pick **only the winning design's changes** (exclude losing prototypes and scratch artifacts; keep the harness script only if it fits repo conventions and provides lasting regression value), and re-run the full build, lint, typecheck, and test suite on the landed branch.
   - Only **after** the winning branch is verified and landed, kill/clean up all swarm workers and temporary workspaces.
   - Open a pull request following repo conventions (or leave the verified feature branch ready locally with the full PR title and body if remote push or PR CLI access is unavailable) containing:
     1. Problem summary, winning design, and why it beat the field
     2. The complete **Baseline vs. 5-Design Evaluation & Trade-Off Table** with exact reproduction commands
     3. One-line rejection rationale for each of the other 4 designs
     4. Verification summary (tests, lint, typecheck, invariants checked)

### Requirements for the prompt you write
1. Make the generated prompt **directly runnable** (beginning with `/swarm` when targeting Antigravity) with explicit model pinning (**Gemini Neon** coordinator + **Gemini Helium** with explicit thinking level for workers, unless the user requested another pairing) and isolated workspaces (`workspace: "share"` or explicit `git worktree`/branch isolation).
2. Anchor the generated prompt in **real file paths, verified build/test/eval commands, git/branch state, real evaluation metrics (perf vs. contract/UX), and hard invariants** discovered in Step 1—never leave placeholder tokens like `INSERT_PROBLEM` or invent synthetic timing benchmarks for non-perf features.
3. Explicitly name **5 (or N) orthogonal, mutually comparable architectural theses** solving the exact same problem boundary so parallel workers neither collapse onto near-clones nor scramble incompatible layers across slots.
4. Require **Phase 0 clean base + frozen harness delivery (plus exact external interface contract for new features)**, **Phase 1 isolated commits with path/SHA handoff**, **Phase 2 independent `@verifier` evaluation inside candidate workspaces (serialized timings when perf matters, max 1 fix retry)**, **Phase 3 transparent scorecard**, and **Phase 4 winner landing before worker cleanup**.
5. Preserve these principles verbatim in the generated prompt:
   - *Isolate every implementation worker in its own working copy (`workspace: "share"` or isolated git worktree/branch)—never let parallel design workers edit the shared working directory, and never kill the winning worker before landing its changes.*
   - *Evaluate apples-to-apples or the comparison is worthless: freeze one shared correctness + evaluation harness on the unmodified baseline first, disqualify any candidate that weakens tests or invariants, never invent synthetic timing benchmarks where speed isn't a real bottleneck, and when runtime/resource metrics do matter, run final timing benchmarks sequentially (one candidate at a time) to avoid CPU/I/O contention.*
   - *Optimize for total engineering value, not benchmark theater: judge winners on measured primary metrics alongside diff complexity, maintainability, and failure modes—then land only the winning design on a clean branch and include the full 5-design comparison table and runner-up rationale in the PR description.*
6. Keep the generated prompt tight, punchy, and directly runnable.

### Output format
1. A brief note (3–5 bullets max) on what you discovered in this repo that shaped the prompt (target problem & owning files, the 5 mutually comparable design axes chosen, evaluation mode & verified harness/git status, hard invariants preserved, recommended coordinator/worker model + thinking setup—plus any separate external-tool workstream split out or, if no problem was specified, 2 alternate problems to swap in).
2. The tailored `/swarm` prompt inside a single Markdown code block, ready to copy and run in a fresh coordinator thread (e.g., Gemini Neon in Antigravity).

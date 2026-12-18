---
name: Swarm Design Bake-Off
category: swarms
summary: Inspects a repository and generates a tailored Antigravity /swarm prompt where a frontier coordinator (e.g., Gemini Neon) dispatches parallel workers (e.g., Gemini Helium) in isolated workspaces to implement and benchmark 5 genuinely distinct designs, pick the winner on measured evidence, and open a clean PR.
applies_to:
  - any-repo
  - architecture
  - performance
  - implementation
  - benchmarking
  - multi-design
skip_when:
  - trivial single-file edits, one-line bug fixes, or style/copy tweaks where one obvious design exists
  - tasks with no runnable correctness check and no measurable comparison axis (latency, throughput, memory, bundle size, accuracy, diff complexity, etc.)
  - empty or pure static prose/content repos with nothing to implement or benchmark
detect_signals:
  - user-specified engineering problem, feature, refactor, or bottleneck with multiple viable architectural approaches
  - existing test suites, build scripts, or benchmark harnesses (Vitest, Jest, pytest, go test -bench, cargo bench, hyperfine, or custom perf scripts)
  - hot paths, algorithms, queries, state/caching layers, UI/rendering pipelines, or complex subsystems with clear trade-off frontiers
output: Antigravity /swarm design bake-off & PR prompt
---

# Swarm Design Bake-Off

Inspect this repository (read-only) and generate a tailored, copy-paste-ready **swarm design bake-off prompt** that dispatches parallel workers in isolated workspaces to implement and benchmark 5 genuinely distinct designs for a concrete problem, picks the winner on measured evidence, and opens a clean PR. **Default mode:** output the tailored prompt only—do not spawn a swarm, do not edit any files, and do not open a PR. Because a multi-worker implementation swarm consumes substantial quota and mutates branches/PRs, wait for the user to paste the generated `/swarm` prompt into a fresh coordinator thread (e.g., **Gemini Neon**) or explicitly confirm before launching it.

> Why a parallel design bake-off instead of picking one approach up front? A single agent commits to the first plausible design and rationalizes its trade-offs in prose. Pinning fast, high-efficiency workers (such as **Gemini Helium**) in isolated workspaces to build **5 orthogonal implementations** and testing them under one frozen benchmark harness replaces armchair debate with measured evidence—while a frontier coordinator (such as **Gemini Neon**) judges the results and ships only the winner.

### Step 1: Discover the problem, harness & constraints before writing the prompt
Inspect only what you need to ground the bake-off in **this repo's real code, tests, and constraints** (never leave generic `INSERT_PROBLEM` placeholders):
- **Lock problem scope, candidate count & model pairing:**
  - If the user specified a problem, feature, refactor, or bottleneck, lock onto it and map the exact owning files, entrypoints, callers, and public contracts.
  - If the user did **not** specify a problem, inspect the codebase to surface the **3 highest-leverage, benchmarkable engineering problems** (e.g., a hot-path bottleneck, a brittle subsystem with competing architectures, a build/test/bundle/query hotspot, or a pending design choice) and build the generated prompt around the **#1 candidate** (listing the 2 alternates in the brief note).
  - Default to **5 distinct designs**—trim to **3–4** only if the problem's real design space genuinely has fewer non-overlapping architectural axes (never pad with filler variants).
  - Default to **Antigravity `/swarm`** with **Gemini Neon** as the main-thread coordinator/judge and **Gemini Helium** (`High` or `Extra` thinking as suited to task complexity) pinned for implementation workers. If the user names another harness (e.g., git worktree subagents) or model pairing, adapt the orchestration syntax and model names cleanly.
- **Inspect existing tests, benchmarks & git/PR workflow:**
  - Record exact, verified commands for **build, typecheck, lint, test, and benchmark** from repo manifests/scripts (`package.json`, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, CI configs).
  - Check whether a realistic benchmark harness or fixture set already exists. If not, define the exact workload/inputs and measurement method the coordinator must create and **freeze** before workers diverge—and explicitly mark the baseline as **unmeasured** until the frozen harness runs on the base commit.
  - Check the default base branch, branch/commit conventions, and any PR template (`.github/pull_request_template.md`) so the final PR matches repo norms.
- **Capture hard invariants & evaluation axes:**
  - Read `AGENTS.md`, `CLAUDE.md`, `README.md`, and core contract/schema docs to lock down **hard invariants** (public APIs, wire/schema compatibility, auth/security boundaries, behavioral parity, browser/runtime targets, dependency rules).
  - Identify the **primary benchmark metric(s)** that actually govern this problem (e.g., p50/p95 latency, throughput, peak memory, gzipped bundle/binary size, query/hop count, build/test runtime, or eval accuracy) alongside **engineering footprint metrics** (net diff LOC, files touched, added dependencies, maintainability).

### Step 2: Generate the tailored swarm bake-off prompt
Structure the generated prompt so the coordinator runs a disciplined, ungameable 4-phase design tournament:

1. **Enter `/swarm` with explicit model pinning & workspace isolation:**
   - Start the generated prompt with `/swarm` (when targeting Antigravity) so the session activates Swarm coordinator mode cleanly.
   - Pin roles to right-sized models: main-thread coordinator/judge on **Gemini Neon** (never writes feature code directly during the race), parallel implementation workers (`@design-1` .. `@design-5`) pinned to **Gemini Helium**, and an independent `@verifier` to audit diffs and execute the official benchmarks.
   - **Mandatory workspace isolation:** Spawn every implementation worker in its own isolated working copy (`workspace: "share"`—or explicit `git worktree` / isolated branch per worker if `share` workspaces are unavailable). Never let parallel implementation workers edit the shared (`inherit`) working directory.
   - **Quota & lifecycle discipline:** Keep the live roster compact (e.g., 5 design workers + 1 verifier = 6 workers, well under the 20-worker cap), cap failed-candidate fix retries to **at most 1 targeted round**, and **never `kill` the winning worker before its branch is safely landed** (killing a worker permanently deletes its isolated workspace).

2. **Assign 5 genuinely orthogonal designs (prevent LLM mode collapse):**
   - Never tell 5 fresh workers *"implement a design for X"* without differentiation—they will converge on near-clones and waste 5x quota.
   - Assign each worker a **named, mutually distinct architectural thesis** grounded in this repo's actual problem, spanning different regions of the trade-off frontier (tailor the 5 axes to this stack—drop any archetype that does not fit):
     - **Minimal / native / zero-dep:** smallest blast radius, leveraging stdlib or platform primitives.
     - **Algorithmic / data-structure shift:** changes asymptotic complexity, representation, or memory layout.
     - **Caching / indexing / precomputation:** trades memory or invalidation discipline for hot-path speed.
     - **Concurrency / streaming / batching:** pipelines work, eliminates blocking/waterfalls, or collapses round-trips.
     - **Clean-sheet structural boundary:** simplifies abstractions or removes intermediate layers altogether.
   - Require every worker brief to be self-contained: exact base/harness commit, assigned thesis, owned files, hard invariants, forbidden edits (never modify the frozen benchmark/verification harness), and concrete "done" criteria.

3. **Freeze the shared harness & serialize official benchmarks (eliminate gaming and noise):**
   - **Phase 0 — Frozen baseline & harness (before spawning design workers):** On a clean commit from the base branch, lock one **shared correctness + benchmark harness** using realistic inputs and edge-case assertions, run it on the unmodified base code, and record the **Baseline** numbers.
   - **Phase 1 — Parallel implementation:** All 5 workers implement their assigned design in isolated workspaces and verify unit tests + harness correctness locally before reporting ready on the shared board.
   - **Phase 2 — Adversarial verification & serialized benchmarking (`@verifier`):** Inspect each candidate's `git diff` to confirm the frozen harness/tests were not weakened or gamed, hard invariants hold, and the full repo test/lint/typecheck suite passes. Run the official performance/resource benchmark **sequentially (one candidate at a time)** on the same machine—with warm-up and multiple iterations reporting **median, p95/variance, and exact commands**—so concurrent builds never skew timings via CPU/I/O contention. Record static metrics (net diff LOC, files touched, new dependencies, bundle/binary delta if applicable).

4. **Judge transparently on total engineering value:**
   - **Phase 3 — Coordinator scorecard & selection:** Synthesize a single **Baseline vs. Design 1–5 Scorecard** covering correctness/CI gate (pass/fail), primary benchmark metrics (and delta vs. baseline), engineering footprint, and failure/maintenance risks.
   - Pick the **single strongest overall design** balancing measured benchmark gains against simplicity, maintainability, and operational risk (e.g., reject a 3% micro-win that adds 600 LOC of fragile complexity over a clean 2x win in 60 LOC). Do not frankenstein incompatible designs—only fold in one small, orthogonal insight from a runner-up if the coordinator explicitly re-runs the full test suite and serialized benchmark on the final branch and proves it strictly dominates.

5. **Land cleanly, purge losers & open an evidence-backed PR:**
   - Create a clean feature branch off the original base branch (never push directly to `main`), merge or cherry-pick **only the winning design's changes** (exclude losing prototypes and scratch artifacts; keep the benchmark script only if it fits repo conventions and provides lasting regression value), and re-run the full build, lint, typecheck, and test suite on the landed branch.
   - Only **after** the winning branch is verified and landed, kill/clean up all swarm workers and temporary workspaces.
   - Open a pull request following repo conventions (or leave the verified feature branch ready locally with the full PR title and body if remote push or PR CLI access is unavailable) containing:
     1. Problem summary, winning design, and why it beat the field
     2. The complete **Baseline vs. 5-Design Benchmark & Trade-Off Table** with exact reproduction commands
     3. One-line rejection rationale for each of the other 4 designs
     4. Verification summary (tests, lint, typecheck, invariants checked)

### Requirements for the prompt you write
1. Make the generated prompt **directly runnable** (beginning with `/swarm` when targeting Antigravity) with explicit model pinning (**Gemini Neon** coordinator + **Gemini Helium** workers, unless the user requested another pairing) and isolated workspaces (`workspace: "share"` or explicit `git worktree`/branch isolation).
2. Anchor the generated prompt in **real file paths, verified build/test/benchmark commands, primary evaluation metrics, and hard invariants** discovered in Step 1—never leave placeholder tokens like `INSERT_PROBLEM` or generic design archetypes that do not apply to this repo.
3. Explicitly name **5 (or N) orthogonal, non-overlapping architectural theses** up front so parallel workers explore genuinely distinct designs instead of collapsing onto near-clones.
4. Require **Phase 0 baseline + frozen harness**, **independent `@verifier` diff/invariant checks**, **serialized (one-at-a-time) final timing runs**, **capped fix retries (max 1)**, and **winner landing before worker cleanup**.
5. Preserve these principles verbatim in the generated prompt:
   - *Isolate every implementation worker in its own working copy (`workspace: "share"` or isolated git worktree/branch)—never let parallel design workers edit the shared working directory, and never kill the winning worker before landing its changes.*
   - *Benchmark apples-to-apples or the comparison is worthless: freeze one shared correctness + benchmark harness on the unmodified baseline first, disqualify any candidate that weakens tests or invariants, and run final timing benchmarks sequentially (one candidate at a time) to avoid CPU/I/O contention.*
   - *Optimize for total engineering value, not benchmark theater: judge winners on measured primary metrics alongside diff complexity, maintainability, and failure modes—then land only the winning design on a clean branch and include the full 5-design comparison table and runner-up rationale in the PR description.*
6. Keep the generated prompt tight, punchy, and directly runnable.

### Output format
1. A brief note (3–5 bullets max) on what you discovered in this repo that shaped the prompt (target problem & owning files, the 5 distinct design axes chosen, verified test/benchmark harness status & primary metric, hard invariants preserved, recommended coordinator/worker model setup—and if the user did not specify a problem, 2 alternate benchmarkable problems they could swap in instead).
2. The tailored `/swarm` prompt inside a single Markdown code block, ready to copy and run in a fresh coordinator thread (e.g., Gemini Neon in Antigravity).

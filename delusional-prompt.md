---
name: Delusional Prompt
category: delusional
summary: Inspects a repository's real baselines and generates a tailored, falsifiable delusional prompt (e.g., 50% smaller, 100x faster, 90% fewer dependencies) that makes incremental tweaks impossible and forces first-principles architectural leaps.
applies_to:
  - any-repo
  - architecture
  - performance
  - simplification
  - moonshot
skip_when:
  - empty, throwaway, or trivial single-file repositories
  - pure static prose/content repos with no code, build, runtime, or workflow to compress or accelerate
detect_signals:
  - non-trivial source tree (LOC, file/module count, abstraction layers)
  - package/dependency manifests, build output, or bundle/binary artifacts
  - hot paths, DB/API/LLM bottlenecks, test/CI runtimes, or multi-step user workflows
output: read-only delusional prompt
---

# Delusional Prompt

Inspect this repository (read-only) and generate a tailored, copy-paste-ready **delusional prompt**—one with an absurdly ambitious, **falsifiable numeric target** that makes incremental tweaks mathematically impossible. **Default mode:** output the tailored prompt only—do not execute it and do not edit any files. If the user explicitly asks you to run or try the prompt too, execute the tailored prompt read-only right after generating it (still do not edit any files).

> Why not *"make this 10x better"*? Because *"better"* has no teeth—an agent will polish comments, tidy names, and stay trapped in the current local optimum. Concrete delusional targets (*50% less code*, *100x faster*, *90% fewer dependencies*, *full test suite in <2s*, *10x fewer clicks*) force first-principles rethinking because micro-optimizations cannot possibly close the gap.

### Step 1: Measure real baselines & constraints before writing the prompt
Inspect only what you need to ground the delusion in **this repo's physical reality** (never invent fake numbers):
- **Lock scope & user target:** Check whether this repo stands alone or belongs to a monorepo / sibling-repo stack so measurements stay apples-to-apples. If the user specified a target (e.g., *"50% smaller"*, *"100x faster"*, *"zero runtime deps"*, *"<2s test suite"*), lock onto it—or sharpen any vague goal (*"faster"*, *"simpler"*, *"better"*) into a brutal concrete number. If the user did not specify a target, discover the **3 sharpest delusional angles** for this repo and build the generated prompt around the #1 highest-leverage one.
- **Measure concrete baselines (read-only):** Gather real numbers from the codebase relevant to the chosen target:
  - *Size / complexity:* source LOC, file/module count, direct & transitive dependency count, built bundle/binary size, duplicate subsystems, and abstraction depth.
  - *Speed / latency / runtime:* query/network hop counts on hot paths, sync/blocking work, hydration/serialization layers, or build/test/cold-start durations. Measure static baselines directly; for runtime metrics not directly observable without running heavy workloads, cite existing benchmark/timing scripts if present or explicitly mark them as **unmeasured** so the generated prompt requires measuring before designing rather than guessing.
  - *Operational / UX / cost surface:* running services, config sprawl, local setup steps, workflow screens/clicks, or external API / LLM token cost drivers.
- **Separate hard invariants from sacred cows:** Read `AGENTS.md`, `CLAUDE.md`, `README.md`, and core architecture/contract docs to capture:
  - **Hard invariants** (cannot cheat by breaking these: active user capabilities, data integrity, auth/security boundaries, read-only external data, required external contracts).
  - **Sacred cows** (inherited technical choices like framework, runtime language, ORM, state library, rendering model, build pipeline, or service split—explicitly fair game to challenge under a delusional constraint).

### Step 2: Generate the tailored delusional prompt
Center the generated prompt on **one primary, falsifiable delusional target** (optionally paired with a non-regression guard constraint that prevents cheating, e.g., *50% less code with zero latency/bundle regression* or *100x faster with no new external services*—keep **one** primary math budget rather than splitting focus across two separate delusional targets) using these lenses:

1. **Lock the target with hard math (ban fuzzy goals):**
   - State the **exact measured baseline → absurd numeric target** (e.g., *42,000 LOC → ≤21,000 LOC*; *1,400 ms p95 → ≤14 ms*; *200 KB gzipped JS → ≤40 KB*; *68 direct packages → ≤10*; *45s test suite → ≤2s*).
   - Pick the axis that actually bites this codebase:
     - **Radical Contraction (`50%–80% smaller`):** source LOC, file count, bundle/binary size, or dependency tree—preserving 100% of active user capability.
     - **Order-of-Magnitude Speed (`10x–100x faster`):** core request/query latency, page load/interaction time, cold start, build time, or test suite runtime.
     - **Moving-Parts Collapse (`80%–95% fewer` / `Zero-X`):** dependencies, runtime services, build steps, abstraction layers, or config files.
     - **Scale, Cost, or Friction Collapse (`10x–100x`):** 100x data/traffic on the same hardware, 95% lower LLM/compute/query cost, or 10x fewer screens/clicks to finish the primary user flow.
   - **Calibration check:** If a cautious engineer could hit the target in a normal sprint with tidy refactors or micro-optimizations, it is **not delusional enough**—increase the multiplier or cut until incrementalism mathematically fails.

2. **Disarm "realism" and ban incremental padding:**
   - Explicitly forbid talking the target down (*"100x isn't realistic, so let's aim for 20%"*). Treat the delusional number as a non-negotiable physical mandate.
   - Explicitly ban micro-optimizations, style polish, or minor refactors unless they sit inside a structural plan whose math actually reaches the target.

3. **Block cheap cheating (keep the constraint honest):**
   - **No feature amputation:** Preserve all active user-facing capabilities. If a feature looks dead or low-value, list it separately as a **Product Cut to Question** rather than silently deleting capabilities to hit the number.
   - **No code golfing or safety stripping:** Shrinking code by obfuscating names, cramming formatting, dropping types, or deleting tests/error handling is disqualified.
   - **No complexity shifting (no shell games):** Moving heavy code or dependencies into a sibling repo, backend service, or build plugin does not count as deletion unless total system complexity genuinely drops (e.g., using an existing OS/server capability instead of shipping a multi-megabyte client WASM bundle)—and any work shifted to another layer must be disclosed explicitly alongside the cut.
   - **Respect hard invariants** from Step 1—and if a sacred cow or external constraint is the *exact* wall blocking the target, isolate it in a **Sacred Cows to Challenge** section showing what breaking it would unlock.

4. **Force a concrete math budget & structural proof:**
   - Require explaining **why the current architecture hits a hard ceiling** (the exact physics/bottleneck making incremental tweaks futile).
   - Require an **itemized, mutually exclusive baseline → target math budget** backed by exact file paths and subsystems (**no double-counting** files, ms, or KB across overlapping buckets) showing `baseline − sum(cuts) = projected total` closing the entire gap.

5. **Deliver BOTH the full delusion AND what to steal from it:**
   - **Part A — The Full Delusional Blueprint:** The uncompromising architecture that actually hits the absurd number—reason as if defending this design against a clean-sheet team starting today with only the hard invariants, keeping only what earns its keep and vaporizing historical accidents.
   - **Part B — Where Physics Pushes Back:** The real physical floor, hidden complexity, migration risks, and **where the cure becomes worse than the disease** (e.g., replacing clear, repetitive files with an opaque meta-framework DSL, or pushing hidden maintenance onto another team/service)—stated bluntly, never as an excuse to dilute Part A.
   - **Part C — Steal From the Delusion (High-Leverage Moves):** The 2–4 concrete structural moves discovered *only* by chasing the impossible target that can be shipped independently right now for outsized payoff (e.g., 30%–45% deletion or 10x speedup without a total rewrite), ranked by leverage.

### Requirements for the prompt you write
1. Make the generated prompt **read-only** (produce an evidence-backed delusional blueprint, itemized math budget, and ranked structural moves; do not edit files until the user chooses what to execute).
2. Anchor the generated prompt in **real measured baselines, file paths, subsystems, and hard invariants** from Step 1—drop any generic examples that do not fit this repo.
3. Explicitly ban vague/subjective targets (*"better"*, *"cleaner"*, *"more modern"*) and require a single **mutually exclusive baseline → target math budget** accounting for the full gap without double-counting.
4. Preserve these principles verbatim in the generated prompt:
   - *Do not negotiate the target down to something "realistic." Incremental tweaks cannot close this gap—if a proposal only moves the needle 10%, throw it out and rethink the architecture from first principles.*
   - *No cheating: you cannot hit the target by amputating active user features, deleting tests, weakening safety invariants, code-golfing readability, or playing shell games that hide the same complexity in another repo/layer.*
   - *Prove it with the repo's real physics: cite exact file paths, subsystems, and a mutually exclusive itemized math budget (no double-counting across buckets) showing how the pieces add up from the current baseline to the delusional target.*
5. Keep the generated prompt tight, punchy, and directly runnable.

### Output format
1. A brief note (3–5 bullets max) on what you measured in this repo that shaped the prompt (observed baselines, the primary delusional target chosen and why incrementalism fails on it, hard invariants preserved, and—if the user did not specify a target—2 alternate delusional targets they could swap in instead).
2. The tailored delusional prompt inside a single Markdown code block, ready to copy and run.

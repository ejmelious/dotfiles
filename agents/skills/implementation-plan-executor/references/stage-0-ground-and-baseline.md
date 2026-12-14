# Stage 0 — Ground & Baseline (once)

Establish solid ground before any code is touched. Read the control spine first. The orchestrator runs this stage, but delegates code reading to drift checkers so its own context stays small.

## 1. Select and verify the plan
Per the SKILL's input rules: find the plan folder(s) under `.ai-dev/implementation-plan/`, select the `<feature-slug>`, read its manifest entry, and **refuse to proceed** unless it is present, `signed_off: true`, `status: complete`, has no blocking `open_decisions`, and `target_repo` matches this repo.

Read the refined PRD, holistic architecture, milestone plan, the Phase 5 final validation (`phase-5-validation/final-validation.md`), and the manifest's milestone list (`depends_on`, `touches`, `kind`). From the final validation, note each cross-milestone seam and the milestones it involves; workers and reviewers get the seams their milestone touches. Don't read every eng spec in full here — the drift checkers and workers do that.

## 2. Discover the verification toolchain
Determine the real commands for install, build, typecheck, lint, and test from the repo — `package.json` scripts, CI config, Makefile. Don't assume command names. If no usable test setup can be established → unrecoverable → hard-stop and escalate.

Then establish a command for **every verifier the plan relies on**. Start from the plan's `verifier-audit.md`; if it's missing or the repo has changed since, run the `verifier` skill's embedded **audit** again. Check each test plan's verifier map and strategy: every existing pre-merge verifier they name — unit, integration, e2e, lint and architecture rules, golden data, contracts — needs a command that actually runs here, plus whatever it needs (a dev server, a database, seed data). "The full suite" means all of them from here on. If one the test plans rely on can't run here, hard-stop now: a run that skips it would report green without running the plan's checks. Post-merge verifiers (shadow, load, canary, rollout) aren't run; they're carried to the PR notes in Stage 2.

**Guardrails CI runs that the local suite doesn't.** Read the CI config for deterministic checks outside build, typecheck, lint and test: static-analysis rules (for example a semgrep rule that flags unbounded database reads), file ratchets that block new files or patterns, and package-boundary rules. For each, record in the main ledger a local command, or that it can't run locally. Those with a command are part of the full suite from here on. Those without one go in every PR note's "not verified" line.

**How to force execution.** Find how each runner bypasses its cache (`turbo … --force` or `TURBO_FORCE=true`, `bazel test --nocache_test_results`) and how to make it carry on after a failed task (`turbo --continue`). Record both. The control spine requires them at the gate and in Stage 2.

**Domain review skills.** List the review skills the repo provides for the kinds of change the plan makes, such as a frontdoor or API-boundary review, an agent-tool audit, or an eval-dataset scorecard. Record each one's name and trigger paths in the main ledger. Reviewers D and E in the gate, and the per-PR reviews in Stage 2, use them. When a skill is missing, say so in the ledger; the reviewer that would use it is skipped.

## 3. Can the test suite run concurrently?
Parallel worktrees each run the suite. Check the test setup for shared resources: a fixed database or schema (docker-compose services, a shared `DATABASE_URL`), fixed ports, global setup that writes to a fixed path, or an external service with shared state.
- Nothing shared → `concurrent_tests: true`.
- Shared, but the repo can point each workspace at its own copy (a database name, port, or output path set by env var or config) → give each worktree its own values and set `concurrent_tests: true`. Record the per-workspace settings in the main ledger.
- Shared and not isolatable, or you can't tell → `concurrent_tests: false`. Any test that touches the shared resource can collide with another workspace's, targeted tests included, so milestones run **one at a time**: every batch has one milestone (step 6).

## 4. Establish the baseline
Run the full toolchain in the main checkout.
- Fully green → that's the baseline.
- Not green → record the **exact set of pre-existing failures** as the baseline set. The invariant becomes "no new failures beyond this set."

Record `baseline_commit`.

## 5. Parallel drift checks
Fire one **read-only drift checker per milestone, in parallel** (Explore agents in Claude Code). Each gets the absolute path to its milestone's eng spec and checks that the files, symbols, routes, and contracts the spec says it will touch or reuse still exist and look as expected. It returns a short list: each drift item, `minor` or `major`, with file + symbol. It also returns three flags read from the eng spec: whether the milestone adds a database migration (its "Data model & migrations" section), changes dependencies, or changes a code-generation input.

- Any **major** drift (a premise no longer holds — the component it builds on was removed, the contract it extends was redesigned) → hard-stop and escalate now, before any code is written.
- **Minor** drift → recorded in that milestone's ledger for its worker to adapt to.

Drift checks see today's code, not the code earlier milestones will write. Give each checker the eng specs of the milestones it `depends_on`: anything those specs say they create is **not** drift, even though it doesn't exist yet. Workers re-check everything at pre-flight, against the merged code.

**Spikes** (`kind: spike`, or a milestone the milestone plan calls a de-risking spike) exist to answer a question later milestones depend on. Their dependents' drift checks here are provisional: each gets a second check after the spike merges, against the spike's findings (Stage 1).

## 6. Compute the execution layers
From the manifest's `depends_on`, group milestones into layers (layer 1 = no dependencies; layer N depends only on layers < N). Within a layer, split milestones that can't safely run side by side into separate sequential batches:
- their `touches` lists overlap (other than files that only get entries appended, like a route or export index — these merge cleanly);
- more than one adds a database migration, changes dependencies / the lockfile, or changes a code-generation input (GraphQL/OpenAPI schema, Prisma schema) — use the drift checkers' flags, not a guess from `touches`.

If a milestone has no `touches` (older plans), derive it from its eng spec's Changes and Traceability sections; if you can't, run it in a batch of its own.

Cap each batch at **3** parallel workers by default, or **1** when `concurrent_tests: false`.

## 7. Branch and initialize the ledgers
Create the integration branch `<feature-slug>` from `baseline_commit`. Initialize `.ai-dev/implementation-plan/<feature-slug>/.execution/ledger.md` (main ledger) and one `.execution/milestone-<N>/ledger.md` per milestone, per the control spine. Set `last_green_commit` to the baseline.

On completion of Stage 0, proceed to Stage 1.

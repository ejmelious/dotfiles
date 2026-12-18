# Stage 2 — End-to-End Validation (once)

Reached only when every milestone is `done` and merged into the integration branch. This is the executor's final proof that the whole plan is implemented and coherent — the mirror of the planning skill's Phase 5.

## 1. Full-suite green
Run the complete toolchain on the integration branch, with the cache bypassed and the CI guardrails from Stage 0 included (control spine). Record the cached-task count. The invariant holds: no new failures beyond the baseline set. If anything is red, it's a regression that slipped through → unrecoverable → hard-stop with an escalation report.

## 2. Traceability and whole-system conformance (fresh subagent)
Hand this to one fresh reviewer so the orchestrator doesn't load every diff. Give it the refined PRD, holistic architecture, the Phase 5 final validation, every milestone's eng spec and milestone ledger, and the full diff `baseline_commit..integration head`. It produces:
- **Traceability, planned vs actual:** start from Phase 5's coverage check (requirement → milestone → test) and fill in the task, commit, and passing test that actually delivered each row. A planned row with no implementing commit or no passing test is a gap; so is built behavior no requirement traces to.
- **Conformance:** the integrated result against the holistic architecture as a whole — each cross-milestone seam Phase 5 listed holds in the integrated code; no drift accumulated across milestones, no boundaries eroded, no duplication between milestones that were built in parallel without seeing each other.

A gap or drift that means the PRD isn't delivered → hard-stop with an escalation report rather than declaring success.

## 2b. Whole-stack correctness review (fresh subagent)
Traceability asks whether the plan was built. This asks whether what was built is right. Milestone gates each saw one diff, so bugs that need two milestones' code to show up get past them: a count path one milestone added, reached with a filter another added; a description sentence that contradicts a later one; a test written against behavior a later milestone changed. Give one fresh reviewer the full diff `baseline_commit..integration head`, the holistic architecture and the Phase 5 seams. Run the repo's local code-review skill if it has one, report-only. It hunts for correctness bugs and rates each.

Run it after the PR stack exists (section 3), so each fix lands on the PR branch that owns the code. Its findings go through the fix flow in section 3b, then the post-gate review. A Critical it marks "needs engineer" → hard-stop with an escalation report.

## 3. Prepare the PR stack (local branches only)
Turn the eng specs' commit plans into branches the human can push as stacked PRs. The stack is **linear, in the order milestones merged** into the integration branch: that's the only order in which every PR's base contains everything beneath it, so milestones built in parallel land one after the other.

1. List the planned PRs in landing order — milestones by merge order, and within a milestone the commit plan's order. Name them `<feature-slug>-pr<K>`. A commit plan that doesn't group into PRs (older plans) makes the milestone one PR.
2. Build each branch on the previous one (the first on `baseline_commit`) by cherry-picking that PR's commits from its milestone branch, using the ranges in the milestone ledger and skipping merge commits.
3. **Verify.** At each milestone's last PR, the tree must equal that milestone's merge commit on the integration branch (`git diff --quiet <pr-branch> <merge-commit>`). For a PR that ends mid-milestone, run the full toolchain; it should be green on its own. If it's red, fold it into the milestone's next PR and note why.
4. **Fallback.** If a cherry-pick conflicts or a tree doesn't match (usually merge rework moved code between milestones), discard the cherry-picked branches and build the stack as **one PR per milestone**, each branch at that milestone's merge commit on the integration branch. That's always exact, because each is a step of the already-verified integration history. Say in the report that the fallback was used and why.

Record the stack in the main ledger.

## 3a. Per-PR domain reviews
For each PR that touches a path a domain review skill covers (Stage 0's list, such as a frontdoor or API-boundary review), run that skill once on the PR's own range (`<previous pr-branch>..<pr-branch>`), report-only, in a fresh subagent. These reviews judge a reviewer-sized change against the domain's rules, so they run per PR, not per milestone. Write each report to `.execution/pr-notes/pr<K>-<skill>-review.md`. Its findings go through section 3b.

## 3b. Fixing after the gates
A fix found in Stage 2, or asked for after it, is committed on the PR branch that owns the code. Then:
1. Merge it forward into every PR branch above, each with `git merge --no-ff`. Never rebase or rewrite the stack.
2. Cherry-pick the fix's commits, not the merges, onto the integration branch.
3. Check that the top PR branch's tree equals the integration branch's.

A new PR that the work needs, such as an eval fix that must land before a scheduling PR, goes into the stack where its dependencies put it, and the branches above it are renamed to keep the order.

Every commit added this way goes through the **post-gate review**: the gate's reviewers that apply to it (A scoped to the fix and the code it touches, and B to E by their triggers) review the new commits together, before the final report. Then the suite runs again (section 1). The gate budget applies per round. A fix that a reviewer escalates stops the run like a gate escalation.

For each PR, write a **verification note** to `.execution/pr-notes/pr<K>.md`, ready to paste into the PR description: the verifiers that ran on it and their results (from the milestone ledgers and gate reviews), new verifiers it adds with their red/green proof, the domain and post-gate reviews it went through, what it could not verify (including CI guardrails that can't run locally), and the post-merge verification from the test plan (shadow, load, canary, rollout) with the evidence each should produce. Record each note's size from the branch itself (`git diff --shortstat <previous pr-branch> <pr-branch>`), and update it whenever a later fix changes that PR.

## 4. Final report
Write the implementation report (format in the control spine), including:
- the whole-stack review, the per-PR domain reviews and the post-gate reviews: findings, fixes and their commits;
- the TypeScript review section, aggregated from each milestone's `typescript-review.md`;
- the unit test audit section, aggregated from each milestone's `test-audit.md` and `probes.jsonl`;
- the PR stack, with each PR's verification note;
- verifiers built in the run, and the proposed verifiers from every `verifier-escapes.md`;
- the post-merge verification still to do;
- every non-blocking open decision the workers settled, with the choice and why;
- the carried-forward risks: test plans' coverage gaps and accepted risks, Phase 5's outstanding concerns and safety flags, and `out_of_scope_findings`, which were left untouched.

Set the main ledger `run_status: complete`.

Then hand back to the human with the report. The PR stack holds the work, committed but unpushed, ready for their review.

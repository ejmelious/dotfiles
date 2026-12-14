# The Execution Loop

Every milestone runs through it: the worker's **per-task cycle** builds and verifies the work, then the orchestrator's **review gate** independently confirms the milestone is done before it's merged. Read the control spine (`verification-ledger-escalation.md`) first — it defines green, budgets, and the hard-stop.

## Per-task cycle (milestone worker)

For each task in the order the eng spec's task list defines:

1. **Read the task** — its description, **acceptance criteria** (eng spec), and the **test the test plan specifies** for it.

2. **Test-first (where a test is specified).** Write or extend that test *before* implementing, and run it to **watch it fail**. A test that passes before the code exists is testing nothing. Where the test plan didn't pre-specify a test, add one alongside the implementation.

   **TypeScript unit tests** follow the `typescript-unit-testing` skill in embedded **write** mode, against the task's entry in the test plan's "Unit test design". Here, run its **`red`** phase: write the tests and watch each fail for the right reason. Don't probe yet; the code doesn't exist, and probes need a green baseline. (A task that only adds tests to existing code skips `red`; its tests are proven in step 4.) If a test exposes a bug in code this task doesn't own, don't encode the buggy behavior and don't fix it: record it in the milestone ledger as a finding for the gate.

3. **Implement** what the eng spec specifies — no more and no less. Honor its reuse-vs-net-new decisions and the architecture, and the error handling and edge cases it lists. Anything in its "Not doing" list is off-limits, even when it looks like an obvious improvement; so are the out-of-scope findings you were given. Scope explosion is an unrecoverable trigger, not a license to keep going.

   **Search before writing a helper.** Before adding a function that parses, normalizes or adapts a shape other code also handles (an error envelope, an ID format, a date, a response body), search for an existing one. Search by the shape's most distinctive access, not by a name you'd choose: `rg -n "networkError.result" packages/`, not `rg parseError`. Check shared packages first, then sibling packages. When you find one, reuse it if it fits. If it almost fits, record in the ledger why it doesn't, and note it as a follow-up candidate. Write a near-duplicate only when the eng spec calls it net-new.

   **Non-blocking open decisions** (in the eng spec or the manifest): don't stop. Take the option the plan recommends; if it names none, take the one most consistent with the holistic architecture. Record the choice and why in your milestone ledger.

4. **Verify (inner loop)** — the task's targeted tests plus typecheck/lint. The previously-failing test should now pass. For TypeScript unit tests, then run `typescript-unit-testing`'s **`verify`** phase: every planned *bug to catch*, and every test written after the code, gets a mutation probe logged to `<abs main checkout>/.ai-dev/implementation-plan/<feature-slug>/.execution/milestone-<N>/probes.jsonl`. A planned bug that survives means the test is weak: strengthen it and probe again before moving on.

5. **Self-correct on failure** — within the per-task budget, each attempt a *different* hypothesis. Same failure signature twice → stop (non-progress). Budget exhausted → return `halted` with the evidence.

6. **Confirm acceptance criteria** — explicitly check each one is met. Tests passing and criteria met are both required, and so is every planned bug to catch for this task showing `KILLED` in the probe log.

7. **Commit** per the eng spec's commit plan, staging files by explicit path. Commit locally — never push. Keep each planned PR's commits contiguous and in plan order, so every PR is a clean range on the branch, and record each PR's last commit in the ledger.

8. **Update the milestone ledger** — task status, commit(s), criteria satisfied, tests covering it.

After the last task, confirm each of the milestone's **exit criteria** (milestone plan) is met — task-level criteria passing doesn't guarantee it. Then run the full suite in the workspace and return `ready_for_gate`.

**Verifier tasks** (from the test plan's "Verifiers to build", or a whole `kind: verifier` milestone) use the `verifier` skill's embedded **build** mode: make the bad case first, then show the verifier fails on it for the right reason and passes on correct code. Record both runs in the milestone ledger. A verifier is proven before any task it guards starts — the guarded task's tests then run with it.

**Spike milestones** answer questions rather than ship behavior. Write the answers, with evidence, to `.execution/milestone-<N>/spike-findings.md`. Commit only code the eng spec says ships; throwaway exploration stays off the branch.

**TypeScript fix rules apply throughout** — not only when fixing review findings. Never make code compile or tests pass with `as any`, `as unknown as T`, a new non-null `!`, `@ts-ignore` / `@ts-expect-error`, `eslint-disable`, loosened tsconfig, or a weakened or deleted test or verifier — no lowered rule levels or thresholds, new skips, or golden or snapshot updates that aren't the intended behavior change. Validate data at trust boundaries instead of asserting its type.

## Review gate (orchestrator)

The gate replaces the human checkpoint, so it must be independent: reviewers are fresh subagents that see only the result, never the worker's reasoning. Fire the reviewers that apply **in parallel**: A always, B to E when their conditions hold. The full-suite result every reviewer receives must come from a run with the cache bypassed (control spine).

### Reviewer A — acceptance & architecture
Inputs: the milestone's exit criteria (milestone plan), the eng spec, task list, acceptance criteria, test plan, holistic architecture, the cross-milestone seams it touches, the milestone diff (`start_commit..branch head`), the milestone ledger, and the full-suite result. Ask it to actively try to falsify:
- **Every acceptance criterion** for every task is met — actually, not approximately — and so is every **exit criterion** of the milestone.
- **Scope** — nothing from the eng spec's "Not doing" list was built, and nothing beyond the spec was added. The error handling and edge cases the spec lists are implemented and tested.
- **Seams** — each cross-milestone seam this milestone touches matches the other side: the merged code, or the other milestone's eng spec if it isn't built yet.
- **Open-decision choices** recorded in the ledger are consistent with the plan and the architecture.
- **Spikes:** the findings answer every question the spike was for, with evidence.
- The **full suite is green** (no new failures beyond the baseline set).
- **Architecture conformance** — no drift from the holistic architecture; reuse honored; net-new introduced cleanly.
- **No regressions** — the milestone's changes are self-consistent and nothing earlier broke.
- **Tests are real** — they assert the behavior, not tautologies. Reviewer C audits TypeScript unit tests in depth; A checks that the tests exercise the criteria at the levels the test plan names.
- **Partial failure after a side effect** — where code does more work after a write, charge or send has happened, each dependency of that later work has a test failing it on its own. A `.catch` on only some of them is a defect: the caller would report a saved write as failed.
- **Duplication** — no new helper repeats one the repo already has. Search by the distinctive access the new code makes, and name the existing helper in the finding.
- **Query cost** — for each query shape the milestone adds or opens to a new caller (a new filter, a count, an existing query reached from an agent tool or public API), name the index that serves it and say whether the query forces one with a hint. Estimate its cost at the largest tenant the plan or repo states; if neither states one, ask in the gate review rather than assume. A filter outside the index that a high-volume caller can reach is a finding, unless the test plan accepted it as a risk with that cost stated. Run the CI guardrails Stage 0 recorded for database reads on the changed files, and treat their findings the same way.
- **Guardrails** — the CI guardrails Stage 0 recorded (static-analysis rules, file ratchets, package-boundary rules) pass on the milestone diff, or the ones that can't run locally are named.
- **Verifiers** — every **pre-merge** verifier the test plan maps to this milestone ran and passed; each new verifier has its red and green proof in the ledger; no existing verifier was weakened. **Post-merge** entries (shadow, load, canary, rollout) can't run yet: check only that each has a verification plan stating the evidence it should produce. They go to the PR notes in Stage 2, and their absence of results is not a defect.
- **Escapes** — if it finds a defect the verifiers all passed, it says so. The orchestrator runs the `verifier` skill's **escape-note** on it and appends the result to `.execution/milestone-<N>/verifier-escapes.md`. The run doesn't build these; they go to the final report.

It writes `.execution/milestone-<N>/gate-review.md` and returns `pass`, `fix` (with specific defects), or `escalate` (a problem that isn't a local fix: drift, scope, design).

### Reviewer B — TypeScript (when the diff touches `.ts`, `.tsx`, `.mts`, `.cts`)
Run the `typescript-review` skill in **embedded, report-only mode** (see that skill's "Embedded mode" section). Give it: the workspace path, the commit range `start_commit..branch head`, the report path `.execution/milestone-<N>/typescript-review.md` (absolute, main checkout), and the full-suite result so it doesn't re-run the checks. It makes no edits and no commits.

Its findings map to the gate like this:

| Finding | Gate effect |
|---------|-------------|
| 🔴 Critical or 🟠 High, fixable by the worker | `fix` — goes to the worker |
| 🔴 Critical marked "needs engineer" (public API used outside the repo, product decision, new dependency) | `escalate` |
| 🟠 High marked "needs engineer" | doesn't block; carried to the final report's follow-ups |
| 🟡 Medium / ⚪ Low | doesn't block; counted in the final report |

### Reviewer C — unit tests (when the milestone has a unit test design, or the diff touches TypeScript test files)
Run the `typescript-unit-testing` skill in **embedded audit** mode (see that skill's "Embedded mode" section). It runs when the test plan has a "Unit test design" for this milestone or the diff adds or changes `*.test.ts(x)` / `*.spec.ts(x)` files. Give it: the workspace path, the commit range `start_commit..branch head`, the test plan, the worker's probe log, the report path `.execution/milestone-<N>/test-audit.md` (absolute, main checkout), and the full-suite result. It reads the tests in scope and checks that every acceptance criterion assigned to a unit test has a test that would fail if the criterion broke. It re-probes the planned bugs to catch in a scratch copy of the workspace, never in the workspace itself, because A and B are reading it at the same time. It makes no edits and no commits.

What counts as Critical/High here: a test that can't fail guarding an acceptance criterion; an acceptance criterion assigned to a unit test that no test would catch breaking; a planned bug to catch that survives; a flaky test. Coupling to implementation, redundancy and weak-but-working oracles are Medium/Low.

Its findings map to the gate exactly like B's: Critical/High fixable by the worker → `fix`; Critical marked "needs engineer" (usually: the intended behavior is a product decision) → `escalate`; High marked "needs engineer" → doesn't block, carried to the final report's follow-ups; Medium/Low → doesn't block, counted in the final report.

### Reviewer D — agent tools (when the diff changes an agent tool's inputs, description or output)
Trigger: the paths Stage 0 recorded for agent tools (in a monorepo with an agent, usually `*-agent-tools/**`). Run the repo's tool audit skill in report-only mode, with the workspace path, the commit range and the report path `.execution/milestone-<N>/agent-tool-review.md`. If the repo has no such skill, D still checks the points below itself.
- **Descriptions describe, they don't direct.** A description or field description says what the tool returns and what each value means. It doesn't tell the agent which tool to call next, what to pass for a given phrasing, or how to break a question into calls; it doesn't name another tool. These recipes go stale silently and override the agent's own judgment.
- **Released inputs stay.** No released input is removed, renamed or narrowed. New inputs are optional.
- **Cost of inputs.** Each new input that reaches the database is covered by Reviewer A's query-cost check; D names the ones that do.
- **Before-and-after evals** ran for the tool change, with every item below the bar explained.

### Reviewer E — eval datasets (when the diff adds or changes eval items)
Trigger: the dataset paths Stage 0 recorded. Run the repo's eval scorecard skill, read-only, on the changed items and the items their fixtures affect, with the report path `.execution/milestone-<N>/eval-scorecard.md`. Blocking findings:
- an item that can pass with a wrong answer, such as one that asserts only tool calls when the question has a checkable answer;
- an item whose seed or mocks make the right answer impossible or trivial, such as a fixture that doesn't exist or mocks the item was meant to test;
- an item that scores below the bar because of this change.

A dataset is not scheduled, and a PR that schedules it is not ready, until its items have passed this review.

D's and E's findings map to the gate like B's: Critical/High fixable by the worker → `fix`; Critical marked "needs engineer" → `escalate`; High marked "needs engineer" → carried to the final report; Medium/Low → counted.

### Combining the verdicts
- Every reviewer that ran returns `pass`, with only non-blocking findings from B to E → **Pass**: merge per Stage 1.
- Any `escalate` → **Escalate**: unrecoverable → hard-stop per the control spine.
- Otherwise → **Fix**: send the worker one combined, numbered list of defects: A's, B's (IDs like `TS-03`), C's (`UT-02`), D's (`AT-01`) and E's (`EV-01`). The worker fixes them with the per-task cycle — test-first where the finding has a runtime failure scenario; a type-only fix is proven with typecheck; a strengthened test is proven by probing the bug it missed; an eval fix is proven by a five-rep run of the changed items — commits each fix with the finding ID in the body, re-runs the full suite, and returns `ready_for_gate`. Then re-review: A re-checks the cited defects plus the new diff; B to E re-check only their cited findings against the new commits. Bounded by the gate budget.

Only a clean **Pass** lets a milestone merge. There is no "merge with known blocking issues" path.

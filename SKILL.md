---
name: vibe-proof
description: >-
  Use only on explicit invocation of vibe-proof or an explicit request for a plain-language statechart, feature map, false-green verification (mutation, property, golden or randomized interaction tests), or ambitious evidence-based optimization.
  仅在点名使用或明确要求上述状态图、功能地图、防假绿灯实证验收或大胆目标实证优化时启用。根据阶段和担忧自动选 1–2 个模块并用一句话说明理由，无需用户记模块名。普通开发、测试、提速不触发。
---

# Vibe-Proof

Identify the exact failure mode the user fears most, then pick the smallest piece of evidence that can expose it.
Use the user's language. Describe things the user can see, perform, and verify.

## Auto-Routing

| Stage & Concern | Primary Module | Deliverable |
|---|---|---|
| Before coding: multi-step flow might miss cancel, retry, or edge cases | **A · Plain-Language Statechart** | Confirmable paths & invariant guardrails |
| Long-term iteration: afraid of forgetting old capabilities and exceptions | **B · Feature Map** | Maintainable 30–40 line feature cards |
| After coding: afraid of false-green tests or fixing one thing breaking three | **C · Anti-False-Green Empirical Verification** | Repro steps, counterexamples, real results |
| Need order-of-magnitude speedup or architectural slimming | **D · Delusional + Empirical Optimization** | Proposal for approval + before/after benchmarks |

1. Do not activate on routine *"run tests"*, *"fix this"*, *"make it faster"*, or mere mentions of the tool name.
2. When the user specifies a deliverable, prioritize that requested scope—do not force the full suite.
3. Pick **1 module** by default. Add a second only to cover an independent risk.
4. For example, taking over an old feature + checking regressions -> **B + C**; optimizing while guarding correctness -> **D + C**.
5. For multi-stage tasks, re-evaluate at stage transitions; never pre-execute later stages.
6. Open with one plain sentence, e.g.: *"You're worried about duplicate submissions—I'll map where timeouts go first, then list the outcomes that must never repeat."*
7. When read-only, output charts, cards, evidence, or verification plans without editing files or injecting faults.
8. Respect existing project approvals, data access limits, and external operation boundaries.

## A · Plain-Language Statechart

Read [Statechart & Feature Map Templates](references/statechart-and-feature-map.md).
Trace from entry point to user-observable outcomes, recording existing behavior separately from proposed behavior.

- Write nodes in plain language (*"Checking payment"*), never code variable names, endpoints, or DB columns.
- Label arrows with user actions, external events, or observable conditions.
- Draw a Mermaid flowchart with **at most 20 arrows**, counted by actual connections.
- If exceeding 20 arrows, summarize the main flow first and break out necessary branches into separate diagrams—each within the cap.
- Check double-clicks, disconnects, timeouts, back navigation, cancellation, recovery, and late-arriving responses.
- Distinguish *"outcome still unknown"* from *"confirmed failure"* so users are not misled into retrying blindly.
- Verify every non-terminal state has an exit, every loop has a termination condition, and every terminal state has a visible outcome.
- Write **3–5 always-true invariants**, each paired with a triggerable counterexample.
- Walk the user through the critical paths on the diagram and highlight branches that still need a decision.
- Submit the diagram and invariants; wait for confirmation before coding. Stop here if only a diagram was requested.

## B · Feature Map

Use [Feature Card Template](references/statechart-and-feature-map.md).
Start from one user goal; inspect existing docs, entry points, actual behavior, and regression evidence first.

- Maintain one card per feature inside existing `docs/features/` or `references/features/`.
- If neither exists and writes are authorized, default to `docs/features/`.
- When read-only or when only content is requested, deliver the card directly in the reply.
- Keep each card **30–40 lines**. Reuse existing cards; split by independent user goal when exceeding the budget.
- **Sub-features**: completable sub-tasks, boundaries, and dependencies.
- **User POV**: entry point, actions, feedback, and fallback from the user's perspective.
- **Proof bar**: replayable steps, expected outcomes, and evidence locations.
- **Gotchas**: fragile exceptions, legacy behavior, and still-unknown conditions.
- Pair every key capability with at least one verification check; mark unknowns explicitly.
- Separate planned capabilities from verified capabilities.
- During iteration, update only changed items and re-check old entry points and failure paths.

## C · Anti-False-Green Empirical Verification

Choose checks matching the user's concern from [Empirical Verification Templates](references/empirical-verification.md).
Pin version, data, environment, and expectations first; record baseline commands, exit codes, and actual test counts.
Zero samples, skipped critical cases, or unexecuted assertions can never be marked as passed.

### Check Real Side Effects · `be empirical`

- Trace user actions to the final persisted outcome; confirm the observation point is independent of the return value under test.
- Re-open saved artifacts and verify contents; re-parse exported files.
- Check invocation count, ordering, durability, and absence of unintended side effects.
- Use isolated data and controlled dependencies—never experiment with real payments, emails, or production writes.
- When only mocked evidence exists, explicitly state which external boundaries remain uncovered.

### Turn Incidents into Property Regressions

- Save the minimal failing input, then generalize the property that all similar inputs must satisfy.
- Construct normal, boundary, and counterexample cases judged against an independent oracle.
- Reproduce the failure on an isolated prior version first, then verify the fix and adjacent behavior.
- If the prior version is unavailable, state the missing pre-fix evidence—never fabricate a failing run.
- Record generator range, sample count, random seed, and the shrunk minimal counterexample.

### Mutation Checkup

- Run only when permitted and isolated; confirm the original test suite passes deterministically first.
- In a temporary copy, inject **5–8 single-point fake bugs**, one at a time.
- Run relevant tests after each injection and verify the failure is caught by the target assertion.
- Classify each as **killed**, **survived**, **equivalent**, **invalid**, or **undecided**; compile errors do not count as killed.
- Restore the temporary copy after every round (even on exception) and verify file hashes before the next mutant.
- Stop and report immediately if restoration fails; never reset the user's workspace.
- Re-run the clean baseline at the end and report surviving gaps and missing tests.

### Golden Samples & Randomized Interaction Tests

- Freeze approved inputs and outputs; document allowed non-semantic normalizations.
- Explain every diff item by item; never overwrite golden samples without confirmation.
- Generate replayable action sequences in an isolated UI, checking invariants at every step.
- Cover rapid repeats, undo, back navigation, timeouts, and recovery; shrink failing sequences.
- If unsafe to run directly, deliver runnable steps and note the evidence gap.

## D · Delusional + Empirical Optimization

Read [Optimization Comparison Template](references/empirical-verification.md).
Treat ambitious targets as testable hypotheses, keeping targets and measured results in separate columns.

1. Pin environment, load, version, warm-up, repetitions, and metric direction.
2. Measure the baseline first; locate the primary bottleneck or complexity source; record resources and variance.
3. Propose a **10x–100x** exploration target or major simplification target, estimating the theoretical ceiling.
4. Lock functional equivalence, data correctness, error rate, test strength, and resource budgets.
5. Present bottleneck evidence, candidate approaches, trade-offs, stop conditions, and rollback plan.
6. Review the plan first; wait for user confirmation before changing implementation. Stop here if only a proposal was requested.
7. Change one primary factor per round; alternate measurements between old and new versions in the same environment.
8. Compare latency, throughput, peak memory, CPU, external calls, and error counts.
9. For code slimming, verify scope removed, relocated complexity, and maintenance cost.
10. Abort immediately if any hard guardrail fails; revert experimental edits within authorization.
11. If below target, report the actual multiplier and remaining bottleneck honestly—never cherry-pick the best run.

## Delivery Format

Organize conclusions by user concern, preserving the shortest reproducible verification path.

| User Concern | Verdict | Evidence | Still Unknown |
|---|---|---|---|
| Can the same action take effect twice? | Passed / Failed / Unverified | Inputs, steps, independent observation, and actual count | Uncovered environments or edge cases |

- Label diagrams and proposals as *Pending Confirmation* or *Confirmed*—never present them as measured results.
- Provide minimal repro steps, required versions, sanitized evidence, and isolation/restoration status.
- When evidence conflicts, present both side by side and point to the check that distinguishes the cause.
- End with one sentence stating what the user can rely on right now and where caution is still needed.

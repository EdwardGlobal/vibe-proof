# Empirical Verification Record

Copy the needed tables; sample expectations do not mean a check has run. Record version, environment, isolation scope, repro command, and exit code.

## From Surface to Evidence

| Claim | Independent Observation | Counterexample |
|---|---|---|
| Saved successfully | Read back in a fresh session and check version count | Duplicate submission after lost receipt |
| Export complete | Re-parse exported file; compare key set, totals, and encoding | Empty sheet, duplicate keys, fields with newlines |
| Filter accurate | Cross-check membership against an independent manual set | Filter unexpectedly returns empty |
| Job finished | Inspect queue terminal state and actual persisted artifact | UI reports done before async write fails |

## Property Regression Record

- Minimal incident input & pre-fix failure evidence: `____`
- Property: Repeating the same request within the retry budget produces the exact same persistent effect as executing it once.
- Valid precondition: First valid request actually writes; business key and payload are fixed.
- Generator: Vary intervals, retry counts, and disconnect timing; also test same-key different-payload.
- Oracle: Independently inspect version count and content, and verify distinct keys produce distinct results.
- Record: seed, sample count, branches hit, minimal counterexample, post-fix result, and gaps.

## Mutation Checkup

Inject one by one only in a disposable copy. Preserve any uncommitted input changes in the baseline.
Record file list and hashes first. Start every round from the clean copy; restore and verify hashes after every run or exception.
Use the table below as a starting point—replace with 5–8 observable single-point faults tailored to the project.

| Mutant | Check That Should Fail | Actual Verdict & Evidence |
|---|---|---|
| Skip write | Re-opened content matches | Pending |
| Duplicate write | Version count increments by 1 only | Pending |
| Invert success check | Draft and error remain visible on failure | Pending |
| Ignore business key | Two distinct requests stay independent | Pending |
| Allow stale receipt overwrite | Newer content stays intact | Pending |
| Off-by-one cap | Boundary value still succeeds | Pending |

Kill rate = `killed by target assertion / (killed by target assertion + valid survivors)`.
Report N/A if denominator is zero. List equivalent, invalid, and undecided counts with reasons.
Record survivor gaps, recommended tests, final restored hashes, and clean baseline re-run result.

## Golden Samples & Randomized Interaction

1. Freeze approved inputs, expectations, source, version, and tolerances. Normalize only explicitly allowed non-semantic fields.
2. Compare structure, key values, and visible output. Preserve the first diff and its impact; never auto-accept new outputs.
3. Generate clicks, back navigation, reconnects, duplicate submits, and cancellations from a seed in an isolated environment.
4. Check reachability, data conservation, and error recovery at every step. Record step count, state coverage, and timeouts.
5. On failure, prune unrelated actions and replay to preserve the shortest known failing sequence.

## 10x–100x Optimization Experiment Sheet

Fill baseline, target, hypothesis, bottleneck share, alternatives, cost, and rollback conditions before review. Fill measured values only after approval.
Use identical hardware, data, and concurrency; record warm-up, sample count, cache state, and variance.

| Metric | Baseline | Target or Guardrail | Measured | Delta |
|---|---|---|---|---|
| Request p95 (ms) | Pending | Explore 10x faster (1/10) | Pending | Old / New |
| Throughput (items/s) | Pending | Per requirement | Pending | New / Old |
| Peak memory, CPU time | Pending | Separate budgets | Pending | Diff per metric |
| External calls & cost | Pending | Cost ceiling | Pending | Per-item cost change |
| Output diff, error rate, regressions | Pending | Match frozen contract | Pending | New failures |
| Maintained modules & dependencies | Pending | Slimming scope | Pending | Net of relocated code |

Do not report multipliers when the denominator is zero. State separately whether the target was met, guardrails held, and gains exceed noise.

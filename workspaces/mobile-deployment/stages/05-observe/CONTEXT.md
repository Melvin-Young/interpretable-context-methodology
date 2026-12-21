# 05 Observe

Confirm sustained operation or recover without losing changes.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Promotion | [Promotion records](../04-promote/output/) | `[slug]-promotion.md` including the targets carried from scope | Establish the actual last operation |
| Policy | [Operating policy](../../shared/policy.md) | Defaults and Permissions | Confirm duration and authority |
| Format | [Working records](../../shared/records.md) | Outcomes | Select an accurate result |
| Guide | [Acceptance and recovery](references/acceptance.md) | Observe, Decide whether to keep the change, Recover and Close | Check service and data continuity |
| Operator | Independent records | Health, writes, scheduled work, recovery and device use | Support the disposition |

## Process

1. Classify the promotion. Preserve a hold or an unknown result without starting the clock.
2. For a verified switch, compare consecutive successes, p95 latency, cost per completed run and manual repairs against the targets recorded in scope over the observation interval.
3. If service fails, establish which writer accepted the latest change and present recovery options.
4. Record the owner's decision and verify its effect, including any reconciled writes.
5. Audit the evidence and save a terminal report or a pending result with a review date.

## Checkpoints

| After step | Present | Owner decides |
| --- | --- | --- |
| 3 | Observed behavior, gaps, prior version and any data at risk | **Accept**, **Keep observing**, **Recover** or **Hold**, as eligible |

## Audit

| Check | Pass condition |
| --- | --- |
| Duration | Acceptance covers the full observed period and required devices |
| Measures | Name the sample size, period, target and observed value. Mark absent or insufficient measurements as unknown |
| Consistency | Writes, pending work and delivery counts agree with independent records |
| Recovery | The final writer and recoverable position are known or explicitly unresolved |
| Disposition | Practice remains labeled and any live acceptance has owner evidence |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Disposition | `output/[slug]-disposition.md` | Working record with elapsed coverage, exceptions, decision, recovery point and next owner |

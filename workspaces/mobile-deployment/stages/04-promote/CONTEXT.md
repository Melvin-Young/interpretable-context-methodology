# 04 Promote

Apply one authorized change or reconcile an operation whose result is uncertain.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Journeys | [Journey records](../03-journeys/output/) | `[slug]-journeys.md` with artifact, recovery and evidence | Identify what the owner can select |
| Destination | Repository, release and data records | Current identities, prior operation, checks and writer | Detect changes before acting |
| Policy | [Operating policy](../../shared/policy.md) | Decisions and Permissions | Identify the authorized action |
| Format | [Working records](../../shared/records.md) | Identity and continuity | Bind operation to evidence |
| Guide | [Owner release](references/owner-release.md) | Reconcile, Then decide, Transfer ownership, Stalled switch and Verify | Choose a safe transition |

## Process

1. Look up any previous operation for this request before evaluating a new release.
2. Compare current facts to the journey record. Hold new operations if earlier results are uncertain or relevant facts changed.
3. Show the exact candidate, consequence, target, checks and recovery point. Hold any pipeline that could start a writer before the transfer checks, including independent automatic deployments.
4. Reserve one durable operation ID for the valid decision. Reservation alone must never trigger a merge, deploy or change of writer.
5. For stateful changes, follow Transfer ownership in the guide. Confirm that the old writer is stopped and the final positions match while the destination remains disabled. Otherwise follow Stalled switch.
6. After the transfer passes, activate the approved destination once. Only a demonstrably stateless release may skip step 5.
7. Verify the destination independently. Resolve a missing response or a stalled transfer using the guide before attempting any further action.
8. Audit the receipt and record the disposition, even if the switch was held.

## Checkpoints

| After step | Present | Owner decides |
| --- | --- | --- |
| 3 | Exact change, target, writer pause, expected interruption and recovery point | **Promote** or **Hold**, with **Merge & Release** only where policy permits |

## Audit

| Check | Pass condition |
| --- | --- |
| Authority | Subject, owner, revision and target match a current decision |
| Execution | One operation ID, no unexplained duplicate effect |
| Writer transfer | The old owner stopped and the final positions matched before the new owner could write. Record both observations or explain why the release is stateless |
| Readback | Actual version, active writer and latest data position match |
| Uncertainty | An unconfirmed result disables resubmission |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Promotion | `output/[slug]-promotion.md` | Working record with operation reference, observations, last writer and any unresolved effect |

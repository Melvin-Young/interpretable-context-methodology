# 04 Promote

Apply one authorized change or reconcile an operation whose result is uncertain.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Journeys | [Journey records](../03-journeys/output/) | `[slug]-journeys.md` with artifact, recovery and evidence | Identify what the owner can select |
| Destination | Repository, release and data records | Current identities, prior operation, checks and writer | Detect changes before acting |
| Policy | [Operating policy](../../shared/policy.md) | Decisions and Permissions | Identify the authorized action |
| Format | [Working records](../../shared/records.md) | Identity and continuity | Bind operation to evidence |
| Guide | [Owner release](references/owner-release.md) | Reconcile, Then decide, Transfer ownership and Verify | Choose a safe transition |

## Process

1. Look up any previous operation for this request before evaluating a new release.
2. Compare current facts to the journey record. Hold new operations if earlier results are uncertain or relevant facts changed.
3. Show the exact candidate, consequence, target, checks and recovery point if eligible.
4. Reserve one durable operation ID for the valid decision. Reservation alone must never trigger a merge, deploy or change of writer.
5. For a writer transfer, confirm recovery and keep destination writes disabled. Pause the old writer, schedules and consumers. Verify they have stopped, drain in-flight writes, then copy and reconcile the final changes. Stop here if any result is uncertain.
6. Only after that comparison passes, promote the approved version and enable the new owner once. For a stateless release, perform the approved action directly. Hold a combined release if its automatic deployment could skip step 5.
7. Verify the destination independently and reconcile any missing response. If a switch stalls after pausing the source, follow the guide’s **Resume previous writer** conditions.
8. Audit the receipt and record the disposition, even if the switch was held.

## Checkpoints

| After step | Present | Owner decides |
| --- | --- | --- |
| 3 | Review with the exact change, target and recovery point | **Promote** or **Hold**, with **Merge & Release** only where policy permits |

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

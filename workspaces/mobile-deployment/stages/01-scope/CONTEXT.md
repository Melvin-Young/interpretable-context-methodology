# 01 Scope

Identify what a person must still be able to do after one handover.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Owner | Selected work item | Requested outcome, existing choices and exclusions | Establish scope |
| Operator | Inventory and recovery evidence | Affected service, dependencies and last verified restore | Identify the current writer |
| Policy | [Operating policy](../../shared/policy.md) | Defaults and Permissions | Confirm who can act |
| Format | [Working records](../../shared/records.md) | Identity and continuity | Name the run |
| Guide | [Boundary](references/boundary.md) | Handover, or Practice for a dry run | Choose observable criteria |

## Process

1. Derive the slug and mode from the chosen item. Reuse decisions the owner already made.
2. Identify the operator, users, visible outcome, relevant devices and dependencies. Set the observation window and measurable targets for each primary journey now.
3. Map current writers, outstanding work, recovery evidence and last reversible point.
4. Show the proposed boundary only if it would change the request or needs new authority.
5. Audit the scope. Record unresolved inputs as holds with an owner and next action.
6. Save the scope in the current output folder.

## Checkpoints

| After step | Present | Owner decides |
| --- | --- | --- |
| 4 | One change, its effect and the point where recovery gets harder | **Keep scope**, **Split change** or **Hold** |

## Audit

| Check | Pass condition |
| --- | --- |
| Observable result | A person can identify success and failure without a console |
| Targets | Record k for consecutive passes, timing endpoints and p95 limit, cost per completed run and zero repairs. Flag unknown targets before staging |
| Reversibility | Every writable store and scheduled producer has a named owner or a hold |
| Authority | Private data, external actions and excluded work are identified |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Scope | `output/[slug]-scope.md` | Working record with journeys, targets, dependencies, exclusions and recovery limits |

# Working records

## Identity and continuity

Choose a short lowercase run name from the selected item. Use it as the slug in every filename. One run covers one independently reversible service change. A public website, a private reader and a messaging worker usually need separate runs. Put dependencies in the scope.

Start every record with these fields, carrying their last verified values forward. Write `unknown` for missing observations. Leave future identities `pending` until created.

| Field | Contents |
| --- | --- |
| Run | Slug, service, goal and mode, either practice, rehearsal or live |
| Acceptance criteria | For each primary journey, carry the agreed observation window from scope, attempt count, p95 time limit, cost ceiling and zero-repair requirement through every stage |
| Source | Repository, reviewed revision, tested base and build inputs |
| Candidate | Immutable artifact identifier or digest and build receipt |
| Target | Named environment, configuration revision, schema and infrastructure version |
| Recovery | Current writer, last safe data position, previous artifact and restore evidence |
| Evidence | Previous record ID, current checks, observer, time and private references |
| Authority | Required decision, its scope and status, excluding approval material |
| Outcome | State, reasons, next safe action and accountable role |

Use the same reference for an unchanged fact. If a build, target, policy or data position changes, record the old and new values. Preserve the prior record. Re-evaluate the affected checks before accepting its successor. Never attach approval for a prior revision to a new one.

## Outcomes

| State | Interpretation |
| --- | --- |
| scoped | Intended change and recovery path identified |
| staged | Named artifact observed on an isolated target |
| eligible | The candidate meets the criteria for an owner decision |
| held | A named blocker prevents the next operation |
| unknown | An operation may have taken effect. Reconcile it by identity |
| promoted | Destination and writer independently confirmed |
| recovered | Prior service restored and post-switch writes reconciled |
| accepted | Required observation completed and owner accepted the result |

Prefix every simulated outcome with **practice**. Record a blocked stage and its reason. A downstream operator may summarize that hold but cannot use it as a successful input. Reading an old file never proves a service is still healthy.

# Owner release

## Reconcile

Start with the durable operation ID. If the result is ambiguous, offer **Check result**. Read the repository, deployment provider and service state independently. Never infer failure from an empty response. One release intent must map to one durable operation even if both devices send it.

| Observation | Safe next action |
| --- | --- |
| A request is outstanding | Show its progress and withhold another attempt |
| Merge confirmed, release failed | Offer **Retry release** for the exact merged build after fresh eligibility checks |
| Release confirmed, response lost | Return the existing receipt and verify service health |
| No reliable result yet | Mark unknown, keep the operation ID and block a new dispatch |
| The provider confirms nothing was accepted | Recheck scope, expiry and authority before offering another decision |
| Old writer paused, switch stalled | Offer **Resume previous writer** only under the conditions below. If any destination write is possible, keep both paused and reconcile |

## Then decide

Bind the proposed action to the owner, repository, reviewed head, tested base or merge candidate, artifact, destination, policy revision, unexpired decision ID and rollback point. Show the effect before accepting input. Verify the permission positively. If a device cannot show those facts, hide the action.

Read the latest required checks and independent reviews for the exact revision. Check that the reviewed candidate is the one that will actually run. A merge queue may produce a different result. If identity changes, re-evaluate the affected checks and obtain any newly required decision. Never deploy whatever happens to be newest.

A host migration can offer **Promote** without a code merge. Where policy joins the two steps, **Merge & Release** records one owner intent. Keep durable, separate merge and deployment results. Stop if either system requires another approval.

## Transfer ownership

Reserving an operation records intent only. Check that the chosen pipeline can delay activation until the old writer is stopped. An automatic deployment that starts a new writer immediately cannot use this path.

1. Confirm a tested recovery point. Keep the destination unable to write or deliver. Pause the source writer, schedulers and consumers. Prevent an automatic restart from reclaiming ownership.
2. Verify the pause independently, let accepted work finish and capture the final durable position. Copy only the remaining changes and reconcile positions, counts and queued operations.
3. If the pause or comparison is uncertain, keep the destination disabled. Record both positions and reconcile before continuing. A failed or missing response cannot authorize either writer.
4. On a match, activate the approved destination and confirm exactly one writer, scheduler, consumer or polling loop per responsibility. Keep the old host available for recovery with writes disabled.

**Resume previous writer** is a separate recovery decision for a stalled switch. First cancel or fence any pending activation and independently verify the destination is disabled, never accepted writes and cannot start later. Confirm the source still holds the last accepted position. On approval, resume only the original writer and verify ownership and one readback. If the destination accepted changes, use the recovery procedure in Observe before resuming.

## Verify

Read the actual running version, route, last accepted write, health and one representative user result. Check unrelated services for impact. If the target is inconsistent, stop new writes where authorized and escalate with both positions. Repointing traffic alone cannot recover writes that only exist on the new host.

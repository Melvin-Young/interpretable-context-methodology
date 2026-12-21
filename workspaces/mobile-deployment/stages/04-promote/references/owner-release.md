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

## Then decide

Bind the proposed action to the owner, repository, reviewed head, tested base or merge candidate, artifact, destination, policy revision, unexpired decision ID and rollback point. Show the effect before accepting input. Verify the permission positively. If a device cannot show those facts, hide the action.

Read the latest required checks and independent reviews for the exact revision. Check that the reviewed candidate is the one that will actually run. A merge queue may produce a different result. If identity changes, re-evaluate the affected checks and obtain any newly required decision. Never deploy whatever happens to be newest.

A host migration can offer **Promote** without a code merge. Where policy joins the two steps, **Merge & Release** records one owner intent. Keep durable, separate merge and deployment results. Stop if either system requires another approval.

## Verify

Before moving a stateful service, confirm recovery, pause the old writer under the approved plan and copy the final changes since staging. Compare the checkpoint, queued operations and counts. Keep the destination unable to write until the old owner is quiet. Confirm exactly one writer, scheduler, message consumer or polling loop per responsibility.

Promote the verified build. Read the actual running version, route, last accepted write, health and one representative user result. Check unrelated services for impact. If the target is inconsistent, stop new writes where authorized and escalate with both positions. Repointing traffic alone cannot recover writes that only exist on the new host.

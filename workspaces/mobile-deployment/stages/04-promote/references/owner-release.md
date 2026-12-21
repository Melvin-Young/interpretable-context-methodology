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

A release is stateless only when it has no writable state, pending work, background producer or delivery responsibility to transfer. A server without a screen can still own data and jobs. When in doubt, treat it as stateful.

The reservation records intent only. **Hold** if any path, including an automatic deployment independent of the merge, could enable the destination early. Use a pipeline with activation deferred or obtain separate authority to disable the trigger before proceeding.

1. Confirm a tested recovery point. Keep the destination unable to write or deliver. Pause the source writer, schedulers and consumers. Prevent an automatic restart from reclaiming ownership.
2. Verify the pause independently, let accepted work finish and capture the final durable position. Copy only the remaining changes and reconcile positions, counts and queued operations.
3. If the pause or comparison is uncertain, keep the destination disabled. Record both positions and reconcile before continuing. A failed or missing response cannot authorize either writer.
4. Record the matching positions and hand back to the activation step. Keep the old host available with writes disabled.

## Stalled switch

Keep the destination disabled while reconciling the operation. Cancel or prevent pending activation, verify independently that no delayed job can start it and compare the accepted writes on both sides.

- If the destination never wrote and the original has the last accepted position, offer **Resume previous writer** as a separate recovery decision. On approval, start the original owner alone and verify one readback.
- If the destination accepted writes, stop it under the recovery plan, preserve both histories and replay its delta exactly once into a compatible prior store. Compare positions and pending operations before authorizing any single writer to resume.
- If the outcome is unclear or the histories diverge, keep both sides read-only. Record both positions and request reconciliation. Do not route traffic back on an assumption.

## Verify

Confirm exactly one writer, scheduler, consumer or polling loop for each responsibility. Read the actual running version, route, last accepted write, health and one representative user result. Check unrelated services for impact. If the target is inconsistent, stop new writes where authorized and escalate with both positions. Repointing traffic alone cannot recover writes that only exist on the new host.

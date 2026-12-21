# Acceptance and recovery

## Observe

Start the observation window when the new service and its owner are independently confirmed. If the goal is independence from a laptop, verify the old machine is unavailable throughout the test. Preserve evidence of real use, a client reconnect, a fresh scheduled result and any required review or approval. Mark coverage gaps. Never shorten the window because a lab test passed.

Compare availability, response time, memory pressure and other services against their agreed baseline. Check storage growth, freshness, queued work and the ability to recover. A quiet day with no eligible work cannot prove that a scheduled action was delivered.

## Recover

Before authorizing a rollback, compare the old and new data positions. Identify any side effects that cannot be reversed, such as sent messages and merged changes. Explain exactly which version, route and writers the action changes.

| Situation | Recovery boundary |
| --- | --- |
| No new writes and compatible schema | Restore the previous artifact and writer under the approved procedure |
| New writes with a verified return path | Pause the current writer, replay the delta exactly once and compare before returning traffic |
| Diverged history or incompatible schema | Preserve both copies, stop the switch and request a reconciliation decision |
| Uncertain external result | Read the provider's record before any retry or compensation |

Verify the active release, sole writer, data position and one device journey afterward. Keep a dated record of anything that still needs attention.

## Close

Summarize the observed result in one sentence. Include a single next action if one remains. Keep evidence separate from the operator's decision. Accepting the move does not authorize deletion, device reset, removal of the recovery copy or publication of the records.

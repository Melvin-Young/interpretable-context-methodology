# Acceptance and recovery

## Observe

Start the observation window when the new service and its owner are independently confirmed. If the goal is independence from a laptop, verify no journey depends on it during the test. Retain the recovery copy. When the goal requires powering off a device, preserve an independent recovery path before starting. Preserve evidence of real use, a client reconnect, a fresh scheduled result and any required review or approval. Mark coverage gaps. Never shorten the window because a lab test passed.

Compare availability, response time, memory pressure and other services against their agreed baseline. Check storage growth, freshness, queued work and the ability to recover. A quiet day with no eligible work cannot prove that a scheduled action was delivered.

## Decide whether to keep the change

Use the journey, window and limits carried from scope. Missing targets stay unknown. Use normal traffic and authorized trials. Separate simulated results from live outcomes. Do not replay vendor tests to fill a sample.

| Measure | Record and compare |
| --- | --- |
| Reliability, `pass^k` | Choose k in advance. Require all k independent attempts at the same journey to succeed without an operator repair. Keep failed attempts in the record. A retry cannot convert the original attempt into a pass. |
| p95 latency | Time each tap through independently confirmed state. Sort the durations and use rank ⌈0.95 × n⌉, counting from one. Report sample count, failures and timeouts alongside p95. Compare like devices and modes. |
| Cost per run | Divide all measured cost in the window, including failures and retries, by successful completions. Record incremental hosting separately. Zero completions or missing prices mean unknown. |
| State integrity | Require zero manual repairs, lost acknowledgments, duplicate effects and unauthorized reads. Compare both ends of each write. |

Keep the change when the primary journey meets its targets through the full window. If data, access or the primary journey fails, contain the affected operation and use the recovery boundary below. Record lesser misses for follow-up. Report insufficient evidence as pending. Never roll back a writer blindly.

## Recover

Before authorizing a rollback, compare the old and new data positions. Identify any side effects that cannot be reversed, such as sent messages and merged changes. Explain exactly which version, route and writers the action changes. Keep the old writer disabled until the active writer is confirmed stopped and the final positions match.

| Situation | Recovery boundary |
| --- | --- |
| No new writes and compatible schema | Confirm the new writer has stopped and both positions still match before restoring the previous artifact and sole writer |
| New writes with a verified return path | Pause the current writer, replay the delta exactly once and compare before returning traffic |
| Diverged history or incompatible schema | Preserve both copies, stop the switch and request a reconciliation decision |
| Uncertain external result | Read the provider's record before any retry or compensation |

Verify the active release, sole writer, data position and one device journey afterward. Keep a dated record of anything that still needs attention.

## Close

Summarize the observed result in one sentence. Include a single next action if one remains. Keep evidence separate from the operator's decision. Accepting the move does not authorize deletion, device reset, removal of the recovery copy or publication of the records.

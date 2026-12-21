# One handover

## Handover

Name the smallest change that can be reversed independently. Describe its visible effect, a deadline if there is one and what must keep working without the old host. Record the owner of every database, job queue, webhook, message channel and device-only store in scope. Include unsynced edits and jobs that are queued but might already have run.

List the existing backup and the last time someone restored it independently. A file count or successful upload is insufficient. Require opening the recovered service, comparing expected history and proving that background writers and outgoing messages stayed off. Mark missing proof as a live transfer blocker. A separate synthetic rehearsal can proceed if authorized.

Write a short acceptance sentence for each journey. For example, a saved item remains saved on the other device after reconnecting. A visitor can see the public entrance but cannot read a private title or download a file.

Use the existing service objective or the owner’s agreed target. Record how many consecutive independent attempts must pass, when timing starts and stops, the p95 limit, the cost ceiling and currency per completion, and the requirement for zero manual repairs. Include the sample size. Start with the configured observation window and apply any longer mandatory period. Carry the resolved number of full days forward unchanged. A later policy change requires reassessment. If a value is missing, mark it unknown and name who can resolve it. Never choose a limit after seeing the result.

Separate the change from adjacent work. An unrelated site launch or cleanup should not delay a reader handover. Preserve the original host until recovery evidence, the observation window and owner acceptance are complete.

## Practice

Use a fictional reading service called **Evening edition**. No network request, server account or actual deployment is needed. Use the slug `evening`. Treat the following as supplied simulation evidence, including the simulated owner decision. These inputs never authorize a live operation.

| Input | Sample observation |
| --- | --- |
| Goal | A phone save survives a move from blue to green and appears on the tablet |
| Practice targets | Seven days, all three independent saves succeed, p95 tap to confirmed save at most two seconds over 20 saves, at most USD 0.01 per completion, zero manual repairs |
| Current writer | Blue at position 40, previous build R7, independently restored in isolation |
| Candidate | Revision C8, base B4, artifact R8, configuration K2, schema S1, rules P3 |
| Rehearsal | R8 is staged privately on green, writers paused. Matching CI passed and rollback to R7 preserved position 40 |
| Scope limits | Saved-state continuity and anonymous access. Publishing, source correction and document rendering are unchanged and excluded |
| Devices | A save on the phone survives reconnect. The tablet sees it. A stale dismissal leaves it saved. The anonymous page reveals no title |
| Decision | The simulated owner chooses **Promote R8**. Blue pauses after position 41. Green catches up and becomes the sole writer |
| Ambiguity | The first response is lost. Reading the destination shows operation A1 once, R8 active, blue paused and green at position 41 |
| Observation | Seven full days. All three independent saves pass. Across 20 saves p95 is 1.4 seconds, total cost USD 0.12, or USD 0.006 per save. Zero repairs, lost writes or duplicate deliveries. Expected issues arrive. Recovery checked. Simulated owner accepts |

Repeat with one changed input. If configuration is now K3, the old permission is invalid. The correct result is a hold pending the affected checks and a new decision. If the operation already started before the connection failed, look it up first.

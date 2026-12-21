# Build and reuse

## Staging

Use the existing release pipeline and the authorized staging target. Prefer promoting the same build to rebuilding it. When staging is available, do not create a parallel test environment. Keep the old service authoritative. Prepare one immutable build for the intended operating system and architecture. Record its digest or immutable release ID alongside its source, dependency lock, build configuration and tool versions. A branch name or a successful launch request cannot identify the resulting bytes.

For a downloaded package, compare its digest with the publisher’s release record obtained independently of the archive. An adjacent checksum alone cannot prove its source. For a provider build, read the immutable ID and source revision back from the build service. Stop a mismatched candidate.

Stage it privately with synthetic inputs, no live subscriptions, no scheduled jobs and outbound delivery disabled. Limit CPU, memory and runtime on shared machines. Verify existing services before and after. A smoke test that removes the temporary process can still identify the exact reusable package. A later installation, capacity check and restore have separate evidence.

If the provider builds environment-specific values into its output, changing them produces a new candidate. If staging cannot promote an identical artifact, name the new artifact and repeat the checks that depend on the changed output. Never transfer private data without separate authority and a verified recovery copy.

## Checks

Use the existing continuous integration (CI) jobs as the primary evidence for unchanged logic. Record the job, source revision, tested base, inputs, runner, result and time. Verify required tests ran. A skipped, stale or missing result is a gap. Follow the stricter rules of the receiving project.

| Change | Reuse when still valid | Recheck |
| --- | --- | --- |
| Same build, same inputs, new machine | Matching unit and static analysis results | Local storage, tool access, restart, isolation, capacity and owner access |
| Same build, new data position | Code and compatible configuration checks | Delta, history, pending jobs, restore and one writer |
| New permission or routing rule | Unaffected artifact checks | Identity, access, denial, delivery and rollback |
| New source, base, dependencies or build flags | Only evidence demonstrably independent of that change | Required CI, candidate identity, review and affected journeys |
| New client, unchanged server | Unchanged service logic | Actual integration behavior on both devices |
| New server version or runtime dependency | Only checks independent of the changed artifact and runtime | Confirm the new artifact, start and restart it on the target, restore a compatible copy with delivery off, verify persistent storage, service isolation and queued work, reconnect a device and verify rollback compatibility |

Run the touched package’s compile, type and lint checks. Pick three to five product journeys or contracts that can disprove the release claim. Cover the integration at the boundary you own. Leave vendor suites with the vendor and full project suites in CI. Preserve observed failures and establish the user impact. Remove a product test only after naming the guarantee that replaces it. Count avoided repeat executions separately from unique coverage.

## TypeScript

Keep orchestration instructions in Markdown. For new TypeScript at process, file, network or deployment boundaries, use the project's pinned [Effect](https://effect.website/docs/v3/error-management/expected-errors/) version. Represent expected failures as typed outcomes. Keep time, storage and provider calls behind injectable services. Run effects at the application boundary. Keep pure transformations small and explicit.

Use the repository's lint policy. Report [cyclomatic complexity](https://eslint.org/docs/latest/rules/complexity/) for changed functions with the rule variant and prior measurement. The [Effect v3.22.4 lint configuration](https://github.com/Effect-TS/effect/blob/effect%403.22.4/eslint.config.mjs) sets no numeric ceiling. Do not introduce one on its behalf. Split independent outcomes where that clarifies ownership or recovery. Typed errors can replace redundant shape checks. Retain runtime validation of external inputs and evidence for duplicate writes, partial failure and recovery.

Never retry a release simply because a transport failed. A timeout after dispatch is an unknown outcome. Read the original operation before taking another action.

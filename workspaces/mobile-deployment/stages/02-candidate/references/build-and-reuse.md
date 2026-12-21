# Build and reuse

## Staging

Use the existing release pipeline. Keep the old service authoritative. Prepare one immutable build for the intended operating system and architecture. Record its digest or immutable release ID alongside its source, dependency lock, build configuration and tool versions. A branch name or a successful launch request cannot identify the resulting bytes.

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
| New client or upstream package | Unchanged service logic | Actual integration behavior on both devices |

Do not recreate a vendor's test suite. Run a focused upstream case when a version change or incident warrants it. Preserve any actual failure and determine whether it affects a user journey. Remove a product test only after naming the guarantee that replaces it. Count savings as avoided repeat executions, separately from unique coverage.

## TypeScript

Keep orchestration instructions in Markdown. For new TypeScript at process, file, network or deployment boundaries, use the project's pinned [Effect](https://effect.website/docs/v3/error-management/expected-errors/) version. Represent expected failures as typed outcomes. Keep time, storage and provider calls behind injectable services. Run effects at the application boundary. Keep pure transformations small and explicit.

Use the repository's lint policy. If it has none, start by reporting [classic cyclomatic complexity](https://eslint.org/docs/latest/rules/complexity/) above 10 per changed function. This is a local proposal. Effect does not prescribe that value in its [v3.22.4 configuration](https://github.com/Effect-TS/effect/blob/effect%403.22.4/eslint.config.mjs). Record the metric and baseline before changing enforcement. Review long decision trees by outcome. Preserve checks for duplicate writes, partial failure and recovery even when a type rules out a malformed input.

Never retry a release simply because a transport failed. A timeout after dispatch is an unknown outcome. Read the original operation before taking another action.

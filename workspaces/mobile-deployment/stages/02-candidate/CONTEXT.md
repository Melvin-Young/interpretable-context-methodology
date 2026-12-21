# 02 Candidate

Prepare one identifiable build that can be promoted without an unnecessary rebuild.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Scope | [Scope records](../01-scope/output/) | `[slug]-scope.md` for this handover | Carry the boundary and recovery conditions |
| Build service | Build and CI receipts | Source, inputs, output and accepted checks | Identify what ran |
| Target | Authorized staging evidence | Runtime, capacity, storage, policies and writer state | Establish isolation |
| Policy | [Operating policy](../../shared/policy.md) | Permissions | Limit what may change |
| Format | [Working records](../../shared/records.md) | Identity and continuity | Preserve the evidence chain |
| Guide | [Build and reuse](references/build-and-reuse.md) | Staging and Checks, plus TypeScript for TypeScript changes | Avoid duplicate work |

## Process

1. Confirm the scope and separate any live hold from permitted rehearsal work.
2. Collect one artifact, its inputs, an independently retrievable rollback version and their receipts.
3. Compare the proposed staging operation with the current authorization and shared capacity.
4. In the allowed environment, stage the artifact and verify its identity, data boundary and writer state.
5. Map required checks to matching results. Run the missing, affected checks through the approved pipeline. A server upgrade needs fresh restart and restore evidence for that build.
6. Audit the result, name uncovered changes and save the candidate.

## Checkpoints

| After step | Present | Owner decides |
| --- | --- | --- |
| 3 | Any new resource, access or side effect and its limit | **Stage in isolation** or **Hold** |

## Audit

| Check | Pass condition |
| --- | --- |
| Identity | Source and immutable artifact are both evidenced |
| Containment | The original writer is intact and the staged copy cannot deliver work |
| Coverage | Every required check has matching evidence or an explicit gap |
| Recovery | Previous build, tested recovery position and compatible restore evidence are identified. For a changed server, verify the new build after restart and restore |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Candidate | `output/[slug]-candidate.md` | Working record with identities, checks, exclusions, rollback and remaining holds |

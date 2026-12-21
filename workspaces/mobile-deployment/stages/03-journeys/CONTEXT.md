# 03 Journeys

Follow the user action through to the state that another device can observe.

## Inputs

| Source | File/Location | Section/Scope | Why |
| --- | --- | --- | --- |
| Candidate | [Candidate records](../02-candidate/output/) | `[slug]-candidate.md` including inherited holds | Identify the build and current evidence |
| Policy | [Operating policy](../../shared/policy.md) | Defaults and Decisions | Pick the required devices and choices |
| Format | [Working records](../../shared/records.md) | Outcomes | Report limits |
| Guide | [Device checks](references/device-checks.md) | Method and the applicable journeys | Select behavior to test |
| Devices | Authorized observations | One run and a second independent view | Confirm persistence and accessibility |

## Process

1. Match the candidate and target. If a required subject is missing, preserve the hold.
2. Choose the journeys tied to the scope and any risks recorded in the candidate.
3. Exercise the ordinary action and a lost response using permitted test data.
4. Read the result independently. Try the same operation from a stale view.
5. Record typed characters, intentional decisions, navigation and operating system prompts separately.
6. Audit each row and save the result, including failures and device gaps.

## Audit

| Check | Pass condition |
| --- | --- |
| Device evidence | Every required device and version is named with an actual or explicitly simulated observation |
| Behavior | One accepted action produces one durable effect or a visible, recoverable hold |
| Accessibility | Routine decisions need zero typed characters |
| Negative cases | Stale, unauthorized or duplicate input cannot cause an unintended change |
| Coverage | Any absent required physical test prevents live eligibility |

## Outputs

| Artifact | Location | Format |
| --- | --- | --- |
| Journeys | `output/[slug]-journeys.md` | Working record and a result row for each required journey |

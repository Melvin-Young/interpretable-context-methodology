# Mobile deployment

Run one release or service migration from a phone or tablet. Leave enough evidence for the next operator to tell whether it ran.

## Folder map

- [CONTEXT.md](CONTEXT.md) routes a task to its stage.
- [setup/questionnaire.md](setup/questionnaire.md) sets three defaults in a private working copy.
- [shared/policy.md](shared/policy.md) defines decisions and permissions.
- [shared/records.md](shared/records.md) defines what follows a build through the pipeline.
- Each stage has its own instructions, one reference and an ignored output directory.

## Triggers

| Request | Read | Result |
| --- | --- | --- |
| **Setup** | Questionnaire and policy only | Saved defaults |
| **Status** | Output filenames, identity and outcome for one run | Pipeline and next decision |
| **Plan** | [Scope](stages/01-scope/CONTEXT.md) | One handover |
| **Prepare** | [Candidate](stages/02-candidate/CONTEXT.md) | Build identity and eligibility |
| **Test** | [Journeys](stages/03-journeys/CONTEXT.md) | Evidence from the devices |
| **Release** | [Promote](stages/04-promote/CONTEXT.md) | A verified result or a hold |
| **Check result** | [Observe](stages/05-observe/CONTEXT.md) | Keep, recover or investigate |

## Status

Select the run from the current work item. Count only matching artifacts in each stage's `output/`. Ignore `.gitkeep`. Show the filename for each complete record. Mark absent records pending. Show the recorded operational outcome alongside each file. A completed report can say **held**.

```text
Scope       -> Candidate   -> Journeys    -> Promote      -> Observe
COMPLETE       COMPLETE       COMPLETE       PENDING         PENDING
scoped         staged         held
```

Open only the chosen stage and the sections it names. A request to read status cannot authorize a release. Use the existing delivery system to execute approved actions. Keep the public workspace free of run data.

# Operating policy

## Defaults

| Setting | Value |
| --- | --- |
| Required devices | {{DEVICE_SET}} |
| Release policy | {{REVIEW_POLICY}} |
| Observation window | {{OBSERVATION_WINDOW}} |

## Decisions

Each question should fit on one phone screen. Show the consequence, the service and target, what the latest check found and a named action. Include **Hold**. Keep optional proof under **Show evidence**. The operator should never need to copy a revision, paste a command or type an explanation. Use the selected work item to supply identifiers.

A tap can open an item or make one decision. An open, a preview, a notification, a timeout or a comment can never publish a change. Show **Check result** when the outcome is uncertain. Make recovery a separate, explicit decision.

Keep the existing repository and destination rules. An agent may prepare a candidate only within its delegated scope. The owner approves a live action bound to its exact revision and destination. If the destination requires separate production approval or more reviewers, keep those controls. Keep combined release unavailable when policy forbids it.

## Permissions

| Allowed by this workspace alone | Requires authority from the owner or existing system |
| --- | --- |
| Organize supplied evidence and play through a sample | Use a real server, account, data source or external communication channel |
| Draft a plan, stop at a hold or inspect an authorized result | Publish data, install a plugin, change a route, spend money or activate a schedule |
| Describe a rollback and its effects | Stop a live writer, change data, restore a backup or retire a host |

Store private material outside the public repository. Use opaque evidence references in working files. Keep credentials, pairing links, messages, personal documents and raw logs out of all records. Use a fresh private location with restricted access. Ignored files can still be copied accidentally.

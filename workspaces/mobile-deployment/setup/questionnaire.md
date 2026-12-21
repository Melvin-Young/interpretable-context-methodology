# Setup

Before setup, copy the workspace into a private directory outside any repository or synced public folder. Keep all operational records there. Offer **Use defaults** once, or let the operator select the answers below in one pass. Use the named choices as buttons. Skip any choice already established by the operator. A default never gives permission to act.

1. Which devices must complete routine actions?
   - **Phone and tablet** (default) · **Phone only** · **Tablet only**
   - Set `DEVICE_SET` in [the operating policy](../shared/policy.md).
2. Which release policy should the interaction follow?
   - **Separate merge and release** (default) · **One owner tap after all checks, where allowed**
   - Set `REVIEW_POLICY` in [the operating policy](../shared/policy.md). In both modes, follow any additional checks or approvals the destination requires.
3. How long should a successful move be observed?
   - **Seven full days** (default) · **Fourteen full days** · **The longer period required by the target**
   - Set `OBSERVATION_WINDOW` in [the operating policy](../shared/policy.md). Record the actual number of full days, such as 7 or 14. Resolve any longer mandatory period from destination policy before starting the clock. An unknown duration cannot prove completion.

## Finish

Replace each double-braced name in the private policy with its selected value. Verify that no double-braced names remain in the private copy. If already configured, show its settings and leave them alone. No additional software is required for a practice run. A live run needs the operator's approved release tools, access and devices.

Show **Practice** and **Select work item**. Practice uses the [fictional handover](../stages/01-scope/references/boundary.md#practice). For real work, derive the per-run details from the chosen item. Stop if the owner, scope or destination cannot be determined.

# Changing deals

Follow [before any change](approval.md), with a table: deal, field, now, after.

- **Automations.** A new stage or status can start workflows in GoHighLevel, for example a text to the customer. You cannot see that from the deal. Say it once before asking.
- **Stage.** `ghl_opportunities_put_updateopportunity_0aaf7cd3` with `id` and, in `body`, `pipelineStageId` from the pipeline list. Moving to another pipeline also needs `pipelineId`.
- **Value, name, owner, close date.** The same tool. Send only the approved fields and leave out the rest, also where the tool list says to send values back.
- **Won, lost, abandoned, open again.** `ghl_opportunities_put_updateopportunitystatus_ba3c898c` with `status`. For a lost deal offer the reasons from `ghl_opportunities_get_getlostreason_94fce8f1` and add `lostReasonId`. No fitting reason: leave it out and say so.

After each change read the deal with `ghl_opportunities_get_getopportunity_a7f5f42e` and compare it with what was approved. What HighLevel does with fields you leave out is not documented, so look at the other values too: if one changed, say so at once and offer to put it back. Keep the old values in the chat, so the person can go back to them. Going back is a new change with its own yes, and it does not undo messages an automation already sent.

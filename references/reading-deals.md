# Reading deals

1. `ghl_opportunities_get_getpipelines_5e945698` once per conversation. It gives the pipelines, their stages in order of `position`, and the IDs. More than one pipeline: use the one the person named, else ask, or show the one with the most open deals and say which it is.
2. `ghl_opportunities_get_searchopportunity_467c06fa` with `pipelineId`, `status: "open"` unless they asked for others, `limit: 100`. `meta.total` is the full number; `meta.nextPage` says whether there is more. Read up to five pages; beyond that ask for one stage or one owner.

A stage ID that is not in the pipeline list belongs to a deleted stage. Show such deals under "unknown stage".

## Age in the stage

Days since `lastStageChangeAt`. Use `createdAt` when it is empty. `updatedAt` is not the age: any edit moves it.

## Value

`monetaryValue` as it is. 0 often means that nobody filled it in. Count those deals apart and never put them in an average.

Say the currency only if the person or the location settings gave it.

## Last contact

Read the thread of a deal only when the question needs it: `ghl_conversations_get_searchconversations_4b1b2a69` with `contactId` and `limit: 1` gives the last message, its date and who wrote it.

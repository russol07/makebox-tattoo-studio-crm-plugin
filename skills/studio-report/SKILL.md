---
name: studio-report
description: Sum up a week or month of the tattoo studio, with new requests, consultations, deposits, sessions held, no-shows and finished pieces, compared with the period before. Use when someone asks how was my week, monthly numbers, how many requests turned into sessions, no-show count, how much came in as deposits, a summary for my partner, or a report by artist, also when they only paste the numbers of a week or month.
---

# Studio report

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the studio's numbers is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Period

The last full week, Monday to Sunday, unless they name another one. Read the same length before it for comparison. Dates in the location's time zone.

## Read

1. **New requests:** `ghl_forms_get_getformssubmissions_0b535aad` with `startAt` and `endAt`; check `createdAt` yourself and count a person once. No form: deals created in the period, as in [reading deals](../../references/reading-deals.md). Say which of the two you used.
2. **Consultations and sessions:** `ghl_calendars_get_getcalendarevents_820b182b` per calendar, as in [calendars and times](../../references/calendar-times.md). Held is `showed`. `noshow` and `cancelled` apart. Past and still open: "not marked", with its number.
3. **Deposits and other payments:** [invoices and payments](../../references/reading-money.md). Money that came in, from payments, never from quotes. Deposits only if the invoice says so.
4. **Finished and lost** tattoos: stages and status of the deals.
5. **By artist**, if asked: `assignedUserId`, names with `ghl_users_get_getuser_e827a925`.

## Work out

From request to session: how many people of this period's requests have a session now. Say that later ones may still book. Under 20 give counts, no percentages. No percentages for changes in money either, only the two sums. No trend from two weeks and no reason nobody told you.

A number you could not read is "no data", not 0.

## Answer

At most 120 words: one sentence about the week, five or six lines with the number and the period before in brackets, then one thing to do next with the number behind it, for example "3 deposits are open". Clients by name only where the person has to act. Nothing about health. No ranking of artists as good or bad: they work on different pieces.

Someone wants it sent to a partner: finish the text, then show the recipient and the exact text and wait for the yes, with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Field names: [tools](../../references/tools.md). Not signed in: work out the same from pasted numbers.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

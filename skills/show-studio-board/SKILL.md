---
name: show-studio-board
description: Show the tattoo studio's day and every open tattoo by stage, such as new requests, waiting for details, consultations, deposits still open, sessions booked and touch-ups, with the next step for each. Use when someone asks what is going on in the studio, who is waiting for me, what do I do today, my studio board, open requests, or which deposits are open.
---

# Show the studio board

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading requests, deposits and sessions is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. `get_location_summary`, then stages and open deals as in [reading deals](../../references/reading-deals.md). Which pipeline and what the stages mean: [how the studio is set up](../../references/studio-setup.md).
2. Today and tomorrow in the calendars: `ghl_calendars_get_getcalendarevents_820b182b` for each active calendar, as in [calendars and times](../../references/calendar-times.md).
3. For deals in Design and quote, Deposit requested and Deposit paid: `ghl_invoices_get_listinvoices_8037fc34` with `contactId`, as in [reading invoices](../../references/reading-money.md). A stage says what somebody noted, the invoice says what was paid. They differ: show both.

Do not open every thread. Open one only when the next step is not clear.

## Work out what needs a hand

- A new request nobody answered, oldest first.
- Waiting for details for more than 3 days.
- A deposit invoice past its due date, or paid while the stage still says requested.
- Deposit paid and no session in the calendar.
- A session tomorrow that is not confirmed.
- A tattoo with sessions left and no next date.

One next step per tattoo. No blame, no guesses about why a client is silent.

## Answer

First one line: how many open tattoos, how many need a hand, what is on today. Then the board in [the window](../../references/window.md) if this app can, else a list by stage: name, idea in a few words, artist, waiting since, next step. First name and last initial are enough. No phones, no emails, nothing about health.

Values are the artists' quotes. A deal with 0 has no quote yet: say so, do not add it up as zero.

Then offer the most urgent step, for example the reply to the oldest request. A choice from the window is a wish, not the yes.

Moving a card: show stage now and stage after, say that a new stage can start an automation, and after the yes follow [changing deals](../../references/changing-deals.md). Say "done" only when a read after the change shows it.

Field names: [tools](../../references/tools.md). Not signed in: sort the pasted list or messages the same way.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

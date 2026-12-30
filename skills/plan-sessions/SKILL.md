---
name: plan-sessions
description: Plan and book tattoo sessions, also several sessions for one large piece, find openings in an artist's calendar, move or cancel a session, and offer a freed slot. Use when someone says book a session, plan three sessions for the sleeve, when is the next opening, move her appointment, my client cancelled, fill this gap, or how many sessions are left.
---

# Plan tattoo sessions

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the artists' calendars and booking sessions are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Know before you look

A hint that the client is under 18: stop, as in [studio rules](../../references/studio-rules.md).

From the artist, never from you: hours per session, number of sessions, time between them, which artist. Missing: ask in one question. "How long should it heal in between?" is a question for the artist, not for you.

Then read:

1. Client and fields: Sessions planned, Sessions done, Preferred days, as in [how the studio is set up](../../references/studio-setup.md). `ghl_contacts_get_getappointmentsforcontact_57add2cd` for what is booked already. The calendar and the fields differ: say so.
2. The deposit: `ghl_invoices_get_listinvoices_8037fc34` with `contactId`. Not paid: say it before you offer times. The person decides whether to go on.
3. Free times of the artist's session calendar: `ghl_calendars_get_getfreeslots_b6bc53e2`, at most 31 days per call, as in [calendars and times](../../references/calendar-times.md). A session longer than the calendar's visit length: send `duration` only if the tool takes it for this calendar, else check that nothing else stands in the whole block. Several dates: search each from the date before it plus the time the artist named.

## Show

A table with every session: number, artist, weekday, date, start, end, time zone. Say how many bookings that is and what the client gets each time. One question for the whole list. No free time that fits: say so and offer the nearest, do not squeeze it in.

## Book

After the yes, one after another, as in [before any change](../../references/approval.md): `ghl_calendars_post_createappointment_fe6debca` with `title` such as "Tattoo session 2 of 3", `assignedUserId` of the artist, start and end. Read each with `ghl_calendars_get_getappointment_3a2ddf89`. One is refused: stop, tell which are booked, ask.

If the person wants it saved, Sessions planned is a field of the client: `ghl_contacts_put_updatecontact_2a40756a` with only this one in `customFields`, as `id` and `fieldValue`.

## Move or cancel

`ghl_calendars_put_updateappointment_b570d3c9` as in [changing appointments](../../references/changing-appointments.md), old time next to new time. Later sessions of the same piece: ask whether they move too. What happens to the deposit is the studio's decision; say that it is open.

## Fill a gap

Look for clients with a paid deposit and no date, or with sessions left, who want that artist. Offer at most five, longest wait first, and write to one at a time or say in the text that the first answer gets it. Send as in [messages to clients](../../references/messages.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: build the plan from the pasted calendar and do not say that anything is booked.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

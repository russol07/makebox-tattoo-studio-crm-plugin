---
name: book-consultation
description: Offer a tattoo client real free times for a consultation and book, move or cancel it after approval. Use when someone says book a consultation or consult, when can she come in to talk about her tattoo, find a time for a design talk, or passes on that a client picked or cannot make a consultation time.
---

# Book a consultation

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading free times and booking are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

**Under 18 is a no.** The studio tattoos adults only, 18 and over. A parent's permission, a parent who comes along or a law that allows it changes nothing. Say this as the studio's rule, book nothing, offer no consultation and no time, and do not ask for the state or for a parent. Give one short friendly reply: we only tattoo people of 18 and over, we would be glad to hear from you then.

## Find

1. The client: `ghl_contacts_post_searchcontacts_421bca85` with `query`, `page: 1`, `pageLimit: 10`. Two fit: ask, with the last digits of the phone. Nobody fits: offer to add them with the name and phone or email the person gives.
2. The consultation calendar, as in [calendars and times](../../references/calendar-times.md). There is none: say so and ask which calendar to use. Do not put a talk into a tattoo session calendar unless the person says so.
3. `ghl_contacts_get_getappointmentsforcontact_57add2cd`: a consultation is already planned? Show it and ask whether to move it.
4. Free times: `ghl_calendars_get_getfreeslots_b6bc53e2`. A wanted artist: add `userId`.

## Offer times

Three at most, on two days if possible, with weekday, date and time zone. A short message for the client: the times, one question, "please bring your references and a photo ID". Do not say that a time is held.

## Book, move or cancel

Show client, calendar, artist, weekday, date, start and end, status. For a move, the old time next to the new one. Say what the client will get from the calendar and that automations may start, as in [changing appointments](../../references/changing-appointments.md). One question.

After the yes, as in [before any change](../../references/approval.md):

- **New client:** `ghl_contacts_post_createcontact_a82b38f4`, named in the preview as its own line.
- **Book:** `ghl_calendars_post_createappointment_fe6debca` with `locationId`, `calendarId`, `contactId`, `startTime`, `endTime`, `title`. `assignedUserId` only if an artist was chosen. `appointmentStatus: "confirmed"` only if the client agreed to this time.
- **Move or cancel:** `ghl_calendars_put_updateappointment_b570d3c9`, only with the fields that reference lists. Cancelled stays in the history.

Read it back with `ghl_calendars_get_getappointment_3a2ddf89`. Just taken: read the free times again and ask. Never take the next one on your own, never repeat a booking with an unclear result.

If the tattoo is on the board, offer to move it to the consultation stage, with its own yes: [changing deals](../../references/changing-deals.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the message to the client from the times the person gives, and do not say that anything is booked.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

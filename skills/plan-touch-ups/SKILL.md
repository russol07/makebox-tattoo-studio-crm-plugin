---
name: plan-touch-ups
description: Find clients whose finished tattoo is due for a touch-up look or who have not been back for a long time, write to them after approval, and book the touch-up. Use when someone asks who needs a touch-up, touch-up list, bring back old clients, who finished a tattoo in the last months, or wants to invite past clients for a new idea.
---

# Plan touch-ups and return visits

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so finding past clients and writing to them are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Who is due

1. The time after which a client is asked comes from the artist: `Touch-up weeks` in `ghl_locations_get_getcustomvalues_66c4104c`, or ask. Never name a usual healing time.
2. Finished tattoos, as in [how the studio is set up](../../references/studio-setup.md) and [reading deals](../../references/reading-deals.md). The date is `Last session` of the client, else the last session with the status showed. No date: list them apart as "date unknown".
3. Leave out, and say how many: a touch-up is already booked (`ghl_contacts_get_getappointmentsforcontact_57add2cd`), the tag `tattoo-touch-up-asked` or `tattoo-no-marketing`, do-not-disturb, a request that is open now.

For "bring back old clients" the person says after how long. No answer: take 6 months and say so.

## Write

- **Touch-up:** would you like your artist to take a look? The artist decides whether a touch-up makes sense. Do not ask how the skin is, do not promise that it is free or what it costs, unless the text of the studio says so (`Touch-up note`, word for word).
- **Return visit:** a friendly hello and the request link of the studio. No discount nobody gave you.

A message each, with the first name and the piece in two or three words. If the client answers with a health worry, use the aftercare skill.

## Show and send

First the number and the list: name, piece, last session, channel. Then the text, or the texts if they differ. Say who is left out and why. For more than 10 start with a small part. After the yes, as in [before any change](../../references/approval.md), send one by one as in [messages to clients](../../references/messages.md). Then offer the tag `tattoo-touch-up-asked`, so nobody is asked twice: `ghl_contacts_post_addtags_da5c7870` with only this tag, named in the same preview.

An automation may do the same: check `list_workflows` first.

## Book the touch-up

The Touch-up calendar, one free time from `ghl_calendars_get_getfreeslots_b6bc53e2`, the same preview and yes as for every booking, then `ghl_calendars_post_createappointment_fe6debca` and a read with `ghl_calendars_get_getappointment_3a2ddf89`. See [changing appointments](../../references/changing-appointments.md). A deal in After the tattoo can move to Touch-up booked with the same yes, if it stood in the preview: [changing deals](../../references/changing-deals.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: work from a pasted client list and write the messages.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

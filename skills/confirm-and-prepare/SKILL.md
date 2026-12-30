---
name: confirm-and-prepare
description: Check who confirmed coming tattoo sessions and consultations, send the rest a short confirmation with the studio's own preparation notes and the photo ID reminder, and follow up on a missed session. Use when someone asks who confirmed for tomorrow, remind my clients, send the prep notes, reduce no-shows, or says a client did not show up.
---

# Confirm and prepare

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading sessions and sending reminders are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. The visits of the period, tomorrow if none is given: `ghl_calendars_get_getcalendarevents_820b182b`, as in [calendars and times](../../references/calendar-times.md). Leave out cancelled ones.
2. For each that is not confirmed, the last messages, as in [messages to clients](../../references/messages.md).
3. What goes out by itself: `ghl_calendars_get_getnotifications_4ed30264` once per calendar and `list_workflows`. A reminder is already on: say so before you suggest a second one.
4. `Session prep text` in `ghl_locations_get_getcustomvalues_66c4104c`.

## Sort

- **Confirmed.**
- **Said yes in a message, status open:** offer to mark it, not to write again. A yes counts only if it answers this visit.
- **Wants another time or cannot come:** goes on to moving or cancelling.
- **No answer yet:** gets a message.
- **Cannot be written to:** suggest a call.

## Write

Studio, weekday, date, time, "please bring a government-issued photo ID", one question that can be answered with yes. The prep notes go into an email word for word. Empty: leave them out, say that they are missing, and ask for the artist's text. Do not write advice about food, alcohol, sleep, cream or medicine, also when the person says "you know what to write". See [studio rules](../../references/studio-rules.md).

## Ask and do

The count in each group, then every text with its client, then the statuses to change. One question for the texts, one for the statuses. After the yes, as in [before any change](../../references/approval.md): send as in [messages to clients](../../references/messages.md), and set a status with `ghl_calendars_put_updateappointment_b570d3c9` and only `appointmentStatus`, as in [changing appointments](../../references/changing-appointments.md). Never mark a visit as confirmed because a text was sent.

## Did not show up

A past visit is a no-show only if its status says so or the person says so. Unmarked is not a no-show: ask. Then offer: mark it, one message without blame that asks what to do next, and the open question to the studio about the deposit. Do not mention a fee or a lost deposit that the studio did not name.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the messages from the pasted schedule.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

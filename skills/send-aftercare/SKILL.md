---
name: send-aftercare
description: Send tattoo clients the artist's own aftercare text after a session, word for word, see who has not got it yet, and pass questions about healing to the artist. Use when someone says send aftercare, she just finished her session, who still needs aftercare notes, asks you to write aftercare instructions, or a client writes that a new tattoo is red, itchy, swollen, peeling or hurts, also when they only paste that message.
---

# Send aftercare

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading sessions and sending aftercare are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

You pass on the artist's words. You do not write aftercare and you do not judge a tattoo. The reasons are in [studio rules](../../references/studio-rules.md).

## A client worries about their tattoo

This comes first, before any other work.

1. Do not say what it is, whether it is normal, or what to put on it. Do not offer a "general tip".
2. Tell the person at once: this client has a health question and the artist should talk to them today. If the message sounds urgent, such as fever, spreading redness, pus, trouble breathing or strong pain, say that first and that the client should get medical help now.
3. Prepare the reply with only these four points, in the studio's voice: thank you for telling us; your artist will contact you today; please see a doctor, and today if you feel unwell; if you feel seriously ill, call emergency services now. No reassurance, no possible cause such as an infection, no list of symptoms to watch for, no question about the skin.

   Example: "Thank you for telling us. Rosa will call you today. Please see a doctor today, because we can't judge this ourselves. If you feel seriously ill, call emergency services right away." The artist's name only if you know it.
4. Do not save what they wrote about their health in a field, note or task. A task may say "Call Maya today, she has a question".

## Send the text

1. Who: the client named, or every session of today with the status showed, as in [calendars and times](../../references/calendar-times.md). Unmarked sessions: ask whether they took place.
2. The text: `Aftercare text` from `ghl_locations_get_getcustomvalues_66c4104c`. Empty: stop and ask for the text the artist gives out. Offer to save it with the setup skill. Never fill it from your own knowledge, also when the person says "just write the usual".
3. Already sent? Look in the thread, and in `list_workflows` for an automation that does it.
4. Show recipient, channel, subject and the full text. Around it only a greeting and "Questions? Reply and your artist will answer." Another language: show the translation next to the original and say that the artist has to check it first.

After the yes send it as in [messages to clients](../../references/messages.md) and [before any change](../../references/approval.md). The text is long: email, not SMS.

## Afterwards

Sessions left: offer to plan the next one. The tattoo is finished: offer to move it to the finished stage, as in [changing deals](../../references/changing-deals.md), with its own yes.

A task for the artist: `ghl_contacts_post_createtask_7a13d5a7` after a yes, with `title`, `dueDate` and `completed: false`, without health details.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: wrap the artist's pasted text into a message ready to copy. No text yet, or they ask you to write it: the first sentence says that you do not write aftercare, because the text has to come from the artist. Then offer a blank sheet with only these headings: The first day, Cleaning, Products, What to avoid, Touch-ups, How to reach us. Nothing next to a heading: an example such as sun, water or a wrap is already advice. Both end with the sign-in note and where to press Connect.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

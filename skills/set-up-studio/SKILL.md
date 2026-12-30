---
name: set-up-studio
description: Guide a tattoo studio owner through the first days, check what is ready in the CRM and fill in what is missing, such as studio name, booking and review links, deposit note, prep and aftercare texts, artists' calendars and automations. Use when someone asks to set up my tattoo studio, what is left to do, is everything ready, where to start, or wants to save or change one of the studio's own texts or links.
---

# Set up the studio

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading and changing the studio's settings are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## The first days

The owner is new, or asks to be led step by step: one step per message. Say in one sentence what you will do together, look at what is there, then begin with the first gap. The first message has two or three lines about what is there, then one question, not a long list of homework. The checklist below is for when they ask what is left. After each saved step say what is done and ask for the next one. They want to stop: say where you are, and next time go on from what the CRM shows.

## Look first

Follow [how the studio is set up](../../references/studio-setup.md). Read, a few calls at a time:

1. `get_location_summary` for name and time zone.
2. `ghl_locations_get_getcustomvalues_66c4104c`: which texts and links are empty.
3. `ghl_calendars_get_getcalendars_8039c35a`: consultation, one calendar per artist, touch-up. Active or not, visit length, still called "Artist 1"?
4. `ghl_opportunities_get_getpipelines_5e945698`, `ghl_locations_get_getcustomfields_60f91da9` and `ghl_forms_get_getforms_e1bc177c`: stages, fields, request form.
5. `list_workflows`: which automations are on and which are drafts.

## Show

A short checklist in three parts: ready, missing, only you can do this. Then the one next step, not all of them at once. Useful order:

1. Name, address, business email, hours, time zone, artists.
2. Links for requests, consultations and reviews; cancellation hours; deposit note; privacy and terms pages for the request form.
3. The artist's own texts for preparing, aftercare and touch-ups.
4. A test request from the owner's own email, then a test deposit.
5. Switch on the automations, a few at a time, and none whose text is still empty, as listed in [how the studio is set up](../../references/studio-setup.md). A calendar that also emails clients by itself would send doubles: say so. News and touch-up offers last, and only after the owner looked at the client list.

A text about preparing or aftercare is never written by you. Ask for the text the artist already gives out and save it as it is, as in [studio rules](../../references/studio-rules.md).

## Save a text or a link

Show name, value now and value after, letter for letter. Say that messages and pages using it change at once. A link without https or with a typo: point it out. After the yes, as in [before any change](../../references/approval.md): `ghl_locations_put_updatecustomvalue_c0d1f56b` with `id`, `name` and `value`. If it does not exist yet: `ghl_locations_post_createcustomvalue_b8d9df49`. Read the list again and compare.

## By hand in GoHighLevel

Payments (Settings, Payments), a phone number and its registration for SMS, staff logins, artists' names and hours in Calendars, and the choices of a list field. Say where to click. Never ask for keys or passwords. An automation is switched on by the owner in Automation, or with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md) after they read what it sends.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: give the checklist and collect the texts, ready to enter.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

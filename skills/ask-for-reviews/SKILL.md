---
name: ask-for-reviews
description: Ask tattoo clients for an honest review after a finished piece and write answers to reviews. Use when someone says ask for reviews, get more Google reviews, who has not been asked for a review, reply to this review, or pastes a good or bad review about the studio.
---

# Ask for reviews

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so finding finished clients and sending review requests are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Who gets the question

Everyone whose tattoo is finished in the period, not only the happy ones: choosing only satisfied clients breaks Google's rules. "Only send it to the ones who loved it": the first sentence of the answer says that Google's rules do not allow choosing only happy clients. Then offer the full list. Never widen the list without saying why.

Finished tattoos: as in [how the studio is set up](../../references/studio-setup.md) and [reading deals](../../references/reading-deals.md). Leave out, and say how many: the tag `tattoo-review-asked`, no agreement to such messages, `tattoo-no-marketing`, do-not-disturb, sessions still open. A client with an open complaint or health question gets a call from the artist first, not this message; that is a delay, so name them.

## Write

`Review link` from `ghl_locations_get_getcustomvalues_66c4104c`. Empty: ask for it. One short message: thank you, an honest review would help, the link, and "if something was not right, just reply". No gift, no discount, no raffle, no star number, no ready-made review text.

Check `list_workflows`: an automation may already ask.

After the yes, as in [before any change](../../references/approval.md), send as in [messages to clients](../../references/messages.md), then add the tag with `ghl_contacts_post_addtags_da5c7870` if it stood in the preview.

## Answer a review

Work from the pasted text; reviews cannot be read or answered from here.

- Good: thank them, one detail they wrote themselves, two sentences.
- Bad: thank them, say sorry that it was not a good visit, invite them to talk directly. No argument, no excuse, no private detail. Do not confirm when they came, which piece they have or anything about health, even if they wrote it.
- It looks fake: say what makes you think so and that the owner can report it in Google. Do not accuse anyone in public.

Never write a review for the studio, for a friend or "as a client".

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the request and the answers ready to copy.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

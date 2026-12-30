---
name: post-finished-work
description: Write portfolio posts about finished tattoos, flash days and free slots for Instagram, Facebook, TikTok or Google, check the client's photo permission first, and save the post as a draft or schedule it after approval. Use when someone wants a caption for a tattoo photo, to post this piece, a portfolio post, flash day announcement, or content for the studio, also when they only paste an idea.
---

# Post finished work

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so checking photo permission and saving posts are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Permission first

A picture of a client's tattoo: find the client and read `Photo permission`, as in [studio rules](../../references/studio-rules.md).

- `Yes`: go on. `Yes but no face`: go on and say that no face may be seen.
- `No`: no post, and no second request.
- Empty or `Not asked`: do not schedule. Write the caption if they want it, and a short question to the client: may we show your tattoo in our portfolio and on social media, with or without your face? The person says "she is fine with it": ask whether that is in writing, and offer to note it. `ghl_contacts_put_updatecontact_2a40756a` with only this field, after the yes.

Never put the client's name, a tag of their account or their story in the text, unless they agreed to exactly that. Flash sheets and the artist's own drawings need no client.

## Write

Follow [what each network takes](../../references/networks.md). One text per network. The piece, the style, the artist, one thing to do: the request link. Only facts you were given: no hours, no price, no "healed perfectly". Say "adults only, 18+" in calls to book. No words about healing or pain. Not a copy of another artist's design and no famous character or logo offered as flash without asking whether they may use it. Alt text: what the picture shows, without naming the person.

## Save

Accounts, pictures and saving as in [reading and saving posts](../../references/reading-and-saving-posts.md). `ghl_medias_get_getlistoffilesfolders_2ebd2907` finds a picture that is already in the media library. No picture: a draft only.

Show network, account, full text, picture, date and time with the time zone, draft or scheduled, and the permission you found. Say that a scheduled post becomes public by itself. One question. After the yes, as in [before any change](../../references/approval.md), save one post per network and read each back.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet". `scheduled` is not published.

Field names: [tools](../../references/tools.md). Not signed in: give the texts ready to copy and remind them of the permission in one line.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

---
name: request-deposit
description: Prepare a deposit invoice for a tattoo, send it after approval, see who has paid a deposit and who has not, and write one friendly reminder. Use when someone says ask for a deposit, send the deposit, take a deposit for a session, did she pay the deposit, who still owes a deposit, or remind them about the deposit.
---

# Ask for a deposit

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so creating invoices and checking payments are paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Prepare

1. Client and deal, as in [how the studio is set up](../../references/studio-setup.md). Under 18, or no word on it and a hint: stop, as in [studio rules](../../references/studio-rules.md).
2. **The amount comes from the person.** Never work it out from the quote, the size or an old invoice. A percentage they name: show the sum and let them confirm it.
3. The studio's own rule from the custom value `Deposit note`. Empty: ask what happens to the deposit when a client moves or cancels. No answer: leave it out and say so. Never write "non-refundable" on your own.
4. Look for a double: `ghl_invoices_get_listinvoices_8037fc34` with `contactId`. A deposit for this tattoo is already there: show it and ask.

The rest follows [writing an invoice](../../references/writing-invoices.md): one line "Deposit for tattoo" with a few words about the piece, the due date from the person, no tax worked out by you. `termsNotes` holds the deposit note, word for word.

## Send, in two steps

1. Show the whole invoice and ask: create it as a draft? After the yes `ghl_invoices_post_createinvoice_7aad626d`, then `ghl_invoices_get_getinvoice_b2202e4d`. Nobody got anything yet. Ask the person to open the draft in GoHighLevel and tell you the total shown there.
2. The total is right: ask whether to send it now, to whom and by which channel, and to move the tattoo to the stage Deposit requested. The reminder and the thank-you automation look at that stage. After the second yes `ghl_invoices_post_sendinvoice_143f482e` with `action` set to `email`, `sms` or `sms_and_email`. Read it again. Only when it shows as sent, move the stage as in [changing deals](../../references/changing-deals.md). Already in a later stage, or no such stage: leave it and say so.

One reply never covers both. All of it as in [before any change](../../references/approval.md). Payments not connected yet: the client cannot pay online; say where to connect them, Settings, Payments.

## Who has paid

Read [invoices and payments](../../references/reading-money.md). Paid, open, late, never sent. The invoice counts, not the stage. A deposit paid in cash is noted by the person in GoHighLevel, or with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

## Remind

At most one reminder, not on the day it was sent. Friendly, no threat, no "your spot is gone" unless the studio says so. Text and sending as in [messages to clients](../../references/messages.md). An automation may already remind: check `list_workflows`.

Charging a card, keeping or returning a deposit: [what stays with the person](../../references/money-limits.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: write the invoice lines and the message ready to copy.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.

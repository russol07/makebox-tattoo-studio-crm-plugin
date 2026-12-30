# Messages to clients

## Before you write

1. The last messages: `ghl_conversations_get_searchconversations_4b1b2a69` with `contactId` and `limit: 1`, then `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` with `limit: 20`. Answer what the client asked, not what a template says.
2. `ghl_contacts_get_getcontact_4470314e`: phone, email, `dnd`, `dndSettings`, tags. Do-not-disturb, a "please stop", or the message status `opt_out`: do not write on that channel. Suggest a call.
3. Reviews, touch-up offers and news are marketing. Leave out everyone with `tattoo-no-marketing`. The field `News OK` exists: write only to those who ticked it. It does not exist: ask the person once whether these clients agreed to such messages.
4. An SMS needs the client's agreement: `Messages OK`, or they wrote by SMS themselves. Neither: use email, or say so.

## How it reads

Like a person at the studio: warm, short, first name, in the client's language. One question or one thing to do. An SMS has up to 320 characters, better 160. Never a price, a free time, a discount or a promise nobody gave you. The rules on health, age and design are in [studio rules](studio-rules.md).

An SMS in the US needs a registered number. If the location has none, or the answer says so, use email.

## Send

After the yes, as in [before any change](approval.md): `ghl_conversations_post_sendanewmessage_87590caf` with `contactId`, `status: "pending"` and

- `type: "SMS"` with `message`, or
- `type: "Email"` with `subject` and `html`.

Read the thread once more. An accepted message is not a delivered one: say "sent, delivery not confirmed yet" when that is what the thread shows.

# How the studio is set up

These are the names in the tattoo studio setup from MakeBox. Many studios have their own names, or only a part of this. So read what is there and match by meaning. A thing that is missing is said once, as "not set up", and the work goes on without it. Never create it in passing.

## Stages

`ghl_opportunities_get_getpipelines_5e945698` gives pipelines, stages and IDs.

- **Tattoo requests:** New request, Waiting for details, Consultation booked, Design and quote, Deposit requested, Deposit paid, Sessions booked, Finished. A client who does not go on is a deal with the status lost.
- **After the tattoo:** Waiting, Touch-up check, Touch-up booked, Done. A separate deal that starts only when the whole tattoo is finished.

A finished tattoo is a deal in Tattoo requests with the stage Finished or the status won. Read both: a search for open deals leaves out the won ones. The last stage of another pipeline does not count.

One tattoo is one deal. Its value is the artist's quote, not the deposit. Reading and moving: [reading deals](reading-deals.md), [changing deals](changing-deals.md).

## Calendars

Consultation (clients book it themselves), one Tattoo session calendar per artist and Touch-up (only the studio books them). Times and dates: [calendars and times](calendar-times.md).

## Fields of the client

`ghl_locations_get_getcustomfields_60f91da9` with `model: "contact"` gives names, IDs and choices. `customFields` of a contact holds `id` and `value`.

Tattoo idea, Tattoo placement, Tattoo size, Tattoo style, Tattoo color, Reference images, Cover-up or rework, Budget range, Preferred artist, Preferred days, Sessions planned, Sessions done, Last session, Photo permission, Messages OK, News OK, No-shows.

They describe the current tattoo. A client with a finished one and a new idea: ask before you write over the old answers, and offer a note with the old ones first.

## Texts and links of the studio

`ghl_locations_get_getcustomvalues_66c4104c` gives them: Studio name, Owner first name, Request link, Consultation link, Review link, Cancellation hours, Deposit note, Session prep text, Aftercare text, Touch-up note, Touch-up weeks, Privacy link, Terms link. The request form shows the last two. An empty one is a question to the person, never a text you make up.

## Tags

`tattoo-new`, `tattoo-booked`, `tattoo-deposit-due`, `tattoo-no-show`, `tattoo-review-asked`, `tattoo-touch-up-asked`. The automations set and remove them. A client with `tattoo-no-marketing` gets no review requests, touch-up offers or news. Messages about their own booking still go out.

## Automations

`list_workflows` shows name and status. `draft` sends nothing. A published one may already send the message you are about to write: say so and do not send it twice. They send emails, no text messages.

- 1 New request, 2 Consultation booked
- 3 Deposit reminder and 4 Deposit received: on or off only together
- 5 Session booked, 5b Touch-up booked, 6a Reminder 3 days before, 6b Reminder 1 day before
- 7 After the session, 7b After the touch-up, 8 Missed session, 12 Visit cancelled
- 9 Tattoo finished and review request, 10 Touch-up check, 11 A new idea. The emails of these three go only to clients with `News OK`
- Helper A, B, C, D: they only set tags and send nothing. All four go on together, before the others

Needed before one is switched on. Empty means it stays a draft, or people get a message with a hole in it:

- all: `Studio name`, and Business Email in Settings, Business Info, because notes to the owner go there. The phone on that page needs its country code, or the page does not save
- 1: `Consultation link`. 3: `Deposit note`. 5: `Session prep text` and `Cancellation hours`
- 7 and 7b: `Aftercare text`. 9: `Review link`. 10: `Touch-up note` and `Touch-up weeks`. 11: `Request link`

The waiting time of 10 stands in the automation itself, in the step "SET THIS: the weeks your artist chose". It holds a placeholder until the owner changes it there, and again whenever `Touch-up weeks` changes.

In 3, 6a, 6b, 8, 9, 10 and 11 emails go out from 9:00 to 20:00. A later one waits for the morning. Tasks for the owner appear only when the client is assigned to someone; the email to the owner comes either way.

GoHighLevel sends its own receipt when an invoice is paid, even while every automation is a draft.

# Reading and saving posts

## Accounts

`ghl_social_planner_get_getaccounts_d8bf0ac7` once per conversation. An account with `isExpired: true` or `active: false` cannot publish; `expire` is the date its sign-in ends. Do not schedule for such an account.

## Posts

`ghl_social_planner_post_getposts_6695671e` with `body`: `type: "all"`, `skip: "0"`, `limit: "50"`, `fromDate`, `toDate`, `includeUsers: "false"`. `skip` and `limit` are text, not numbers. The dates are ISO in UTC: turn the start and the end of the person's days from the location's time zone into UTC. `results.count` is the full number; read on with `skip`.

- **Network:** match `accountIds` with the accounts list. `platform` of a post made for several accounts can be wrong; do not use it alone.
- **Time:** `displayDate`, shown in the location's time zone with the weekday.
- **Status:** `draft` does not go out. `scheduled` goes out by itself. `in_review` waits for an approver. `failed` did not go out; the reason is in `error`. `published` is public; `previewLink` opens it. `in_progress` and `pending` are on their way out: do not change or save them again. `notification_sent` means that somebody got a reminder to post a story by hand, so do not call it published.
- Drafts without a date can be missing from a period. Ask for them with `type: "draft"` when they matter.
- Category queues repeat posts by themselves and are a separate list: `ghl_social_planner_post_getscheduledpostscalendarview_babc3a70`. Read it once when the person wants the full calendar.

## Save a new post

Only after the yes, as in [before any change](approval.md). One call of `ghl_social_planner_post_createpost_a88b75e2` per post, with `accountIds`, `summary`, `type`, `status` and the points below. `type` is `post`, or `story` or `reel` if they asked for that. A text with a gap in square brackets is only saved as a draft, never scheduled.

- **Draft:** `status: "draft"`. Nothing goes out.
- **Scheduled:** `status: "scheduled"` and `scheduleDate` in UTC. Also `userId`: the person's user ID. Take `createdBy` from a recent post they made, or find them with `ghl_users_get_searchusers_d32a172a`; its `companyId` comes from `ghl_locations_get_getsubaccountformerlylocation_6999e859`.
- **Picture or video:** `media` with `url` (a public https address), `type` such as `image/jpeg`, and `altText`. Files in the media library: `ghl_medias_get_getlistoffilesfolders_2ebd2907` with `type: "file"`, `sortBy: "updatedAt"`, `sortOrder: "desc"`.

"Post it now": ask for the nearest time that suits, a few minutes ahead, or save a draft that the person publishes in Social Planner.

## Check

Read each post back with `ghl_social_planner_get_getpost_45eee41c`: status, time, accounts and text. `scheduled` means planned, not published. Never save a post again because an answer was unclear; look for it in the list first.

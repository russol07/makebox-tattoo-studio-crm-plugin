# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_calendars_get_getappointment_3a2ddf89`**: read one appointment, before and after a change

- `eventId*`

**`ghl_calendars_get_getblockedslots_ef5f9fb9`**: read blocked time in a period; same fields as for appointments

- `userId`
- `calendarId`
- `groupId`
- `startTime*`
- `endTime*`

**`ghl_calendars_get_getcalendarevents_820b182b`**: read appointments in a period; times are milliseconds as text, and one of `calendarId`, `userId` or `groupId` is needed

- `userId`
- `calendarId`
- `groupId`
- `startTime*`
- `endTime*`

**`ghl_calendars_get_getcalendars_8039c35a`**: list calendars with their ID, active state, visit length and artists

- `groupId`

**`ghl_calendars_get_getfreeslots_b6bc53e2`**: read free start times of one calendar, at most 31 days; dates are milliseconds as numbers

- `calendarId*`
- `startDate*` number
- `endDate*` number
- `timezone`
- `userId`
- `duration` number

**`ghl_calendars_get_getnotifications_4ed30264`**: see which messages a calendar sends to the customer by itself, with their text

- `calendarId*`
- `isActive` boolean
- `limit` number

**`ghl_contacts_get_getappointmentsforcontact_57add2cd`**: see all appointments of one contact

- `contactId*`

**`ghl_contacts_get_getcontact_4470314e`**: check phone, email, time zone and do-not-disturb of one contact

- `contactId*`

**`ghl_contacts_get_lookupcontactbyemailorphone_d618b44d`**: find a customer by exact email or phone

- `email`
- `phone`
- `limit` integer

**`ghl_contacts_post_searchcontacts_421bca85`**: find a client by name, email or phone; in `body` send `query`, `page` and `pageLimit`

- `body*` object

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read the last messages of one thread

- `conversationId*`
- `limit` number

**`ghl_conversations_get_searchconversations_4b1b2a69`**: see the last message of one contact

- `contactId`
- `limit` number

**`ghl_forms_get_getforms_e1bc177c`**: list forms with their IDs, up to 50 at a time

- `skip` number
- `limit` number

**`ghl_forms_get_getformssubmissions_0b535aad`**: read tattoo requests, up to 100 per page; pages start at 1, dates are YYYY-MM-DD

- `page` integer
- `limit` integer
- `formId`
- `q`
- `startAt`
- `endAt`

**`ghl_invoices_get_getinvoice_b2202e4d`**: read one invoice, before and after a change

- `invoiceId*`
- `altId*`
- `altType*` location

**`ghl_invoices_get_getinvoicesettings_5cce1b91`**: read the usual due days, terms, business details and which messages customers get

- `altId*`
- `altType*` location

**`ghl_invoices_get_listinvoices_8037fc34`**: list invoices by status, date, customer or text

- `altId*`
- `altType*` location
- `status`
- `startAt`
- `endAt`
- `search`
- `contactId`
- `limit*`
- `offset*`
- `sortField` issueDate
- `sortOrder` ascend|descend

**`ghl_locations_get_getcustomfields_60f91da9`**: turn field IDs into names and choices; `model: "contact"`

- `model` contact|opportunity|all

**`ghl_locations_get_getcustomvalues_66c4104c`**: read the studio's own texts and links

- No fields.

**`ghl_locations_get_getsubaccountformerlylocation_6999e859`**: read the company ID, needed only to look up a user

- No fields.

**`ghl_medias_get_getlistoffilesfolders_2ebd2907`**: find a picture or video in the media library; `type` is `file`

- `offset`
- `limit`
- `sortBy*`
- `sortOrder*`
- `type*`
- `query`
- `altType*` location
- `altId*`

**`ghl_opportunities_get_getlostreason_94fce8f1`**: list the lost reasons set up in this location

- `query`
- `limit` number

**`ghl_opportunities_get_getopportunity_a7f5f42e`**: read one deal, before and after a change

- `id*`

**`ghl_opportunities_get_getpipelines_5e945698`**: list pipelines with their stages and stage IDs

- No fields.

**`ghl_opportunities_get_searchopportunity_467c06fa`**: list deals by pipeline, stage, status, contact or owner

- `q`
- `status` open|won|lost|abandoned|all
- `order`
- `page` number
- `limit` number
- `getTasks` boolean
- `getNotes` boolean
- `pipelineId`
- `pipelineStageId`
- `contactId`
- `assignedTo`

**`ghl_payments_get_listtransactions_ea51f3e5`**: list payments of a period or of one customer

- `altId*`
- `altType*`
- `startAt`
- `endAt`
- `search`
- `subscriptionId`
- `entityId`
- `contactId`
- `limit` number
- `offset` number

**`ghl_products_get_listpricesforaproduct_47169f15`**: read the prices of one product

- `productId*`
- `limit` number

**`ghl_products_get_listproducts_a475b141`**: find a product by name

- `limit` number
- `offset` number
- `search`

**`ghl_social_planner_get_getaccounts_d8bf0ac7`**: list connected accounts: `id`, `name`, `platform`, `isExpired`, `expire`, `active`

- No fields.

**`ghl_social_planner_get_getpost_45eee41c`**: read one post, before and after a change

- `id*`

**`ghl_social_planner_post_getposts_6695671e`**: list posts of a period; `skip` and `limit` are text

- In `body`: `type`, `accounts`, `skip`, `limit`, `fromDate`, `toDate`, `includeUsers`, `postType` post|story|reel

**`ghl_social_planner_post_getscheduledpostscalendarview_babc3a70`**: list coming posts from category queues, which repeat by themselves

- In `body`: `locationId*`, `startDate*`, `endDate*`, `categoryIds` [string], `accountIds` [string]

**`ghl_users_get_getuser_e827a925`**: turn a user ID from a calendar or a visit into a team member's name

- `userId*`

**`ghl_users_get_searchusers_d32a172a`**: find the user ID a scheduled post is saved under

- `companyId*`
- `query`
- `limit`

**`list_workflows`**: list the automations with name and status

- No fields.

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_calendars_post_createappointment_fe6debca`**: book one consultation, session or touch-up

- In `body`: `title`, `appointmentStatus` new|confirmed|cancelled|showed|noshow|invalid|completed|active, `assignedUserId`, `description`, `address`, `toNotify` boolean, `ignoreFreeSlotValidation` boolean, `calendarId*`, `locationId*`, `contactId*`, `startTime*`, `endTime`

**`ghl_calendars_put_updateappointment_b570d3c9`**: move one booking or change its status

- `eventId*`
- In `body`: `appointmentStatus` new|confirmed|cancelled|showed|noshow|invalid|completed|active, `assignedUserId`, `toNotify` boolean, `ignoreFreeSlotValidation` boolean, `calendarId`, `startTime`, `endTime`
- Send only what [changing appointments](changing-appointments.md) lists. Never send `address`, `meetingLocationType`, `meetingLocationId`, `overrideLocationConfig`, `rrule` or `ignoreDateRange`: they can change the meeting place or the series, or skip a check.

**`ghl_contacts_post_addtags_da5c7870`**: add one tag to a client; tags they already have stay

- `contactId*`
- In `body`: `tags*` [string]

**`ghl_contacts_post_createcontact_a82b38f4`**: add a new client who is not in the CRM yet

- In `body`: `firstName`, `lastName`, `email`, `locationId*`, `phone`

**`ghl_contacts_post_createtask_7a13d5a7`**: add a reminder for the artist on the client; never with health details

- `contactId*`
- In `body`: `title*`, `body`, `dueDate*`, `completed*` boolean, `assignedTo`

**`ghl_contacts_put_updatecontact_2a40756a`**: save approved answers in the client's own fields

- `contactId*`
- In `body`: `customFields` [{id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value} | {id*, key, fieldValue, field_value}]
- Never send `tags` or the do-not-disturb fields here: they replace what is there. Leave out every other field that was not approved, with one exception: with `additionalEmails` always send the current main `email`, and with `additionalPhones` the current main `phone`. Compare the whole record afterwards.

**`ghl_conversations_post_sendanewmessage_87590caf`**: send one approved SMS or email to a client

- In `body`: `type*` SMS|Email|WhatsApp|IG|FB|Custom|Live_Chat|InternalComment, `contactId*`, `appointmentId`, `html`, `message`, `subject`, `status*` delivered|failed|pending|read

**`ghl_invoices_post_createinvoice_7aad626d`**: create a draft invoice; nothing goes out yet

- In `body`: `altId*`, `altType*`, `name*`, `businessDetails*` {logoUrl, name, phoneNo, address:{addressLine1, addressLine2, city, state, countryCode, postalCode}, website, customValues:[string]}, `currency*`, `items*` [{name*, description, productId, priceId, currency*, amount*:number, qty*:number, taxes:[{_id*, name*, rate*:number, calculation, description, taxId}], automaticTaxCategoryId, isSetupFeeItem:boolean, type:one_time|recurring, taxInclusive:boolean}], `discount*` {value:number, type:percentage|fixed, validOnProductIds:[string]}, `termsNotes`, `title`, `contactDetails*` {id*, name*, phoneNo*, email*, additionalEmails:[{email*}], companyName, address:{addressLine1, addressLine2, city, state, countryCode, postalCode}, customFields:[string]}, `issueDate*`, `dueDate`, `sentTo*` {email*:[string], emailCc:[string], emailBcc:[string], phoneNo:[string]}, `liveMode*` boolean, `automaticTaxesEnabled` boolean

**`ghl_invoices_post_sendinvoice_143f482e`**: send one invoice, or send it again

- `invoiceId*`
- In `body`: `altId*`, `altType*`, `userId*`, `action*` sms_and_email|send_manually|email|sms, `liveMode*` boolean, `sentFrom` {fromName, fromEmail}

**`ghl_locations_post_createcustomvalue_b8d9df49`**: add one text or link of the studio

- In `body`: `name*`, `value*`

**`ghl_locations_put_updatecustomvalue_c0d1f56b`**: change one text or link of the studio; send both `name` and `value`

- `id*`
- In `body`: `name*`, `value*`

**`ghl_opportunities_put_updateopportunity_0aaf7cd3`**: change stage, name, value, owner or expected close date of one deal

- `id*`
- In `body`: `pipelineId`, `name`, `pipelineStageId`, `monetaryValue` number, `forecastExpectedCloseDate`, `forecastProbability` number, `assignedTo`
- Leave out `status` and `customFields` unless the person approved a change of them, and compare the whole deal afterwards.

**`ghl_opportunities_put_updateopportunitystatus_ba3c898c`**: mark one deal won, lost, abandoned or open again

- `id*`
- In `body`: `status*` open|won|lost|abandoned|all, `lostReasonId`

**`ghl_social_planner_post_createpost_a88b75e2`**: save one post as draft or schedule it

- In `body`: `accountIds` [string], `summary`, `media` [{url*, caption, originalUrl, watermarkedUrl, type*:image/jpeg|image/jpg|image/png|image/gif|video/mp4|video/mov|video/webm, thumbnail, defaultThumb, id, optimizedUrl, optimizedType, isModified:boolean, altText}], `status` draft|scheduled|in_review|published|in_progress|pending|failed|notification_sent|deleted, `scheduleDate`, `createdBy`, `followUpComment`, `type*` post|story|reel, `postApprovalDetails` {approver, requesterNote, approverNote, approvalStatus:pending|approved|rejected|not_required}, `tags` [string], `tiktokPostDetails` {privacyLevel:PUBLIC_TO_EVERYONE|MUTUAL_FOLLOW_FRIENDS|SELF_ONLY, promoteOtherBrand:boolean, enableComment:boolean, enableDuet:boolean, enableStitch:boolean, videoDisclosure:boolean, promoteYourBrand:boolean}, `gmbPostDetails` {gmbEventType*:STANDARD|EVENT|OFFER, title, offerTitle, startDate:{startDate:{…}, startTime:{…}}, endDate:{endDate:{…}, endTime:{…}}, termsConditions, url, couponCode, redeemOnlineUrl, actionType:none|order|book|shop|learn_more|call|sign_up}, `userId`, `linkedinPostDetails` {pdfTitle, postAsPdf:boolean, poll:{question*, options*:[{…}], settings*:{…}}}, `pinterestPostDetails` {title, link, boardIds:object, pinterestBoards:[{accountId*, boards*:[string]}], shortenedLinks:[string]}, `facebookPostDetails` {type*:post|story|reel, textFormatPresetId}, `instagramPostDetails` {type*:post|story|reel, collaborators:object, publishViaPushNotification:boolean, publisherNote, notificationSentCount:number, postedVia:web|mobile, showOnFeed:boolean}, `youtubePostDetails` {title, privacyLevel:private|public|unlisted, type*:video|short}

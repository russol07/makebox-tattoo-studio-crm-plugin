# Writing an invoice

The same rules hold for one invoice and for a recurring one.

## Customer

Find the contact by exact email or phone with `ghl_contacts_get_lookupcontactbyemailorphone_d618b44d`, else by name with `ghl_contacts_post_searchcontacts_421bca85`. Two people fit: ask. None fits: say so; do not create one in passing. `contactDetails` takes the ID, name, phone and email of that contact. A missing email or phone is a question, not a guess.

`sentTo` says where the invoice goes: only the email or phone the person approved. No Cc and no Bcc, unless they asked for one and saw it.

## Lines

A line is a name, a quantity, a price for one and a currency.

- The price comes from the person, or from their products: `ghl_products_get_listproducts_a475b141` with `search`, then `ghl_products_get_listpricesforaproduct_47169f15`. Several prices: show them and ask. A `recurring` price is a subscription: ask before you use it on a one-time invoice.
- `amount` is the price for one: 60.5 for 60.50. HighLevel does not write down the unit, and reading back only repeats the number you sent. So the first invoice of a conversation is only saved as a draft: ask the person to look at its total in GoHighLevel, and ask again before sending.
- No price anywhere: ask. Never estimate it from other invoices.
- Currency: from the product, or from the person's other invoices. Unclear: ask.

## Total

Quantity times price for every line, then the sum, then the discount if the person named one. `discount` is required: without one send `value: 0` and `type: "fixed"`.

## Tax

No tool here lists tax rates, and you do not work out tax yourself. If tax belongs on the invoice, only create the draft and stop. The person adds the tax in GoHighLevel. Then read the draft again, show the new total with the tax, and ask before you send it.

## Dates and texts

`issueDate` is today unless they say otherwise. The due date comes from the person, else from `dueAfterXDays` in `ghl_invoices_get_getinvoicesettings_5cce1b91`; say which. That tool also gives `title`, `termsNote` and `businessDetails`. If the business details are empty, take name and address from `ghl_locations_get_getsubaccountformerlylocation_6999e859`.

## Sender

Sending needs `userId`, a team member. Take `assignedTo` of the contact, or find the person with `ghl_users_get_searchusers_d32a172a` and the `companyId` from the location tool. Several fit: ask whose name it goes from.

Always `liveMode: true`, unless they asked for a test.

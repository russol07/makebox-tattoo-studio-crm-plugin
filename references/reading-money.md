# Reading invoices and payments

Every invoice and payment tool needs `altId` from `get_location_summary` and `altType: "location"`. The same answer gives the time zone. "Today" and "late" follow that time zone.

## Invoices

`ghl_invoices_get_listinvoices_8037fc34` with `limit: "100"` and `offset: "0"`. `total` is the full number; go on with a higher `offset`, up to five pages, then ask for a period or a customer.

For unpaid ones ask with `status: "sent"`, then with `status: "partially_paid"`. Check the `status` of every row yourself and count an invoice once by `_id`.

- `amountDue` is what is still open. `total` is the whole invoice, `amountPaid` what came in. Always chase `amountDue`.
- `draft` was never sent, so nobody owes it. `void` and `paid` are closed. `payment_processing` is on its way: list it apart and do not chase it.
- `liveMode: false` is a test. Leave it out and say so.

## How late

Whole days from `dueDate` to today. Due today is not late. With a `paymentSchedule` the invoice is paid in parts: only the parts whose date is over are late. If you cannot read the parts, name the invoice apart, and do not chase the whole amount. Groups: not due, 1 to 30, 31 to 60, over 60 days late. No `dueDate`: it counts as not due; name it as "no due date".

## Payments

`ghl_payments_get_listtransactions_ea51f3e5` with `startAt` and `endAt`. Look at `createdAt` of each row and leave out rows outside the period and tests (`liveMode: false`). Go on with a higher `offset` until you have as many rows as `totalCount`. `status` says whether the payment went through; use the word that is there. `amountRefunded` is money that went back.

HighLevel does not say in which unit these amounts are. Compare one payment with its invoice before you add them up. If one is 100 times the other, show both and ask.

## Sums

Keep each currency apart; never add or convert them. Add up step by step and check that the parts give the total. Read only a part: say "first 100 of 340" and do not call the sum a total.

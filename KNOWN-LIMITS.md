# Known limits

Read this once before you test. It saves you from reporting things that are meant to be this way, and it tells you what is not in this release.

The tech lead keeps this page up to date. Last checked against the `test` branch on 18 December 2026 (backend `f12cfdd`, frontend `a0f371ba`; see `WHAT-CHANGED.md`).

The product was renamed from SoBoss to SOBOS on 14 December. The test server may still say "SoBoss" in places: not a bug.

## Removed: don't report these as missing

These existed when the kit was first written and were taken out on purpose.

| What | Removed | What you will see instead |
|---|---|---|
| Opening and closing a cash shift, pay in, safe drop; the dashboard's **Shifts** tab; the printer opening the cash box | 2 and 13 Dec 2026 | None of it exists. Cash is an ordinary payment. Cash paid out for a cost is an **expense** (Pay out on the till, or Expenses in the dashboard). One optional cash count at day end. Open the cash box with its key |
| The waiter app's **Cash shift** | 2 Dec 2026 | Not shown |
| Printing the X and Z reports on the till; the till's day-end screen | 4–5 Dec 2026 | The day is closed in the dashboard: Orders & Billing → **Day end** → **Take Z report** |
| Carrying a table forward to the next day | 4–5 Dec 2026 | An open table with food on it stops the day from closing until it is paid or voided |
| "Cash is refused at the dashboard's POS page" | 1 Dec 2026 | Cash **is** taken at POS in a browser now |
| POS in a browser signing you out after a few idle minutes | 13 Dec 2026 | It stays signed in, like the dashboard. Only the till locks itself |
| Cloud Outlet refusing an order because a station's Kitchen screen is closed (decision 15 at Cloud only outlets) | 15 Dec 2026 | The order goes through. Its ticket waits and shows once when a screen for that station opens. Keep a screen open per station |
| The Star cloud printer at a Cloud only outlet | 15 Dec 2026 | Not offered in Node & Devices. Bills print from the browser |
| "This outlet has no till. Do this from Tables in the dashboard" when freeing a table at Cloud Outlet | 17 Dec 2026 | POS has **Guests left** and **Mark clean & available** |
| Split payment as its own screen; separate payment screens in different places | 17 Dec 2026 | One **Settle** dialog everywhere, with splitting as a step inside it |

## Not in this release

**Locked features.** The test server shows these with a lock and a short reason, never hidden. Don't test them; if one is not locked, or is hidden instead, report it.

| What | Where you would see it |
|---|---|
| Offers, offer booklets and offer QR codes; applying an offer at the bill; birthday offers; combos | Dashboard → Customers & Engagement; the bill |
| Gift cards, store credit, khata (pay later), referrals; gift-card opening balances | Dashboard; the Settle dialog; imports. A credit note refunds to cash or back to UPI only |
| Guest takeaway by QR (pay first) | The counter's takeaway QR. Counter takeaway in POS is unaffected |
| The guest feedback form, its settings and insights | Dashboard → Customers & Engagement → Feedback |
| SMS and WhatsApp messages to guests, campaigns | Booking confirmations and reminders, "your takeaway is ready". Sign-in codes are not affected |
| Holding menu changes for approval | Menu & Recipe |
| Batches, best-before dates, the expiring-stock list and automatic write-off | Inventory |
| Shift swaps; the shared tip pool | Staff & Management; the tip setting |
| Booking deposits; the walk-in list and table suggestions | Reservations; the floor |
| Tally export; GST e-invoice (IRN) and e-way bills | Reports → Exports; bills |
| Swiggy and Zomato orders arriving by themselves; delivery partners; Google Business | They do not arrive in the app |

**Off by default.** Built, and switched on per organisation in the console's Features page. The kit switches on only what a step needs (`SETUP.md` section 1).

| What | Notes |
|---|---|
| Bookings, the online booking page, the waitlist, pre-orders | Script 13 needs them on |
| Likely no-show scoring | Not tested |
| Guests paying from their own phone | For outlets without a till. Off: the guest sees "Your server will take payment at the table." (`tech/guest-ordering-security.md` section 6) |
| Delivery orders typed in by hand (Swiggy, Zomato) | Not tested |
| Ask AI and AI credits | Script 1 O-84, `tech/platform-console.md` PC-28 |
| The automatic switch between till and cloud in an outage | Off until a practice run |

**Not built.**

| What | What you will see |
|---|---|
| Loyalty points | Not there |
| A UPI QR in the waiter app | Not there. The till and POS show the QR |
| Selling at Cloud Outlet with no internet | Nothing can be ordered or paid. Switch the device to a phone hotspot |
| A second till taking over by itself when the first one fails, or a manager taking over a dead till's tables | One till per outlet. A backup till is made the main till by hand, by the tech team only |
| "Till offline" mode at Main Outlet when the till is off but the internet is up (view-only tables, a counter order labelled with the table) | Decided but not built. Table actions say the till can't be reached |
| Bill numbers ending in `C` or `L` | Only from 1 April 2027. Today's numbers keep the old format |
| Firing starters before mains (courses); barcode scanning; a customer display | Not there |

## Meant to be this way: not a bug

| What you see | Why it is right |
|---|---|
| The till does not know about the change float in the box | The day end shows a cash summary: cash taken, refunded, paid out and expected |
| Card on the bank's machine, or UPI marked paid by hand, is refused for a cashier or waiter | Only the provider can confirm a payment. A typed slip needs a manager's right and a slip number (owner decision 14). Use the UPI QR, or call the manager. In the Settle dialog those methods say **Needs a manager**, and a slip number is required. **But see KG-5:** the till itself does not check this yet |
| Card and hand-marked UPI show as "unconfirmed" in the day end | Nobody but the bank or the guest's UPI app saw that money arrive |
| At Cloud Outlet, a ticket shows on a Kitchen screen only once that station's screen is open | Orders are never refused for kitchen reasons there (15 December). Keep one screen open per station |
| Main Outlet **(Cloud runs tables)** with the till switched off: new orders are refused ("ordering unavailable") | The cloud asks the till before taking an order there. A Kitchen screen in the dashboard does not stand in for it (XO-18) |
| Cloud Outlet's POS is covered by "No internet" | It sells on the cloud. Nothing can land without the internet. Switch to the hotspot |
| Cloud Outlet's receipt says "This outlet has no receipt printer. The receipt is digital." | Decision 16: a cloud outlet without a receipt printer gives digital receipts |
| Main Outlet **(Cloud runs tables)**: for about half a minute after the internet drops, a change is refused with "This outlet is switching between Cloud and the till…" | The till waits until the cloud can no longer write, so the two never both change a table. Check the screen, then try again |
| Main Outlet **(Cloud runs tables)**: after the internet returns, the phones stay on the till for a minute or more | The till hands back only after 60 seconds of steady internet and once everything is sent |
| Main Outlet **(Cloud runs tables)**: settling a table during an outage first asks you to review its rounds and give a reason | The table was carried over from the cloud. The review records that you checked the food on it. Late rounds must be sorted out before the day closes |
| Bill numbers jump between the till and the cloud | Each has its own block of numbers. A number must **never repeat**; that would be a bug |
| The till locks after 5 minutes, but POS in a browser never does | Each person unlocks the till with their own PIN, so every sale has a name on it. POS in a browser is signed in like the dashboard (owner, 13 December) |
| A feature shows a lock and a reason | It is not in this release, or switched off for this organisation ("Not in this release" above) |
| On the test server, the sign-in code shows under the code box ("Test code: …", "shown because SMS is not set up on this server") and no SMS arrives | Test servers only: type the code you see. It shows in every app: dashboard, console, waiter app, guest pages, booking page and the till's setup. If no code shows, report it. On the live server it is never shown |
| On the test server, a staff invite sent to a phone number never arrives | An invite's link goes out by SMS, which is not set up there, and it is not shown on screen. Record the steps that need the link (O-32, O-33, O-36, SF-01 to SF-05) as **Blocked**, unless the tech lead says invites by email are set up: then invite by email |
| The console's Features page lists "Refunds, joined tables and merged bills in the browser POS" as partly built | Joining tables does work there since 15 December. Refunds and merged bills don't (KG-1, KG-2) |
| Switch role is in the dashboard but not in the product specification | It is on the test server for owners and managers to try other roles. Report anything odd, but not its existence |
| A guest's phone order does not reach the kitchen at once | The table's waiter accepts it first. If nobody accepts within 90 seconds, the table shows "Order waiting" |
| The waiter's pairing code stops working | It lasts about 2 minutes. The waiter shows a fresh one |
| A paid bill cannot be changed or deleted | A manager issues a credit note instead. The original bill stays as it was |
| The cashier removes the service charge without a manager | The guest has a legal right to refuse it |
| The waiter's Kitchen tab has no buttons | It is view-only. The kitchen marks food ready; the waiter marks it served |
| A cash tip cannot be recorded | Cash tips go straight to staff and never enter the system |
| Guests cannot order from their phones when Main Outlet's internet is down | They are told the waiter will take the order. The till and the waiter app keep working |
| The printed bill has no payment QR | It is off unless the outlet turns it on. The paid receipt never has one |
| The total changes by a paisa or two when the same dish is added in two rounds | GST is rounded on each line. **To pay** must still match the answer sheet |
| Back-office pages on the till say "This page needs the internet" | Only selling works offline. Menu, staff and reports need the internet |
| The day cannot close while a table has food on it | Carrying a table forward was removed. Settle or void it first |

## Known gaps: report once, then carry on

These are real gaps in the current build. If you hit one, open an issue the first time (the KG number in the title and in the form's "Known gap or open question" box), unless one is already open. After that, record the step as **Known** with that issue's number.

| ID | Gap | Where you meet it |
|---|---|---|
| KG-1 | **No credit note for a bill the cloud made.** At Cloud Outlet every bill is a cloud bill, and at Main Outlet a takeaway sold in a browser is one too. POS says "Credit notes are issued from the till"; the dashboard says to use the POS terminal. Only a UPI QR payment can be refunded, from the dashboard | P-39, M-29, D-29, MT-43, PM-12, CO-21 |
| KG-2 | **Where the cloud runs the tables** (Cloud Outlet, and Main Outlet **(Cloud runs tables)**): merging two bills into one says "Table operations are managed by the till". Moving a table, joining tables and moving dishes between tables **work** since 15 December: if one is refused, that is a bug, not KG-2 | P-34, CO-21, CO-36, XO-20 |
| KG-3 | **Where the cloud runs the tables:** a discount must be an amount (no %); a walk-out is not recorded ("Void the bill and give the reason"); one dish can't come off a sent round ("Cancel the whole round"); a manager approval is not a PIN pop-up ("a manager signs in and does it") | C-28, C-33, C-39, M-01 to M-09, W-33, P-19, P-24, P-27, P-29, D-11, D-30, CD-25, K-12, MT-17, MT-18, XO-19 |
| KG-4 | "Add guest" (a customer's name and phone on a bill) is on the till's POS only | C-48, XO-20, CO-21 |
| KG-5 | **The till does not check the hand-marked payment rule.** On the till, or the waiter app talking to the till, a cashier or waiter can record a card or hand-marked UPI without the manager's right or a slip number. Only the cloud refuses it | C-14, C-16, W-43, W-44, MT-34, PM-08, RS-07 |
| KG-6 | Main Outlet **(Cloud runs tables)**: the review of a table carried over from the cloud is on the waiter app's bill screen. The till's own POS has no review screen | D-36, XO-07 |
| KG-7 | **Cloud Outlet's Kitchen screen** shows a ticket number, the order number and the minutes, but not the table or "Takeaway". The cook cannot see where the food goes | K-33, CO-11 |

## Open questions: report it once, then carry on

These are being decided by the owner. If you hit one, open an issue the first time (the OQ number in the title and in the form's "Known gap or open question" box), unless one is already open. After that, record the step as **Known**.

| ID | Question | Where you meet it |
|---|---|---|
| OQ-1 | **Service charge after a discount.** The rule is that the service charge is 10% of the bill *after* the discount. Order E with ₹142 off should be ₹1,476. If you see ₹1,491, the service charge was not recalculated. | C-34, M-02, P-25, P-28, CD-11, MT-11 |
| OQ-2 | **"Reserved" on the floor.** A booked table may not show as Reserved on the till or the waiter app yet, so "Seat anyway" for a reserved table may have nothing to act on. | M-20, D-46 |
| OQ-3 | *(decided)* Closing the day: the day is closed in the dashboard's Day end. The till no longer closes the day or prints X and Z. | — |
| OQ-4 | **Who may take card payments.** Decision 14 treats every card on the bank's own machine as "marked by hand", and the seeded Cashier and Waiter roles do not hold that right. So at Cloud Outlet only a manager can take card. Should pilot cashiers hold it? | C-14, P-10, W-43, W-71, CD-12, O-35, RS-07 |
| OQ-5 | **Table PIN while the cloud runs the tables.** The table PIN lives on the till. While the cloud runs Main Outlet's tables, and at Cloud Outlet, guests prove they are seated with the waiter's QR only (owner decision O-1, open). | W-21, G-12, G-44, GS-18, S-28 |
| OQ-6 | **A table still eating at day end.** With carrying forward removed, the day can't close while a table has food on it. Is that right for outlets that serve past 5 am? | M-33, D-49, TM-04 |
| OQ-7 | **Digital receipts only.** GST rules for an outlet with no receipt printer are to be confirmed with the CA (decision 16). | P-07, CO-19 |
| OQ-8 | **Which mode Main Outlet goes live in:** till runs tables, or Cloud runs tables. The switch-over is a shell step on the server and is not yet certified. | `SETUP.md` section 1, `GO-LIVE.md` |
| OQ-9 | **Which off-by-default features the pilot uses:** bookings, the waitlist, pre-orders, guest payment, Ask AI. Each needs switching on per organisation. | `MANUAL-TEST-STRATEGY.md` section 3, script 13 |
| OQ-10 | **Locked features wanted for the pilot.** Anything in "Not in this release" the owner wants must be finished, switched on and given steps first. | `MANUAL-TEST-STRATEGY.md` section 3 |

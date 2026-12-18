# SoBoss manual test strategy

> Built 11 Dec 2026 from backend `main` (`c7180e6`, Cloud Outlet support included) and [FEATURE-CHECKLIST.md](FEATURE-CHECKLIST.md).
> Every subgroup has a to-do list: **Do this → expect that**. Lines starting **[Tech]** need the tech team. Unmarked lines run at **both outlets** (Till outlet and Cloud outlet); lines marked (Till outlet) or (Cloud outlet) run only there.
> Priority: **Must** = everyday use or money · **Should** = less frequent · **Could** = rare or optional.

## 1. Summary: groups and hours

Hours are for **one person doing one pass of the group, at both outlets, including setup**. Subgroup hours are in each group's own table below.

| # | Group | To-dos | Non-tech h | Tech h | Total h | of which Must |
|---|---|---|---|---|---|---|
| 1 | [Ordering & Billing (POS)](#1-ordering--billing-pos) | 93 | 7.8 | 5.7 | 13.5 | 13.5 |
| 2 | [Table & Floor Management](#2-table--floor-management) | 54 | 5.0 | 1.0 | 6.0 | 5.0 |
| 3 | [Menu](#3-menu) | 72 | 6.0 | 1.0 | 7.0 | 5.0 |
| 4 | [Inventory & Purchasing](#4-inventory--purchasing) | 65 | 6.3 | 0.2 | 6.5 | 4.0 |
| 5 | [Staff Access & Management](#5-staff-access--management) | 61 | 5.2 | 0.8 | 6.0 | 3.5 |
| 6 | [Reservations (Admin)](#6-reservations-admin) | 43 | 3.8 | 0.2 | 4.0 | 3.0 |
| 7 | [Guest Ordering & Online Booking](#7-guest-ordering--online-booking-the-guests-own-phone) | 110 | 6.4 | 5.1 | 11.5 | 5.5 |
| 8 | [Nodes & Devices](#8-nodes--devices) | 70 | 0.0 | 9.0 | 9.0 | 6.0 |
| 9 | [Integrations & Payments](#9-integrations--payments) | 51 | 2.4 | 3.1 | 5.5 | 2.5 |
| 10 | [Customers, Offers & Feedback](#10-customers-offers--feedback-admin-side) | 42 | 3.5 | 0.5 | 4.0 | 2.0 |
| 11 | [Reports & Audit](#11-reports--audit) | 42 | 3.0 | 1.0 | 4.0 | 1.0 |
| 12 | [Outlet Setup & Onboarding](#12-outlet-setup--onboarding) | 41 | 3.8 | 0.2 | 4.0 | 3.0 |
| 13 | [Platform Console](#13-platform-console-soboss-team-all-tech) | 47 | 0.0 | 7.0 | 7.0 | 2.5 |
| S | [Everyday settings](#settings-change-it-check-the-effect-change-it-back) | 46 settings | 6.7 | 1.5 | 8.2 | 5.4 |
| | **Total** | **791 + 46** | **60** | **36** | **96** | **62** |

## 2. How many people, and for how long

The estimates above assume a tester who already knows the app. Plan a round like this:

| | Non-tech | Tech |
|---|---|---|
| One pass of every group (table above) | 60 h | 36 h |
| First-round slowness (learning, setup hiccups, writing bugs): ×1.5 | 90 h | 54 h |
| Full-day rehearsals, whole team together: Till outlet (3 h) and Cloud outlet (2.5 h), about 7 people | 28 h | 11 h |
| Re-testing fixes: about +20% | 18 h | 11 h |
| **Per round** | **136 h** | **76 h** |

At about **5 hours of real testing per person per day**, a round fits into about **one working week** with:

- **5 non-tech testers + 3 tech testers + 1 tech lead** (the tech lead sets up, triages and runs the rehearsals).
- With fewer people the round stretches: 3 non-tech + 2 tech is about 2 weeks.

**Suggested split** (one-pass hours):

| Person | Groups | Hours |
|---|---|---|
| Non-tech 1, "Cashier" | 1 Ordering & Billing (non-tech part), 9 Integrations (non-tech part), settings for ordering, tax and bills | ~13 |
| Non-tech 2, "Floor & waiter" | 2 Table & Floor, 6 Reservations (admin), settings for tables and reservations | ~11 |
| Non-tech 3, "Guest" | 7 Guest ordering (non-tech part), 10 Customers, Offers & Feedback, settings for guest QR ordering | ~11 |
| Non-tech 4, "Menu & stock" | 3 Menu, 4 Inventory & Purchasing, settings for kitchen and stock | ~13 |
| Non-tech 5, "Owner & admin" | 5 Staff Access, 11 Reports & Audit, 12 Outlet Setup, settings for hours, staff and payments | ~13 |
| Tech 1, "Till & devices" | 8 Nodes & Devices, 1.7 Exact money rules, 1.8 Speed & concurrency | ~15 |
| Tech 2, "Guest web & security" | 7.8–7.10 (website, phones, guest security), tech lines in 3, 5, 11, settings needing a printer or device | ~11 |
| Tech 3, "Integrations & platform" | 9 Integrations (tech part), 13 Platform Console | ~10 |

**Order of work:** all **Must** subgroups first (about 62 h in total), then Should, then Could. Run the full-day rehearsals last, after everyone has finished their own groups. Recalibrate the hours after the first day: if testers are slower than 3 minutes per to-do, multiply everything.

## 3. Open points to settle before testing starts

These came up while writing the to-dos. Each changes what testers should expect.

1. **Features with no screen yet.** The backend has them, but no dashboard or POS screen was found for: selling a gift card, adding store credit, merging guests, applying an offer at the bill, and the AI controls. Their to-dos say "if the screen is there". Decide whether they are in this release.
2. **Restaurant SMS and WhatsApp are not live.** Booking confirmations and reminders and the automatic feedback ask go out by SMS or WhatsApp, so they won't arrive. Decide whether to drop those to-dos or keep them as "nothing is sent".
3. **Till takeover.** The code reviews disagree on whether another till takes over **automatically** when the lead till fails, or only when a manager forces it. Group 8.4 tests both; confirm the intended behaviour.
4. **Cloud outlet table actions.** Moving, joining and merging tables, and credit notes on cloud-made bills, may still be refused at the Cloud outlet. Those to-dos say "works, or a clear message; note which".
5. **Guest paying from the phone at the Till outlet.** The backend refuses it while the till runs the table; it works at the Cloud outlet. Confirm that is intended.
6. **Settings that nothing uses.** About 35 settings are on the screen but no code reads them (listed at the end). Hide them or build them; until then they are not tested.

---

## 1. Ordering & Billing (POS)

**What it covers:** Selling at the counter and at tables, kitchen tickets, bills and payments, corrections and refunds, day end, and the exact money rules.
**Who tests:** Non-tech (cashier, manager, waiter, cook) for 1.1 to 1.6 · Tech for 1.7 and 1.8
**Outlets:** Both

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 1.1 Counter & takeaway sale | Non-tech | Must | 1.5 |
| 1.2 Dine-in orders & rounds | Non-tech | Must | 1.0 |
| 1.3 Kitchen tickets & kitchen display | Non-tech + Tech | Must | 1.5 |
| 1.4 Bills & money | Non-tech | Must | 1.5 |
| 1.5 Corrections & refunds | Non-tech + Tech | Must | 1.5 |
| 1.6 Day end & cash summary | Non-tech | Must | 1.5 |
| 1.7 Exact money rules | Tech | Must | 2.5 |
| 1.8 Speed & concurrency | Tech | Must | 2.5 |

### 1.1 Counter & takeaway sale — Non-tech · Must · 1.5 h
- [ ] Sell order T1 (1 Chicken Biryani, 1 Sweet Lassi) as takeaway for "TEST Ravi", cash, ₹500 given → ₹10 packaging, no service charge, To pay ₹483, change ₹17, one bill number and a pickup token, ticket reaches the kitchen
- [ ] Try to charge a takeaway with no customer name → it asks for the name, nothing is charged
- [ ] Sell order T2 (Masala Dosa with Cheese, Filter Coffee) with a 10-digit phone number → To pay ₹284 (round off +₹0.50); pick Tandoori Chicken Half then Full → ₹320 then ₹580
- [ ] Type part of a dish name in the search box and press Enter, then change a quantity to 3 and remove it → the first match is added and the total updates correctly each time
- [ ] Hold a ticket with 2 dishes and a customer name, sell something else, then recall the held ticket → same dishes, quantities and customer come back
- [ ] Pay T2 by UPI QR with the test UPI app → QR shows exactly ₹284 with a 5-minute countdown, and the sale completes by itself with no one pressing "mark paid"
- [ ] Let a UPI QR run out its 5 minutes without paying → a clear "expired" message, no bill made, a new QR can be started
- [ ] As the cashier, try to pay T3 (4 Chicken Biryani, 2 Veg Biryani, 6 Gulab Jamun, ₹2,783) by card with a slip number → refused with a message that a manager is needed; if it is accepted, report it
- [ ] As the manager, pay T3 by card with a slip number and approval code → sells in the manager's name; with no slip number it is refused
- [ ] Enter ₹400 cash on the ₹483 sale, then 0 and letters → "₹83 still to pay" and clear messages, never a wrong change figure
- [ ] Tap Charge twice very fast on a UPI takeaway → one bill and one token only (check Today's bills)
- [ ] (Cloud outlet) Leave the browser POS untouched for 6 minutes → you are signed out after about 5 minutes and sign in again without losing the held tickets

### 1.2 Dine-in orders & rounds — Non-tech · Must · 1.0 h
- [ ] Seat 2 guests at table 4, add order A (1 Butter Chicken, 2 Butter Naan, 1 Jeera Rice) without sending → dishes sit under "New items", and the bill cannot be settled yet
- [ ] Send to kitchen → dishes move to "Sent to the kitchen" with a ticket number; Butter Chicken and Jeera Rice at Main Kitchen, Butter Naan at Tandoor
- [ ] Add 1 Gulab Jamun as a second round and send it → only the Gulab Jamun is a new kitchen ticket, not the whole order again
- [ ] Before sending, change a quantity, remove a dish and add a note → the total follows and nothing reaches the kitchen until you send
- [ ] Add the note "less spicy" to a dish already sent → the kitchen gets the note and the bill does not change
- [ ] Cancel the Gulab Jamun after it was sent: (Till outlet) remove just that dish; (Cloud outlet) cancel that round → a reason is asked, the kitchen is told, the table drops by ₹120 plus its GST
- [ ] As a waiter, cancel a dish the kitchen has already started → it needs a manager: (Till outlet) a manager PIN pop-up; (Cloud outlet) a manager signs in and does it; nothing changes without it
- [ ] (Till outlet) Move table 1 (2 Masala Chai) to free table 8, then move 1 chai from table 8 to table 1 → everything moves, nothing is lost or doubled, the total is unchanged
- [ ] (Till outlet) Order H: in Main Hall 1 Butter Chicken and 2 Butter Naan, move the party to the Rooftop, add 2 Mango Lassi → first round keeps Main Hall prices, lassis cost ₹145 each, To pay ₹912
- [ ] (Cloud outlet) Try the same table move and move-items → it works as above, or a clear message says it is not available here; note which
- [ ] Seat Rooftop table R2 and order F (Butter Chicken, 2 Garlic Naan, 2 Mango Lassi) → Rooftop prices are used, To pay ₹1,016, not ₹912
- [ ] Take a table round as a waiter on the waiter app and send it → same ticket and same totals as the till or POS gives

### 1.3 Kitchen tickets & kitchen display — Non-tech + Tech · Must · 1.5 h
- [ ] Send order A and order B (3 Garlic Naan, 2 Masala Chai) → each station sees only its own dishes: Main Kitchen, Tandoor and Beverage Bar, with no prices
- [ ] Send a second round → only the new dishes appear on a new ticket
- [ ] Reprint a kitchen ticket → same ticket number, marked as a copy
- [ ] Reduce a sent dish from 3 to 2, and add a new dish later → "3 → 2" and a NEW label show; (Till outlet) a removed dish is struck through with a sound; (Cloud outlet) only a whole round can be cancelled and the kitchen screen shows it clearly
- [ ] Void a kitchen ticket with a reason → the kitchen sees the void and the bill drops by those dishes
- [ ] Cook marks a ticket ready → it leaves the board; when every station is done the waiter app tells the waiter the order is ready
- [ ] Leave a ticket open for 15 minutes → (Till outlet) turns "Aging" at 15 and "Late" at 20 minutes; (Cloud outlet) turns late at 15 minutes; minutes always shown
- [ ] Sell a takeaway, a table round, a waiter-app round and an accepted guest round → each reaches the board with the right label (takeaway name or token, table number)
- [ ] Open the kitchen screen as a waiter or cashier → view only, no ready or bump button
- [ ] A guest order that is waiting, or declined, is checked on the kitchen board → it never appears
- [ ] [Tech] Mark the same ticket ready from two screens at the same moment → done once, both screens agree, the waiter is told once
- [ ] [Tech] (Till outlet) Close every kitchen display for 20 seconds and send two orders → tickets print on paper; reopen the display → they are on the board and are not printed again

### 1.4 Bills & money — Non-tech · Must · 1.5 h
- [ ] Make the bill for order A on table 4 and pay cash ₹800 → Subtotal ₹680.00, service charge ₹68.00, GST ₹37.40, round off −₹0.40, To pay ₹785, give back ₹15, one invoice number
- [ ] Order A again, guest refuses service charge, cashier removes it with a reason → no manager needed, To pay ₹714; ₹1,000 cash gives ₹286 back
- [ ] Order E (2 Mutton Biryani, 1 Chicken Tikka, 2 Mango Lassi, ₹1,640) with 10% off: (Till outlet) enter 10% or ₹142; (Cloud outlet) enter ₹142 → To pay ₹1,476, service charge recalculated to ₹127.80
- [ ] As cashier, try a ₹600 discount on order D (₹3,107) → needs a manager: (Till outlet) manager PIN pop-up; (Cloud outlet) a manager signs in; a discount under ₹500 needs no manager
- [ ] Try a 150% discount, a discount bigger than the bill, and a minus amount → each refused clearly, the bill never goes below zero
- [ ] Split order C (₹1,086) equally three ways, pay one in cash and two by UPI QR → three shares of ₹362, table shows Paid only after the third
- [ ] Pay order D with ₹2,000 cash then the rest by UPI QR → "Still to pay ₹1,107", QR for exactly ₹1,107, one invoice and both payments listed
- [ ] Split a bill by items so each dish is on one bill → two bills with their own numbers, charges, GST and round off, together within ₹1 of one bill
- [ ] (Till outlet) Join two tables and make one bill for both → one bill, one invoice; (Cloud outlet) merging is either not offered or says so clearly
- [ ] Order B (₹433) with ₹400 cash → "₹33 still to pay" and it does not settle; exactly ₹433 settles with nothing to give back
- [ ] Add a tip when paying by card or UPI and add a tip to an already closed bill → the bill total does not change and the tip is recorded; a cash tip cannot be recorded
- [ ] Reprint the paid bill, then search for it by invoice number, customer name and phone typed with spaces or +91 → same bill number and amounts, found every time; a paid bill cannot be edited or deleted

### 1.5 Corrections & refunds — Non-tech + Tech · Must · 1.5 h
- [ ] As cashier, void a paid same-day bill (order K, ₹139) → needs a manager; manager voids with a reason, bill shows Void, table is free, cash summary drops
- [ ] Void a bill above ₹500 (order D) → a manager must approve it; without approval nothing changes
- [ ] Record a walk-out on an unpaid table bill → needs a manager and a reason, it shows in the day's corrections; (Cloud outlet) if walk-out is not offered, void the bill with the reason
- [ ] Try to void yesterday's bill → refused, and a credit note is offered instead
- [ ] Issue a credit note for the Sweet Lassi on T1 refunded in cash → ₹115.50 (₹110 plus ₹5.50 GST), its own credit note number, the original bill unchanged, cash summary down by ₹115.50
- [ ] Issue a credit note refunded to the original payment (UPI or card) → shows "refund initiated" and follows to done; the guest is told
- [ ] Issue a credit note refunded to store credit → the guest's store credit balance rises by the same amount; if the outlet does not offer it, note that
- [ ] Try credit notes that add up to more than the bill → refused, the total can never pass the bill
- [ ] (Cloud outlet) Issue a credit note on a bill made at the Cloud outlet → it works from the dashboard or POS; if it says credit notes come from the till, note the message
- [ ] Refund an online UPI payment from the dashboard → the guest sees "refund initiated" and it follows until complete
- [ ] [Tech] Slow or failed gateway refund, then press refund again → status stays honest (initiated or failed), money is never shown as returned early, and a second tap never refunds twice

### 1.6 Day end & cash summary — Non-tech · Must · 1.5 h
- [ ] Open Day end in the middle of the day → X-style view of sales, payment methods and cash summary; nothing is closed and it can be opened again and again
- [ ] After sales by two cashiers and a waiter, read "cash by staff" and "by where it was taken" → each person and each device (till, browser, waiter app) matches your cash sheet, and they add up to the total cash
- [ ] Pay out ₹150 for milk with an expense head from the till or POS → recorded as an expense paid in cash, expected cash drops by ₹150, and it is in Expenses once
- [ ] Try a pay out with no head and with ₹0 → each is refused clearly, nothing is recorded
- [ ] Refund a credit note in cash → expected cash drops by that amount in the cash summary
- [ ] Take a card payment and a hand-marked UPI with slip numbers → both show as "unconfirmed" in Payment methods
- [ ] Try to Take Z with an open table, an unpaid bill and a guest round waiting → refused, listing each one; settle or void them and try again
- [ ] Take Z with a counted cash figure, then another day without one → with a count it shows counted minus expected as variance; without one, no variance is shown (not "0")
- [ ] Take Z → the day closes; a second manager tries Take Z for the same day → refused, the day closes only once
- [ ] Read "Invoices by series" → each series shows its first and last number, no number appears twice, and each outlet shows only its own sales
- [ ] Compare Day end with your own cash sheet for the day → every total matches to the rupee; unmatched amounts are explained

### 1.7 Exact money rules — Tech · Must · 2.5 h
- [ ] [Tech] Enter orders A, B, C and D at the till and in the browser POS → every line and To pay matches the answer sheet: ₹785, ₹433, ₹1,086, ₹3,107, same subtotal, service charge, GST and round off
- [ ] [Tech] Enter orders E, F, G, H, J and K → ₹1,640, ₹1,016, ₹681, ₹912, ₹81, ₹139, each to the paisa at both outlets
- [ ] [Tech] Enter takeaways T1, T2 and T3 → ₹483, ₹284, ₹2,783, packaging ₹10 once, no service charge
- [ ] [Tech] Check rounding edges: J (round off +₹0.14), K (+₹0.40), A (−₹0.40), T2 (+₹0.50) → each is on its own round-off line and rounds the right way
- [ ] [Tech] Add the same dish in two separate rounds (order G: two rounds) → GST may differ by a paisa on the lines, but To pay is still ₹681
- [ ] [Tech] Split order D three ways → ₹1,035.67 + ₹1,035.67 + ₹1,035.66 add up to exactly ₹3,107
- [ ] [Tech] Apply ₹142 off order E → service charge ₹127.80, GST ₹70.30, To pay ₹1,476, never ₹1,491
- [ ] [Tech] Read the stored bill after it syncs and compare the till's figures with the cloud's for the same order → identical to the paisa, no extra rounding
- [ ] [Tech] Sell at 11:55 pm and 5:05 am, and just before and after 5 am → each sale lands on the right business day in Day end
- [ ] [Tech] Move a test server's date to 1 April 2027 and sell from the cloud, the till and a second till → numbers end C, L and L2, 16 characters or fewer, never repeating; credit notes follow
- [ ] [Tech] Build a ticket of 30 dishes with quantities above 10 and a ₹1,00,000 total → readable, correct and written the Indian way (₹1,00,000)

### 1.8 Speed & concurrency — Tech · Must · 2.5 h
- [ ] [Tech] Double-click Charge on a takeaway paid by UPI QR, and double-click Settle on a table → one bill, one payment, one invoice each
- [ ] [Tech] Tap Send to kitchen twice very fast → one kitchen ticket only
- [ ] [Tech] Two users add items to the same table at the same moment (waiter app and till) → both items are kept, nothing lost or doubled
- [ ] [Tech] Two users settle the same table at the same moment → one wins, the other is told it is already paid, one invoice
- [ ] [Tech] Two users apply a discount or cancel the same dish at the same moment → one result, the total never goes negative
- [ ] [Tech] Refresh the browser POS right after the UPI QR appears, and again after typing a card slip but before confirming → the sale is paid once or still unpaid, never paid twice and never lost
- [ ] [Tech] Pay the UPI QR a moment after it expires → the money is not lost: the sale completes once or shows as an unmatched payment for the manager
- [ ] [Tech] Throttle the network to very slow and tap Charge, then tap it again → one bill; the screen shows it is working
- [ ] [Tech] (Cloud outlet) Drop the internet the moment a payment or order is sent → the screen says it is checking and shows one result; never a "try again" that could charge or order twice
- [ ] [Tech] Waiter phone goes into airplane mode right after Send and comes back → the round shows one result and is not sent twice
- [ ] [Tech] (Till outlet) Close the till app in the middle of an order on a table and open it again → the table, sent dishes and total are all still there
- [ ] [Tech] Send 20 tickets within a minute → all arrive in order, none missing or doubled, no bill number repeats

Not in this release: loyalty points, khata (pay later), Swiggy and Zomato orders.

---

## 2. Table & Floor Management

**What it covers:** Setting up the floor, the live board, seating and moving parties, pairing guest phones to a table, and the waiter app.
**Who tests:** Non-tech (manager, cashier, waiter) · a little Tech
**Outlets:** Both (the table PIN and the till's Wi-Fi apply to the Till outlet only)

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 2.1 Floor setup | Non-tech + Tech | Should | 1.0 |
| 2.2 Live floor board | Non-tech + Tech | Must | 1.0 |
| 2.3 Table sessions | Non-tech | Must | 1.0 |
| 2.4 Guest phone pairing | Non-tech + Tech | Must | 1.5 |
| 2.5 Waiter app | Non-tech + Tech | Must | 1.5 |

### 2.1 Floor setup — Non-tech + Tech · Should · 1.0 h
- [ ] Create a section "TEST Terrace" with two tables and their seats → they appear on the board, the till and the waiter app within a minute
- [ ] Change a table's seats and name → the new details show everywhere
- [ ] Try a second table with a name already used in the same section → refused with a clear message
- [ ] Try to remove a table that has guests seated → refused, telling you to close the table first
- [ ] Print the QR sheet for all tables → every table has its own QR and label; scanning one opens the menu for that table's section (Rooftop shows Rooftop prices)
- [ ] Replace one table's QR → the old sticker says "this code is no longer valid, ask your server", the new one works, and every other table's QR is untouched
- [ ] Set a default waiter for a section → a party seated there is given to that waiter
- [ ] Sign in as a waiter and try to edit the floor → not allowed, or the options are not shown
- [ ] Make a floor change at one outlet → the other outlet's floor is not changed
- [ ] [Tech] Move table 3's sticker onto table 9, scan it and have the waiter pair → the order goes only to the table the waiter opened, never the sticker's table

### 2.2 Live floor board — Non-tech + Tech · Must · 1.0 h
- [ ] Open the board → every table shows its real state (available, occupied, reserved, paid, cleaning) with section, guests, waiter and minutes seated
- [ ] Seat a party → the table turns occupied within seconds on the till or POS, the waiter phones and the dashboard, without a refresh
- [ ] Add order A to table 4 → the table shows a running total of ₹714 (dishes plus GST; service charge appears when the bill is made)
- [ ] Add a second round on another device → the running total updates everywhere
- [ ] Make the bill, then pay → table shows bill printed, then Paid, then Cleaning for about 5 minutes, then Available by itself
- [ ] Place a guest phone order and wait 2 minutes without accepting → the table shows "Order waiting" with the minutes, and clears once accepted
- [ ] Look at a table that has a booking coming up → it shows Reserved near the booking time; seating over it warns you and flags the booking
- [ ] (Cloud outlet) Run the board on a phone on mobile data → it updates just as fast as on the outlet Wi-Fi
- [ ] [Tech] Cut a phone's connection for one minute while tables change → on return the board catches up; no table is stale, doubled or lost
- [ ] [Tech] (Till outlet) Restart the till with tables open → every table, order and total is still on the board

### 2.3 Table sessions — Non-tech · Must · 1.0 h
- [ ] Log a walk-in party of 3 → the app suggests a free table that fits (not far too big), preferring the section asked for; seat them there
- [ ] Log a party bigger than any free table seats → the app says no single table fits and suggests joining tables or a waitlist
- [ ] Seat 2 guests at table 4, change the guest count and add a note → the board shows the new count and note
- [ ] Try to seat a party at an occupied table → refused clearly
- [ ] (Till outlet) Transfer the party from table 1 to table 8 → orders and total move, table 1 becomes free or Cleaning
- [ ] (Till outlet) Join table 7 to a seated table 8 and then unjoin → one party and one bill while joined; table 7 is released after
- [ ] (Cloud outlet) Try to transfer and join tables → it works as above, or a clear message says it is not available here; note which
- [ ] Hand table 4 from Wasim to Arjun with a reason → Arjun now gets its guest rounds and alerts, Wasim no longer does, and the bill keeps the right waiter
- [ ] Settle a table, mark the guests as left → Paid, then Cleaning for about 5 minutes, then Available; seating it during Cleaning needs "mark clean" first
- [ ] Try to close a table that still has unpaid food → blocked until it is paid or voided
- [ ] Seat guests who walk out without paying → record a walk-out; the table is freed and the loss shows in corrections

### 2.4 Guest phone pairing — Non-tech + Tech · Must · 1.5 h
- [ ] Waiter opens table 4 for ordering and shows the pairing QR; guest scans it with their phone → the phone says it is paired to table 4 and the guest can order
- [ ] Wait more than 2 minutes then scan an old QR → it says the code expired; the QR on the waiter's screen refreshed by itself
- [ ] Two diners at the same table scan the same QR → both phones can order; the waiter sees who paired
- [ ] (Till outlet) Guest enters the 4-digit table PIN the waiter gives → paired; a wrong PIN is refused
- [ ] (Cloud outlet) Look for a table PIN option → none is offered; guests pair with the waiter's QR only
- [ ] Waiter rotates the pairing code → the old code stops working at once; phones already paired keep ordering
- [ ] Waiter cuts one guest phone's access → that phone cannot order from then on; the other phones are fine
- [ ] Pay and close the table → every phone loses ordering at once, can still browse the menu, and new orders say "ask your server"
- [ ] Clock the waiter out, then try to open the table for ordering → refused with a message to clock in
- [ ] Guest scans only the table sticker and taps "Ready to order" → told to ask the server; no order can be placed
- [ ] [Tech] Replay an old code, guess codes, and hammer the pairing page → refused and slowed down; no order from an unpaired phone

### 2.5 Waiter app — Non-tech + Tech · Must · 1.5 h
- [ ] Sign in and clock in → (Till outlet) "Find till" finds the till on the outlet Wi-Fi with no address typed; (Cloud outlet) it says "Cloud ordering", no till search
- [ ] Take a table order, send it, then add a second round → only the new dishes go to the kitchen
- [ ] Guest places order G round 1 (2 Masala Dosa, 2 Filter Coffee) → the waiter gets an alert; Guest orders shows table, dishes, notes and wait time; accept it → it goes to the kitchen
- [ ] Guest adds round 2 (1 Rasmalai) → accepted separately; the bill later reads ₹681
- [ ] Decline a guest round with a reason → the guest's phone shows it was declined with the reason, nothing reaches the kitchen
- [ ] Edit a guest round before accepting (remove a dish) → the kitchen gets the edited round
- [ ] Do not accept a guest round for 90 seconds → "Order waiting" shows and the manager or another waiter is alerted
- [ ] Guest taps "call waiter" → the waiter is alerted, taps acknowledge, and the guest sees it was acknowledged
- [ ] Kitchen marks the order ready → the waiter gets an order-ready alert and marks it served; the Kitchen tab has no buttons
- [ ] Settle table 4 in cash, then try card or UPI as a waiter → cash works; card and hand-marked UPI are refused (call a manager); no UPI QR in the app
- [ ] (Till outlet) Take the phone off the outlet Wi-Fi onto mobile data → it says it cannot reach the till and does not lose the work; (Cloud outlet) the same phone keeps working on mobile data
- [ ] [Tech] Switch the phone from Wi-Fi to mobile data in the middle of sending a round → the round is sent once

---

## 3. Menu

**What it covers:** building and pricing the menu, photos, "sold out" (86), kitchen stations and tax, optional approval of changes, menu import, and the menu reaching every screen.
**Who tests:** Non-tech (manager, cashier, waiter, kitchen) · Tech for the till's offline menu
**Outlets:** Both (3.7 has Till outlet steps)

Rule for this group: never rename, reprice or delete the standard menu from `TEST-RESTAURANT.md`. Build everything on dishes whose names start with `TEST`.

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 3.1 Menu builder | Non-tech | Must | 1.0 |
| 3.2 Prices & price lists | Non-tech | Must | 1.0 |
| 3.3 Dish photos | Non-tech + Tech | Should | 0.5 |
| 3.4 Availability ("86") | Non-tech | Must | 1.0 |
| 3.5 Kitchen stations & tax groups | Non-tech | Must | 1.0 |
| 3.6 Menu approval workflow | Non-tech | Could | 0.5 |
| 3.7 Menu reaching the till | Non-tech + Tech | Must | 1.0 |
| 3.8 Menu import (CSV/JSON) | Non-tech + Tech | Should | 1.0 |

### 3.1 Menu builder — Non-tech · Must · 1.0 h
- [ ] As manager, add a category "TEST Specials" and move it above another category → it shows in that order on the till or POS, the waiter app and the guest menu
- [ ] Add a dish "TEST Thali" at ₹110, veg, with the 5% GST group and the Main Kitchen station → it can be ordered at both outlets. Takeaway of one: To pay ₹126 (₹110 + ₹10 packaging + ₹6 GST)
- [ ] Give "TEST Thali" two sizes, Half ₹110 and Full ₹230 → the POS asks for a size. Takeaway of one Full: To pay ₹252
- [ ] Add an add-on group "Sauce" where the guest must pick one (Mint free, Cheese ₹30) → the POS will not add the dish until one is chosen, and Cheese adds ₹30 to the line
- [ ] Under "Cheese" add a follow-up group "Cheese type" (Cheddar, Mozzarella), and one level deeper another group → the guest and the cashier are asked each follow-up in turn. Building a fourth level down is refused with a clear message
- [ ] Make an add-on group with "pick at least 2, at most 1" → refused with a clear message; nothing saved
- [ ] Tag a dish as non-veg and give another two allergens (e.g. nuts, dairy) → the guest menu shows the veg or non-veg mark and the allergens
- [ ] Rename "TEST Thali", change its description, reorder it within its category → the new name and order show everywhere. An order already open still shows the old name on its bill
- [ ] Delete "TEST Thali" after it has been sold once → it disappears from the menu but old bills and reports still show it. Deleting a category that still has dishes is refused
- [ ] Try to save a size with no price or a negative price → refused; nothing half-saved

### 3.2 Prices & price lists — Non-tech · Must · 1.0 h
- [ ] Change "TEST Thali" Half from ₹110 to ₹130 with a reason → a new takeaway order shows To pay ₹147 (₹130 + ₹10 + ₹7 GST). An order opened before the change keeps ₹110
- [ ] Open the price history of that dish → both prices are listed with who changed it, when and why. The old entry cannot be edited or deleted
- [ ] Change an add-on price (Cheese ₹30 to ₹40) → new orders charge ₹40
- [ ] Enter a negative price → refused. Enter ₹0 on a dish → works and bills at ₹0 (a free dish)
- [ ] Open the Rooftop price list for the standard dishes → Rooftop prices match the answer sheet. Order F (Rooftop) shows To pay ₹1,016, not ₹912
- [ ] Attach a "TEST Happy Hour" price list to the Main Hall only, with "TEST Thali" at ₹90 → Main Hall orders use ₹90; the Rooftop and the other outlet still charge the normal price
- [ ] Make the "TEST Happy Hour" list active only in one day part (the current one) → inside the window the new price shows; set it to a later day part and the price goes back at once (no restart)
- [ ] Remove the price override → the dish goes back to its normal price. A price list that is still attached to a floor section cannot be deleted
- [ ] Change a price at Main Outlet's till while the manager is also editing it in the dashboard → the latest saved price wins on both screens; no screen shows a mix
- [ ] [Tech] Change a price three times fast and check the till afterwards → the till ends on the last price, and every bill uses the price at the time it was made

### 3.3 Dish photos — Non-tech + Tech · Should · 0.5 h
- [ ] Add three photos to "TEST Thali" → all three show on the guest menu dish page, in order
- [ ] Choose the second photo as the main one → the guest menu list and the till tile show that photo
- [ ] Drag the photos into a new order → the guest menu follows the new order
- [ ] Delete the main photo → the next photo becomes the main one by itself; the dish is never left with two mains
- [ ] Add photos until there are 10, then try an 11th → the 11th is refused with a clear message
- [ ] Upload a large phone photo → it saves and loads fast on the guest menu (no waiting for a huge file)
- [ ] Upload a text file renamed to .jpg → refused; nothing saved
- [ ] [Tech] Upload a photo over 15 MB → refused with a size message and no half-saved record

### 3.4 Availability ("86") — Non-tech · Must · 1.0 h
- [ ] As cashier at Main Outlet, mark "TEST Thali" sold out → the till, waiter app and guest menu all show it sold out and it cannot be ordered
- [ ] Open the same dish at Cloud Outlet → it is still available there (86 is per outlet)
- [ ] As waiter, mark it back available → ordering works again at Main Outlet
- [ ] As kitchen (Farhan), mark a dish sold out → it works, and the kitchen can do it without being able to change prices
- [ ] Mark only the Half size sold out → Half is blocked, Full still sells
- [ ] Mark one add-on (Cheese) sold out → the dish still sells; Cheese cannot be picked
- [ ] Mark a dish sold out while a guest has it in their phone cart, then the guest tries to order → the guest is told it is no longer available and the order is not sent
- [ ] With a table already holding the dish, mark it sold out → that table's order stays as it is; new orders are blocked
- [ ] With menu approval on, mark a dish sold out → it takes effect at once, no approval needed
- [ ] [Tech] (Till outlet) Mark a dish sold out on the till with the internet cut → sold out on the till and the waiter app at once; after reconnect it is sold out in the dashboard and on the guest menu too

### 3.5 Kitchen stations & tax groups — Non-tech · Must · 1.0 h
- [ ] Send Order A on a table → Butter Chicken and Jeera Rice go to the Main Kitchen, the two Butter Naan to the Tandoor; the right station sees each ticket
- [ ] Send an order with Masala Chai and Paneer Tikka → Chai on the Beverage Bar, Tikka on the Tandoor, never on the wrong screen or printer
- [ ] Move "TEST Thali" from Main Kitchen to Tandoor → the next order's ticket goes to the Tandoor
- [ ] Create a dish whose station does not exist at one outlet, and order it there → the order stops at the kitchen step with a clear message naming the missing station. It is not sent to some other station
- [ ] (Cloud outlet) Take away a station's last Kitchen screen, then order a dish for it → the screen says that station is not taking orders (see the 2-minute limit in the test restaurant notes)
- [ ] Order A is priced → To pay ₹785 with GST at 5% (₹37.40) at both outlets
- [ ] Assign a different GST group to "TEST Thali" at one outlet and bill it → the bill shows the new rate and the CGST/SGST split of that rate; the other outlet is unchanged
- [ ] Try to delete a tax group still used by a dish → refused until the dish is moved to another group
- [ ] Look at a dish bill → GSTIN, tax split and invoice number are always on it (they cannot be turned off)

### 3.6 Menu approval workflow — Non-tech · Could · 0.5 h
- [ ] As owner, switch on "hold menu changes for approval" → setting saved; a note says only price, name and photo changes are held
- [ ] As a person with a custom role that can edit prices but not approve (create "TEST Menu Editor"), change a dish price → a "waiting for approval" message shows; the till and guest menu still show the old price
- [ ] As owner, open the approvals list and approve it → the new price goes live on all screens
- [ ] Make another change and reject it without a reason → refused; add a reason → rejected, the old price stays, and the editor can see why
- [ ] Try to approve or reject the same change twice → refused ("already decided")
- [ ] Change a dish name and a photo as the editor → both wait for approval; description edits and marking sold out go live at once
- [ ] As manager (who can approve), change a price → it goes live without waiting (your own changes do not queue)

### 3.7 Menu reaching the till — Non-tech + Tech · Must · 1.0 h
- [ ] (Till outlet) Add "TEST Quick Bite" ₹60 in the dashboard → it appears on the till within a minute or two with no restart. Note how long it took
- [ ] (Till outlet) Change its price and mark it sold out → the till follows both
- [ ] (Cloud outlet) Make the same change → the browser POS and Kitchen screen show it after a refresh, with no till involved
- [ ] (Till outlet) Order a dish whose photo was just added → the photo shows on the till
- [ ] [Tech] (Till outlet) Cut the till's internet and keep selling → the till uses its last menu, bills correctly (Order A To pay ₹785) and prints kitchen tickets
- [ ] [Tech] (Till outlet) While offline, edit the price of "TEST Quick Bite" in the dashboard, then reconnect the till → within a minute or two the till shows the new price; bills made offline kept the old price
- [ ] [Tech] (Cloud outlet) Cut a POS browser's internet and try to add a dish → the screen says it is offline; nothing is ordered
- [ ] [Tech] Restart the till app after a menu change → the till comes back on the latest menu, not an old one

### 3.8 Menu import (CSV/JSON) — Non-tech + Tech · Should · 1.0 h
- [ ] Download or open the sample import file and fill a small menu (two dishes, one with Half and Full rows, all with prices in rupees) → upload; the check screen lists every row as OK and nothing has been added yet
- [ ] Click "Import" after the check → the dishes appear in the menu; the Half and Full rows became one dish with two sizes
- [ ] Upload a file with one unknown GST group, one missing price and one price like ₹12.345 → the check lists those rows with a plain reason; nothing can be committed until fixed
- [ ] Switch to "show errors only" → only the bad rows are shown, with their row numbers
- [ ] Fix the file and upload again → check passes, commit adds the dishes
- [ ] Upload the exact same file again after it has been imported → no duplicates; the app points to the earlier import
- [ ] Upload a different file that repeats an existing dish name → the whole file is refused, nothing is added, and the message names the row
- [ ] Upload a file with a new dish under an existing category → the dish lands in that category (no second copy of the category)
- [ ] Start a check, then cancel before importing → nothing is added and the import shows as cancelled; a finished import cannot be cancelled
- [ ] [Tech] Upload a file with a bad format (wrong column names, empty file, broken JSON) → a clear message, nothing saved

*Not in this release: Swiggy/Zomato menu sync.*

---

---

## 4. Inventory & Purchasing

**What it covers:** ingredients and recipes, stock moving with sales, production, wastage, counts, transfers, suppliers, purchase orders, goods receipt, supplier bills and stock reports.
**Who tests:** Non-tech (manager, kitchen, owner) · Tech for the stock ledger checks
**Outlets:** Both (stock is kept per outlet; transfers need both)

Rule for this group: build stock on items starting with `TEST` (e.g. "TEST Milk"), and record one starting count before each test so the figures are known.

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 4.1 Ingredients, recipes & dish cost | Non-tech | Must | 1.0 |
| 4.2 Stock moving with orders | Non-tech + Tech | Must | 1.0 |
| 4.3 Production, wastage & expiry | Non-tech | Should | 1.0 |
| 4.4 Stock counts & opening stock | Non-tech | Must | 1.0 |
| 4.5 Transfers between outlets | Non-tech | Should | 1.0 |
| 4.6 Suppliers, purchase orders & bills | Non-tech | Must | 1.0 |
| 4.7 Stock dashboard & reports | Non-tech | Should | 0.5 |

### 4.1 Ingredients, recipes & dish cost — Non-tech · Must · 1.0 h
- [ ] As manager, add ingredients "TEST Milk" (litres), "TEST Tea Leaf" (kg) and "TEST Sugar" (kg) with a unit cost and a re-order level → they show in the stock list at zero
- [ ] Add a prepared item "TEST Chai Mix" made of Milk + Tea Leaf + Sugar → the item shows its components and its cost per unit worked out from them
- [ ] Give Masala Chai a recipe (e.g. 0.1 litre Milk, 0.005 kg Tea Leaf) → the dish page shows its food cost and cost percentage next to the ₹60 price
- [ ] Change the milk's unit cost → the dish cost updates at once
- [ ] Give a dish with a Half and a Full size a different recipe amount for each → each size shows its own cost
- [ ] Give an add-on (Extra butter) a recipe → ordering it takes that stock out as well
- [ ] Save a recipe using an ingredient in a different unit (grams in place of kg) → the app converts it correctly, or refuses with a clear message
- [ ] Try to delete an ingredient used in a recipe → refused, naming where it is used
- [ ] As kitchen, open the stock list → can see stock and recipes; cannot change prices on the menu

### 4.2 Stock moving with orders — Non-tech + Tech · Must · 1.0 h
- [ ] Record a count of "TEST Milk" 10 litres, then accept Order K (two chai) → To pay ₹139; milk drops by 0.2 litre (two chai × the recipe)
- [ ] Accept a guest phone order (Order G round 1) → stock drops only when the waiter accepts it, not when the guest sends it
- [ ] Cancel Order K after it was accepted → the stock comes back; cancelling twice does not give it back twice
- [ ] Sell enough chai to take milk below zero → the sale still goes through (the till never refuses), the stock shows a minus, and the manager gets a "negative stock" alert
- [ ] Add Extra butter to a dish with a recipe → the extra butter stock drops too
- [ ] (Till outlet) Take Order K while the till is offline, then reconnect → stock drops by the right amount once reconnect finishes (not twice)
- [ ] Sell the same item at Main Outlet and Cloud Outlet → each outlet's own stock drops; the other's does not move
- [ ] Open the stock history for milk → every sale, cancel and correction is a line with who, when and the order it came from
- [ ] [Tech] Check the stock history after the offline test above → one deduction line per order, no duplicates, and the running total matches the starting count minus all sales

### 4.3 Production, wastage & expiry — Non-tech · Should · 1.0 h
- [ ] As kitchen, record a production run of "TEST Chai Mix" (e.g. 5 litres) → the raw stock goes down by the recipe amounts and the prepared stock goes up
- [ ] Try a production run when one raw item is short → refused, naming the short item; nothing is deducted
- [ ] Record wastage of 0.5 litre milk with reason "spoiled" → stock drops by 0.5; the entry shows who and why
- [ ] Try to record a wastage larger than what is on hand → refused
- [ ] Try a wastage without a reason (when reason is required) → refused
- [ ] Switch on batch tracking for the outlet, then receive milk with a best-before date tomorrow → the lot shows its expiry in the expiring-stock list
- [ ] Set a lot's date to yesterday → it appears under "expired"; one tap writes it off and the stock drops
- [ ] Make a prepared item with a very short shelf life (1 hour), produce it and wait → after that time the batch is written off by itself and the loss figure shows in the report
- [ ] A prepared batch that was used up before its shelf life ends → it is not written off again

### 4.4 Stock counts & opening stock — Non-tech · Must · 1.0 h
- [ ] As manager, submit a count of "TEST Milk" a little different from the system figure (small gap, under ₹500) → it shows the variance and is accepted or queued by the outlet's rule
- [ ] Submit a count with a large gap (₹500 or more, or more than 5%) → it waits for approval
- [ ] As the same person, try to approve your own count → refused ("a different person must approve")
- [ ] As owner, approve it → stock moves to the counted figure and one adjustment line per item is saved, with the approver's name
- [ ] Approve the same count a second time → refused
- [ ] Make a sale between submitting and approving the count → the approver sees a "stock moved meanwhile" warning but can still approve
- [ ] As kitchen, try to submit a count → refused (no right)
- [ ] Import an opening-stock file (CSV) for a new outlet → the check screen lists every row first; commit loads the stock
- [ ] Import the same opening-stock file again → no duplicate stock is added
- [ ] Import an opening-stock file worth ₹5,00,000 or more as manager → needs the owner's approval before it goes in

### 4.5 Transfers between outlets — Non-tech · Should · 1.0 h
- [ ] As manager, send 2 litres of milk from Main Outlet to Cloud Outlet → Main Outlet stock drops; Cloud Outlet's rises when received
- [ ] With both outlets under the same GSTIN → a delivery challan is produced and can be printed or downloaded
- [ ] With outlets under different GSTINs → a branch-transfer invoice is needed and cannot be skipped; it carries GST
- [ ] Try to send more than is on hand → refused
- [ ] Receive less than was sent → the difference shows as short; nothing disappears quietly
- [ ] Cancel a transfer before it is sent → no stock moves
- [ ] Open the transfer history at both outlets → each outlet sees the same transfer and its document number
- [ ] As cashier, try to start a transfer → refused
- [ ] Look at the stock history of both outlets → one out-line and one in-line, with the same transfer reference

### 4.6 Suppliers, purchase orders & bills — Non-tech · Must · 1.0 h
- [ ] As manager, add a supplier "TEST Dairy" with phone and GSTIN → listed and can be picked on a purchase order
- [ ] Raise a purchase order for 20 litres of milk below the approval limit → it goes straight to "approved" and can be sent
- [ ] Raise one above the owner-set limit → it waits for the owner. As the manager who raised it, try to approve it → refused ("not your own")
- [ ] As owner, approve it → it can now be received. Owner raising their own PO and approving it is also refused
- [ ] Receive the goods against the PO (full) → stock goes up; the lot's batch number, expiry and supplier are recorded
- [ ] Receive part of the order and mark one item rejected → only the accepted part is added; the PO stays open for the rest
- [ ] Receive goods in a different unit (cartons for litres) → stock shows the converted amount
- [ ] Return 2 litres to the supplier → stock drops; a debit note is made and the amount owed to the supplier falls
- [ ] Record the supplier's bill → the amount owed to that supplier rises by the bill total
- [ ] Pay part of the bill by bank or cash → the dues drop; a second payment clears it
- [ ] Open the supplier's dues and ageing → bills are in the right age bucket (0-30, 31-60 days and so on)
- [ ] As kitchen, receive a delivery → works. Try to approve a PO or pay a bill → refused

### 4.7 Stock dashboard & reports — Non-tech · Should · 0.5 h
- [ ] Open the stock dashboard after the earlier tests → stock, usage, wastage, expiring lots and low or out-of-stock items match the history
- [ ] Item below its re-order level → it appears under "low stock"; at zero it shows "out of stock"
- [ ] "Expected vs actual" after a count → matches the variance posted
- [ ] Receive milk at two prices from two suppliers → the price trend shows both with dates
- [ ] Open the FSSAI report for the outlet and the month → each received lot shows supplier, their FSSAI number, batch and dates
- [ ] Open the dashboard at Cloud Outlet → it shows only Cloud Outlet's stock, not Main Outlet's
- [ ] As cashier, try to open the stock dashboard → refused


---

---

## 5. Staff Access & Management

**What it covers:** signing in safely, inviting and assigning staff, what each role can and cannot do, attendance and rosters, payroll and the performance leaderboard.
**Who tests:** Non-tech (owner, manager, each role) · Tech for security probing
**Outlets:** Both

Rule for this group: each role is tested by signing in as that person (Rohan owner, Meera manager, Priya cashier, Wasim waiter, Farhan kitchen). Create new people and roles with names starting `TEST`.

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 5.1 Sign-in & account security | Non-tech + Tech | Must | 1.0 |
| 5.2 Invite & assign staff | Non-tech | Must | 1.0 |
| 5.3 Roles & permissions | Non-tech + Tech | Must | 1.5 |
| 5.4 Attendance, rosters, swaps & leave | Non-tech | Should | 1.0 |
| 5.5 Payroll | Non-tech | Should | 1.0 |
| 5.6 Staff performance leaderboard | Non-tech | Could | 0.5 |

### 5.1 Sign-in & account security — Non-tech + Tech · Must · 1.0 h
- [ ] Sign in with phone and a one-time code as manager → code arrives, works once and gets you in
- [ ] Sign in with email and password as manager → works
- [ ] Sign in as the owner → after the first step a second code is asked for; the owner cannot skip it
- [ ] Type a wrong code, then the right one → works. Use the same code twice, or after 5 minutes → refused
- [ ] Type 5 wrong passwords in a row → the account is locked for a while with a message that does not say whether the account exists; the right password is still refused during the wait
- [ ] Ask for a code more than 5 times in 15 minutes → refused with a "try later" message
- [ ] Open "My devices" → each signed-in device is listed. Sign one out → it stops working at its next action
- [ ] Use "sign out everywhere" → every device is signed out, including the one you are on if you choose it
- [ ] As owner, change bank details, edit a role or export the customer list → a fresh code is asked first. Within about 10 minutes of confirming, the next sensitive action does not ask again
- [ ] [Tech] Sign out and press Back or open a saved link → no data shown; the data is not in the network replies either
- [ ] [Tech] Type a till PIN into the dashboard sign-in → does not work; a PIN only unlocks a till
- [ ] [Tech] Try the sign-in and code steps 10 times from a script or tool → limited, and the limit does not lock out other people

### 5.2 Invite & assign staff — Non-tech · Must · 1.0 h
- [ ] As manager, invite a new person by phone as waiter at Main Outlet → they receive the invite and can accept it with a code
- [ ] Invite another by email → same
- [ ] Resend an invite → a new link works; the old one stops working. Cancel an invite → it can no longer be accepted
- [ ] Wait past 7 days (or ask the tech lead to age the invite) → expired invites are refused with a clear message
- [ ] Upload or paste a list of several invites at once → each row is reported on its own (some sent, some refused with a reason)
- [ ] Invite someone to both outlets with different roles at each (cashier at Main Outlet, waiter at Cloud Outlet) → after accepting, they see each outlet with the right role
- [ ] Move a staff member from Main Outlet to Cloud Outlet → they lose the old outlet and get the new one; their history stays
- [ ] Set who a person reports to → later leave and swap requests go to that person
- [ ] Deactivate a signed-in waiter → they are refused at their next action on dashboard, POS, waiter app and till. Reactivate them → access comes back with the same role
- [ ] Set a POS PIN for a cashier → it unlocks the till; a second person with the same PIN is refused
- [ ] Enter 5 wrong PINs on the till → that person is locked out; a manager's PIN clears it on the spot

### 5.3 Roles & permissions — Non-tech + Tech · Must · 1.5 h
- [ ] As Meera (manager), edit the menu and price, change a floor table, record a card payment with a slip number → all work
- [ ] As Priya (cashier), take an order and take cash and UPI QR payment → works. Try to change a menu price, view staff or open payroll → refused with a clear message
- [ ] As Wasim (waiter), take an order, accept a guest round at his own tables, mark a dish sold out → works. Try to give a discount, void a bill or take a card payment → refused
- [ ] As Farhan (kitchen), see tickets and mark one ready, mark a dish sold out, receive a delivery → works. Try to take payment or see sales reports → refused
- [ ] As owner, open payroll, bank details and the plan → works. As manager, open the same pages → refused or hidden
- [ ] As manager, approve a stock count or a large purchase order → refused (only the owner can)
- [ ] Create a role "TEST Outlet Manager" with only some rights, give it to a test person → they can do exactly that and nothing else
- [ ] As that person, edit a role to add a right they do not hold → refused ("you cannot give what you do not have")
- [ ] As that person, try to invite someone as Owner, or edit the built-in Owner or Manager role → refused
- [ ] Change a role's rights while a person with it is signed in → the dashboard applies it at their next action; the till and waiter app within a few minutes
- [ ] [Tech] As cashier, paste the web address of an owner-only dashboard page → blocked with a message; no data flashes and none is in the network replies
- [ ] [Tech] As staff of Main Outlet only, change an ID in the address to open Cloud Outlet records, then records of a different restaurant → nothing found; no hint that it exists, in lists, search or exports

### 5.4 Attendance, rosters, swaps & leave — Non-tech · Should · 1.0 h
- [ ] As waiter, clock in at the start of a shift and clock out at the end → both punches are saved with times; hours show on "My shifts"
- [ ] Try to clock in twice without clocking out → refused
- [ ] Clock in from outside the outlet's area (if a location limit is set) → refused with a message
- [ ] As manager, build a weekly roster with a shift for Wasim → it shows on his "My shifts"
- [ ] Add a second shift for Wasim that overlaps the first, even at the other outlet → refused naming the clash. Back-to-back shifts (one ends as the next starts) are allowed
- [ ] Add so many shifts that his week goes past the weekly hours limit → refused
- [ ] Wasim asks Arjun to swap a shift → the request goes to Wasim's reports-to person, not to Arjun. Approve it → the shifts switch; decline another → they stay
- [ ] Wasim applies for leave → it goes to his reports-to person; approve it → shown on the roster. Applying for a day already on the roster or already on leave is refused
- [ ] Try to roster Wasim on a day of approved leave → refused
- [ ] As manager, correct a wrong punch with a reason → the corrected time is used for hours and the original stays on record
- [ ] Try to approve your own leave or swap → refused
- [ ] With no reports-to set, apply for leave → goes to the outlet's manager instead; with neither, a clear message says there is no approver

### 5.5 Payroll — Non-tech · Should · 1.0 h
- [ ] As owner, set a monthly pay rate for one person and an hourly rate for another, each with a start date → saved; a later start date does not change this month
- [ ] Change a rate from a future date → this month's run uses the old rate; next month's uses the new one
- [ ] Run payroll for a period with attendance, an overtime shift and tips → the run shows hours, overtime, tips and gross for each person; the hours match the attendance (including any correction)
- [ ] Check the PF, ESI and professional-tax lines → shown as "indicative" and the export says so
- [ ] Re-run the draft after correcting a punch → the numbers update
- [ ] Finalise the run → it is locked; trying to edit, recalculate or delete it is refused
- [ ] Need a change after finalising → a new run is made; the old one stays as it was
- [ ] Export the finalised run → a file downloads with the same totals; exporting a draft is refused
- [ ] As manager, try to run, finalise or export payroll → refused (owner only)

### 5.6 Staff performance leaderboard — Non-tech · Could · 0.5 h
- [ ] After Orders A, B and C by Wasim and G by Arjun, open the leaderboard for today → each waiter shows the right count and value of orders they took
- [ ] Move a table from Wasim to Arjun mid-service, then take another order → earlier orders stay with Wasim; later ones go to Arjun
- [ ] Choose a date range with no orders → empty list with a clear message, not an error
- [ ] As cashier or waiter, open the leaderboard → refused (manager and owner only)
- [ ] Compare the leaderboard at Main Outlet and Cloud Outlet → each shows only its own outlet's staff and sales


---

---

## 6. Reservations (Admin)

**What it covers:** Staff taking and managing bookings, the waitlist, pre-orders and deposits, and the rules that decide when a table is held or released.
**Who tests:** Non-tech (manager, cashier, waiter) · one Tech check for two people booking at once
**Outlets:** Both (seating a party goes through the till at a Till outlet and straight to the cloud at a Cloud outlet)

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 6.1 Bookings: slots, capacity and lifecycle | Non-tech + Tech | Must | 1.0 |
| 6.2 Waitlist | Non-tech | Must | 1.0 |
| 6.3 Pre-orders and deposits | Non-tech | Must | 1.0 |
| 6.4 Booking page setup, floor board and no-show release | Non-tech | Should | 1.0 |

### 6.1 Bookings: slots, capacity and lifecycle — Non-tech + Tech · Must · 1.0 h
- [ ] Turn Reservations on for the outlet, keep 30-minute slots and party size 1 to 12, then open Reservations → Availability → times are offered in 30-minute steps, only while the outlet is open
- [ ] As the cashier, book a table for 4 tomorrow at 8:00 pm with a name and phone → the booking shows Confirmed, once, with the right date, time, party size, name and phone
- [ ] Tap Create twice very quickly on a second booking → one booking is made, not two
- [ ] Keep booking the 8:00 pm slot until it is full, then try one more → the extra one is refused as "slot full", and Availability shows the slot full (never more people than the slot allows)
- [ ] Try a party of 0 and a party of 13, then lower the largest party to 6 and try 8 → each is stopped with a clear message and nothing is booked
- [ ] Set a minimum lead time of 2 hours and try a slot that starts in 1 hour, then try a slot that already started and a date past the furthest allowed → each is refused with a clear message
- [ ] Reschedule a booking to another time and to a bigger party → the old slot gets its seats back and the new slot loses them; a full target slot refuses the move
- [ ] Cancel a booking with a reason → the seats come back and the slot can be booked again; a booking that is already completed cannot be cancelled
- [ ] On the day, check in a Confirmed booking and pick a free table → status becomes Seated and the table shows occupied (Till outlet: the till opens the table); checking in again or picking a table in use is refused
- [ ] Mark a party that never came as a no-show → the seats are released and the table is free at once; a party that is already seated cannot be marked no-show
- [ ] After the seated party has paid (Order A, ₹785), mark the booking Completed → status Completed and the seats are released; a booking that was never seated cannot be completed
- [ ] [Tech] Two people book the last seats of one slot at the same moment from two devices → exactly one booking succeeds and the other is told the slot is full

### 6.2 Waitlist — Non-tech · Must · 1.0 h
- [ ] Turn the waitlist on, then add a party of 3 with a name and phone while the floor is full → the party joins at position 1 with an estimated wait in minutes
- [ ] Add two more parties → they take positions 2 and 3 in the order added, with no repeated or missing number
- [ ] Close the waitlist and open it again after a few minutes → each party still shows the wait it was first quoted (it does not change by itself)
- [ ] Tap Notify on the first party when a table is ready → status becomes "Table ready, notified" and the guest gets one message (if a phone was given)
- [ ] Tap Notify twice quickly → the guest gets one message, not two
- [ ] Seat the notified party → they leave the queue and the table opens for them (Till outlet: through the till); the parties behind move up
- [ ] Try to seat a party on a table that is in use → refused with a clear message and the party stays in the queue
- [ ] Remove a party that walked away → they leave the queue, the ones behind move up one place and no gap is left
- [ ] Switch the filter to show seated and removed parties too → the history lists them with the right status
- [ ] Turn the waitlist off → adding a party is not possible and the screen says the waitlist is off

### 6.3 Pre-orders and deposits — Non-tech · Must · 1.0 h
- [ ] Turn pre-orders on with "send to kitchen when seated", then attach 1 Butter Chicken and 2 Butter Naan to a booking → the pre-order shows as held and nothing appears on any kitchen screen or printer
- [ ] Check the party in at a table → the pre-order goes to the kitchen once, on that table, at the menu prices; checking in again does not send it a second time
- [ ] Change the release to "30 minutes before the slot" on a booking that is 35 minutes away → nothing is sent yet, and at the 30-minute mark the kitchen gets it once
- [ ] Try to add or change a pre-order after the cut-off before the slot → refused with a clear message
- [ ] Cancel a booking that has a pre-order, and mark another as no-show → the pre-order is cancelled with the booking and the kitchen never receives it
- [ ] (Deposits switched on for the restaurant by the SoBoss team) Record a ₹500 deposit on a booking → deposit shows Held; recording a second deposit on the same booking is refused
- [ ] The party is seated and eats Order A (₹785), then use "adjust against bill" → the ₹500 counts as one payment, ₹285 is left to pay, the deposit shows Adjusted and cannot be used again
- [ ] Try to adjust a ₹500 deposit against Order K (₹139) → refused because the deposit is bigger than the bill; the extra must be refunded as a refund
- [ ] Policy "full refund" and the booking is cancelled more than 24 hours ahead → full ₹500 refunded and the deposit shows Refunded; inside 24 hours the refund is refused
- [ ] Policy "partial" and the booking is cancelled inside the cut-off → ₹250 (half) is refunded and the deposit shows Refunded
- [ ] Policy "forfeit": try to refund → refused; after marking the party a no-show, the manager forfeits the deposit → status Forfeited with who and when (the no-show alone does not forfeit it)
- [ ] With deposits switched off for the restaurant → no deposit option is shown on bookings

### 6.4 Booking page setup, floor board and no-show release — Non-tech · Should · 1.0 h
- [ ] In Settings, switch on the online booking page for the outlet and open its link → the page shows the outlet's name and its available times
- [ ] Switch the online booking page off and open the same link → "not found", no booking is possible
- [ ] Set "cancel unconfirmed bookings after 1 hour" and the reminder times 24 hours and 2 hours → both are saved and show again after a refresh
- [ ] Create a booking that holds table 3 for 8:00 pm → on Tables & Floor the board shows table 3 as Reserved from 30 minutes before 8:00 pm
- [ ] The party is 14 minutes late → table 3 still shows Reserved; at 15 minutes past, the table shows free again
- [ ] Mark the late party as no-show before the 15 minutes are up → the table frees at once
- [ ] (Till outlet) Seat a walk-in party at a table that is Reserved → the booking is flagged "table taken" and the host is warned; nothing is moved by itself
- [ ] Seat the booked party at a different free table than the one set aside → check-in works and the first table is released
- [ ] Sign in as the waiter, the cashier and the kitchen → waiter and cashier can open Reservations; the kitchen login cannot

Not in this release: guests paying a deposit or a pre-order prepayment on the online booking page (an outlet that needs a deposit refuses online bookings).

---

## 7. Guest Ordering & Online Booking (the guest's own phone)

**What it covers:** A guest scanning a table QR, ordering and paying from their phone, takeaway pay-first, booking a table online, leaving feedback, and keeping all of it safe.
**Who tests:** Non-tech (a tester on their own phone with a waiter and a cashier helping) + Tech (security, phones and browsers, restaurant website)
**Outlets:** Both (table PIN is for Till outlets only; the waiter's QR works at both)

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 7.1 Scan and join a table | Non-tech | Must | 1.0 |
| 7.2 Order from the phone | Non-tech | Must | 1.0 |
| 7.3 Live status, call a waiter, view the bill | Non-tech | Must | 1.0 |
| 7.4 Pay from the phone with a tip | Non-tech + Tech | Should | 1.0 |
| 7.5 Takeaway pay-first | Non-tech + Tech | Must | 1.0 |
| 7.6 Online table booking as a guest | Non-tech | Should | 1.0 |
| 7.7 Feedback form after the bill | Non-tech | Should | 1.0 |
| 7.8 Ordering inside the restaurant's own website | Tech | Could | 1.5 |
| 7.9 Phones and browsers | Tech | Should | 1.5 |
| 7.10 Guest ordering security | Tech | Must | 1.5 |

### 7.1 Scan and join a table — Non-tech · Must · 1.0 h
- [ ] Scan table 3's QR with your phone camera, with no waiter near → the menu opens in about 2 seconds with the outlet's name and "table 3"; no app to install, no sign-in
- [ ] Put 1 Masala Chai in the cart and try to place the order before any waiter has paired you → you cannot; you are told to ask your server; nothing reaches the outlet
- [ ] Tap "Ready to order" → the waiter is told, and you are asked to scan the waiter's code; an order is never placed by itself
- [ ] The waiter shows the pairing code and you scan it from the page's scanner → you are connected to table 3 and the screen names your server
- [ ] (Till outlet) Type a wrong table PIN, then the right one the waiter reads out; (Cloud outlet) look for a PIN box → Till outlet: the wrong PIN is refused with the tries left and the right one connects you; Cloud outlet: no PIN is offered, only the waiter's QR works
- [ ] (Till outlet, on a spare table) Type 5 wrong PINs → PIN entry for that table locks for 10 minutes with a countdown; the waiter's QR still works
- [ ] (When the outlet asks guests to sign in) Enter your phone number and the code you receive, once with a wrong code first → the code arrives within about a minute, the wrong one is refused, the right one lets you in
- [ ] Refresh the page, then close the browser and scan table 3's QR again → you are still connected and your orders are still there; the waiter is not needed again
- [ ] Scan table 4's QR while paired at table 3 → you see the menu but none of table 3's orders, and you cannot order on table 4
- [ ] Open table 3's link in a private window → you see the menu only and are not connected to any table
- [ ] A second guest scans table 3, tries to order, then joins with "Invite your table" or the waiter's code → first they can only browse, then they join the same table and see the same orders and total
- [ ] After the waiter takes payment and the table closes, try to order again → refused; a new visit needs the waiter to pair you again

### 7.2 Order from the phone — Non-tech · Must · 1.0 h
- [ ] Browse every category, use search and the vegetarian filter → all dishes load at Main Hall prices, veg dishes carry the veg mark, search finds part of a name and photos show where they were added
- [ ] On Masala Dosa add Cheese, set the quantity to 2 and add the note "less spicy" → price shows ₹150 + ₹40 each, ₹380 for 2, and the note is kept
- [ ] On Paneer Butter Masala tap Add without choosing a spice level → it stops you and shows what is required; with a choice made it adds
- [ ] Edit a line, change a quantity, remove a dish, then clear the cart → the total is right each time, removing offers Undo and clearing asks you to confirm
- [ ] Ask the waiter to mark Rasmalai sold out, then bring it back → it shows sold out and cannot be added; when it is back you can add it again
- [ ] Place round 1 of order G (2 Masala Dosa, 2 Filter Coffee) → you see it was sent to your server and is waiting; nothing shows on a kitchen screen or printer yet
- [ ] The waiter accepts it → within a few seconds your screen shows it accepted and the kitchen gets the ticket once
- [ ] Place a 1 Gulab Jamun order and tap Place order twice very quickly → one order is sent, not two
- [ ] The waiter rejects that order with a reason → your screen shows it was not accepted, with the waiter's reason, and it is not counted in your total
- [ ] Place round 2 (1 Rasmalai) without scanning anything again → it waits, then shows accepted after the waiter accepts; My orders lists both rounds with a running total of ₹590 of dishes
- [ ] Place an order and leave it for more than 90 seconds with nobody accepting → it shows "Order waiting" and the branch manager is alerted; the alert repeats about every minute until someone accepts, then stops
- [ ] (Cloud outlet) Close the Beverage Bar kitchen screen for 3 minutes, order 1 Sweet Lassi and ask the waiter to accept → the round stays waiting and is never shown accepted while the station is closed; once the screen is back and it is accepted it shows accepted once

### 7.3 Live status, call a waiter, view the bill — Non-tech · Must · 1.0 h
- [ ] Place a round and let the waiter and kitchen move it along → your page follows waiting, accepted, being cooked and ready within a few seconds, with no refresh
- [ ] Tap Call server → it shows sent, then "On their way" when the waiter picks it up, and the waiter's phone alerts
- [ ] Tap Ask for water, then Ready to order → each shows as sent; asking for the same thing again says you already asked
- [ ] Tap Call server and let nobody answer for 60 seconds → the manager on shift is alerted
- [ ] Switch off one request type (for example Ask for water) in Settings → that button disappears from the guest's phone
- [ ] Tap Ask for the bill → the waiter is told to prepare it and the table shows the bill is being settled
- [ ] The waiter prepares the bill for order G → you see every line, the 10% service charge, GST, round off and "To pay ₹681", the same as the waiter's screen
- [ ] The waiter takes ₹300 cash first → your bill shows ₹300 paid and ₹381 still to pay
- [ ] With guests paying from phones switched off, look for a way to pay → there is no Pay button and you are told your server will take payment at the table
- [ ] Lock your phone for 5 minutes, then come back → the page still works and the orders and totals are right

### 7.4 Pay from the phone with a tip — Non-tech + Tech · Should · 1.0 h
- [ ] With "guests pay from their phones" switched off, open the bill → no Pay button; you are told your server will take payment
- [ ] The tech lead switches it on (payment provider in test mode, tip suggestions 5%, 10%, 15%), then tap Pay on order G → the bill is made by itself at ₹681 with service charge and GST shown, and the table goes to settling
- [ ] Pick a 10% tip, then pay with the test UPI → the tip shows as its own line, the bill total itself stays ₹681, and the receipt lists the tip separately
- [ ] Pay the full amount with no tip → the bill settles, the table closes, the waiter and cashier are told, and you see Paid
- [ ] Two guests each pay half → two payments on one bill, and the table closes only after the second
- [ ] Close the browser straight after paying → the bill is still settled once the payment confirms
- [ ] Start paying and abandon it → the bill stays open and unpaid, and the waiter can still take cash
- [ ] Use a payment that fails in the test provider, then try again → you are told it failed, nothing is settled and you are never charged twice
- [ ] Look at the payment choices on the phone → only online methods (UPI, card) are offered; cash, gift card and store credit are not
- [ ] (Till outlet) Tap Pay while the till is running the table → Pay is not available and the guest is told staff will take payment
- [ ] [Tech] Two guests pay the full amount at the same moment → the bill settles once; the second payment is listed in Orders & Billing → Day end as an extra payment, and "Refund extra" refunds exactly that amount only when the manager taps it
- [ ] [Tech] Cut the outlet's internet and tap Pay → the guest cannot pay and is told staff will take payment

### 7.5 Takeaway pay-first — Non-tech + Tech · Must · 1.0 h
- [ ] Open the takeaway link and add order T1 (1 Chicken Biryani, 1 Sweet Lassi) → no waiter is needed and the total is ₹483, with ₹10 packaging and no service charge
- [ ] Add order T2 (1 Masala Dosa with Cheese, 1 Filter Coffee) → total ₹284
- [ ] Pay T1 with the test payment → you see Paid and a collection number, and the counter and kitchen get the order only after the payment went through
- [ ] Start another takeaway and cancel the payment half way → you are told it did not go through; no order reaches the kitchen or appears in Orders; you are not charged
- [ ] Start a takeaway, get to the payment screen and walk away → after the waiting time the checkout closes by itself and no order is ever created
- [ ] Close the browser right after paying but before the confirmation page → the order still reaches the kitchen and is cooked
- [ ] Pay with a slow bank (test provider delay) → the page says the payment is being confirmed, with no retry button that could charge twice; it ends as paid (order fires) or failed (nothing ordered)
- [ ] Give a phone number and have the kitchen mark the order ready → one "ready" message arrives
- [ ] A dish goes sold out after the guest paid → the manager refunds that dish back to the guest's payment method and the refund shows as initiated, then processed
- [ ] Pay for the office order T3 (4 Chicken Biryani, 2 Veg Biryani, 6 Gulab Jamun) → total ₹2,783 and the order reaches the kitchen once
- [ ] [Tech] Decline the payment in the test provider → no order exists; the day's order count, reports and kitchen history show no trace of a cancelled order
- [ ] [Tech] Replay the payment confirmation twice from the provider's tool → one order only, one payment only

### 7.6 Online table booking as a guest — Non-tech · Should · 1.0 h
- [ ] Open the booking link, choose tomorrow and 4 people → times are offered in 30-minute steps, only while the outlet is open
- [ ] Book 8:00 pm with your name and phone number → you are asked to verify the phone with a code; a wrong code is refused and the right one lets the booking go through
- [ ] After booking → you see "request sent, the restaurant will confirm" and Reservations shows the booking once as Pending, with the right date, time, party size, name and phone
- [ ] The manager taps Confirm → status becomes Confirmed and the guest gets one confirmation message with the right restaurant, date, time and party size
- [ ] Make 3 pending bookings from one phone and try a 4th → the 4th is refused (at most 3 unconfirmed per phone)
- [ ] Set "cancel unconfirmed bookings after 1 hour" and leave one pending → it is cancelled by itself after the hour and the seats come back
- [ ] Try a past date, 0 people, 13 people, a phone with letters and no name → each is stopped with a clear message and nothing is booked
- [ ] Tap Book twice very quickly → one booking is made, not two
- [ ] Try the slot that is already full → it is not offered or is refused clearly
- [ ] Enter a wrong verification code 5 times → the code is cancelled and a new one is needed
- [ ] Switch the online booking page off in Settings, then open the link → "not found"; with a deposit required at the outlet, an online booking is refused with a clear message

### 7.7 Feedback form after the bill — Non-tech · Should · 1.0 h
- [ ] In Customers → Feedback, turn feedback on, set the wait to 5 minutes, then pay order K (₹139) with a phone number → after about 5 minutes the guest gets the request (it is normally 2 hours)
- [ ] Open the feedback link on a phone with no account → you can give 1 to 5 stars, answer the outlet's questions, write a comment and rate the dishes you ordered
- [ ] Send 4 stars with a comment → you see a thank-you and the response shows in Customers → Feedback within a minute
- [ ] Open the same link again and send again → no second response is created
- [ ] Pay another bill for the same guest within a week → no second request is sent (at most one per guest per week)
- [ ] Scan the feedback QR printed on the receipt → it opens the feedback form for that bill
- [ ] Try to send without a star rating → you are asked to give a rating first
- [ ] Type a comment with `<b>bold</b>` and emoji → it shows as plain text in the dashboard
- [ ] Turn feedback off and pay a bill → no request is sent; an expired link shows a friendly message

### 7.8 Ordering inside the restaurant's own website — Tech · Could · 1.5 h
- [ ] [Tech] In Tables & Floor → Website, add a test website → it is listed as unverified, with the text record to publish
- [ ] [Tech] Open the ordering page inside that website before verifying → the browser refuses to show it
- [ ] [Tech] Publish the record and tap Verify → status becomes verified and the ordering page now shows inside the website like part of it
- [ ] [Tech] Scan the waiter's pairing QR from inside the website and place 1 Masala Chai → you are paired to the table and the round reaches the waiter as usual
- [ ] [Tech] Refresh the website → you are still connected to your table with your order
- [ ] [Tech] Open the same ordering page inside a website that is not on the outlet's list → it does not show
- [ ] [Tech] Open any dashboard page inside any website → it never shows (the dashboard cannot be framed)
- [ ] [Tech] Use the embed from another outlet of the same restaurant → it shows only for the outlet whose address it carries
- [ ] [Tech] Add a sixth website to one outlet → refused (limit is 5); remove one → ordering stops showing on that site
- [ ] [Tech] Scan the table sticker (not the website) at an outlet that has a verified website → the scan opens ordering inside the website

### 7.9 Phones and browsers — Tech · Should · 1.5 h
- [ ] [Tech] Run order G on an Android phone (Chrome) and an iPhone (Safari) → menu, add-ons, cart, My orders and call a waiter all work and nothing is cut off
- [ ] [Tech] Repeat on one old or cheap phone with the smallest screen you have → buttons are tappable, prices and the total are never hidden
- [ ] [Tech] Set the phone's text to its largest size → the menu, cart and bill stay readable and usable
- [ ] [Tech] Throttle the network to slow 3G and place a round → the menu loads, no action shows a spinner for more than about 5 seconds, and the round goes once
- [ ] [Tech] Switch between Wi-Fi and mobile data while placing an order → the order goes once or you get a clear offline banner, never twice
- [ ] [Tech] Turn on airplane mode in the middle of an order, then turn it off → the cart is kept, an offline message shows, and nothing is lost or doubled
- [ ] [Tech] Scan the table QR with the phone camera and with a QR app on both Android and iPhone → both open the right table
- [ ] [Tech] Open the table link inside WhatsApp's and Instagram's built-in browsers → ordering still works
- [ ] [Tech] Rotate the phone and switch to dark mode → the page stays usable and readable
- [ ] [Tech] Scan a creased or small printed QR from arm's length → it still opens the right table (or the table's number is also printed for the waiter to help)

### 7.10 Guest ordering security — Tech · Must · 1.5 h
- [ ] [Tech] Scan a table QR with no waiter, then repeat an order request from developer tools → refused; no order can be placed without a waiter's pairing
- [ ] [Tech] Use a pairing QR after its screen was closed for 3 minutes, use the previous refreshed QR within about 15 seconds, then after tapping Rotate → the old one is refused as expired, accepted within the short grace, and refused at once after Rotate
- [ ] [Tech] Pair the same phone twice, then pair phones until the table's device limit → the same phone counts once; the next phone over the limit is refused, and the waiter can unpair one to make room
- [ ] [Tech] Send a photo of the pairing QR to a phone elsewhere and use it within 2 minutes → it can pair, but the waiter's app shows the extra device at once and Unpair removes it
- [ ] [Tech] The waiter opens table 3, the guest scans table 4's sticker and pairs with table 3's code, then edits the page address to another table's code → orders go to table 3 only; another table's code shows its menu and never its orders, bill or guests
- [ ] [Tech] After the bill is made, a new phone tries to pair; after the bill is paid, a paired phone tries to order and reloads → the new phone is refused while paired phones may still add a dish; after payment the paired phone is refused and a new party sees none of the old orders
- [ ] [Tech] The waiter unpairs one device with a reason → that phone can no longer order and the others on the table still can
- [ ] [Tech] (Till outlet) Try wrong PINs, 5 wrong in 10 minutes, 3 lockouts, a new PIN, and more than 5 tries in a minute → PIN locks for 10 minutes and alerts the waiter and manager, turns off after 3 lockouts until a new PIN is issued, the old PIN is refused after "New PIN", and extra tries per minute are refused
- [ ] [Tech] Look for the table PIN and tokens in page addresses, the till's floor screen, logs and dashboard screenshots; check the "Invite your table" link → the PIN appears only on the waiter's pairing screen, and links hold only random codes (no phone, name or guessable table number)
- [ ] [Tech] Place 10 orders in 10 seconds from one phone, and send an order with 50 lines and a 2,000-character note containing `<b>` and emoji → too-fast orders are slowed or refused and nothing fires before the waiter accepts; the note is refused clearly or shown as plain text on the till, kitchen screens and paper
- [ ] [Tech] Cut the outlet's internet while a guest is paired, then restore it → the guest is told ordering is not available and nothing is taken; after the internet is back the same guest orders without pairing again (and a pairing revoked during the outage stays revoked)
- [ ] [Tech] (Cloud outlet) A second waiter tries to accept another waiter's table's guest round, and a waiter who is not clocked in tries to show a pairing code → both are refused; the table's own waiter (or someone allowed to accept any table) can; a manager can show a code

Not in this release: loyalty points shown to the guest, Google reviews, Swiggy and Zomato orders.

---

## 8. Nodes & Devices

**What it covers:** The till PC and its lock, printers, selling without internet, takeover between tills, sync problems and alerts, and the Cloud outlet's Kitchen screens and cloud printer.
**Who tests:** Tech
**Outlets:** 8.1 to 8.5 Till outlet only · 8.6 Cloud outlet only

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 8.1 Till install, pairing and lock | Tech | Must | 1.5 |
| 8.2 Printers & print routing | Tech | Must | 1.5 |
| 8.3 Internet down at the Till outlet | Tech | Must | 1.5 |
| 8.4 Till takeover and hand-back | Tech | Should | 1.5 |
| 8.5 Sync conflicts & device alerts | Tech | Should | 1.5 |
| 8.6 Cloud outlet devices | Tech | Must | 1.5 |

### 8.1 Till install, pairing and lock — Tech · Must · 1.5 h
- [ ] [Tech] Install the till app on a fresh PC and start the setup wizard → a manager signs in (with authenticator code where set) and picks the outlet; the Cloud outlet is not offered
- [ ] [Tech] Finish the wizard with "takes payments" and a bill printer → the till shows online in Node & Devices within a minute with its counter name
- [ ] [Tech] Run the wizard on a second PC to replace the first till while the first is running → refused; after shutting the first down and waiting until it shows offline, the replacement works, keeps the name and history, and the old PC can no longer sell
- [ ] [Tech] Unlock with a wrong PIN once → refused with a clear message; the right PIN opens the till as that person
- [ ] [Tech] Enter a wrong PIN five times for one person → that person is locked out with a countdown; another person's PIN still works
- [ ] [Tech] Leave the till untouched for 5 minutes → it locks; unlocking returns to the same screen with nothing lost; change "lock after" to 60 seconds in the dashboard and the till follows, then set it back
- [ ] [Tech] Lock the till manually and unlock as a cashier, then as a manager → each sees only what their role allows; locking signs the back-office window out
- [ ] [Tech] Open device settings as a cashier → cannot change anything; reset or un-pair asks for a manager PIN and a clear confirmation
- [ ] [Tech] Restart the PC → the till starts by itself on the lock screen with open tables and unpaid bills intact
- [ ] [Tech] Kill the till app in the middle of settling a bill → afterwards the bill is fully paid or not paid, never half, and no bill number is used twice
- [ ] [Tech] Remove a staff member's till PIN in the dashboard → it is refused on the till within a few minutes and the old PIN does not work

### 8.2 Printers & print routing — Tech · Must · 1.5 h
- [ ] [Tech] Add a network printer and a USB printer, set 80 mm and 58 mm paper and send a test print → both print; nothing is cut off on either width
- [ ] [Tech] Print the bill for order A before payment, then the receipt after payment → bill has restaurant name, GSTIN, items, ₹785 total and no invoice number; receipt adds the invoice number, payment method, cash given and change
- [ ] [Tech] Send order A to the kitchen → Butter Naan prints at Tandoor, Butter Chicken and Jeera Rice at Main Kitchen, drinks at the Beverage Bar; a second round prints only the new dishes
- [ ] [Tech] Reprint a bill and a kitchen ticket → same numbers and amounts, marked as a copy
- [ ] [Tech] Switch the kitchen printer off and send a ticket → the till says the slip did not print, the order still goes through, and after switching it on the ticket prints once
- [ ] [Tech] Keep a printer off for over a minute or over 10 tickets waiting → a "printer down" banner shows on the till (even with no internet) and clears when fixed
- [ ] [Tech] Set a backup printer for a station and switch the main printer off → after three tries the ticket prints on the backup headed "REROUTED" with the station name, and not again on the main one
- [ ] [Tech] Send a station's ticket when that station has no printer of its own → it falls back to the till's printer
- [ ] [Tech] Run out of paper, open the cover and pull the network cable during printing → clear warnings, no crash, and it recovers when fixed
- [ ] [Tech] Restart the till app with tickets waiting → they print once, none lost, none twice
- [ ] [Tech] Print 20 tickets fast, a bill with "₹" and a Hindi dish name, and a 40-line bill → all complete in order, characters readable, totals at the end
- [ ] [Tech] Open the print queue → jobs show as queued, sent, done or failed; clear a stuck job

### 8.3 Internet down at the Till outlet — Tech · Must · 1.5 h
- [ ] [Tech] Cut the outlet's internet but keep the Wi-Fi → the till and waiter app keep taking orders, kitchen tickets and the display work as before, and the till says it is offline and sales stay on it until it reconnects
- [ ] [Tech] Settle order A in cash and order B by card with a slip number (as manager) while offline → both settle with bill numbers continuing from the last online bill, none repeating
- [ ] [Tech] Open the payment screen offline → the UPI QR is greyed out with "Needs internet"; cash, card and hand-marked UPI still work
- [ ] [Tech] A guest tries to order from their phone while offline → within about 5 seconds they are told the waiter will take the order; no order appears later
- [ ] [Tech] A waiter already signed in keeps working; a fresh sign-in is refused saying it needs the internet
- [ ] [Tech] Clock a waiter in and out, record a ₹150 pay out and a cash credit note offline → all are taken; after reconnecting each appears once in the dashboard
- [ ] [Tech] Restart the till while offline → every open table, unpaid bill and unsent sale is back
- [ ] [Tech] Change a dish's price in the dashboard while the outlet is offline → the till keeps the old price until reconnect; bills already made keep their price
- [ ] [Tech] Bring the internet back → the till says all sales are sent; bill counts, numbers and totals by payment method match the dashboard exactly, no duplicates
- [ ] [Tech] Stay offline for an hour selling 30 or more bills, then reconnect → the whole backlog arrives, no number repeats, nothing missing or doubled
- [ ] [Tech] Kill the till app while it is sending the backlog and restart it → it carries on, no bill or payment arrives twice
- [ ] [Tech] Use up the till's block of bill numbers on a test build → the till keeps billing with the fallback number form (16 characters or fewer) and never repeats a number

### 8.4 Till takeover and hand-back — Tech · Should · 1.5 h
- [ ] [Tech] With two tills at the outlet, open Node & Devices → one shows Leader and the other Follower, both online, both showing the same tables
- [ ] [Tech] Switch the lead till off → within about 90 seconds it shows offline with an alert, the second till does not take over by itself, and sales can still be made on the second till's own counter
- [ ] [Tech] A manager promotes the second till (a forced switch) → it becomes the only Leader, open tables and their orders come back, and the old leader is demoted
- [ ] [Tech] Promote while the old leader is still running → exactly one Leader remains within a heartbeat and a "taken by force" entry shows in Conflicts
- [ ] [Tech] Cut a bill but do not pay it, then fail over → the new till cuts the bill again from the restored orders, with no invoice number wasted or doubled
- [ ] [Tech] Promote with the internet cut → the till says "Promoted without Cloud, tables not restored" in plain words
- [ ] [Tech] Switch the old till back on → it returns as Follower, not Leader, and no bill appears twice
- [ ] [Tech] (Cloud runs the tables) Cut the internet at the outlet → the till takes over no sooner than about 25 seconds and usually within 40; under 25 seconds is a fail; the phones switch to it by themselves
- [ ] [Tech] (Cloud runs the tables) Try a table change during the change-over, and from a phone on mobile data → refused with "switching between Cloud and the till", nothing written
- [ ] [Tech] (Cloud runs the tables) Settle a table carried over from the cloud during the outage → the waiter app asks to review its rounds with a reason first, then the bill settles once
- [ ] [Tech] (Cloud runs the tables) Restore the internet → the till hands back only after at least 60 seconds of steady internet and once everything is sent; every bill appears once and totals are exact to the paisa
- [ ] [Tech] (Cloud runs the tables) Create a hand-back blocker, such as a money conflict → plain words say what to do, and it clears only by resolving it in Conflicts

### 8.5 Sync conflicts & device alerts — Tech · Should · 1.5 h
- [ ] [Tech] Make two tills change the same bill or table → a conflict shows in Node & Devices in plain words; resolve it with a note and its alert clears
- [ ] [Tech] Send a sale the cloud will refuse → it is listed in Conflicts, never silently dropped
- [ ] [Tech] Make a till bill disagree with the cloud's arithmetic → a "money conflict" is listed and the day cannot close until it is sorted
- [ ] [Tech] Switch a printer off for over a minute → a banner on the till and a notification in the dashboard; one alert, not a new one every few seconds
- [ ] [Tech] Switch the till off or cut its internet for over 90 seconds → a "till offline" alert in the dashboard that clears when it returns
- [ ] [Tech] Leave a kitchen ticket unsent for over 2 minutes → a banner says a kitchen ticket was not sent
- [ ] [Tech] Hold sync back (more than 500 events or 10 minutes behind) → a "sync behind" alert, cleared when it catches up
- [ ] [Tech] Use up most of a block of invoice numbers (80%) → a "numbers running low" alert and the next block is ready before the till runs out
- [ ] [Tech] Fix each problem above → each alert clears by itself, and the till's banners keep working with no internet
- [ ] [Tech] Try to edit a till-made order or bill from the dashboard → refused, the till owns it; the dashboard can only view it
- [ ] [Tech] After each outage, compare the till's bills with the dashboard's → counts, numbers, payment types, who took each payment and totals are equal; Conflicts is empty or each entry is explained

### 8.6 Cloud outlet devices — Tech · Must · 1.5 h
- [ ] [Tech] Open a Kitchen screen for Main Kitchen, Tandoor and Beverage Bar and sell a takeaway with one dish from each → one ticket on each station's screen within about 5 seconds, once
- [ ] [Tech] Close the Tandoor screen and sell Butter Naan at once, then after 3 minutes → straight away it may still go; after 3 minutes it is refused before payment naming Tandoor, with no bill, order or payment made
- [ ] [Tech] Send a table round from POS, from the waiter app and by accepting a guest round with the Tandoor screen closed → each is refused naming the station; the draft and the waiting guest round are kept
- [ ] [Tech] Open two screens for one station and close one → orders still go; reopen the closed one and they go through as soon as it checks in
- [ ] [Tech] Look at a station that has never had a screen or printer → Node & Devices lists it as having no destination and orders for it are refused from the start
- [ ] [Tech] Register a Star cloud printer → its set-up details are shown once, and it reads "never polled" until it first asks for work, then shows the last time it polled
- [ ] [Tech] Route Beverage Bar tickets to the cloud printer → a ticket prints within seconds, once; with every Beverage Bar screen closed, orders still go
- [ ] [Tech] Switch the cloud printer off for 3 minutes with no screen open → Beverage Bar orders are refused naming the station; switching it on prints the waiting tickets once and orders go again
- [ ] [Tech] Look for a cloud printer for bills → not offered; a paid sale shows "This outlet has no receipt printer. The receipt is digital."
- [ ] [Tech] Cut the laptop's internet at the browser POS → the screen is covered by "No internet", nothing can be ordered or paid, and it lifts by itself on return
- [ ] [Tech] Cut the outlet's internet and use only the laptop on a phone hotspot → POS works; orders for stations whose screens are still on the outlet Wi-Fi are refused after about 2 minutes, and go again once those screens move to the hotspot
- [ ] [Tech] Let a Kitchen screen lose its connection for 1 minute → it shows a lost-connection notice with Retry and catches up on return with no ticket missing or doubled; longer than about 90 seconds stops orders for its station

---

## 9. Integrations & Payments

**What it covers:** Razorpay payments and refunds, sign-in and notification messages, provider key setup, the Tally export, and gift cards and store credit.
**Who tests:** Tech (payments, messages, keys, balances) with Non-tech helpers (cashier, owner, accountant)
**Outlets:** Both (the UPI QR is on the till at a Till outlet and in the browser POS at a Cloud outlet)

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 9.1 Razorpay: UPI, refunds and missed confirmations | Non-tech + Tech | Must | 1.5 |
| 9.2 Messages and alerts | Non-tech + Tech | Must | 1.0 |
| 9.3 Provider setup and key rotation | Non-tech + Tech | Should | 1.0 |
| 9.4 Tally export | Non-tech + Tech | Should | 1.0 |
| 9.5 Gift cards and store credit | Tech | Could | 1.0 |

### 9.1 Razorpay: UPI, refunds and missed confirmations — Non-tech + Tech · Must · 1.5 h
- [ ] With Razorpay in test mode, choose UPI on Order A at the till (Till outlet) and in POS (Cloud outlet) → a QR appears for exactly ₹785 with a 5-minute countdown
- [ ] Pay the test QR → the bill is marked paid by UPI by itself within a few seconds, without anyone pressing "mark paid", with one payment only
- [ ] Let a QR run out without paying → it says "This QR has expired", the bill is still unpaid, "New QR" gives a fresh one and the old one can no longer be paid
- [ ] [Tech] Pay a QR after it expired, and separately pay a QR then settle the bill another way → the money is listed in Orders & Billing → Day end as UPI money that reached no bill, for a manager to refund; it is never attached to a bill by guess
- [ ] [Tech] Pay the same bill twice from two phones → the bill stays settled once; the extra shows with "Refund extra" for exactly the extra amount and is never refunded automatically
- [ ] Split Order C three ways and show the QR for one share → the QR is for ₹362
- [ ] [Tech] In POS, drop the connection the moment the QR shows paid, then reconnect → POS checks and shows the payment once and never offers to charge again before checking; one payment in Orders
- [ ] [Tech] Block Razorpay's payment notification from reaching the system, then pay a QR → within a few minutes the system asks Razorpay itself and marks the bill paid (a missed confirmation is picked up)
- [ ] Issue a credit note on a bill paid by the till's UPI QR and refund it to UPI → the till says refund initiated, the bill shows initiated then processed, and the test payment is refunded once
- [ ] As manager, open a bill paid through Razorpay and use Refund with a reason, then try a second refund that takes the total over the payment → the reason is required, the first refund works and the second is refused or capped
- [ ] [Tech] Refund while Razorpay cannot be reached → the refund waits and is sent later, is never shown processed until Razorpay says so and is never sent twice
- [ ] [Tech] Take a payment by payment link and by card terminal (only if set up for the outlet) → each confirms itself automatically, and a bill paid by the bank's own card machine offers no online refund

### 9.2 Messages and alerts — Non-tech + Tech · Must · 1.0 h
- [ ] Ask for a staff sign-in code to a phone that really receives SMS → it arrives within a minute, works once, expires after about 5 minutes and 5 wrong tries cancel it
- [ ] Ask for codes again and again for one number → after a few, further requests are refused for a while with a clear message
- [ ] [Tech] Make SMS fail (or leave it unset) with WhatsApp set up → the same code arrives on WhatsApp, and there are never two different live codes
- [ ] Invite a new staff member by email and by SMS → the message arrives with a working link; the link works once and for 7 days, and sending again replaces the old link
- [ ] Ask for a guest sign-in code on the ordering page → same rules as the staff code
- [ ] Make a booking with a phone number and look at the confirmation and the reminders (if switched on) → each arrives once with the right restaurant, date, time and party size
- [ ] Mark a takeaway ready when the customer gave a phone number → one "ready" message arrives
- [ ] Have a guest place a round and tap Call server while the waiter app is in the background → the waiter's phone alerts within seconds and tapping the alert opens that table
- [ ] Have the kitchen mark an order ready → the waiter's phone alerts that the order is ready
- [ ] Read every message sent → correct spelling, the restaurant's real name, no placeholder text and no internal codes
- [ ] [Tech] Search the logs and the audit trail after sending codes → no one-time code, no full phone number and no message text appears

### 9.3 Provider setup and key rotation — Non-tech + Tech · Should · 1.0 h
- [ ] As the owner, open Integrations → each service (payments, messages, email) shows whether it is connected at this outlet and whether Razorpay is in test or live mode
- [ ] Connect the outlet's Razorpay test keys → saved; the page afterwards shows only a masked key and never the full key or secret
- [ ] Sign in as the manager and try to open or change Integrations → refused (only the owner can connect providers)
- [ ] [Tech] Check the page, its network responses and the audit trail after saving keys → no full key or secret appears anywhere
- [ ] Enter a wrong key and save → it is refused or flagged with a clear message and does not go live
- [ ] Disable Razorpay for the outlet → no UPI QR is offered, cash still works and the till does not fail; enable it again and the QR returns
- [ ] [Tech] Rotate the key → the new key works at once, the old key still works for 24 hours, then is revoked by itself
- [ ] Connect the SMS and the email providers and send a test sign-in code and a test email → both arrive
- [ ] Connect keys at the first outlet only → the second outlet is unaffected and still shows its own state
- [ ] [Tech] Look at the audit trail after the changes → it shows who changed which provider and when, without the key

### 9.4 Tally export — Non-tech + Tech · Should · 1.0 h
- [ ] As the owner, open Reports → Exports and request a Tally file for last month → it is queued, becomes ready, and downloads
- [ ] Open the file → it holds sales, credit notes, purchases, expenses and a payroll total (not per person)
- [ ] Add up the debits and credits in the file → they are equal
- [ ] Import the file into a test company in Tally → it imports without errors and the sales total matches the Sales summary for the same month
- [ ] Look at a gift card sale and a credit note in the file (T1's Sweet Lassi credit note is ₹115.50) → gift card money is shown as money owed to the guest, not as sales, and the credit note is a reversal
- [ ] Ask for a month whose end is before its start → refused with a clear message
- [ ] [Tech] Make the test books unbalanced for one month and ask for that month → no file is made and the message says the books do not balance
- [ ] Tap Export twice quickly for the same month → one file, not two
- [ ] Sign in as a manager without the export right → the Tally option is not offered
- [ ] [Tech] Look at the file's list entry and its date → it shows when it will be removed (30 days) and opens only for signed-in people with the right

### 9.5 Gift cards and store credit — Tech · Could · 1.0 h
- [ ] [Tech] Sell a ₹500 gift card → a code is made, the balance reads ₹500, and the sale is booked as money owed, not as sales
- [ ] [Tech] Check the balance of that card → ₹500
- [ ] [Tech] Pay Order K (₹139) with the gift card (tender switched on for the test outlet) → ₹361 is left on the card and the bill settles by gift card
- [ ] [Tech] Try to redeem more than the balance, and the same card at a second outlet at the same moment → refused when there is not enough, and the same money cannot be held twice
- [ ] [Tech] Start redeeming and abandon it → the held amount is released after 15 minutes and the full balance is available again
- [ ] [Tech] Refund a bill that was paid by gift card → the money goes back to the card, never out as cash
- [ ] [Tech] Let a card pass its expiry date (move the card's date) → within the hour it shows Expired, cannot be used, and the leftover is booked as income and shown in the reports
- [ ] [Tech] Add ₹200 store credit to a guest and use it on a bill → the balance reads ₹200, then reduces by what was used, and it cannot be paid out as cash

Not in this release: guests or restaurants paying SoBoss subscription in the app, GST e-invoice submission, pay-later (khata), AI credit top-up.

---

## 10. Customers, Offers & Feedback (admin side)

**What it covers:** The guest directory and privacy tools, offers and how they apply at the bill, and feedback settings and insights.
**Who tests:** Non-tech (owner, manager, cashier) with a few Tech checks
**Outlets:** Both

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 10.1 Guest directory and consent | Non-tech | Must | 1.0 |
| 10.2 Guest data export and erasure | Non-tech + Tech | Must | 1.0 |
| 10.3 Offers, booklets and applying an offer | Non-tech + Tech | Should | 1.0 |
| 10.4 Feedback settings, insights and guest segments | Non-tech | Should | 1.0 |

### 10.1 Guest directory and consent — Non-tech · Must · 1.0 h
- [ ] Open Customers → Guests and search by full phone, by last digits and by name → the right guest is found each time
- [ ] At the counter (POS), add a guest with a new phone number and name → the profile is created and attached to the order
- [ ] Add the same phone number again at the counter with a different name → the same guest is returned, the name is not changed and no duplicate is made
- [ ] Enter the same number as +91 98xxxxxxxx, 98xxxxxxxx and with spaces → all three find the one guest
- [ ] Enter a phone number with letters or too short → refused with a clear message
- [ ] Edit a guest's name, email and tags as manager and as cashier → saved; the waiter login cannot open the directory
- [ ] Open a guest → it shows visits, total spend, last visit and their past bookings
- [ ] Add a guest with marketing consent ticked, then change it and change it back → the consent history lists each change with date and where it was recorded; earlier entries are never overwritten
- [ ] Merge two profiles of the same guest (survivor and duplicate) → one profile remains with the combined visits and spend, the duplicate is gone and the consent history is kept
- [ ] Export the directory as CSV → the file lists every guest; an erased guest appears as Erased with zero spend
- [ ] Look up a guest at the second outlet of the same restaurant → the same guest is found

### 10.2 Guest data export and erasure — Non-tech + Tech · Must · 1.0 h
- [ ] As the owner, open a guest and choose Export → you are asked for extra verification; a wrong code is refused; with the right code the file has profile, visits, consent history and feedback
- [ ] Sign in as the manager and open the same guest → export and erase are not offered, and trying the action is refused
- [ ] Erase a guest who has a past bill (use the guest on Order A) and cancel at the verification step → nothing is erased
- [ ] Erase that guest and complete the verification → the name becomes "Deleted Customer", phone and email are gone and the guest shows as Erased
- [ ] Open the earlier bill, the Day end and the GST report for that day → the bill, its number and amounts are unchanged and the tax figures are the same as before erasing
- [ ] Look at the erased guest in the directory, in a segment and in the CSV export → shown as Erased with zero spend and cannot be edited
- [ ] Try to erase the same guest again → refused as already erased
- [ ] Add a guest with the same phone number again → a fresh profile with no old history is made
- [ ] [Tech] Fetch the erasure proof for that guest and read the audit trail → the proof shows the erasure was done, with who and when, without the phone number
- [ ] [Tech] Double-click Erase → one erasure only

### 10.3 Offers, booklets and applying an offer — Non-tech + Tech · Should · 1.0 h
- [ ] Switch offers on for the outlet, then create "TEST 10% off" with a minimum bill of ₹1,000, valid this week, code TEST10 → saved and listed as running
- [ ] Create a flat ₹100 off, a buy-one-get-one, a combo and a free-item offer, each with its own condition (items, time window, outlet) → all are listed with the right type and dates
- [ ] Set one offer to 1 use per guest and 2 uses in total, and use it three times → the third use is refused with a message that the cap is reached
- [ ] (Where the Apply offer button is on the bill) Apply TEST10 to Order E (₹1,420 before discount) with a manager as approver → discount ₹142 comes off first and To pay becomes ₹1,476
- [ ] Apply TEST10 to Order A (₹680) → refused because the bill is under the minimum
- [ ] Apply a second offer to a bill that already has one → refused (one offer per bill)
- [ ] Try an expired offer, one outside its time window and one for another outlet → each is refused with its own clear reason
- [ ] Try a flat offer bigger than the bill, and apply an offer to a bill that is already paid → both refused
- [ ] Create a booklet of two offers and make an offer QR for one → both are listed, and scanning the QR shows that offer
- [ ] Revoke the offer QR and scan it again → it no longer works
- [ ] Look at the discounted bill and the Day end → the discount shows as an offer line with the offer's name and the approver, and in the Voids, cancels and offers views
- [ ] [Tech] (Till outlet) Cut the internet and try an offer that has a per-guest cap → the offer is simply not offered; it is never applied without being checked

### 10.4 Feedback settings, insights and guest segments — Non-tech · Should · 1.0 h
- [ ] In Customers → Feedback, turn feedback on and set how long after the bill to ask, the channel and the questions → saved and still there after a refresh
- [ ] Add one custom question → it shows on the guest's form
- [ ] Enter 5 test responses with 5, 4, 4, 2 and 1 stars (some with dish ratings) → the CSAT score and the star counts match what you entered
- [ ] Rate one dish high and one low in several responses → the best and worst dishes list them in the right order
- [ ] Open the comments list → every comment is there in full with its date, and text with `<b>` shows as plain text
- [ ] Sign in as a cashier, then as a custom role that has Reports but no money right → the cashier cannot see Feedback; the custom role sees CSAT and dish ranking but no offer cost
- [ ] Create a segment "visited 3 or more times", another "spent over ₹5,000" and another "not visited in 60 days" → each member list matches the guests who meet the rule
- [ ] Give a guest a third visit and refresh the segment → they join the "3 or more visits" segment
- [ ] Create a segment that nobody fits → it shows 0 members without an error

Not in this release: loyalty points earning and redeeming, the "bonus points" offer type, campaigns actually sending messages, referral rewards.

---

## 11. Reports & Audit

**What it covers:** The report library, the live dashboard, exports, and the audit trail, all by role.
**Who tests:** Non-tech (owner, manager, custom roles) with a few Tech checks
**Outlets:** Both

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 11.1 Report library, date ranges and role access | Non-tech | Must | 1.0 |
| 11.2 Live dashboard tiles | Non-tech + Tech | Should | 1.0 |
| 11.3 Exports | Non-tech + Tech | Should | 1.0 |
| 11.4 Audit trail and record history | Non-tech + Tech | Should | 1.0 |

### 11.1 Report library, date ranges and role access — Non-tech · Must · 1.0 h
- [ ] Take Orders A, B and C today (A cash, B UPI, C card with a slip number from the manager) and open Sales summary for Today → the figures reconcile to ₹785 + ₹433 + ₹1,086 = ₹2,304
- [ ] Open the GST tax summary for Today → GST for A, B and C is ₹109.74 in total, shown half as CGST and half as SGST
- [ ] Open the Payment-method breakdown → ₹785 under cash, ₹433 under UPI and ₹1,086 under card
- [ ] Try Today, Yesterday, last 7 days, last 30 days, month to date, quarter to date and a custom range → each shows the right dates, and a sale made after midnight but before 5 am counts in the earlier business day
- [ ] Switch on "compare with the previous period" and "compare with last year" → changes are shown, and a period with no earlier data shows blank, not a wrong number
- [ ] View the same report for the Till outlet, the Cloud outlet and both together → the two outlets differ and add up to the combined figure
- [ ] Void a dish, cancel a dish after it is cooked and issue the credit note for T1's Sweet Lassi (₹115.50) → each appears in Voids, cancels and credit notes with its amount
- [ ] Open Peak hours, Top-selling items, Day-part revenue and Reservations and waitlist → each opens and matches what was done earlier (the reservations counts match bookings, no-shows and waitlist from group 6)
- [ ] Sign in as a custom role with Reports but no right to money → Peak hours and Reservations open; Sales, Payments, Margin and Day-part show no rupee figures or are refused
- [ ] Sign in as a cashier, a waiter and a kitchen user → none of them can open Reports
- [ ] Sign in as a manager who can see sales but not payroll → Payroll cost is not available; the owner sees it
- [ ] Save a report setup and pin it to the dashboard → reopening it shows the same dates and filters

### 11.2 Live dashboard tiles — Non-tech + Tech · Should · 1.0 h
- [ ] Open the dashboard → tiles show today's sales, payment mix, day-part revenue and peak hours for the outlet
- [ ] Settle order K (₹139) with the dashboard open → the sales tile goes up within about 10 seconds without a refresh
- [ ] Settle one bill in cash and one by UPI → the payment mix tile moves to match
- [ ] Void that bill or issue a credit note → the sales tile goes down by the right amount
- [ ] Pin a report as a tile, move it, then reload → the tile stays where you put it; unpin it and it is gone
- [ ] Sign in as a role with no right to money → money tiles are absent, not shown as zero
- [ ] Switch outlet → the tiles show that outlet only
- [ ] [Tech] Block the live connection (websocket) while the dashboard is open → it falls back to refreshing every 10 seconds and shows the same numbers
- [ ] [Tech] (Till outlet) Sell with the internet off, then restore it → after the till syncs, the tiles and reports catch up to the right totals

### 11.3 Exports — Non-tech + Tech · Should · 1.0 h
- [ ] Open a report and tap Export as Excel → "Export queued", then the file is ready and the same figures as the screen are in it
- [ ] Export the same report as PDF → the report name, dates and the report's notes (limitations) are printed on it
- [ ] Export as CSV and open it in a spreadsheet → amounts are in rupees (not paise)
- [ ] Export a Tally file for a month → it is made and listed (see 9.4 for the checks on its content)
- [ ] Tap Export twice quickly → one file, not two
- [ ] Export with a custom date range and a comparison → the file matches the screen for the same filters
- [ ] Export as a role that may export but has no right to money → the file holds only what that person can see, with no money
- [ ] Sign in as a role without the export right → no Export button is shown
- [ ] Export a 30-day range → it finishes without an error
- [ ] [Tech] Open a download link in a private window while signed out → refused; only a signed-in person with the right can open it
- [ ] [Tech] Move the date forward past 30 days → the file is gone and the entry shows it expired

### 11.4 Audit trail and record history — Non-tech + Tech · Should · 1.0 h
- [ ] As a manager, change a dish price, void a bill, edit a role and change a setting → each appears in Audit → Audit trail with who did it, what, which record and when
- [ ] Filter by person, by action, by record type and by date → results match each filter; as owner, with no outlet chosen, you see every outlet
- [ ] Open a bill's history → the whole story is there in order: created, discounted, paid, voided, each with who
- [ ] Open the history of a dish and of a guest → changes to each are listed
- [ ] Sign in as a cashier and as a waiter → neither can open the audit trail
- [ ] Look for any way to edit or delete an entry → none exists
- [ ] Read entries for a staff invite, a key change and a sign-in → no password, key or one-time code appears
- [ ] Have SoBoss support open a session and erase a guest → both appear in the trail
- [ ] [Tech] Ask the tech team to check a day's entries for tampering → the check passes; change one stored row in a test copy and it fails
- [ ] [Tech] On test data older than 24 months, run the monthly archive → old entries move to the archive and can still be found, none are deleted

---

## 12. Outlet Setup & Onboarding

**What it covers:** the business profile and outlets, bank details, opening hours, the invoice layout, and bringing in customers and gift-card balances.
**Who tests:** Non-tech (owner, manager) · Tech for printing checks
**Outlets:** Both (printing differs by outlet type)

Rule for this group: create new outlets and imports with names starting `TEST`; the standard outlets are only read, never changed.

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 12.1 Business profile, outlets & bank details | Non-tech | Must | 1.0 |
| 12.2 Opening hours, day parts & day rollover | Non-tech | Must | 1.0 |
| 12.3 Invoice template & printing | Non-tech + Tech | Must | 1.0 |
| 12.4 Data imports | Non-tech | Should | 1.0 |

### 12.1 Business profile, outlets & bank details — Non-tech · Must · 1.0 h
- [ ] As owner, open the business profile → name, legal details, brands and restaurant type are shown; edit one and save, and a fresh code is asked first
- [ ] Add a brand "TEST Brand" → listed; an outlet can be placed under it
- [ ] As owner, add an outlet "TEST Outlet" with address, time zone, a valid 15-character GSTIN and an FSSAI number → saved; it appears in the outlet switcher
- [ ] Give it an invoice code of 3 letters or digits (e.g. T01) → saved. Try a 2-letter code, lower-case symbols, or a code already used by another outlet → refused
- [ ] Enter a GSTIN that is too short or too long → refused with a clear message
- [ ] Make the first bill at "TEST Outlet" and then try to change its invoice code → refused (locked after the first bill). Before the first bill it can still be changed
- [ ] As manager, edit the address of an existing outlet → allowed. Try to add an outlet or brand, edit the business's legal details or open bank details → refused (owner only)
- [ ] As owner, open bank details → the account number is hidden except the last digits. Change them → a fresh code is needed first; the old details stay until the change is confirmed
- [ ] Check the audit trail → profile, outlet and bank changes show with who and when
- [ ] Open the plan and subscription page as owner → plan and any amount due are shown; as manager it is refused

### 12.2 Opening hours, day parts & day rollover — Non-tech · Must · 1.0 h
- [ ] As manager, set weekly hours (e.g. 11:00 to 23:00, closed Monday) → saved; the guest menu and booking page follow them
- [ ] Try to order from a guest phone while the outlet is closed → refused with the opening hours shown
- [ ] Add a holiday closure for one date → that date shows closed; the next day is normal
- [ ] Add a special one-day opening time → that date uses it; the normal day does not change
- [ ] Add day parts (Lunch 11:00-15:00, Dinner 15:00-23:00) that exactly cover the opening hours → saved
- [ ] Add day parts that leave a gap, or overlap, or stick out past closing → refused naming the uncovered or overlapping time
- [ ] Change the opening hours so the day parts no longer fit → refused until the day parts are cleared and set again
- [ ] A late-night outlet open 18:00 to 02:00 with a 22:00-02:00 day part → accepted (a day part can pass midnight)
- [ ] Sell something at 01:30 → it counts in the previous business day; sell something after 5 am → it counts in the new day
- [ ] The hours change shows on the till within a minute or two; a day part used by a time-of-day menu switches the menu at the right time (links to 3.2)

### 12.3 Invoice template & printing — Non-tech + Tech · Must · 1.0 h
- [ ] As manager, change the bill header (turn the logo and address on or off) → the next printed or PDF bill follows it
- [ ] Write a footer message (e.g. "Thank you, visit again") → it shows at the bottom of a printed bill and a reprint
- [ ] Turn on the feedback QR and UPI QR → both QR codes print; scanning the feedback one opens the feedback form
- [ ] Try to turn off GSTIN, FSSAI, invoice number and tax split → they still print (they cannot be removed)
- [ ] Choose tax breakup "summary", then "per line" → Order A shows ₹37.40 GST in one block, then per line, both adding up to the same To pay ₹785
- [ ] Reprint Order A → same invoice number, and it is marked as a duplicate
- [ ] Take Order A on A4 or PDF → the layout fits the page; the tax figures match the receipt
- [ ] Change paper size (58 mm, 80 mm) → the print wraps and fits; no cut-off text
- [ ] (Till outlet) Print from the till printer → text and QR are readable
- [ ] (Cloud outlet) Download the bill as PDF or print via the cloud printer if one is set up → same layout and numbers
- [ ] [Tech] Check the invoice number prefix for the outlet → Cloud uses `C`, tills use `L`, `L2` to `L9`; the number runs on without gaps over 5 bills

### 12.4 Data imports — Non-tech · Should · 1.0 h
- [ ] As manager, upload a customer file with 3 good rows and 1 repeated phone → the check shows the repeated phone as an error and the others as OK; nothing is added yet
- [ ] Fix the repeat and commit → the 3 customers appear in the customer list, with their consent answers
- [ ] Import a file where one phone number already exists in the system → that guest is updated, not duplicated; the count of guests is unchanged
- [ ] Import the same customer file again → no duplicates; the app points to the earlier import
- [ ] As owner, import an opening gift-card balances file (3 cards, amounts in rupees) → the check lists each card with its balance; commit creates the cards at those balances
- [ ] Spend ₹100 from one imported gift card on a bill → the balance drops by ₹100 and the rest remain. Try an imported card with a negative balance in a file → the row is refused
- [ ] As manager, try to import gift-card balances → refused (owner only)
- [ ] Open the import list → every import shows its kind, who, when, row counts and status; "errors only" shows just the bad rows
- [ ] Cancel an import after the check but before commit → nothing is added and it shows cancelled; a committed import cannot be cancelled
- [ ] Upload a file with a missing column, extra blank rows or a wrong phone format → clear row-by-row messages; the good rows are not added while any row blocks the file (the file goes in as a whole or not at all)

*Not in this release: khata (pay-later) opening balances.*

---

## 13. Platform Console (SoBoss team, all Tech)

**What it covers:** The tools the SoBoss team uses to sign in safely, onboard restaurants, manage plans and billing, support customers and watch the fleet.
**Who tests:** Tech (SoBoss platform admin)
**Outlets:** Both (only fleet health shows the difference between Till and Cloud outlets)

| Subgroup | Team | Priority | Hours |
|---|---|---|---|
| 13.1 Operator sign-in | Tech | Must | 1.0 |
| 13.2 Onboard a restaurant and its lifecycle | Tech | Must | 1.5 |
| 13.3 Plans, feature flags, templates and tax presets | Tech | Should | 1.5 |
| 13.4 Subscription invoices, payments and suspension | Tech | Should | 1.5 |
| 13.5 Support access, fleet health, offboarding and AI controls | Tech | Should | 1.5 |

### 13.1 Operator sign-in — Tech · Must · 1.0 h
- [ ] [Tech] Sign in with email and password → you are asked for a one-time code, and the screen says where it went with the address masked
- [ ] [Tech] Enter a wrong code, then the right one, then try the same code again → wrong refused, right lets you in, a used code is refused; it expires after about 5 minutes and 5 wrong tries cancel it
- [ ] [Tech] Try a wrong password and an unknown email → the same message both times, with no hint which was wrong
- [ ] [Tech] Sign in as an operator with no phone number → the code comes by email and works
- [ ] [Tech] On a test server, let a code fail to deliver → the tech lead can read it from the server for 10 minutes; on a production server this never happens
- [ ] [Tech] Leave the console idle → a countdown warns, then you are signed out; a session ends after 8 hours
- [ ] [Tech] Try a restaurant owner's login on the console, and open the console from a network that is not allowed → both refused
- [ ] [Tech] Sign out, then press Back → the console does not reopen

### 13.2 Onboard a restaurant and its lifecycle — Tech · Must · 1.5 h
- [ ] [Tech] Create a tenant with the wizard: organisation `TEST Spice Garden`, a brand, an outlet, an owner, a role template, a settings template and a tax preset → one tenant is created and the owner is sent an invitation
- [ ] [Tech] Refresh or double-click on the wizard's last step → no duplicate tenant, outlet or owner
- [ ] [Tech] Enter a wrong PAN or GSTIN, a phone with letters, and an owner email that already exists → each is refused with a clear message
- [ ] [Tech] The new owner signs in to the dashboard → they must set up an authenticator app and then see only their own empty restaurant with first steps
- [ ] [Tech] Check the new tenant's roles, settings and taxes → they match the templates; GST 5% is two parts of 2.5%; Manager can mark payments by hand and Cashier and Waiter cannot; there are no cash drawer settings
- [ ] [Tech] Use the new outlet before any till is paired → it works as a Cloud outlet (POS in the browser, Kitchen screens); it becomes a Till outlet only when a till is paired
- [ ] [Tech] Look at the suggested invoice code → 3 characters taken from the outlet's name, unique in the organisation, and editable until the outlet's first bill
- [ ] [Tech] Search tenants by organisation name, legal name and PAN in any letter case → the right tenants are found, including ones past the first page
- [ ] [Tech] Open a tenant → outlets, plan, status and owner are right, and no customer names, bills or sales are shown
- [ ] [Tech] Suspend `TEST Spice Garden` with a reason, then reinstate it → while suspended its dashboard sign-in shows a clear "suspended" message (note what its till does); other tenants are unaffected; after reinstating, everything works with data intact
- [ ] [Tech] Move a tenant to deactivated and try to move it from trial or active to a state that is not allowed → deactivation works with a reason; only the platform can reactivate; invalid moves are refused; every move is in the history
- [ ] [Tech] Try to suspend without a reason → refused

### 13.3 Plans, feature flags, templates and tax presets — Tech · Should · 1.5 h
- [ ] [Tech] View the plans, create `TEST Plan` and edit it → saved; a new tenant on that plan gets its features
- [ ] [Tech] Upgrade a tenant's plan in the middle of a month, then downgrade it → the upgrade is charged pro rata at once; the downgrade starts at the next renewal
- [ ] [Tech] Switch one feature off for `TEST Spice Garden` → that tenant's apps hide or refuse it; other tenants are unaffected; switch it back
- [ ] [Tech] Switch the booking-deposits feature off for the tenant → the deposit option disappears from its bookings (see 6.3); on again, it returns
- [ ] [Tech] Create and publish a `TEST` settings template, then create a new tenant → the new tenant starts with it; existing tenants do not change
- [ ] [Tech] Create and edit a `TEST` role template → saved; a tenant created afterwards starts with those roles
- [ ] [Tech] Create a tax preset for GST 5% as 2.5% + 2.5%, then edit it → saved; new tenants use it and existing ones are unchanged
- [ ] [Tech] Look at every template → none brings back cash drawer settings
- [ ] [Tech] Look at platform config and everything you changed → config is readable with no secrets, and every change is recorded with your name and the time
- [ ] [Tech] Open the restaurant's dashboard as a normal user after a flag change → the screen follows the flag without a new deployment

### 13.4 Subscription invoices, payments and suspension — Tech · Should · 1.5 h
- [ ] [Tech] Open a tenant's invoices → each invoice shows number, period, amount and due date, and the owner sees the same list in their own dashboard
- [ ] [Tech] Record a part payment of a subscription invoice → the balance goes down and the invoice stays due
- [ ] [Tech] Record the rest → balance is zero, the next due date moves on, and a suspended tenant is reactivated once paid in full
- [ ] [Tech] Let an invoice go unpaid past its due date and advance the clock → reminders go to the billing contact on days 1, 3 and 6 of the 7-day grace, once each
- [ ] [Tech] Run the reminder job twice on the same day → no duplicate reminder is sent
- [ ] [Tech] Leave the invoice unpaid after the 7 days → the tenant is suspended by itself; 30 days later it is deactivated
- [ ] [Tech] Open the tenant's reminder history → every reminder, suspension and deactivation is listed with its date
- [ ] [Tech] End a trial → the first invoice is due on or after the trial end, never before it

### 13.5 Support access, fleet health, offboarding and AI controls — Tech · Should · 1.5 h
- [ ] [Tech] Start support access to a tenant → a reason and a fresh extra verification (done within the last 10 minutes) are required; the session lasts 2 hours; the owner is notified
- [ ] [Tech] Look at the tenant's own audit trail → it shows that SoBoss support looked, who and when
- [ ] [Tech] Revoke the support session early, and let another one run out → access stops at once when revoked, and after 2 hours when it runs out
- [ ] [Tech] Open fleet health → it shows which outlets are online, which tills are outdated, last seen times and which alerts are firing, and no secrets
- [ ] [Tech] Switch off a till (Till outlet) → after the freshness time it shows offline and one alert is raised for that issue, not many
- [ ] [Tech] Request an offboarding export for a test tenant → it completes with secure download links that expire, the owner is notified, and it holds guests, menu, suppliers and financials but no login codes or keys
- [ ] [Tech] Try to open an export link while signed out, or as a person without the right → refused
- [ ] [Tech] Open AI controls (no screen in the console; use the platform's AI settings) and pick a provider, set credit pricing and a usage limit → each saves and shows again; adjusting a tenant's credits changes its balance and is recorded
- [ ] [Tech] Use up a tenant's AI limit → the next AI request is refused with a clear message and usage matches what was used

Not in this release: restaurants paying their subscription inside the app, AI credit top-up by restaurants.

---

## Settings: change it, check the effect, change it back

**What it covers:** the restaurant settings an owner or manager changes or relies on in everyday use (31 Must, 15 Should), checked only as "change the setting, see the effect, change it back". General feature testing is in the other sections.
**Who tests:** Non-tech (manager, cashier) for most rows; Tech only where a printer or a device has to be checked (marked Tech).
**Outlets:** Both, unless a row says (Till outlet) or (Cloud outlet).

### How to run

1. **One setting at a time.** Change it in Dashboard, Settings (the screen groups them: Orders & service, Billing & tax, Payments & tips, Approvals & limits, Receipts & printing, Guest QR ordering, Kitchen, Reservations & floor, Stock, Staff & payroll). The name in the first column is the name on that screen. Note the old value before you change it.
2. **Check the effect at both outlets** (Main Outlet with the till, Cloud Outlet), on the screens the Check column names. Use the standard orders and totals in `TEST-RESTAURANT.md` (A to K, T1 to T3). If a figure differs, that is a bug.
3. **Change it back, and check that the old behaviour is back,** before the next setting is touched or anyone else continues. Never leave a changed setting overnight.
4. **Cloud Outlet and guest phones** see a change at once (reload the guest page). **The till picks the change up on its next refresh**: after saving, wait about a minute and reopen the screen. If the till still shows the old behaviour after a few minutes, write that down as a finding, not as a pass.
5. Settings that change money (service charge, GST, rounding, packaging) must give the **same figure at the till and at the cloud**.
6. Where two settings must both allow something (for example a payment method), change only the one named and leave the other as it was.
7. Cash drawer is off in this release, so cash float, shift, blind close and cash in/out settings are not tested (see the last section).

**Hours** (one person, both outlets, change-back included): Non-tech 10 min per setting, Tech 15 min per setting.

| | Settings | Non-tech | Tech | Hours |
|---|---|---|---|---|
| Must | 31 | 28 | 3 | 5.4 h (28 x 10 + 3 x 15 = 325 min) |
| Should | 15 | 12 | 3 | 2.8 h (12 x 10 + 3 x 15 = 165 min) |
| **Total** | 46 | 40 | 6 | **8.2 h** |

---

### 1. Ordering & POS (including approvals)

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-1 | Order types this outlet takes | Turn off "Counter and takeaway", keep dine-in | POS has no Takeaway or Counter order type; the counter QR on a guest phone says ordering is not available; dine-in tables, waiter app and table QR ordering are unaffected. Back on: all return | Non-tech | Must |
| S-2 | Minimum order value | ₹200 instead of none | Takeaway with 1 Masala Chai (₹60) is refused with a "below minimum order" message; Order T1 goes through; a table order is not affected | Non-tech | Must |
| S-3 | Largest bill discount without approval | 5% instead of no limit | Order E: 5% off needs no manager; 10% off (₹142) asks for a manager (PIN at the till; manager sign-in at Cloud Outlet) | Non-tech | Must |
| S-4 | Discounts above this amount need a manager | ₹100 instead of ₹500 (put S-3 back first) | Order E with ₹142 off asks for a manager; ₹50 off does not | Non-tech | Must |
| S-5 | Voids above this amount need a manager | ₹100 instead of ₹500 | Voiding the Order K bill (₹139) asks for a manager; voiding a takeaway of 1 Masala Chai (about ₹74) does not | Non-tech | Must |
| S-6 | Cancelling after the kitchen ticket needs a manager | Off instead of on | On Order A, a cashier cancels a dish already sent to the kitchen without a manager; the kitchen still gets the cancel. Back on: it asks for a manager | Non-tech | Must |
| S-7 | Largest item discount without approval | 5% instead of no limit | 5% off one dish needs no manager; 10% off one dish asks for a manager (till and browser POS) | Non-tech | Should |
| S-8 | Combine a table's orders into one bill | Off instead of on | (Till outlet) Orders B and K on Table 1, then "Cut bill": two separate bills. Back on: one bill. (Cloud outlet) note what you see; the till is where this setting is read | Non-tech | Should |

### 2. Tax, charges & rounding

Answers are worked from the standard price list: GST 5% on dishes, service charge and packaging.

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-9 | Service charge | 5% instead of 10% | Order A on a table: service charge ₹34.00, GST ₹35.70, round off +₹0.30, **To pay ₹750** (not ₹785). Takeaway T1 has none. Till bill, browser POS, waiter app and guest phone all agree | Non-tech | Must |
| S-10 | Service charge applies to | Dine-in and Takeaway (instead of dine-in only) | Order T1: service charge ₹45.00 appears, **To pay ₹530** (packaging ₹10, GST ₹25.25, round off -₹0.25). Table orders unchanged | Non-tech | Must |
| S-11 | Charge GST on the service charge | Off instead of on | Order A: service charge still ₹68.00 but GST only on the dishes (₹34.00), **To pay ₹782**, no round-off line | Non-tech | Must |
| S-12 | Menu prices include GST | On instead of off | Order A: the dishes total stays ₹680 with GST shown as included, not added on top, so To pay is lower than ₹785. Same figure at till and cloud. Back off: ₹785 | Non-tech | Must |
| S-13 | Packaging charge | ₹20 instead of ₹10 | Order T1: packaging ₹20.00, GST ₹23.50, round off +₹0.50, **To pay ₹494** (not ₹483). Order A unchanged | Non-tech | Must |
| S-14 | Round off the bill total | Off instead of on | Order A shows **₹785.40** and no round-off line; Order K shows ₹138.60. Back on: ₹785 and ₹139 | Non-tech | Must |
| S-15 | Round the total | "Always up" instead of nearest rupee | Order A **₹786** (+₹0.60); Order B **₹434** (+₹0.86). Back to nearest: ₹785 and ₹433 | Non-tech | Should |
| S-16 | GST composition scheme | On instead of off | Order A has no GST lines and is a bill of supply, not a tax invoice: dishes ₹680 + service charge ₹68 = **₹748**. Back off: ₹785 | Non-tech | Should |

### 3. Bills, receipts & printing

Printed output is checked on the till printer (Till outlet) and on the cloud printer if one is set up (Cloud outlet, Star CloudPRNT).

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-17 | Print the receipt automatically | Off instead of on | Pay Order K: nothing prints by itself; "Print bill" prints it on request. Back on: the receipt prints by itself after payment | Tech | Must |
| S-18 | Print the bill only once it is paid | On instead of off | Table order: "Cut bill" prints nothing; paying then prints the bill. Back off: the unpaid bill prints when it is cut | Tech | Must |
| S-19 | Receipt layout | Footer message "Thank you, visit again"; address hidden; kitchen ticket number shown | Printed bill (and the bill copy on screen) show the footer and the ticket number and no address; GSTIN, FSSAI and invoice number still print (they cannot be hidden). Back: old layout | Tech | Must |
| S-20 | Copies of each bill | 2 instead of 1 | (Till outlet) paying Order K prints two copies. Back to 1: one copy | Tech | Should |

### 4. Kitchen

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-21 | Warn about a ticket after | 2 minutes instead of 15 | Send Order A to the kitchen and wait. (Till outlet) the ticket on the kitchen display turns "Aging" after 2 minutes. (Cloud outlet) the ticket on the Kitchen screen turns amber, then late, by 2 minutes | Non-tech | Must |
| S-22 | Mark a ticket late after | 3 minutes instead of 20 | (Till outlet) the ticket turns "Late" (red, with a sound) at 3 minutes. (Cloud outlet) no change: its Kitchen screen has no separate late setting | Non-tech | Should |
| S-23 | Reprint the whole ticket on a change | On instead of off | Add a dish to an order whose ticket is already printed: the kitchen printer prints the whole order again (off: only the new dish) | Tech | Should |

### 5. Guest QR ordering

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-24 | Who can order from a table | First "Anyone at the table can order", then "Staff only" (instead of "A waiter pairs the table") | Anyone: a guest phone orders Order G round 1 with no waiter pairing. Staff only: the guest can read the menu but cannot place an order, and the waiter app still can. Back: a waiter must pair first | Non-tech | Must |
| S-25 | Waiter reviews guest orders | Off instead of on | Guest places Order G round 1: it goes straight to the kitchen with no "Order waiting" and no accept step. Back on: it waits on the waiter app until accepted | Non-tech | Must |
| S-26 | Guest request buttons | Remove "Bring water" | The guest phone no longer shows "Bring water"; "Call the waiter" still pings the waiter app. Remove all: no request buttons. Put them back | Non-tech | Must |
| S-27 | Guest sign-in | "Required before ordering" instead of "Optional" | The guest phone asks for a phone number and code before adding to the cart; with Optional the guest can skip | Non-tech | Must |
| S-28 | How guests prove they are seated | "Table PIN" instead of "Waiter shows a QR code" | (Till outlet) the guest enters the 4-digit table PIN instead of scanning the waiter's QR. (Cloud outlet) stays waiter QR only: confirm there is no PIN option | Non-tech | Should |

### 6. Tables

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-29 | Cleaning time | 1 minute instead of 5 | Pay Order A: Table shows "Cleaning" on the till floor, waiter app and dashboard for about 1 minute, then Free. Back to 5: it shows Cleaning for 5 minutes | Non-tech | Must |
| S-30 | Release a booked table after | 2 minutes instead of 15 | Book a table for a time a few minutes ahead and do not arrive: about 2 minutes after the booking time the table is freed and the booking is marked no-show. Back to 15 | Non-tech | Should |

### 7. Reservations

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-31 | Take reservations | Off instead of on | Dashboard Reservations will not create a new booking; the guest booking page says bookings are not being taken. Back on: both work | Non-tech | Must |
| S-32 | Booking slots every | 60 minutes instead of 30 | The guest booking page and the dashboard Availability list show hourly times only. Existing bookings are unaffected. Back to 30 | Non-tech | Must |
| S-33 | Largest party | 6 instead of 12 | Booking for 8 is refused with a clear message on the booking page and in the dashboard; booking for 6 works | Non-tech | Should |

### 8. Business hours & day

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-34 | Opening hours (one weekday) | Close 2 hours earlier than normal | The guest booking page shows the new hours and offers no slots after the new closing time; the dashboard Availability list agrees. Back: the old hours | Non-tech | Must |
| S-35 | Business day starts at | 11 pm instead of 5 am (do it mid-day, before any day end is taken) | Today's paid orders show under yesterday's date in Day end and in the reports; set back to 5 am: they show under today. Never take the day end while it is changed | Non-tech | Must |
| S-36 | Holiday or special closing | Mark tomorrow as closed | The booking page and Availability show no slots for tomorrow; other days are normal. Remove the closure: slots return | Non-tech | Should |

### 9. Payments & tips

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-37 | Payment buttons on the till | Remove Card (leave Cash and UPI) | The payment screen at the till and in the browser POS shows only Cash and UPI; Card cannot be recorded. Put Card back: it returns. (A method shows only if it is also on in "Payment methods offered"; leave that one alone) | Non-tech | Must |
| S-38 | Allow paying one bill several ways | Off instead of on | Order A: only one payment method can be used, with no "add another payment"; on: ₹400 cash plus the rest by UPI settles it | Non-tech | Must |
| S-39 | Ask for a tip | On instead of off | The payment screen at the till and POS, and the guest phone pay screen, suggest 5%, 10%, 15% tips; off: no tip step | Non-tech | Must |
| S-40 | Who gets the tip | "To the table's waiter" instead of "Into the shared tip pool" | A ₹50 tip on Order A shows under that waiter in the dashboard staff tips report and not in the pool. Back: it goes to the pool | Non-tech | Must |
| S-41 | Tip suggestions | 10, 15, 20 instead of 5, 10, 15 | The tip step shows 10%, 15%, 20% at the POS and on the guest phone | Non-tech | Should |

### 10. Inventory

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-42 | Use up stock when an order is confirmed | Off instead of on | Sell Order A and open the dashboard stock levels: its ingredients are not reduced. Back on: sell Order K and the stock drops by its recipe | Non-tech | Must |
| S-43 | Purchase orders above this need approval | ₹1,000 (it starts with no limit) | A purchase order of ₹2,000 cannot be approved by the person who made it, another person must; one of ₹500 needs no second person. Back: no limit | Non-tech | Should |

### 11. Staff & attendance

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-44 | Lock the till after | 30 seconds instead of 5 minutes | The till locks after 30 seconds without a tap and asks for the PIN; the browser POS signs you out after the same time. Back to 5 minutes | Non-tech | Must |
| S-45 | Most hours in a week | 20 hours instead of 48 | Rostering a third 8-hour shift for the same person in a week is refused with a message; two shifts work. Back to 48 | Non-tech | Should |

### 12. Messages & feedback

Restaurant SMS and WhatsApp, offers sending, loyalty and Google reviews are not in this release, so almost nothing in this area can be checked now.

| # | Setting (plain name) | Change it to | Check | Team | Priority |
|---|---|---|---|---|---|
| S-46 | How guests get receipts | Remove "Printed receipt" (leave the rest) | Pay Order K: nothing prints by itself, and the bill prints only when staff ask. Put it back: the receipt prints by itself again | Tech | Should |

---

## Not tested now

The rest of the settings that something does read, one line per area. They are less frequent or rare, or they depend on things not in this release.

- **Ordering & POS:** New orders start as · Allow holding orders · Guest details to ask for · Allow changes after the kitchen ticket prints (till only) · Time to void a paid bill.
- **Bills, receipts & printing:** When to print · Allow reprinting bills · Paper size · Second copy caption · Footer message by order type · Copies of each kitchen ticket · Cut the paper after each ticket · Tries before the backup printer · Printer alert thresholds (2).
- **Kitchen:** Kitchen screen layout (till) · Highlight add-ons and notes (till).
- **Guest QR ordering:** Let guests build a cart before pairing · When guests sign in · Time to accept a guest order · Repeat the alert every · Who is alerted · Time to answer a guest request · Guests pay from their phones (needs the online payment provider).
- **Tables:** none left.
- **Reservations:** Smallest party · Book at least / Book up to · Guests per time slot · Gap between bookings · Keep a waitlist · Send reminders (needs SMS or WhatsApp) · Cancel unconfirmed bookings after · Flag likely no-shows · Deposit (3 settings, need the payment provider) · Pre-orders (5 settings) · Online booking page switch.
- **Payments & tips:** Payment methods offered · Payment methods when the internet is down (Tech, offline) · UPI ID and payment QR on the bill (till print) · Tip pool shares · Online payment provider.
- **Inventory:** Low stock warning · Ask for a reason when recording waste · Count difference that needs approval (2) · Large opening stock needs approval.
- **Staff & attendance:** PIN length · Wrong PIN attempts before lockout · New staff clock in and out · Overtime starts after / Overtime pay rate · Shift swaps need a manager · PF, ESI and professional tax rates · Show chefs on the tip screen · Let devices find the till on the network.
- **Messages & feedback:** Ask for feedback, its questions and timing (sends by SMS or WhatsApp) · Quiet hours · Birthday offers · Offers · Website look, search listing and address.
- **Not in this release:** loyalty points (4 settings) and referral reward · khata · gift cards · Swiggy and Zomato orders · GST e-invoicing and e-way bill · Google review requests.
- **Cash drawer is off in this release (the settings screen hides these):** Open a drawer before billing · Opening float · Hide expected cash when closing · Several cashiers per drawer · Drawer difference that needs a manager · Reasons for cash in and out · Cash collected by waiters goes to · Open the drawer on cash payments.
- **Set by SoBoss, not by restaurants:** platform feature flags, AI limits, billing and trial days, till sync and timing settings.

## Not tested: nothing uses them yet

Checked in the backend and in the till (and the browser POS) code; the key is declared and shown on the settings screen, but nothing reads it, so changing it does nothing.

- **Ordering:** Allow open-price items · Allow changing the order type · Extra order fields · Ask for a phone number at the counter · Send to the kitchen on save (only mentioned in comments) · Ask for a reason when voiding (the till loads it, no screen or backend uses it) · How a manager approves.
- **Tax & receipts:** Round GST (per item or on total) · Show HSN codes on the bill · Receipt languages · Keep digital receipts for (days) · Record every reprint · Print a feedback QR on the receipt · Show loyalty points on the receipt · Print the e-invoice QR on the bill · This till has a cash drawer.
- **Kitchen:** Ready only when every station is done · Time to undo a bump.
- **Day:** Close the day automatically at.
- **Payments:** Card and UPI surcharge (only checked when saved, never applied to a bill) · Round cash payments · Allow part payment · Accept gift cards · Khata credit limit.
- **Messages:** Tell guests when takeaway is ready · Marketing needs the guest's consent · Which messages go where (only checked when saved) · Message wording (only checked when saved) · Sender name or number · Owner alerts on Telegram.
- **Offers & stock:** Reply to reviews automatically · Join loyalty on the first order · Ask for a Google review · Track batches and expiry dates.
- **Website:** Website address.

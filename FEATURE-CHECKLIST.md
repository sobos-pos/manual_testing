# SOBOS: Feature checklist

> Updated 18 Dec 2026 for the test server, built from the `test` branch (backend `f12cfdd`, frontend `a0f371ba`, 17 Dec). The first version (8 Dec, backend `main` `7c6a6a1`) is in this repo's history.
> Roles shown are the default roles each restaurant starts with. Owners can create custom roles and change any role's permissions.
> `[Owner]` = super admin · `[Manager]` = admin · `[Cashier]` · `[Waiter]` · `[Kitchen]` · `[All Staff]` · `[Guest]` = diner · `[Platform Admin]` = SOBOS support team
> **Locked** = shown in the apps with a lock and a reason; not in this release. **Off by default** = built, and switched on per restaurant by the SOBOS team in the console's Features page. The kit tests locked features only to see the lock (`KNOWN-LIMITS.md`).

## App summary

SOBOS is a restaurant management platform for single outlets and chains in India. Each outlet runs one of two ways, chosen when it is set up: **Local + Cloud**, with a till PC on the restaurant's network that keeps billing, kitchen tickets and printing going when the internet is down; or **Cloud only**, with no till: POS in a browser, Kitchen screens in the dashboard and digital receipts. Both run the counter and the dining floor: billing, kitchen tickets, QR table ordering and reservations. The back office covers menus, inventory and purchasing, staff rosters and payroll, guests, GST-ready reports and a full audit trail. A platform console lets the SOBOS team onboard restaurants, switch features, manage subscriptions and support customers.

## Major features

### Account and access
- [ ] **Phone or email sign-in** `[All Staff]` — Sign in with a one-time code sent to your phone, or with email and password. On the test server no SMS is sent: the code shows under the code box.
- [ ] **Forgot password** `[All Staff]` `[Platform Admin]` — Reset your own password from the sign-in page of the dashboard or the console.
- [ ] **Extra verification for sensitive actions** `[Owner]` `[Manager]` — A fresh one-time code is required before exporting or erasing guest data, changing roles, bank details or payment keys.
- [ ] **Session management** `[All Staff]` — See every device you're signed in on and log out of one or all of them. Signing in clears the previous user's data from the browser.
- [ ] **Till PIN** `[Cashier]` `[Waiter]` — Unlock a till with a personal PIN; one PIN pad, and a manager's PIN approves overrides in a pop-up. The till locks itself when idle; POS in a browser does not.
- [ ] **Switch role** `[Owner]` `[Manager]` — Holders of the staff-roles right can work as another role in the dashboard and POS, from a button at the foot of the side menu. On the test server; not in the product specification.
- [ ] **In-app notification inbox** `[All Staff]` — Receive alerts, then acknowledge or resolve them.
- [ ] **Guest sign-in** `[Guest]` — Diners verify with a one-time code to order or book; a profile is created on first visit.

### Staff, roles and permissions
- [ ] **Invite staff** `[Owner]` `[Manager]` — Invite people by phone or email, one at a time or in bulk, and resend or cancel invitations.
- [ ] **Custom roles** `[Owner]` `[Manager]` — Create, clone, rename and edit roles from a permission catalogue. You can never grant more than you hold.
- [ ] **Multi-outlet assignments** `[Owner]` `[Manager]` — Assign staff to one or more outlets with a role, transfer them between outlets, and set who they report to.
- [ ] **Deactivate / reactivate staff** `[Owner]` `[Manager]` — Remove someone's access everywhere at once, or bring them back.
- [ ] **Waiter phone alerts** `[Waiter]` — Push alerts when a table calls you or an order is ready.
- [ ] **Kitchen staff land on the Kitchen screen** `[Kitchen]` — Someone who may mark tickets ready but not make bills opens the Kitchen screen, not the dashboard home.

### Restaurant and outlet setup
- [ ] **Business profile** `[Owner]` — Manage the legal entity, brands and restaurant type (fine dining, QSR, café, cloud kitchen, bar, bakery).
- [ ] **Outlets** `[Owner]` `[Manager]` — Add outlets with address, timezone, GSTIN, FSSAI number and invoice code.
- [ ] **Outlet mode** `[Platform Admin]` — Each outlet is stored as **Cloud only** or **Local + Cloud**, chosen at onboarding; outlets added from the dashboard start Cloud only. Only the platform operator changes it, with a reason. A Cloud only outlet can't register a till.
- [ ] **Dashboard home** `[Owner]` `[Manager]` — A card with the outlet's mode; at Local + Cloud outlets, a health line (PCs and printers online) and a six-step "Finish setting up" list.
- [ ] **Opening hours** `[Manager]` — Weekly hours, holiday or special-day exceptions, and named day parts.
- [ ] **Settlement bank details** `[Owner]` — View masked bank details and update them with extra verification.
- [ ] **Outlet settings** `[Owner]` `[Manager]` — POS rules, taxes, bill numbering, invoice layout, kitchen display, accepted payment types and message channels. About 35 settings on the screen have no effect yet (`MANUAL-TEST-STRATEGY.md`).
- [ ] **Invoice template** `[Manager]` — Customise the bill header and footer and add the outlet's UPI QR.
- [ ] **Subscription** `[Owner]` — See your plan, subscription invoices and the amount due, pay with **Pay now**, and a banner during the grace period.

### Menu
- [ ] **Menu builder** `[Manager]` — Categories, dishes, sizes, add-on groups and nested add-ons (three levels).
- [ ] **Price control** `[Manager]` — Change prices on dishes, sizes and add-ons, with a permanent price history.
- [ ] **Dish photos** `[Manager]` — Up to 10 photos per dish, reordered, with a main one.
- [ ] **Price lists** `[Manager]` — Separate price lists attached to floor sections, optionally by day part.
- [ ] **Sold out ("86")** `[Cashier]` `[Waiter]` `[Kitchen]` — Switch a dish, size or add-on off at one outlet without affecting the others.
- [ ] **Menu approval** `[Owner]` `[Manager]` — Hold price, name and photo changes for approval. **Locked.**
- [ ] **Kitchen stations and tax groups** `[Manager]` — Route dishes to kitchen stations and assign tax groups per outlet.
- [ ] **Dietary and GST tags** `[Manager]` — Veg/non-veg, allergens, GST category and more.
- [ ] **Recipes and dish cost** `[Manager]` `[Kitchen]` — A recipe per dish and size, with live food cost.
- [ ] **Combos** — **Locked.**

### Orders, kitchen and billing
- [ ] **POS** `[Cashier]` `[Waiter]` — The same POS in the till and in a browser: a top bar with **Dine in** (F3), **Takeaway** (F2), **Guest orders** and **Bills**, a jump box, held tickets and a Recent strip. Takeaway can be switched off per outlet (shown locked).
- [ ] **Take orders** `[Cashier]` `[Waiter]` — Dine-in, counter and takeaway orders, and further rounds on a table.
- [ ] **Accept guest rounds** `[Waiter]` `[Cashier]` — Review orders placed from guest phones before they reach the kitchen.
- [ ] **Kitchen tickets (KOT)** `[Waiter]` `[Kitchen]` — Accepted orders print or display at the right station; reprint, modify or void a ticket with a reason. At Local + Cloud outlets POS warns when a station's kitchen printer is offline.
- [ ] **Kitchen display** `[Kitchen]` — On the till at Local + Cloud outlets; a **Kitchen screen** in the dashboard at Cloud only outlets (Chef view remembers the station, layout and sound). A Cloud only outlet never refuses an order because a screen is closed: the ticket waits and shows once.
- [ ] **Table actions** `[Cashier]` `[Waiter]` — One menu per table: edit guests, move the table, join or unjoin tables, move items to another table, split by items, discount or void, print and share the bill. Moving, joining and moving items work wherever the tables are run. Merging bills is till-only.
- [ ] **Settle** `[Cashier]` `[Waiter]` — One Settle dialog everywhere, with splitting (equal shares or several methods) as a step inside it.
- [ ] **POS dialogs** `[Cashier]` `[Manager]` — Discount, service-charge waiver, void, walk-out, remove a dish, kitchen note and cancel order, each with a reason and the manager's approval where needed. Where the cloud runs the tables a discount is an amount, a walk-out is a void, and one dish can't come off a sent round (KG-3).
- [ ] **Hand-marked payments** `[Manager]` — A card on the bank's machine, or UPI marked paid by hand, needs the right to mark payments and a slip number; others see "Needs a manager". Shown as unconfirmed at day end. (The till's own check is still owed: KG-5.)
- [ ] **Void and credit notes** `[Manager]` — Void a bill on the same business day, or issue a credit note later, refunded to the original payment or cash. Credit notes are issued on the till only (KG-1).
- [ ] **Print and share a bill** `[Cashier]` `[Waiter]` — Reprint with the same invoice number; in a browser, print the bill and share a settled bill as a PDF (VOID heading on a void bill).
- [ ] **Bill search** `[Cashier]` `[Manager]` — Find any bill by invoice number, customer name or phone.
- [ ] **Who took each payment** `[Manager]` — Every payment records the staff member, where it was taken (till, POS, waiter app, guest phone) and the counter, plus cash handed over and change given.
- [ ] **Table release** `[Cashier]` `[Waiter]` — At Cloud only outlets, **Guests left** and **Mark clean & available** free a paid table at once; otherwise it frees after the cleaning time.
- [ ] **Custom reason lists** `[Manager]` — Your own reasons for cancels, voids, discounts, waivers and moves.

### Day end and expenses
- [ ] **Day end** `[Manager]` — In the dashboard: sales, payment methods with unconfirmed amounts, corrections, a cash summary by staff member and by where it was taken, invoices by series; then close the day with the Z report and an optional cash count. The till no longer prints X or Z reports.
- [ ] **Expenses** `[Owner]` `[Manager]` — Expense heads, outlet expenses, which were paid in cash.
- [ ] **Pay out** `[Cashier]` — Cash paid out at the till or in POS is recorded as an expense paid in cash.
- [ ] **Cash drawer** — Removed on 13 Dec 2026. Cash is an ordinary payment.

### Tables and floor
- [ ] **Floor plan** `[Manager]` — Sections, tables and a sheet of table QR codes.
- [ ] **Live floor board** `[Cashier]` `[Waiter]` — Every table's status (available, occupied, reserved, paid, cleaning) in real time.
- [ ] **Walk-in list and table suggestions** — **Locked.**
- [ ] **Table sessions** `[Cashier]` `[Waiter]` — Seat a party, transfer it, join tables, close the session.
- [ ] **Guest phone pairing** `[Waiter]` — Link a guest's phone with a rotating QR, or a 4-digit table PIN where the till runs the tables.
- [ ] **Waiter assignment** `[Manager]` — Default waiters per section or table, and handing a table over mid-service.
- [ ] **QR security** `[Manager]` `[Waiter]` — Replace a damaged or stolen table QR, or cut off a guest phone at once.

### QR ordering (guest)
- [ ] **Scan-to-order** `[Guest]` — Scan the table QR to browse the menu with photos and order from your phone.
- [ ] **Live table status** `[Guest]` — Rounds, requests and balance due in real time.
- [ ] **Call a waiter** `[Guest]` — A service request that escalates if no one responds.
- [ ] **View the bill** `[Guest]` — Every line, tax and charge before paying.
- [ ] **Pay from your phone** `[Guest]` — UPI, card or wallet. **Off by default**; for outlets without a till.
- [ ] **Takeaway by QR, pay first** `[Guest]` — **Locked.**
- [ ] **Public menu page** `[Guest]` — Browse an outlet's menu without signing in.
- [ ] **Order inside the restaurant's own website** `[Guest]` `[Manager]` — Up to 5 verified websites; table scans open dine-in ordering inside them.

### Reservations and waitlist
- [ ] **Book a table** `[Cashier]` `[Waiter]` `[Manager]` — Slots without overbooking, within opening hours and party-size rules. **Off by default.**
- [ ] **Booking lifecycle** `[Waiter]` `[Manager]` — Confirm, reschedule, cancel, check in, mark no-show, complete.
- [ ] **Online booking page** `[Guest]` — Book from a public page after verifying your phone. **Off by default**; when closed, it asks the guest to call or walk in.
- [ ] **Waitlist** `[Waiter]` `[Manager]` — Parties with an estimated wait, notified when a table is ready. **Off by default.**
- [ ] **Pre-orders** `[Manager]` — Food attached to a booking, sent when the party is seated or at a set time. **Off by default.**
- [ ] **Deposits** — **Locked.**
- [ ] **No-show risk** — **Off by default.**

### Guests and privacy
- [ ] **Guest directory** `[Cashier]` `[Manager]` — Browse, search by phone, add and edit guest profiles, with visits and spend.
- [ ] **Merge duplicates** `[Manager]` — Combine two profiles of the same guest.
- [ ] **Consent tracking** `[Manager]` — Marketing consent changes kept as a permanent history.
- [ ] **Guest data export and erasure** `[Owner]` — Export one guest's data, or erase it while keeping tax records, with proof.
- [ ] **Guest segments** `[Owner]` — Group guests by visits, spend or time since the last visit.

### Offers, loyalty, feedback and messages
- [ ] **Offers, booklets and offer QR codes, applying an offer** — **Locked.**
- [ ] **Birthday offers, referrals, gift cards, store credit and khata** — **Locked.**
- [ ] **Loyalty points** — Not built.
- [ ] **Guest feedback form, settings and insights** — **Locked.**
- [ ] **SMS and WhatsApp messages to guests, campaigns** — **Locked.** Sign-in codes are not affected.

### Inventory and stock
- [ ] **Stock overview** `[Kitchen]` `[Manager]` — Stock, usage, wastage, actual against expected, low or out-of-stock items.
- [ ] **Ingredients and prepared items** `[Kitchen]` `[Manager]` — Raw ingredients and in-house prepared items with their parts.
- [ ] **Production runs** `[Kitchen]` — A prep batch takes raw stock out by recipe, refused if anything is short.
- [ ] **Wastage** `[Kitchen]` — Spoiled, expired, over-prepared or dropped stock with a reason.
- [ ] **Batches, best-before dates and expiry write-off** — **Locked.**
- [ ] **Stock counts** `[Manager]` `[Owner]` — A physical count; a different person approves and the differences are posted.
- [ ] **Transfers between outlets** `[Manager]` — With a delivery challan or a branch-transfer invoice.
- [ ] **Ingredient price trends** `[Manager]` — An ingredient's price across suppliers and deliveries.

### Purchasing and suppliers
- [ ] **Suppliers** `[Manager]` — Your vendors.
- [ ] **Purchase orders** `[Manager]` `[Owner]` — Draft and submit; large ones need approval, and no one approves their own.
- [ ] **Goods receipt** `[Kitchen]` `[Manager]` — Receive deliveries, reject items, add to stock with unit conversion.
- [ ] **Supplier returns** `[Manager]` — Return goods and raise a debit note.
- [ ] **Supplier bills and payments** `[Manager]` — Supplier invoices and payments, what you owe, with ageing.

### Rosters, attendance and payroll
- [ ] **Shift roster** `[Manager]` — No double-booking, no weekly-hour overruns, no clashes with approved leave.
- [ ] **My shifts** `[All Staff]` — Your own schedule and attendance.
- [ ] **Shift swaps** — **Locked.**
- [ ] **Leave requests** `[All Staff]` — Goes to the person you report to.
- [ ] **Clock in / clock out** `[All Staff]` — You must be clocked in to pair guest phones.
- [ ] **Attendance corrections** `[Manager]` — With a reason; the original stays on record.
- [ ] **Pay rates** `[Owner]` — Hourly or monthly, with an effective date.
- [ ] **Payroll runs** `[Owner]` — From attendance with overtime, leave and indicative PF/ESI/PT; reviewed, then finalised and locked.
- [ ] **Payroll export** `[Owner]` — A finalised run for your payroll or banking tool.
- [ ] **Staff performance** `[Manager]` — Staff compared by the orders they handled.
- [ ] **Tip pooling** — **Locked.**

### Payments
- [ ] **UPI QR, card and payment link** `[Cashier]` — A dynamic UPI QR on the till and in POS that confirms itself; card on the bank's machine.
- [ ] **Refunds** `[Manager]` — Refund an online payment, followed until it completes.
- [ ] **Unmatched payments** `[Manager]` — UPI that arrived after the QR expired, and double payments, listed for refund.
- [ ] **Payment provider setup** `[Owner]` — Your own Razorpay, SMS and email accounts per outlet, masked keys, key rotation.

### Reports, AI and audit
- [ ] **Report library** `[Manager]` — Sales, payments, day parts, peak hours, leakage, margin, top dishes and payroll cost, by access.
- [ ] **Date ranges and comparisons** `[Manager]` — Today to quarter to date or custom, against the previous period or last year.
- [ ] **Live dashboard, saved reports, pinned tiles** `[Manager]`
- [ ] **Export reports** `[Manager]` — Excel, PDF or CSV, kept for 30 days.
- [ ] **Ask AI and AI credits** `[Owner]` — Ask questions about your data in Analytics; buy credit packs (50 for ₹99, 250 for ₹399, 1,000 for ₹1,299; never expire). **Off by default.**
- [ ] **Tally export** — **Locked.**
- [ ] **FSSAI report** `[Owner]` `[Manager]` — Supplier and licence records from goods receipts.
- [ ] **Audit trail** `[Owner]` `[Manager]` — Every change by person, action, record and date; the full history of any bill.
- [ ] **Full data export** `[Owner]` — All your restaurant's data, with extra verification.

### Data import
- [ ] **Menu import** `[Manager]` — CSV or JSON, checked row by row before it goes in.
- [ ] **Customer import** `[Manager]` `[Cashier]`
- [ ] **Opening stock import** `[Manager]` — With owner approval for large imports.
- [ ] **Gift-card opening balances** — **Locked.**
- [ ] **Import tracking** `[Manager]` — Errors only, cancel before commit, no duplicates on re-upload.

### Tills, printers and offline (Local + Cloud outlets)
- [ ] **Till and counter setup** `[Manager]` — Register tills and counters, each with its own bill printer. The setup wizard refuses a Cloud only outlet.
- [ ] **Printers and print routing** `[Manager]` — Network or USB printers, paper width, test print, kitchen tickets and bills per station, a backup printer.
- [ ] **Printer alerts** `[Manager]` — The till reports printer state; managers are alerted after "Wait before alerting", only in opening hours. A till counts as offline after 90 seconds.
- [ ] **Works offline** `[Cashier]` `[Waiter]` — Billing, invoice numbers and kitchen tickets continue with the internet down, and sync when it returns.
- [ ] **Cloud runs the tables** `[Platform Admin]` — A Local + Cloud outlet can have the cloud run its tables, with the till taking over in an outage. Switched per outlet by a shell step; the automatic switch is off until a practice run.
- [ ] **Till failover** `[Manager]` — A manager makes a backup till the main till. Whether it ever switches by itself is an open owner question.
- [ ] **Sync conflicts and device health** `[Manager]` — Conflicts in plain language; alerts for printers, tills, sync and invoice numbers. Greyed out at Cloud only outlets.
- [ ] **Star cloud printer** — Hidden at Cloud only outlets.

### Platform administration (SOBOS team)
- [ ] **Secure operator sign-in** `[Platform Admin]` — Password plus a one-time code; forgot password.
- [ ] **Restaurant onboarding** `[Platform Admin]` — Company, brand, outlet (with its mode), owner, roles and settings in one step.
- [ ] **Tenants, brands and outlets** `[Platform Admin]` — Search, edit and delete; outlet search and till counts.
- [ ] **Account lifecycle** `[Platform Admin]` — Trial, active, suspended, deactivated, with a reason.
- [ ] **Plans** `[Platform Admin]` — Upgrades prorated, downgrades at renewal.
- [ ] **Features page** `[Platform Admin]` — Switch features for the whole platform or one organisation. A switched-off feature is shown with a lock and a reason, never hidden.
- [ ] **Subscription billing** `[Platform Admin]` — Invoices, reminders, payments; paying in full reactivates a suspended account.
- [ ] **Templates and tax presets** `[Platform Admin]`
- [ ] **Support access** `[Platform Admin]` — A 2-hour session with a reason and extra verification; the owner is told.
- [ ] **Fleet health** `[Platform Admin]` — Outlets online, outdated tills, alerts.
- [ ] **Offboarding export** `[Platform Admin]` — A full export with secure links.
- [ ] **AI controls** `[Platform Admin]` — Provider, credit prices and packs, usage limits, credit adjustments.

## Integrations and automations

- [ ] **Razorpay payments** — UPI QR, card, payment-link and online payments, confirmed automatically, with a check on any whose confirmation never arrived. Also AI credit packs and subscription payments.
- [ ] **Automatic refund tracking** — Refunds sent to Razorpay and followed until they settle.
- [ ] **Old payment key revocation** — A rotated key is revoked after its 24-hour overlap.
- [ ] **Sign-in codes by SMS, WhatsApp and email (MSG91, Amazon SES)** — WhatsApp as a backup to SMS; staff invitations by email.
- [ ] **Waiter push notifications (Expo)** — When a table calls or an order is ready.
- [ ] **Secure cloud storage (Cloudflare R2)** — Report exports, invoices, menu photos and till logs.
- [ ] **Automatic stock deduction** — Ingredients out by recipe when an order is accepted, back on cancel, an alert when stock goes negative.
- [ ] **Escalation of waiting guests** — Unanswered guest orders and waiter calls go to the manager.
- [ ] **Unconfirmed booking clean-up and timed pre-order release** — When bookings are on.
- [ ] **Abandoned takeaway clean-up** — Unpaid takeaway checkouts closed with no order.
- [ ] **Leave reminders, daily performance rebuild, guest visit and spend tracking, live report refresh**
- [ ] **Export clean-up** — Report files deleted after 30 days.
- [ ] **Subscription invoicing and reminders** — Reminders on days 1, 3 and 6 of the grace period, then suspension if unpaid.
- [ ] **AI credit management** — Monthly credits, nightly balance checks, low-credit warnings, question text deleted after 90 days.
- [ ] **Till alerts** — Printers, tills, sync and invoice-number supply, one alert per issue.
- [ ] **Owner notices** — Support sessions and data exports.
- [ ] **Privacy retention** — Inactive guests flagged after 36 months; former staff anonymised 3 years after leaving.
- [ ] **Audit log archiving** — History older than 24 months archived monthly, nothing deleted.
- [ ] **Locked, so not running for restaurants:** gift card expiry, prepared food expiry, automatic feedback requests, Tally XML, guest SMS and WhatsApp.

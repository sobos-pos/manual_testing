# SoBoss: Feature Checklist

> Updated 8 Dec 2026 from backend `main` (7c6a6a1).
> Roles shown are the default roles each restaurant starts with. Owners can create custom roles and change any role's permissions.
> `[Owner]` = super admin · `[Manager]` = admin · `[Cashier]` · `[Waiter]` · `[Kitchen]` · `[All Staff]` · `[Guest]` = diner · `[Platform Admin]` = SoBoss support team

## App Summary

SoBoss is an all-in-one restaurant management platform for single outlets and multi-outlet chains in India. It runs the counter and the dining floor: billing, kitchen tickets, QR table ordering, reservations and the cash drawer, even when the internet is down. It also covers the back office: menus, inventory and purchasing, staff rosters and payroll, guest feedback, GST-ready reports and accounting exports. A platform console lets the SoBoss team onboard restaurants, manage subscriptions and support customers.

## Major Features Checklist

### Account & Access
- [ ] **Phone or email sign-in** `[All Staff]` — Sign in with a one-time code sent to your phone, or with email and password.
- [ ] **Extra verification for sensitive actions** `[Owner]` `[Manager]` — A fresh one-time code is required before exporting or erasing guest data, changing roles, bank details or payment keys.
- [ ] **Session management** `[All Staff]` — See every device you're signed in on and log out of one or all of them.
- [ ] **POS PIN** `[Cashier]` `[Waiter]` — Unlock a till with a personal PIN; a manager's PIN approves overrides on the spot.
- [ ] **In-app notification inbox** `[All Staff]` — Receive alerts, then acknowledge or resolve them.
- [ ] **Guest sign-in** `[Guest]` — Diners verify with a one-time code to order or book; a profile is created on first visit.

### Staff, Roles & Permissions
- [ ] **Invite staff** `[Owner]` `[Manager]` — Invite people by phone or email, one at a time or in bulk, and resend or cancel invitations.
- [ ] **Custom roles** `[Owner]` `[Manager]` — Create, clone, rename and edit roles from a permission catalogue. You can never grant more than you hold.
- [ ] **Multi-outlet assignments** `[Owner]` `[Manager]` — Assign staff to one or more outlets with a role, transfer them between outlets, and set who they report to.
- [ ] **Deactivate / reactivate staff** `[Owner]` `[Manager]` — Remove someone's access everywhere at once, or bring them back.
- [ ] **Waiter phone alerts** `[Waiter]` — Register your phone for push alerts when a table calls you or an order is ready.

### Restaurant & Outlet Setup
- [ ] **Business profile** `[Owner]` — Manage the legal entity, brands and restaurant type (fine dining, QSR, café, cloud kitchen, bar, bakery).
- [ ] **Outlets** `[Owner]` `[Manager]` — Add outlets with address, timezone, GSTIN, FSSAI number and invoice code.
- [ ] **Opening hours** `[Manager]` — Set weekly hours, holiday or special-day exceptions, and named day parts (breakfast, lunch, dinner).
- [ ] **Settlement bank details** `[Owner]` — View masked bank details and update them with extra verification.
- [ ] **Outlet settings** `[Owner]` `[Manager]` — Configure POS rules, taxes, bill numbering, invoice layout, kitchen display, cash, accepted payment types and message channels.
- [ ] **Invoice template** `[Manager]` — Customise the bill header and footer and add feedback, UPI and e-invoice QR codes.
- [ ] **Subscription view** `[Owner]` — See your plan and subscription invoices with the amount due.

### Menu Management
- [ ] **Menu builder** `[Manager]` — Create categories, dishes, variants (sizes), add-on groups and nested add-ons.
- [ ] **Price control** `[Manager]` — Change prices on dishes, variants and add-ons, with a permanent price-change history.
- [ ] **Dish photos** `[Manager]` — Upload several photos per dish, reorder them and pick the main one.
- [ ] **Multiple menus** `[Manager]` — Build separate price lists and attach them to floor sections, optionally by time of day.
- [ ] **Mark items unavailable ("86")** `[Cashier]` `[Waiter]` `[Kitchen]` — Switch a dish, variant or add-on off at one outlet without affecting the others.
- [ ] **Menu approval workflow (optional)** `[Owner]` `[Manager]` — Hold price, name and photo changes for approval before they go live.
- [ ] **Kitchen stations & tax groups** `[Manager]` — Route dishes to kitchen stations and assign tax groups per outlet.
- [ ] **Dietary & GST tags** `[Manager]` — Tag dishes as veg/non-veg, allergens, GST category and more.
- [ ] **Recipes & dish costing** `[Manager]` `[Kitchen]` — Attach a recipe to each dish and see its live food cost.

### Orders, Kitchen & Billing
- [ ] **Take orders** `[Cashier]` `[Waiter]` — Place dine-in, counter and takeaway orders, and add further rounds to a table.
- [ ] **Accept guest rounds** `[Waiter]` `[Cashier]` — Review orders placed from guest phones before they reach the kitchen.
- [ ] **Kitchen tickets (KOT)** `[Waiter]` `[Kitchen]` — Accepted orders print or display at the right station; reprint, modify or void a ticket with a reason.
- [ ] **Kitchen display screen (KDS)** `[Kitchen]` — See tickets per station with prep timers and mark them ready; the waiter is told when the full order is ready.
- [ ] **Hold, recall, move & cancel** `[Cashier]` `[Waiter]` — Park and recall orders, move items to another table, and cancel with a reason. A manager approves once the kitchen has started.
- [ ] **Bills** `[Cashier]` `[Waiter]` — Generate a bill from one or more orders, merge tables onto one bill, or split it into separate checks or equal shares.
- [ ] **Discounts** `[Cashier]` — Apply a discount with a reason; large discounts need manager approval.
- [ ] **Service-charge waiver** `[Cashier]` — Remove the service charge when a guest asks.
- [ ] **Split payments** `[Cashier]` `[Waiter]` — Settle with any mix of cash, card, UPI, gift card or store credit, plus a tip.
- [ ] **Void & credit notes** `[Manager]` — Void a bill on the same business day, or issue a credit note later, refunding to the original payment, cash or store credit.
- [ ] **Bill reprint & digital invoice** `[Cashier]` `[Waiter]` — Reprint a bill with the same invoice number, or produce an A4/PDF invoice.
- [ ] **Bill search** `[Cashier]` `[Manager]` — Find any bill from one search box by invoice number, customer name or phone (typed any way).
- [ ] **Card slip details** `[Cashier]` — Keep the card machine's slip number and approval code on the bill.
- [ ] **Who took each payment** `[Manager]` — Every payment records the staff member, where it was taken (dashboard, till, guest phone) and at which counter, plus cash handed over and change given.
- [ ] **Counter POS** `[Cashier]` — Quick counter sales in one step, held tickets, and today's transactions with filters.
- [ ] **Custom reason lists** `[Manager]` — Set your own reasons for cancels, voids, discounts, waivers and moves.

### Cash Management & Day End
- [ ] **X report** `[Cashier]` `[Manager]` — See a mid-shift sales and cash summary without closing anything.
- [ ] **Z report (day close)** `[Manager]` — Close the business day for the outlet.
- [ ] **Cash by staff & device** `[Manager]` — The X and Z reports show how much cash each staff member and each counter took.
- [ ] **Expenses** `[Owner]` `[Manager]` — Define expense heads, record outlet expenses, mark which were paid in cash, and categorise loose pay-outs.
- [ ] **Till expenses** `[Cashier]` — Expenses recorded at the till are added to the books automatically and taken off the day's expected cash.
- [ ] **Cash drawer shifts (optional, off by default)** `[Cashier]` — When switched on: open a drawer with a float, record pay-ins, pay-outs and drops, then count and close it, with manager sign-off on large variances.

### Tables & Floor
- [ ] **Floor plan** `[Manager]` — Create sections and tables and print a sheet of table QR codes.
- [ ] **Live floor board** `[Cashier]` `[Waiter]` — See every table's status (available, occupied, reserved, paid, cleaning) update in real time.
- [ ] **Seat walk-ins** `[Cashier]` `[Waiter]` — Log a walk-in party and get a suggested table that fits.
- [ ] **Table sessions** `[Cashier]` `[Waiter]` — Seat a party, transfer it to another table, join tables, and close the session.
- [ ] **Guest phone pairing** `[Waiter]` — Link a guest's phone to the table with a rotating QR or a 4-digit table PIN.
- [ ] **Waiter assignment** `[Manager]` — Set default waiters per section or table, and hand a table to another waiter mid-service.
- [ ] **QR security** `[Manager]` `[Waiter]` — Replace a damaged or stolen table QR, or cut off a guest phone's access immediately.

### QR Ordering (Guest Experience)
- [ ] **Scan-to-order** `[Guest]` — Scan the table QR (or enter the table PIN) to browse the menu with photos and order from your phone.
- [ ] **Live table status** `[Guest]` — Follow your rounds, requests and balance due in real time.
- [ ] **Call a waiter** `[Guest]` — Send a service request from your phone; it escalates to a manager if no one responds.
- [ ] **View the bill** `[Guest]` — See every line, tax and charge, plus what's already paid, before paying.
- [ ] **Pay from your phone** `[Guest]` — Pay the table by UPI, card or wallet, with an optional tip (when the outlet turns it on).
- [ ] **Takeaway pay-first ordering** `[Guest]` — Walk-in and takeaway guests pay upfront, and the order reaches the kitchen only once payment succeeds.
- [ ] **Public menu page** `[Guest]` — Browse an outlet's menu online without signing in.
- [ ] **Order inside the restaurant's own website** `[Guest]` `[Manager]` — Managers add up to 5 of their own websites and verify each one; table scans then open dine-in ordering inside the restaurant's site.

### Reservations & Waitlist
- [ ] **Book a table** `[Cashier]` `[Waiter]` `[Manager]` — Book parties into available slots without overbooking, within opening hours and party-size rules.
- [ ] **Booking lifecycle** `[Waiter]` `[Manager]` — Confirm, reschedule, cancel, check in, mark no-show or complete a booking.
- [ ] **Online booking page** `[Guest]` — Book from a public page after verifying your phone; the outlet confirms the booking.
- [ ] **Waitlist** `[Waiter]` `[Manager]` — Add parties with an estimated wait, notify them when a table is ready, and seat them.
- [ ] **Pre-orders** `[Manager]` — Attach food to a booking and send it to the kitchen when the party is seated or at a set time.
- [ ] **Deposits** `[Manager]` — Record a booking deposit, then adjust it against the bill, refund it or forfeit it under your policy.
- [ ] **Guest visit history** `[Manager]` — See a guest's past visits and profile.

### Guests & Privacy
- [ ] **Guest directory** `[Cashier]` `[Manager]` — Browse, search by phone, add and edit guest profiles.
- [ ] **Merge duplicates** `[Manager]` — Combine two profiles of the same guest.
- [ ] **Consent tracking** `[Manager]` — Record each guest's marketing consent changes as a permanent history.
- [ ] **Guest data export & erasure** `[Owner]` — Export one guest's data, or erase it while keeping tax records, with proof the erasure was done.

### Offers, Loyalty & Marketing
- [ ] **Promotions** `[Owner]` `[Manager]` — Create percent-off, flat-off, BOGO, combo and free-item offers with conditions (minimum bill, items, time window) and usage caps.
- [ ] **Offer booklets & QR codes** `[Manager]` — Group offers into booklets and generate offer QR codes.
- [ ] **Apply an offer** `[Cashier]` `[Waiter]` — Apply one offer to an open bill by code, recorded with an approver.
- [ ] **Guest segments** `[Owner]` — Group guests by visit count, spend or how long since their last visit.
- [ ] **Referral codes** `[Owner]` — Generate a referral code for a guest.
- [ ] **Loyalty points view** `[Cashier]` `[Manager]` — See a guest's points balance and history.

### Feedback & Ratings
- [ ] **Feedback form** `[Guest]` — Rate your visit 1–5 stars, answer the outlet's questions, comment, and rate the dishes you ordered. No account needed.
- [ ] **Feedback settings** `[Manager]` — Choose whether to ask, how long to wait after the bill, the channel and the questions.
- [ ] **Feedback insights** `[Manager]` — See your CSAT score, star distribution, best and worst dishes, and every comment.

### Inventory & Stock
- [ ] **Stock dashboard** `[Kitchen]` `[Manager]` — Track stock, usage, wastage, expiries, actual vs expected stock and low or out-of-stock items.
- [ ] **Ingredients & prep items** `[Kitchen]` `[Manager]` — Manage raw ingredients and in-house prepared items (sauces, bases) with their components.
- [ ] **Production runs** `[Kitchen]` — Record a prep batch; raw stock is deducted by recipe, and the run is refused if anything is short.
- [ ] **Wastage log** `[Kitchen]` — Record expired, spoiled, over-prepared or dropped stock with a reason.
- [ ] **Expiring stock** `[Kitchen]` — See raw lots past their best-before date and write them off in one tap; prepared food past its shelf life is written off automatically.
- [ ] **Stock counts** `[Manager]` `[Owner]` — Submit a physical count; a different person approves it and the variances are posted.
- [ ] **Inter-outlet transfers** `[Manager]` — Move stock between outlets with a delivery challan or branch-transfer invoice.
- [ ] **Ingredient price trends** `[Manager]` — Track how an ingredient's price changes across suppliers and deliveries.

### Purchasing & Suppliers
- [ ] **Supplier directory** `[Manager]` — Manage your vendors.
- [ ] **Purchase orders** `[Manager]` `[Owner]` — Draft and submit POs; large ones need the owner's approval, and no one approves their own.
- [ ] **Goods receipt (GRN)** `[Kitchen]` `[Manager]` — Receive deliveries, record rejected items, and add them to stock with unit conversion.
- [ ] **Supplier returns** `[Manager]` — Return goods and raise a debit note.
- [ ] **Supplier bills & payments** `[Manager]` — Record supplier invoices and payments and see what you owe, with ageing.

### Staff Scheduling, Attendance & Payroll
- [ ] **Shift roster** `[Manager]` — Schedule shifts, with no double-booking, no weekly-hour overruns and no clashes with approved leave.
- [ ] **My shifts** `[All Staff]` — View your own schedule and attendance.
- [ ] **Shift swaps** `[Waiter]` `[Kitchen]` — Request a swap; a manager approves or declines it.
- [ ] **Leave requests** `[All Staff]` — Apply for leave; it goes to the person you report to.
- [ ] **Clock in / clock out** `[All Staff]` — Punch attendance; you must be clocked in to pair guest phones.
- [ ] **Attendance corrections** `[Manager]` — Fix a punch with a reason; the original stays on record.
- [ ] **Kitchen station mapping** `[Manager]` — Map chefs to stations so dishes can be credited to the cooks who made them.
- [ ] **Pay rates** `[Owner]` — Set hourly or monthly pay per person with an effective date.
- [ ] **Payroll runs** `[Owner]` — Calculate pay from attendance with overtime, tips, leave and indicative PF/ESI/PT, then finalise it (finalised runs are locked).
- [ ] **Payroll export** `[Owner]` — Export a finalised payroll for your payroll or banking tool.
- [ ] **Staff performance leaderboard** `[Manager]` — Compare staff by the orders they handled.

### Payments, Tips & Stored Value
- [ ] **Card & UPI payments** `[Cashier]` — Take payment through a dynamic UPI QR, card terminal or payment link, and check whether it was paid.
- [ ] **Refunds** `[Manager]` — Refund an online payment; the guest sees "refund initiated" and the system follows it until it completes.
- [ ] **Unmatched payments** `[Manager]` — Find UPI payments that arrived after the QR expired, plus double payments, and refund the extra.
- [ ] **Tips after closing** `[Cashier]` — Add a tip to a closed bill without changing the bill total.
- [ ] **Gift cards** `[Manager]` `[Cashier]` — Sell gift cards, check a balance and redeem them against bills.
- [ ] **Store credit** `[Manager]` — Add store credit to a guest and check their balance.
- [ ] **Payment provider setup** `[Owner]` — Connect your own Razorpay, SMS and email accounts per outlet, with masked keys and key rotation.

### Reports & Analytics
- [ ] **Report library** `[Manager]` — 15 reports covering sales, payments, day parts, peak hours, leakage, CSAT, dish ranking and payroll cost, depending on your access.
- [ ] **Flexible date ranges** `[Manager]` — Today, yesterday, last 7 or 30 days, month or quarter to date, or a custom range, compared with the previous period or last year.
- [ ] **Live dashboard** `[Manager]` — Sales, payment mix, day-part revenue and peak hours, updating in real time.
- [ ] **Saved reports & pinned tiles** `[Manager]` — Save report setups and arrange your dashboard.
- [ ] **Export reports** `[Manager]` — Download any report as Excel, PDF, CSV or Tally XML (kept for 30 days).
- [ ] **Leakage report** `[Owner]` `[Manager]` — Track ticket voids, cancels after cooking, bill voids and credit notes.

### Accounting & Compliance
- [ ] **Tally export** `[Owner]` — Monthly Tally XML covering sales, aggregator settlements and gift cards; it won't export unless the books balance. Credit notes, purchases, expenses and payroll are not included yet.
- [ ] **FSSAI compliance report** `[Owner]` `[Manager]` — Batch-level supplier and licence records captured at goods receipt, per outlet and period.
- [ ] **Audit trail** `[Owner]` `[Manager]` — Search every change by person, action, record and date, and see the full history of any bill or record.
- [ ] **Full data export** `[Owner]` — Download all your restaurant's data (guests, menu, suppliers, financials), with extra verification.

### Data Import (Onboarding)
- [ ] **Menu import** `[Manager]` — Upload your menu as CSV or JSON, see a row-by-row check first, then commit.
- [ ] **Customer import** `[Manager]` `[Cashier]` — Bring in your existing guest list.
- [ ] **Opening stock import** `[Manager]` — Load opening stock as a count, with owner approval for large imports.
- [ ] **Opening balances import** `[Owner]` — Carry over existing gift-card balances.
- [ ] **Import tracking** `[Manager]` — Follow each import, view errors only, or cancel before commit; re-uploading the same file won't duplicate data.

### Tills, Printers & Offline Mode
- [ ] **Till & counter setup** `[Manager]` — Register tills and counters, each with its own bill printer.
- [ ] **Printer setup** `[Manager]` — Add network or USB receipt printers, set the paper width and send a test print.
- [ ] **Print routing** `[Manager]` — Send kitchen tickets and bills to the right printer per station, with a backup printer.
- [ ] **Print queue** `[Manager]` — See which print jobs are queued, sent, done or failed.
- [ ] **Works offline** `[Cashier]` `[Waiter]` — Keep billing, numbering invoices and printing KOTs when the internet is down; everything syncs when it returns.
- [ ] **Till failover** `[Manager]` — If the lead till goes down, a manager promotes a backup till, which takes over with the open tables, orders and drawers. It never switches by itself.
- [ ] **Sync conflict review** `[Manager]` — Review and resolve cases where two tills changed the same bill or table, in plain language.
- [ ] **Device health alerts** `[Manager]` — Get alerted when a printer goes down, a till goes offline, sync falls behind or invoice numbers run low.

### Platform Administration (SoBoss Team)
- [ ] **Secure operator sign-in** `[Platform Admin]` — Email and password plus a mandatory one-time code by email or SMS.
- [ ] **Restaurant onboarding** `[Platform Admin]` — Set up a new restaurant in one step: company, brand, outlet, owner account, default roles and a settings template.
- [ ] **Account lifecycle** `[Platform Admin]` — Move restaurants between trial, active, suspended and deactivated, with a recorded reason.
- [ ] **Plans & feature flags** `[Platform Admin]` — Assign plans (upgrades prorated, downgrades at renewal) and switch features on or off per restaurant.
- [ ] **Subscription billing** `[Platform Admin]` — View invoices and reminder history and record payments; paying in full reactivates a suspended account.
- [ ] **Settings templates** `[Platform Admin]` — Publish ready-made settings for each restaurant type, plus platform tax presets.
- [ ] **Support access** `[Platform Admin]` — Open a 2-hour support session into a restaurant with a reason and extra verification; the owner is notified.
- [ ] **Fleet health** `[Platform Admin]` — See which outlets are online, which tills are outdated and which alerts are firing.
- [ ] **Offboarding export** `[Platform Admin]` — Produce a full data export for a departing restaurant with secure download links.
- [ ] **AI controls** `[Platform Admin]` — Pick the AI provider (OpenAI, Anthropic, Gemini, Groq, Mistral), set credit pricing and usage limits, adjust credits and view usage.

## Integrations & Automations

- [ ] **Razorpay payments** — Handles UPI QR, card, payment-link and online payments, confirms each one automatically, and checks on any whose confirmation never arrived.
- [ ] **Automatic refund tracking** — Sends refunds to Razorpay and keeps checking until they settle.
- [ ] **Gift card expiry** — Closes expired gift cards every hour and books the leftover balance as income; releases unused balance holds after 15 minutes.
- [ ] **Old payment key revocation** — Revokes a rotated payment or messaging key automatically once its 24-hour overlap ends.
- [ ] **SMS, WhatsApp & email sign-in codes (MSG91)** — Delivers one-time sign-in codes by SMS, with WhatsApp as a backup.
- [ ] **Email via Amazon SES** — Sends staff invitations and transactional emails.
- [ ] **Waiter push notifications (Expo)** — Alerts waiters' phones when a table calls or an order is ready.
- [ ] **Secure cloud storage (Cloudflare R2)** — Stores report exports, invoices, menu photos and till logs privately.
- [ ] **Tally accounting** — Produces a ready-to-import monthly Tally XML file.
- [ ] **Automatic stock deduction** — Deducts ingredients by recipe when an order is accepted, returns them on cancel, and alerts you if stock goes negative.
- [ ] **Prepared food expiry** — Writes off prepared food every 15 minutes once it passes its shelf life, so stock and waste figures stay accurate.
- [ ] **Automatic feedback requests** — Asks the guest for feedback a set time after the bill is settled, at most once a week per guest.
- [ ] **Escalation of waiting guests** — Escalates unanswered guest orders and waiter calls to the branch manager.
- [ ] **Unconfirmed booking clean-up** — Auto-cancels online bookings the outlet never confirmed, if the outlet sets a time limit.
- [ ] **Timed pre-order release** — Sends a booking's pre-order to the kitchen at the scheduled time.
- [ ] **No-show risk scoring (optional)** — Rates upcoming bookings as low, medium or high no-show risk every night.
- [ ] **Abandoned takeaway clean-up** — Closes unpaid takeaway checkouts automatically; no order is created.
- [ ] **Leave & swap reminders** — Tells approvers about pending requests, nudges them after 24 hours, and tells staff the outcome.
- [ ] **Daily performance rebuild** — Recalculates yesterday's staff performance every morning.
- [ ] **Guest visit & spend tracking** — Keeps each guest's visit count and total spend up to date for segments.
- [ ] **Live report refresh** — Refreshes dashboards and reports automatically when late data arrives.
- [ ] **Export clean-up** — Deletes report files after 30 days.
- [ ] **Subscription invoicing & reminders** — Issues each restaurant's subscription invoice, sends reminders on days 1, 3 and 6 of the grace period, then suspends the account if it stays unpaid.
- [ ] **AI credit management** — Renews monthly AI credits, checks every wallet balance nightly, warns owners when credits run low, and deletes AI question text after 90 days.
- [ ] **Till alerts** — Watches printers, tills, sync and invoice-number supply around the clock and raises an alert once per issue.
- [ ] **Owner notices** — Tells the owner automatically when a support session is opened or a data export is ready.
- [ ] **Privacy retention** — Flags guests inactive for 36 months and anonymises them where the restaurant switches this on; anonymises former staff 3 years after they leave.
- [ ] **Audit log archiving** — Moves audit history older than 24 months to a long-term archive each month, without deleting anything.

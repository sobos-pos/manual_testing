# SOBOS manual test plan

> Kit version 3, 18 December 2026, for the test server built from the `test` branch (backend `f12cfdd`, frontend `a0f371ba`, 17 December).
> This page is the plan: what is tested, how important it is, how long it takes, and who does it. **The steps themselves are in `scripts/` and `tech/`**, each with a frozen ID; this page only points at them. The first version of this page (11 December) had its own to-do lists; they were moved into scripts 10 to 15 and the tech checklists, so there is one list of steps.
> Priority: **Must** = everyday use or money · **Should** = less frequent · **Could** = rare or optional.

## 1. Groups, priorities and where the steps are

Hours are for one person doing one pass, at both outlets, including setup. "Team" is who runs it: **N** non-tech testers, **T** the tech team.

| # | Group | Priority | Team | Steps | Hours |
|---|---|---|---|---|---|
| 1 | Ordering and billing at the till and in POS | Must | N + T | Script 2 (C-01 to C-75), script 6 sections 1, 2, 4 (M-01 to M-17, M-26 to M-31), script 8 (P-01 to P-50); `tech/money-and-tax.md` (MT), `tech/edge-cases.md` EC-01 to EC-14 | 8 N + 7 T |
| 2 | Kitchen | Must | N + T | Script 4 (K-01 to K-42); `tech/kitchen-screen.md` (KD), `tech/cloud-outlet.md` sections 1 and 2 | 1.5 N + 3 T |
| 3 | Tables, floor and the waiter app | Must | N | Script 1 section 4 (O-24 to O-30), script 3 (W-01 to W-77), script 6 section 3 (M-18 to M-25) | 4 N |
| 4 | Guests ordering from their phones | Must | N + T | Script 5 (G-01 to G-53); `tech/guest-ordering-security.md` (GS), `tech/devices-and-browsers.md` (DB) | 2 N + 5 T |
| 5 | Day end and cash | Must | N | Script 2 section 9 (C-67 to C-70), script 6 sections 5 and 6 (M-32 to M-45), script 8 section 10 (P-45 to P-48) | 1.5 N |
| 6 | Menu | Must | N | Script 10 (MN-01 to MN-45), script 1 section 3 (O-11 to O-23); `tech/sync-and-reconciliation.md` SY-15, SY-29, SY-30 | 5 N |
| 7 | Stock and purchasing | Must | N | Script 11 (IN-01 to IN-48), script 1 section 6 (O-40 to O-50) | 5 N |
| 8 | Staff, roles and payroll | Must | N + T | Script 12 (SF-01 to SF-35), script 1 section 5 (O-31 to O-39, O-82); `tech/roles-and-security.md` (RS) | 4 N + 3.5 T |
| 9 | Bookings and waitlist | Should | N | Script 13 sections 1 to 4 (BG-01 to BG-29), script 1 O-60 to O-62, script 5 section 7 (G-38 to G-42); EC-35 | 4 N |
| 10 | Guest list and privacy | Must | N + T | Script 13 sections 5 to 7 (BG-30 to BG-48), script 1 O-59; RS-48 to RS-50 | 2 N + 0.5 T |
| 11 | Reports and history | Must | N + T | Script 14 sections 1 to 4 (RA-01 to RA-23), script 1 sections 9 and 11 (O-64 to O-69, O-74 to O-76, O-84); RS-51, RS-52, EC-36 | 3 N + 0.5 T |
| 12 | Outlet setup | Must | N | Script 14 sections 5 to 8 (RA-24 to RA-47), script 1 sections 1, 2 and 10 (O-01 to O-09, O-70 to O-73, O-80, O-81, O-83) | 3 N |
| 13 | Settings | Must (31) / Should (15) | N + T | Script 15 (S-01 to S-46) | 7 N + 1.5 T |
| 14 | The till: installing, offline, the till taking over, sync | Must | T | `tech/till-and-offline.md` (TL, OF, XO, AL, TM, CL), `tech/sync-and-reconciliation.md` (SY) | 9 T |
| 15 | Printers | Must | T | `tech/printer.md` (PR) | 3 T |
| 16 | Cloud Outlet's counter and devices | Must | T | `tech/cloud-outlet.md` sections 3 to 6 | 2 T |
| 17 | Payments, refunds and messages | Must | N + T | `tech/payments-and-messages.md` (PM), script 1 O-53 | 3 T |
| 18 | Platform console | Should | T | `tech/platform-console.md` (PC-01 to PC-38) | 4 T |
| 19 | Full days, whole team | Must | N + T | Script 7 (D-01 to D-56) at Main Outlet, script 9 (CD-01 to CD-41) at Cloud Outlet | 3 h and 2.5 h, about 7 people |
| | **One pass** | | | | **about 52 N + 38 T**, plus the full days |

## 2. People and time

| | Non-tech | Tech |
|---|---|---|
| One pass of every group | 52 h | 38 h |
| First round: learning, setup hiccups, writing issues (× 1.5) | 78 h | 57 h |
| Full days, whole team together (scripts 7 and 9) | 28 h | 11 h |
| Retesting fixes (about +20% of one pass) | 10 h | 8 h |
| **Per round** | **about 116 h** | **about 76 h** |

At about **5 hours of real testing per person per day**, a round fits into **one working week** with **5 non-tech testers, 3 tech testers and a tech lead** (who sets up, triages issues and runs the full days). With 3 non-tech and 2 tech testers it takes about two weeks.

**Suggested split** (one-pass hours):

| Person | Scripts and checklists | Hours |
|---|---|---|
| Non-tech 1, "Cashier" | Scripts 2, 6, 8; script 15 sections 1 to 3 (S-01 to S-20) | ~11 |
| Non-tech 2, "Floor and team" | Scripts 3, 12; script 13 sections 1 to 4; script 15 sections 6 to 8 (S-29 to S-36) | ~12 |
| Non-tech 3, "Guest and kitchen" | Scripts 4, 5; script 13 sections 5 to 7; script 14 sections 1 to 4; script 15 sections 4 and 5 (S-21 to S-28) | ~10 |
| Non-tech 4, "Menu and stock" | Scripts 10, 11; script 15 section 10 (S-42, S-43) | ~10 |
| Non-tech 5, "Owner" | Script 1; script 14 sections 5 to 8; script 15 sections 9, 11 and 12 (S-37 to S-41, S-44 to S-46) | ~8 |
| Tech 1, "Till and devices" | `printer.md`, `till-and-offline.md`, `sync-and-reconciliation.md`, `kitchen-screen.md` | ~13 |
| Tech 2, "Money, Cloud Outlet and guest web" | `money-and-tax.md`, `cloud-outlet.md`, `guest-ordering-security.md`, `devices-and-browsers.md` | ~13 |
| Tech 3, "Payments, security and platform" | `payments-and-messages.md`, `roles-and-security.md`, `edge-cases.md`, `platform-console.md`; the **(Tech)** settings in script 15 | ~12 |

An intern starts with script 1 (to learn the dashboard), then a role script such as 2 or 10, paired with an experienced tester for the first day.

**Order of work:** the Must groups first, then Should. Within a person's list, the role scripts before the back-office scripts. Run the full days (scripts 7 and 9) last, after everyone has finished their own. After the first day, compare real speed with the hours above: if testers are slower than about 4 minutes a step, scale everything.

**Reporting:** every bug is a GitHub issue in this repo, opened with the bug form (`README.md`, `HOW-IT-WORKS.md`). Progress is in `bugs/<name>/progress.md`; the tech lead's view is `TRIAGE.md`.

## 3. Open points

These change what testers should expect. Each is also in `KNOWN-LIMITS.md` where it affects a step.

1. **Features that are locked on the test server.** Unfinished features show with a lock and a reason (`KNOWN-LIMITS.md`, "Not in this release"). The scripts list them as "not in this release" rather than testing them. If the owner wants one in the pilot, it must be finished and switched on first, and its steps written.
2. **Off-by-default features.** Bookings, the online booking page, the waitlist, pre-orders, delivery orders typed in by hand, guest payment and Ask AI are built but off by default. Script 13 needs the booking ones switched on for the test organisation. Decide which of them the pilot uses.
3. **Restaurant SMS and WhatsApp are not live** (locked). Booking confirmations, reminders and "your takeaway is ready" messages won't arrive. On the test server, staff and guest sign-in codes show under the code box instead of arriving by SMS, and staff invites by phone can't arrive (`KNOWN-LIMITS.md`). Real delivery is proved in `GO-LIVE.md` section 6.
4. **The till taking over.** Whether another till takes over by itself when the main till fails, or only when a manager makes it, is still an owner question; the outage switch is off until a practice run (`tech/till-and-offline.md`).
5. **Browser POS table actions.** Since 15 December, moving, joining and moving items work where the cloud runs the tables. Merging bills and credit notes on cloud-made bills are still refused (KG-1, KG-2). The console's feature list still describes joined tables as till-only; the kit tests the 15 December behaviour.
6. **Decision 14 on the till.** The till itself doesn't yet check the hand-marked payment rule (KG-5).
7. **Settings that nothing uses.** About 35 settings are on the screen but no code reads them (list below, as found on 11 December). Hide them or build them; until then they are not tested.

## 4. Settings not tested now

The rest of the settings that something does read, one line per area. Less frequent, or they depend on features not in this release. Script 15 tests the 46 everyday ones.

- **Ordering and POS:** New orders start as · Allow holding orders · Guest details to ask for · Allow changes after the kitchen ticket prints (till only) · Time to void a paid bill.
- **Bills, receipts and printing:** When to print · Allow reprinting bills · Paper size · Second copy caption · Footer message by order type · Copies of each kitchen ticket · Cut the paper after each ticket · Tries before the backup printer · Printer alert thresholds (2).
- **Kitchen:** Kitchen screen layout (till) · Highlight add-ons and notes (till).
- **Guest QR ordering:** Let guests build a cart before pairing · When guests sign in · Time to accept a guest order · Repeat the alert every · Who is alerted · Time to answer a guest request · Guests pay from their phones (guest payment is off by default).
- **Reservations:** Smallest party · Guests per time slot · Gap between bookings · Send reminders (needs SMS or WhatsApp) · Flag likely no-shows · Deposit (3 settings, locked) · Pre-orders (5 settings).
- **Payments and tips:** Payment methods offered · Payment methods when the internet is down (Tech, offline) · Tip pool shares (locked) · Online payment provider.
- **Inventory:** Low stock warning · Count difference that needs approval (2) · Large opening stock needs approval.
- **Staff and attendance:** PIN length · Wrong PIN attempts before lockout · New staff clock in and out · Overtime starts after / Overtime pay rate · Shift swaps need a manager (locked) · PF, ESI and professional tax rates · Show chefs on the tip screen · Let devices find the till on the network.
- **Messages and feedback:** Ask for feedback, its questions and timing (locked) · Quiet hours · Birthday offers (locked) · Offers (locked) · Website look, search listing and address.
- **Node and devices:** Wait before alerting (`tech/till-and-offline.md` AL-06).
- **Not in this release:** loyalty points (4 settings) and referral reward · khata · gift cards · Swiggy and Zomato orders · GST e-invoicing and e-way bill · Google review requests.
- **Removed:** every cash drawer setting (the drawer was deleted on 13 December).
- **Set by the SOBOS team, not by restaurants:** feature switches, AI limits and credit prices, billing and trial days, till sync and timing settings (`tech/platform-console.md`).

## 5. Settings nothing uses yet

Found on 11 December in the backend, the till and the browser POS: the key is on the settings screen but nothing reads it, so changing it does nothing. Recheck before reporting any of these as a bug.

- **Ordering:** Allow open-price items · Allow changing the order type · Extra order fields · Ask for a phone number at the counter · Send to the kitchen on save · Ask for a reason when voiding · How a manager approves.
- **Tax and receipts:** Round GST (per item or on total) · Show HSN codes on the bill · Receipt languages · Keep digital receipts for (days) · Record every reprint · Print a feedback QR on the receipt · Show loyalty points on the receipt · Print the e-invoice QR on the bill.
- **Kitchen:** Ready only when every station is done · Time to undo a bump.
- **Day:** Close the day automatically at.
- **Payments:** Card and UPI surcharge (only checked when saved, never applied to a bill) · Round cash payments · Allow part payment · Accept gift cards · Khata credit limit.
- **Messages:** Tell guests when takeaway is ready · Marketing needs the guest's consent · Which messages go where · Message wording · Sender name or number · Owner alerts on Telegram.
- **Offers and stock:** Reply to reviews automatically · Join loyalty on the first order · Ask for a Google review · Track batches and expiry dates.
- **Website:** Website address.

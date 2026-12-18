# What changed since the first kit

For the manager and the tech lead. The first kit was written on 14 November 2026. Kit version 3 (18 December 2026) adds section 6. Kit version 2 (8 December 2026) covers every product change made in the backend (`backend_api`) and the web, till and waiter apps (`sobos-frontend`) from 15 November to 7 December 2026. Commit IDs are short hashes in those two repositories.

## Which build has what

As of 18 December 2026 the kit tests the **`test` branch** (backend `f12cfdd`, frontend `a0f371ba`, 17 December), which the test server runs. Everything in sections 1 to 6 is on it. Sections 3 and 4 were built on branches and merged into `main` on 9 December (backend `c7180e6`, frontend `fe4fbc73`); since 13 December the branches are `dev`, `test` and `prod`.

Kit version 2 (8 December) was written when `main`, `claude/later-wave` and `codex/cloud-first-execution` differed; that table is in this file's history.

## 1. On `main`: 15 to 25 November

| Date | Change | Commits | What it changed in the kit |
|---|---|---|---|
| 17 Nov | One PIN pad at the till and in POS; a manager's approval is a pop-up; a clearer table turn card | fe `9a1feca` | C-01 to C-06 and M-01 to M-09 use the one pad and the pop-up; W-11 and M-20 the turn card |
| 17 Nov | One bill search box (bill number, customer name or phone) | be `880c1a3`, fe `5d13ab9` | C-62, M-40, O-55 |
| 17 Nov | The card slip number and approval code are kept and shown | be `e21ff7c` | C-14, M-10, O-57, SY-09 |
| 17 Nov | A takeaway's name and phone reach the cloud | fe `9ca656a` | SY-08 |
| 17 Nov | Block-issued invoice numbers carry the outlet and the year; a lease renewal takes the series' current format | fe `d45d18f`, `e479bbb` | MT-44 to MT-48 |
| 17 Nov | Printer code page set; tickets sent as plain characters | fe `3c03b47` | PR-21, PR-23 (a Hindi or Telugu dish name must fall back cleanly) |
| 17 Nov | Node & Devices: edit and remove devices | fe `3a66c95` | O-51 to O-53 |
| 17 Nov | POS counter reaches table release, keeps the Paid dialog, takes cash typed on the keyboard | fe `dc962a3` | M-26 to M-31 |
| 17 Nov | The tables board counts paid tables without failing | be `0189c76` | O-29, O-30 |
| 19 Nov | Background jobs scheduled, worker heartbeats, sync clean-up; the till re-starts its download when its place is too old instead of failing | be `551c304`, fe `3afb597` | Only indirectly: SY-19 to SY-22. The jobs themselves are under "Not covered" in `COVERAGE.md` |
| 24 Nov | Guest pages redesign: dish page, options pop-up, friendlier ordering | fe `65e6c23` | G-04, G-06 to G-08, DB-21 |
| 24 Nov | Dine-in ordering inside a restaurant's own website | be `ca41b25`, fe `98a247a` | O-27, G-50 to G-53, GS-34 to GS-36, DB-26 |
| 25 Nov | Platform operators get sign-in codes by email first, then SMS or WhatsApp; a test server can hold an undelivered code | be `77e0f3e` | PC-01 to PC-03, PM-23; GO-LIVE section 6 checks the production server holds none |
| 25 Nov | `seed_dashboard_more` fills the remaining dashboard screens | be `3dfb720` | `SETUP.md` section 3 |

## 2. On `main`: the cash drawer is off, 2 to 5 December

The owner's decisions of 1 December 2026 (recorded in final_prd, be `03769ee`) split outlets into those with a till and those without, and switched the cash drawer off.

| Date | Change | Commits | What it changed in the kit |
|---|---|---|---|
| 1 Dec | Owner decision 8: POS in a browser takes cash (the first kit expected it to refuse cash) | decision recorded in be `03769ee` | M-28, P-07, P-22; `KNOWN-LIMITS.md` "Removed" |
| 2 Dec | The cash drawer is off unless `SOBOSS_CASH_DRAWER_ENABLED` is set: no opening float, no drawer open or close, no pay in, no safe drop, no Shifts tab, no Cash shift in the waiter app | be `7cc808e`, `3de3f1c`, `a276a17`; fe `3cdcafe`, `af3afff`, `c3f6ae7` | Every drawer step removed. C-02, C-69, W-07, O-04, TL-12 and RS-20 now check the drawer is **gone**. The cash sheet in `AGENTS.md` has no float. `KNOWN-LIMITS.md` "Removed" |
| 2 Dec | A pay out is recorded as a cash expense | be `0f21f2f`, `7e3a44d`; fe `56f2688`, `38f1cb6` | C-67, C-68, M-22, M-43, P-45, D-31, CD-26, SY-14 |
| 2 Dec | Every payment records who took it, where (the till, the waiter app, the browser), the counter, the cash given and the change | be `7c0476a`, `594b7d0`; fe `59875d2`, `0116141` | M-35, M-41, O-56, SY-06, MT-52. The cash sheet has a "Taken or paid by" column |
| 2 Dec | Day end has a Cash summary: Cash taken, Cash refunded, Cash expenses, Expected cash, Counted (optional), Difference; cash by staff member and by where it was taken | be `594b7d0`; fe `af3afff` | M-32 to M-39, D-48 to D-52, CD-35 to CD-38, MT-51 to MT-53 |
| 2 Dec | A till credit note sends the cash refunded; cash handed back is booked | be `f4674cc`; fe `5e3af57` | MT-42, D-29 |
| 5 Dec | X report, Z print and carrying a table forward are removed. The Z is taken in Dashboard → Day end → Take Z report | be `bc3b1d5`; fe `89ebc40` | The two-day carry-forward run of script 7 is gone. PR-15 and TM-04 check X and Z are not on the till. OQ-3 decided; OQ-6 opened |
| 5 Dec | Credit note in a pop-up: a reason is required, a dish goes back only as often as it was sold, one credit note per click | be `4d143ae`; fe `f5b2856` | M-11 to M-16, MT-37 to MT-39 |
| 5 Dec | Tills lease credit-note numbers, so a till can issue a credit note | fe `c1c5ac5` | M-12, MT-44 |
| 5 Dec | A used number named by two reports counts once | be `152fae8` | MT-45, MT-46 |
| 5 Dec | Dashboard floor simplified | fe `76ecb3c` | O-24 to O-30 |
| 5 Dec | Owner's invoice number format from FY 2027-28 recorded (built only on the branches, section 3) | be `7c6a6a1` | MT-49 |

## 3. Outlets with no till, 5 and 6 December (merged 9 December)

In version 2 an outlet with no active paired till counted as a **cloud outlet** (the kit's Cloud Outlet). Since 12 December the mode is stored on the outlet (section 6).

| Date | Change | Commits | What it changed in the kit |
|---|---|---|---|
| 5 Dec | A counter with no till: POS in a browser sells takeaways and runs tables on the cloud; digital receipts (decision 16); an offline cover | be `2e32eb8`, `0e99ed7`, `766830c`; fe `c4eb5fa`, `4c41118`, `641fa5f`, `3bd77a7` | New script 8 (P-01 to P-48); new `tech/cloud-outlet.md` CO-19 to CO-27; KG-1 to KG-4 |
| 5 Dec | An order is refused when a station has no kitchen screen or cloud printer that checked in recently (decision 15) | be `2e32eb8` | P-14 to P-16, K-40, CD-21 to CD-23, CO-01 to CO-07 |
| 5 Dec | Cloud Kitchen screen: station picker, auto-acknowledge, Ready, check-in | be `bb9c8b7`; fe `ac0f01b` | Script 4 section 7 (K-28 to K-42); CO-08 to CO-13; KG-7 |
| 5 Dec | Star CloudPRNT cloud printer: registered with no till, details shown once, routed kitchen tickets | be `d036ae1`; fe `7b3333b` | CO-14 to CO-18, O-52 |
| 5 Dec | Decision 14: card and UPI marked by hand need the right to mark payments by hand and a slip number; Day end shows them as unconfirmed | be `0de21c1`; fe `aefe89c` | C-14 to C-16, P-10 to P-12, W-43, W-71, MT-30 to MT-34, PM-08, RS-07; KG-5 and OQ-4 |
| 5 Dec | Invoice series from FY 2027-28: cloud bills end in `C`, the till's in `L`, other tills `L2` to `L9` | be `9b482c5`; fe `a0179e5` | MT-49 |
| 5 Dec | Day end lists a till that is gone, with the last number the cloud received ("Till lost") | be `5ec3aab`; fe `4e2a041` | MT-50 |
| 5 to 6 Dec | Waiter app orders through the cloud at an outlet with no till | fe `4b1c100`, `0ca0386` | Script 3 section 9 (W-60 to W-72); CO-28 to CO-31 |
| 6 Dec | POS takes guest orders from the cloud's review queue at an outlet with no till | fe `44f763b` | P-35 to P-38, CD-15 to CD-20 |
| 6 Dec | A table's running total includes tax | be `ce4c7dd` | P-17, C-23, MT-63 |
| 6 Dec | POS Billing is one screen at every width; on a phone the bill is a "View bill" bar | fe `24d69f2` | P-04, DB-18 |
| 6 Dec | Node & Devices: Add kitchen station and Add print route open empty | fe `f89d209` | O-52, CO-14 |
| 6 Dec | final_prd: the waiter app stays on the till at a till outlet; wording when the till is off | be `5d6046b` | M-30, OF-17, DB-13 |

## 4. Cloud runs a till outlet's tables, 7 December (merged 9 December)

| Date | Change | Commits | What it changed in the kit |
|---|---|---|---|
| 7 Dec | The cloud runs a till outlet's tables while the internet is up; the till takes over when it goes down and hands back after; a "switching" refusal during the change-over; the waiter app reviews carried tables; late kitchen tickets wait on the till's late list; replication and a drill kit | be `d77e402`; fe `8841ff0`, `f0f6d58` | The **(Cloud runs tables)** mode across scripts 2, 3, 4, 5, 6 and 7; `tech/till-and-offline.md` section 3 (XO-01 to XO-20); GS-30 to GS-33; SY-24, SY-25; KD-21; PR-18, PR-20; KG-6; OQ-5 and OQ-8; round R2-C |

This is switched on only by a shell step on a fresh outlet that has never traded (`SETUP.md` section 1). It is not certified for production, and the revocation of a guest's pairing during an outage is the known risk to check first (XO-14).

## 5. The code behind cash shifts is deleted, 13 December

| Date | Change | Commits | What it changed in the kit |
|---|---|---|---|
| 13 Dec | Cash shifts are deleted from the Cloud, the till, the browser POS and the waiter app, with their settings, permissions and the server switch. The printer no longer opens the cash box | be `52d42ee`, fe `5c84670a` | PR-16 and RS-20 removed; GO-LIVE asks for the cash box key; steps that checked the old screens were gone are reworded, with the same numbers |

## 6. 9 to 17 December

| Date | Change | Commits | What it changed in the kit |
|---|---|---|---|
| 9 Dec | Waiter app: one set of screens at till and Cloud outlets | fe `8e69872b` | Script 3 wording |
| 9 Dec | POS design A in the till and the browser: a dark bar on the left; Dine in (F3), Takeaway (F2), Guest orders and **Bills** (was Orders) in the top bar; a jump box | fe `61c9202c` | C-03, C-04, C-07, C-22, C-23, P-01, P-02, D-02, CD-03; "Orders" → "Bills" |
| 12 Dec | Outlet operating mode stored and chosen at onboarding; only the platform operator changes it, with a reason; a Cloud only outlet can't register a till (`outlet_cloud_only`); outlets added from the dashboard start Cloud only. Labels "Cloud only" and "Local + Cloud" from 15 Dec | be `b32c617`, `1fecd05`; fe `1d35a435` | `SETUP.md` sections 1 and 3, PC-10, PC-27, TL-13, RA-26, O-80; outlet tables in README and TEST-RESTAURANT |
| 12 Dec | Platform console: forgot password; edit and delete tenants, brands and outlets; outlet search and till counts; test-server codes shown under the code box in every app; dashboard subscription panel with Pay now and a grace banner | be `11b1070`, `5939972`; fe `1053e104`, `c20f3192`, `bd718a42` | PC-03, PC-14, PC-25, PC-26, O-83, O-85 |
| 13 Dec | POS in a browser has no idle lock | be `10b2cd7`; fe `81526d92` | P-05, S-44; KNOWN-LIMITS "Removed" |
| 13 Dec | Switch role (on test; not in the product specification) | fe `e61e1207`, `b5498ae9` | O-82 |
| 14 Dec | Product renamed SoBoss → SOBOS (the test server kept some old names on 16 Dec) | be `64ce1de`, `a3993c1`; fe `407ec581` | README, KNOWN-LIMITS |
| 13–15 Dec | AI credit packs (50 for ₹99, 250 for ₹399, 1,000 for ₹1,299; never expire; the payment link lasts 24 hours); Ask AI in Analytics | be `74dd92f`; fe `bdb6159d` | O-84, PC-28, PC-38 |
| 14–15 Dec | Feature switches: the console's Features page, for the whole platform or one organisation. A switched-off feature shows a lock and a reason, never hidden. Unfinished features are locked on the test server | be `e97a1d0`; fe `152563a6` | PC-21, O-81, KNOWN-LIMITS "Not in this release", every "not in this release" note in scripts 5, 10–15 and GS |
| 15 Dec | A Cloud only outlet never refuses an order for kitchen reasons (decision 15 now applies only where a till runs) | be `71a01ef` | P-14 to P-16, P-37, P-38, P-44, CD-21 to CD-23, W-67, K-30, K-40, G-47, CO-01 to CO-07 (CO-06 removed), CO-13, CO-26, XO-18, GO-LIVE |
| 15 Dec | POS notices by mode; a kitchen printer warning per station at Local + Cloud | fe `bea7e268` | PR-41 |
| 15 Dec | Node & Devices at Cloud only outlets: till, print-route and printer parts greyed out, Conflicts and Alerts tabs off, the Star cloud printer hidden; the printer grid gains Use and Till state | fe `cfb7149f` | O-52, CD-04, CO-14 to CO-18 removed |
| 15 Dec | The till setup wizard says "Cloud only" for such an outlet | fe `599f3b5b` | TL-13 |
| 15 Dec | The till reports printer state; managers alerted after "Wait before alerting", only in opening hours, only at Local + Cloud | be `cb9b18f`; fe `599f3b5b` | AL-06 |
| 15 Dec | Dashboard home: mode card, health line, six-step checklist; kitchen-only users land on the Kitchen screen | fe `8be2278a` | O-80, CO-37 |
| 15 Dec | Chef view remembers the station, layout and sound | fe `b50db5cd` | CO-37 |
| 15–16 Dec | Bill print from the browser (HTML) and PDF share; PDF for settled bills only; VOID and unpaid headings; a separate share setting | be `66d60b3`, `e7bba03`; fe `ffc4de4f` | P-50, CO-35, RA-42 |
| 15 Dec | Table actions across both executors: move, join or unjoin, move items where the cloud runs the tables | be `08944f8`; fe `f13d1031` | C-50 to C-52, W-37 to W-39, W-62, P-34, D-09, script 7 scene 5, MT-59, XO-20, CO-21, CO-36; KG-2 narrowed to merging bills |
| 16 Dec | Dashboard fixes: usable stock and re-order levels, suppliers per outlet, impossible booking slots refused and rescheduling, payroll review, staff scope, report margin; sign-in clears the previous user's data; the dashboard bill drawer asks for the slip number | be and fe, 16 Dec | Scripts 11 to 14, O-86 |
| 17 Dec | One Settle dialog everywhere (split is a step inside it); the slip number is required, from Cloud's `hand_marked_tenders`, and methods show "Needs a manager"; POS dialogs for discount, waive, void, walk-out, remove dish, kitchen note, split by items and cancel order; a Table actions menu; ticket buttons Add items, Print bill, Settle; at Cloud only outlets, **Guests left** and **Mark clean & available** | be `f12cfdd`; fe `a0f371ba` | C-25, C-40, C-42, C-55, P-10 to P-12, P-22, P-49, CD-10, CD-12, CO-22, CO-23, S-37, S-38. The till's own settle does not yet enforce decision 14 (KG-5) |

## What changed in the kit itself

**Version 3 (18 December 2026).** No step ID was renumbered or reused.

- **Bugs are GitHub issues** in this repo, opened by the tester with the bug form; the AI checks the problem and writes the text. Progress and the cash sheet stay in `bugs/<name>/`. `TRIAGE.md` holds label rules, saved searches and step progress.
- **Two documents added:** `MANUAL-TEST-STRATEGY.md`, now the plan (groups, priorities, hours, people, open points) pointing at step IDs, and `FEATURE-CHECKLIST.md`, refreshed to 17 December.
- **New scripts 10 to 15** from the strategy's to-do lists: menu (MN), stock and purchasing (IN), staff and payroll (SF), bookings and guests (BG), reports and setup (RA), settings (S-01 to S-46).
- **New steps** in existing files: P-49, P-50, O-80 to O-86, PC-25 to PC-38, TL-13, AL-06, PR-41, CO-35 to CO-37, SY-29, SY-30, PM-29 to PM-33, EC-34 to EC-36, RS-50 to RS-52. **Removed:** CO-06, CO-14 to CO-18.
- **Rewritten for section 6:** the kitchen-refusal steps, table moves, POS names, the Settle dialog, locked features, `SETUP.md` (the `test` branch, stored outlet mode, feature switches, labels), `KNOWN-LIMITS.md` (locked and off-by-default lists, KG-2 narrowed, OQ-9 and OQ-10), `GO-LIVE.md`.

**Version 2 (8 December 2026).**

- **Every step was renumbered.** No result had been recorded against version 1 (`bugs/` held only the example), so nothing pointed at the old IDs. From now on step IDs are never renumbered or reused.
- **Two outlets.** `TEST-RESTAURANT.md` describes Main Outlet (with the till) and Cloud Outlet (no till), the same menu and prices at both, and the same answer sheet.
- **Two modes at Main Outlet.** Steps marked **(till runs tables)** or **(Cloud runs tables)**. Testers tell their AI the mode each round; bug reports and progress record it.
- **New:** script 8 (the counter at Cloud Outlet), script 9 (a full day at Cloud Outlet), `tech/cloud-outlet.md`, this page.
- **Rewritten:** script 7 (no drawer, no carry forward, a Take Z close, totals for both modes), `SETUP.md` (which build, both outlets, the round record), `GO-LIVE.md` (both outlets, both modes, the known gaps), `COVERAGE.md`, `TRIAGE.md` (new step counts, an Outlet column, a Kitchen screen area).
- **Cash sheet** (`AGENTS.md`): no float; who took or paid each amount. The figures to match are C-70 ₹4,627, P-48 ₹1,480, D-50 ₹2,531.50 and CD-36 ₹1,913.
- **`KNOWN-LIMITS.md`**: the drawer, X/Z and carry forward under "Removed"; known gaps KG-1 to KG-7; open questions OQ-1 to OQ-8 (OQ-3 decided).

## Not done in the product, worth knowing before testing

- The till's own settle does not check decision 14 (KG-5).
- The console's feature list still describes joined tables in the browser POS as till-only; they work since 15 December.
- Sign-in codes show on screen on the test server since its settings were corrected on 18 December (they were missing on 17 December). It still sends no SMS, so staff invites by phone can't arrive there (`KNOWN-LIMITS.md`).
- There is no seed for Cloud Outlet. The tech lead builds it by hand (`SETUP.md` section 3).
- The developers' own manual tests for the later wave (W01 to W13 in `sobos-frontend`) are marked NOT RUN in that repository. This kit is the first run.

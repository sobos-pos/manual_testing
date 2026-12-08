# What is tested where

For the manager and the tech lead. Use it to answer "is this covered?" and to find the steps to re-run after a fix. Step IDs are those of kit version 2 (8 December 2026).

Step prefixes: **O** owner · **C** cashier at the till · **W** waiter · **K** kitchen · **G** customer · **M** manager · **D** full day at Main Outlet · **P** counter at Cloud Outlet · **CD** full day at Cloud Outlet · and the tech checklists **PR** printer · **TL OF XO AL TM CL** till, offline and takeover · **SY** sync · **MT** money · **KD** kitchen display · **CO** Cloud Outlet · **GS** guest security · **PM** payments and messages · **RS** roles · **EC** edge cases · **DB** devices · **PC** platform console.

## By part of the product

| Part of the product | Non-tech scripts | Tech checklists |
|---|---|---|
| Signing in: dashboard, till PIN, POS, waiter app, guest code | O-01, C-01 to C-06, P-01, P-05, W-01 to W-07, W-60, G-13 | RS-35 to RS-44, TL-05 to TL-07, PM-16 to PM-20 |
| Business details, outlets, hours, bank | O-02, O-06 to O-10 | RS-38, EC-24, PC-06 to PC-12 |
| Menu: dishes, sizes, add-ons, photos, prices, sold out | O-11 to O-23, W-19, W-20, G-02 to G-08, D-24 to D-27 | SY-11, SY-15, OF-13, OF-14, PM-26 to PM-28, EC-11, EC-23 |
| Rooftop and Main Hall prices | O-22, C-53, W-18, D-21 to D-23, CD-13, CD-14 | MT-58, MT-59, MT-60 |
| Tables, sections, QR stickers, assignments, status board | O-24 to O-30, C-23 to C-25, W-08 to W-11 | GS-08, SY-10, SY-16 |
| Taking a table order | C-23 to C-29, W-10 to W-17, P-17 to P-18, W-61 to W-64, D-09 to D-12, CD-08 | EC-08, EC-09, OF-01 |
| Takeaway (pay first, name, token) | C-07 to C-22, P-06 to P-13, W-50 to W-52, D-05 to D-08, CD-05 to CD-07 | MT-16, PR-04, SY-08 |
| Kitchen tickets, stations, timers, ready, served (till) | K-01 to K-27, W-32, W-36, D-08, D-12 | KD-01 to KD-21, PR-05 to PR-08 |
| Cloud Outlet's Kitchen screen and cloud printer | K-28 to K-42, P-03, P-08, CD-02, CD-07, CD-21 to CD-23, CD-30 | CO-01 to CO-18, DB-08, DB-09, RS-34 |
| No kitchen, no order (decision 15) | P-14 to P-16, P-37, P-44, W-67, G-47, K-40, CD-21 to CD-23 | CO-01 to CO-07, CO-16, CO-17, XO-18 |
| Cancelling a dish or an order after the kitchen has it | C-28, W-33, W-34, M-05, M-06, P-19, P-20, D-11 | RS-03, KD-10, PR-08 |
| The bill: GST, service charge, packaging, round off | C-07, C-11, C-13, C-30, C-44, C-47, C-53, P-06, P-21, W-41, W-43, D-13, D-20, D-23, CD-10 | MT-01 to MT-16, MT-63, PR-01 to PR-04 |
| The same bill at the till and on the cloud | P-06 to P-31 (against the answer sheet), CD-05 to CD-24 | MT-01, MT-02, CO-20 |
| Discounts and removing the service charge | C-32 to C-39, M-01 to M-04, P-24 to P-28, D-28, CD-11 | MT-11, MT-13, MT-17 to MT-22 |
| Paying: cash and change, UPI QR, in parts, split | C-09 to C-12, C-30, C-38, C-40 to C-46, P-07, P-09, P-22, P-31 to P-33, W-42, W-44, W-46, W-70, D-14, CD-24 | MT-23 to MT-29, PM-01 to PM-07, EC-07 |
| Card and UPI marked by hand (decision 14), unconfirmed | C-14 to C-16, M-10, P-10 to P-12, W-43, W-44, W-71, D-07, D-14, CD-12 | MT-30 to MT-34, PM-08, RS-07, RS-26, CO-23, CO-31 |
| Moving and joining tables, moving dishes, separate bills | C-50 to C-52, C-55, P-33, P-34, W-37 to W-39, W-62, D-09, D-22 | MT-24, MT-59, EC-12, XO-20 |
| Guests ordering from their phones | G-01 to G-34, G-43 to G-49, W-21 to W-31, W-63 to W-66, C-56 to C-60, P-35 to P-38, M-18, M-19, D-15 to D-20, CD-15 to CD-20 | GS-01 to GS-29, EC-13 |
| Guest pages redesign: dish page, options pop-up | G-04, G-06 to G-08 | DB-21 |
| Ordering inside the restaurant's website | O-27, G-50 to G-53 | GS-34 to GS-36, DB-26 |
| Guest requests (water, bill, ready to order) | G-10, G-20, W-29, W-30, D-19, CD-19 | EC-31 |
| Takeaway by QR, guests paying from their phones | G-35 to G-37, G-21, G-49 | GS-37 to GS-47 |
| Correcting bills: void, walk-out, credit note, refund | C-64, C-66, M-07, M-08, M-11 to M-17, P-29, P-30, P-39, P-40, D-29, D-30, CD-25 | MT-35 to MT-43, PM-11 to PM-15, PR-14 |
| Bill numbers and series | C-65, O-72, O-73, M-36, CD-37 | MT-44 to MT-50, SY-02, SY-24, OF-16, EC-18 |
| Cash: pay outs as expenses, who took the cash, cash summary | C-67 to C-70, M-22, M-35, M-43, P-45, P-48, D-31, D-50, D-51, CD-26, CD-36, CD-38 | MT-51 to MT-53, SY-06, SY-14, CO-27, OF-15 |
| The drawer, X report and carry forward are gone | C-02, C-10, C-69, M-33, P-01, W-07, O-04, O-58, D-02, D-49 | TL-12, PR-15, RS-20, TM-04 |
| Closing the day in Day end (Take Z report) | M-32 to M-39, P-46, P-47, D-48 to D-52, CD-35 to CD-38 | MT-54 to MT-56, TM-01 to TM-04, CO-32, CO-33 |
| Manager approvals: PIN pop-up at the till, sign-in on the cloud | M-01 to M-09, C-39, P-27, P-28, W-33 | RS-03, RS-08, MT-18, XO-19 |
| POS in a browser at Main Outlet | M-26 to M-31 | RS-41, PR-17, PR-19, OF-17 |
| The counter at Cloud Outlet (POS) | P-01 to P-48 | CO-19 to CO-27, DB-18 |
| Waiter app at Cloud Outlet (cloud mode) | W-60 to W-72, CD-01, CD-08, CD-31 | CO-28 to CO-31, DB-13 |
| Internet down at Main Outlet (till runs tables) | D-32 to D-44, K-25, W-54, W-56, M-30 | OF-01 to OF-17, SY-19 to SY-22 |
| The till taking over and handing back (Cloud runs tables) | D-34, D-36, D-42, K-25, K-26, W-55, W-57, G-25 | XO-01 to XO-20, GS-30 to GS-33, SY-24, SY-25, KD-21, PR-18, PR-20, EC-06 |
| Internet down at Cloud Outlet | P-41 to P-44, W-72, G-48, CD-27 to CD-34 | CO-24 to CO-26, CO-30, CO-13 |
| The till and the dashboard holding the same records | O-54 to O-58, M-34 to M-36, D-43, D-54 | SY-01 to SY-28 |
| Bills, payments and expenses in the dashboard | O-55 to O-58, O-63, M-40 to M-44 | SY-01 to SY-09, SY-14 |
| Customers | O-59, C-48 | RS-31, RS-48, RS-49, EC-28 |
| Bookings and the waitlist | O-60 to O-62, G-38 to G-42, M-25, D-45 to D-47 | EC-19, PM-21 |
| Stock: purchase, receive, recipe, sale, wastage, count | O-40 to O-50 | SY-12, EC-28 |
| Staff: invite, roles, till PINs, removal | O-31 to O-37, M-21, M-23 | RS-01 to RS-26, RS-44, OF-11, OF-12, PM-19 |
| Roster, attendance, leave, payroll | O-38, O-39, W-06, W-73 to W-77, M-24 | OF-07, SY-13 |
| Reports and exports | O-64 to O-69, M-34 | MT-57, SY-26 to SY-28, EC-29, EC-30 |
| Settings, order reasons | O-70 to O-73 | SY-16, SY-17, KD-04, CO-06 |
| Devices: the till, kitchen stations, cloud printers, alerts | O-51 to O-53, CD-04 | TL-01 to TL-12, AL-01 to AL-05, PR-29 to PR-40, CO-14, CO-15 |
| Printing | — (the tech team's) | PR-01 to PR-40, KD-13, KD-14, CO-14 to CO-18 |
| Who can do what | C-14, C-16, C-64, C-66, C-74, W-07, M-04, M-17, P-02, P-10, P-27 | RS-01 to RS-34 |
| History of changes | O-74 to O-76, M-45, D-55, CD-41 | RS-45, RS-46 |
| Messages: SMS, WhatsApp, email, notifications | W-01, O-05, O-31, G-39 | PM-16 to PM-25, EC-31, EC-32 |
| Two people doing the same thing at once | C-71, W-16, W-46, G-16, G-32, G-41, P-13 | EC-01 to EC-14, KD-07, CO-09 |
| Phones, tablets, screen sizes, browsers | O-77, P-04, W-58, K-27, K-42 | DB-01 to DB-29 |
| Platform console | — | PC-01 to PC-24 |
| Importing menus, customers and stock | — | EC-27, EC-28 |

## Changes since the first kit (14 November to 8 December 2026)

Each product change, and where kit version 2 tests it. Dates and commits are in `WHAT-CHANGED.md`.

| Change | Steps |
|---|---|
| Two outlet profiles: Main Outlet with a till, Cloud Outlet without | O-02, O-52, P-01 to P-48, W-60 to W-72, K-28 to K-42, G-43 to G-49, CD-01 to CD-41, CO-01 to CO-34, PC-10 |
| Cash drawer switched off: no float, open, close, pay in, safe drop, Shifts tab, Cash shift | C-02, C-69, W-07, O-04, O-35, M-35, TL-12, RS-20 |
| Pay outs become cash expenses | C-67, C-68, M-22, M-43, P-45, D-31, CD-26, SY-14, CO-27 |
| Who took each payment, from where, cash given and change | M-35, M-41, O-56, D-43, D-50, CD-36, SY-06, MT-52 |
| Day end Cash summary and optional counted cash | M-35, M-37, P-46, D-50, D-51, CD-38, MT-51, MT-53, EC-20 |
| X report, Z print and carry forward removed; the Z is taken in Day end | C-69, M-32 to M-38, D-48 to D-52, PR-15, TM-04, MT-55 |
| Browser POS takes cash (decision 8) | M-28, P-07, P-22 |
| Credit note pop-up: reason required, per-dish cap, one per click; tills lease credit-note numbers | M-11 to M-16, D-29, MT-37 to MT-39 |
| Card and hand-marked UPI need the manager's right and a slip (decision 14); unconfirmed in Day end | C-14 to C-16, M-10, M-34, P-10 to P-12, W-43, W-71, MT-30 to MT-34, PM-08, RS-07 |
| No order without a reachable kitchen (decision 15) | P-14 to P-16, P-37, W-67, K-40, CD-22, CO-01 to CO-07 |
| Digital receipts at an outlet with no receipt printer (decision 16) | P-07, CO-18, CO-19 |
| Cloud Kitchen screen; Star CloudPRNT cloud printer | K-28 to K-42, O-52, CO-08 to CO-18 |
| Tables at Cloud Outlet run on the cloud; guest orders in POS from the cloud's review queue | P-17 to P-38, CD-08 to CD-25 |
| Waiter app Cloud ordering at outlets with no till | W-60 to W-72, CO-28 to CO-31 |
| Table running total includes tax | P-17, D-21, MT-63 |
| POS Billing as one screen at every width (phone: "View bill" bar) | P-04, DB-18 |
| Cloud runs tables at a till outlet: takeover, hand-back, "switching", carried-table review, late tickets | D-34, D-36, D-42, XO-01 to XO-20, GS-30 to GS-33, KD-21, PR-20 |
| Invoice series from FY 2027-28 (`C`, `L`, `L2` to `L9`); "Till lost" in Day end | MT-49, MT-50, EC-18 |
| One PIN pad; manager approval as a pop-up; table turn card with "Seat anyway" | C-01 to C-06, C-31, M-01, M-02, M-20, W-11 |
| One bill search box (number, name or phone) | C-62, M-40, O-55 |
| Card slip number and approval code kept and shown | C-14, M-10, M-41, O-57, SY-09 |
| Guest pages redesign: dish page, options pop-up, Undo | G-04, G-06 to G-08, DB-21 |
| Dine-in ordering inside a restaurant's own website | O-27, G-50 to G-53, GS-34 to GS-36, DB-26 |
| Platform operator sign-in codes by email | PC-01 to PC-03, PM-23 |
| Background jobs; till re-bootstrap after a too-old sync cursor | SY-19 to SY-22 (indirectly) |
| Dashboard floor simplified | O-29, O-30 |
| Seed for more dashboard screens (`seed_dashboard_more`) | `SETUP.md` section 3 |

## Not covered by this kit

These need their own proof, outside manual testing. They are listed so nobody assumes otherwise.

- Load: many outlets and many orders at once.
- Backups, restoring from a backup, and disaster recovery.
- The till's installer signing, automatic updates and rollback.
- A security review by a specialist (this kit checks behaviour, not code).
- The background workers themselves (the jobs added on 19 November); their effects show only indirectly.
- Features in `KNOWN-LIMITS.md` under "Not in this release".

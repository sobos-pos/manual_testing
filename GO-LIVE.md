# Go-live sign-off

SoBoss goes to a real restaurant only when every condition on this page is met on the **release build**: the exact versions written in the final round's record in `SETUP.md` section 2. A fix after that means a new build, a new round, and this page again.

Ask an AI "go-live check" (see `AGENTS.md`) for a report of what stands in the way. People tick the boxes; the AI does not.

First write down what is going live. The rest of the page depends on it.

| | Answer |
|---|---|
| Pilot outlets with a till (like Main Outlet) | |
| Pilot outlets with no till (like Cloud Outlet) | |
| Mode of each till outlet: till runs tables, or Cloud runs tables (OQ-8) | |
| Release build: backend branch and commit | |
| Release build: dashboard, POS and guest app branch and commit | |
| Release build: till app and waiter app versions | |

A pilot outlet with no till needs a build with Cloud Outlet support. `main` of 5 December 2026 has none (`SETUP.md` section 1).

## 1. Everything was tested

- [ ] Every step of scripts 1 to 6 and 8 has a result from at least one tester in round R1 or later. No step is "not run". Script 8 and the Cloud Outlet sections of scripts 3, 4 and 5 may be left only if no pilot outlet has no till.
- [ ] Every item of every `tech/` checklist has a result. Skipped is allowed only for: the "Two tills" items and the guest-payment items if the pilot does not use them; `tech/cloud-outlet.md` if no pilot outlet has no till; the CO cloud-printer items if no Star CloudPRNT printer is used; the **(Cloud runs tables)** items if no till outlet goes live in that mode.
- [ ] If a till outlet goes live with **(Cloud runs tables)**: round R2-C was run (`HOW-IT-WORKS.md`), and `tech/till-and-offline.md` section 3 (XO-01 to XO-20) and `tech/guest-ordering-security.md` GS-30 to GS-33 all have results.
- [ ] Every **Blocked** step was unblocked and run, or the owner accepts in writing below why it was not.
- [ ] Every **Not there** step is explained by `KNOWN-LIMITS.md`, or has a bug.

## 2. No serious bug is open

- [ ] No open P0.
- [ ] No open P1.
- [ ] Every P0 ever raised has **Retest passed**, by the tester who found it.
- [ ] The owner has read the list of open P2 bugs and accepts going live with them.
- [ ] No bug is waiting as "Needs owner decision".
- [ ] Every **Known gap** bug is answered in section 8: built and retested, or accepted by the owner for the pilot.

## 3. The money is right

On the release build:

- [ ] The answer check passes at every kind of outlet going live: order A is ₹785 and T1 is ₹483, on the till and in the waiter app (Main Outlet), and in POS and the waiter app (Cloud Outlet).
- [ ] Every standard order on the answer sheet (A to K, T1 to T3) was rung up on the till **and** in Cloud Outlet's POS, and both matched the sheet to the paisa (`tech/money-and-tax.md` MT-01).
- [ ] **Main Outlet's day:** script 7 was run from opening to the next morning in the mode Main Outlet goes live in. Day end, the dashboard's sales summary and the testers' cash sheets agree:
  - **(till runs tables):** 10 bills, ₹10,564.00 collected, expected cash ₹2,531.50;
  - **(Cloud runs tables):** 9 bills, ₹9,652.00 collected, expected cash ₹2,531.50.
- [ ] **Cloud Outlet's day:** script 9 was run from opening to the next morning. 8 bills, ₹6,244.00 collected, expected cash ₹1,913.00, card ₹1,476.00 shown as unconfirmed.
- [ ] The figures above were reached with OQ-1 and KG-1 answered. If the owner's answer changes a figure (script 7's ₹2,647.00 if D-29 cannot be done, script 9's ₹6,259.00 if OQ-1 keeps ₹1,491), the new figure is written here and was the one matched: ______
- [ ] Every cash payment in Day end shows who took it and where (the till, the waiter app, POS in a browser), and "Cash taken by staff member" adds up to Cash taken (MT-52).
- [ ] The Z report was taken in Dashboard → Day end for each day of scripts 7 and 9, and could not be taken twice (MT-56).
- [ ] No bill number or credit-note number was repeated in any round, at either outlet.
- [ ] Day end showed no "Till lost" section at the end of the final round, or each entry is explained (MT-50).

## 4. It keeps working when things fail

On the release build:

**Main Outlet (till runs tables)**

- [ ] Internet off for 20 minutes during service (script 7, scene 8): the till, the waiter app and the kitchen kept working, and every offline bill reached the dashboard once.
- [ ] Internet off for an hour or more with at least 30 bills (`tech/till-and-offline.md` OF-10): the same.
- [ ] The till was killed during a settle and the PC restarted (TL-09, TL-10): nothing lost, nothing doubled.

**Main Outlet (Cloud runs tables)**, only if a till outlet goes live in this mode

- [ ] The till took over within the stated window and never sooner than 30 seconds after its last answered offer (XO-03).
- [ ] During the change-over, table changes were refused with the "switching" message and nothing was written (XO-04, XO-05).
- [ ] Hand-back came only after at least 60 seconds of steady internet with everything sent, and the day's bills and payments appeared once (XO-09, XO-11, SY-24).
- [ ] A guest's pairing revoked on the till during the outage stayed revoked after hand-back (XO-14). **This is the known risk of the Cloud-first build; if it fails, this mode does not go live.**
- [ ] A ticket that reached the till late was held on the late list and printed only by a person's choice (XO-17, PR-20).

**Cloud Outlet**

- [ ] The counter's internet was cut and moved to the backup hotspot during script 9's outage scene (CD-27 to CD-34): POS said "No internet" and promised nothing, the waiter on mobile data carried on, and every bill appeared once.
- [ ] A payment or order sent the moment the internet dropped produced one result, never two (CO-25, CO-30, PM-07).
- [ ] A station with no Kitchen screen or cloud printer open refused orders by name, and took them again as soon as a screen came back (CO-02, CO-17, K-40).

**Both**

- [ ] The kitchen printer was switched off and on mid-service: tickets printed once, none lost (PR-29, PR-30).

## 5. The real hardware

- [ ] `tech/printer.md` passed on the same printer models, paper width and connection type the pilot outlet uses.
- [ ] The cash box opens on cash only, if the printer drives one (PR-16). There is no drawer screen to test any more.
- [ ] The waiter app passed on the phone models the pilot outlet's waiters use, at the till outlet (on Wi-Fi) and at the cloud outlet (on mobile data) (DB-10 to DB-14).
- [ ] The till passed on a PC no faster than the pilot outlet's.
- [ ] At a pilot outlet with no till: the Kitchen screen passed on the tablets the kitchen will use, with screen sleep off, for a full service (DB-08, DB-09). If a Star CloudPRNT printer is used, CO-14 to CO-17 passed on that model.
- [ ] At a pilot outlet with no till: the outlet has a backup internet connection for the counter and the kitchen tablets (CO-26).

## 6. The outside services, live

These cannot be proved on test data. Do each once, for real, before the first guest.

- [ ] Razorpay in **live** mode: one ₹1 UPI payment on the till's QR, confirmed by itself.
- [ ] At a pilot outlet with no till: one ₹1 UPI payment by QR in POS, confirmed by itself.
- [ ] That ₹1 refunded: from a credit note at the till outlet; from Dashboard → the bill → Refund at a cloud outlet (KG-1). The refund arrived.
- [ ] A staff sign-in code arrived by SMS on a real number, from the approved sender.
- [ ] The WhatsApp fallback delivered a code when SMS was switched off (if WhatsApp is set up).
- [ ] A platform operator sign-in code arrived by email (PC-01, PM-23). The production server holds no fallback code (`SOBOSS_OTP_SERVER_FALLBACK` unset; PC-03).
- [ ] A dish photo uploaded in production shows on the guest menu.
- [ ] If the restaurant's own website takes orders: the embedded menu orders end to end on the live website, on a phone (G-50 to G-53).
- [ ] The production restaurant has no demo staff, demo dishes or test bills, and its first bill number starts where the owner expects. Each outlet has its own invoice code.
- [ ] The outlet's legal name, GSTIN, FSSAI number and address print correctly on a bill, and show on the digital receipt at an outlet with no receipt printer.
- [ ] The server has `SOBOSS_CASH_DRAWER_ENABLED` unset (the drawer stays off).

## 7. Open questions are decided

From `KNOWN-LIMITS.md`. Each needs the owner's answer before going live. OQ-3 is already decided (the day is closed in Day end).

| ID | Question | Decision | Decided by, date |
|---|---|---|---|
| OQ-1 | Is the service charge recalculated after a discount? (order E: ₹1,476 or ₹1,491) | | |
| OQ-2 | Should a booked table show as Reserved on the till and the waiter app? | | |
| OQ-4 | Who may take card payments? Should pilot cashiers and waiters hold the right to mark payments by hand (decision 14)? | | |
| OQ-5 | Is the waiter's QR the only way guests prove they are seated while the cloud runs a till outlet's tables? | | |
| OQ-6 | Can the day stay open while a table is still eating at day end? | | |
| OQ-7 | Are digital receipts alone acceptable under GST at an outlet with no receipt printer? (CA to confirm) | | |
| OQ-8 | Which mode each till outlet goes live in: till runs tables, or Cloud runs tables | | |

## 8. Known gaps are answered

From `KNOWN-LIMITS.md`. For each: built and retested (write the build), or accepted for the pilot with the workaround staff will use.

| ID | Gap | Built in, or accepted with this workaround | Decided by, date |
|---|---|---|---|
| KG-1 | No credit note for a bill the cloud made (refund from the dashboard instead) | | |
| KG-2 | Where the cloud runs the tables: no move, join, move dishes or merge bills | | |
| KG-3 | Where the cloud runs the tables: amount-only discounts, no walk-out, no single-dish cancel from a sent round, manager signs in instead of a PIN pop-up | | |
| KG-4 | "Add guest" only on the till's POS | | |
| KG-5 | The till does not enforce decision 14 (manager's right and slip for card or hand-marked UPI) | | |
| KG-6 | Carried-table review only in the waiter app (Cloud runs tables) | | |
| KG-7 | Cloud Outlet's Kitchen screen shows no table or "Takeaway" | | |

## 9. The pilot outlet is ready

- [ ] Its menu, prices, taxes, service charge and packaging charge were entered and read back by the owner.
- [ ] Every staff member has their own login, and every till user their own till PIN, and each has clocked in once.
- [ ] The roles match the owner's answer to OQ-4: the people who may take card or mark UPI by hand hold that right; no one else does.
- [ ] The cashier and one waiter have each run a practice sale, a practice cash payment with change, and a practice pay out.
- [ ] The manager has done one approval, one credit note (or one dashboard refund at a cloud outlet) and one Day end with Take Z report.
- [ ] At a pilot outlet with no till: the kitchen staff know a closed or sleeping Kitchen screen stops orders for their station.
- [ ] Someone on the tech team is reachable during the first week's opening hours.

## Sign-off

| | Name | Date | Signature or "approved" |
|---|---|---|---|
| Release build (backend, web, till, waiter app) | | | |
| Tech lead: sections 1 to 6 are true | | | |
| Manager: the testers' results are complete | | | |
| Owner: sections 7 and 8 are answered; go live | | | |

Accepted exceptions (anything above left unticked, and why):

-

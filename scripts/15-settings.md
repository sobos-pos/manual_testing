# Script 15: Settings: change it, check it, change it back

**You are:** Meera, the manager, changing one restaurant setting at a time. Priya (cashier) or a teammate checks the effect at the till and in Cloud Outlet's POS.
**You need:** the dashboard on a laptop with the manager login (sent privately), the till at Main Outlet, Cloud Outlet's POS in a browser, a phone for the customer's menu and the waiter app, and [the test restaurant page](../TEST-RESTAURANT.md). Steps marked **(Tech)** need the printer and are for the tech team.
**Teammates:** a cashier at the till. A waiter and a customer for section 5.
**Time:** about 8 hours (about 10 minutes a setting, 15 for a Tech one, change-back included). Split it over several days.

These 46 settings are the ones an owner or manager changes or relies on day to day. S-01 to S-46 are the same settings, in the same order, as S-1 to S-46 in `MANUAL-TEST-STRATEGY.md`.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "S-xx not there". If you can't do a step, say "S-xx blocked". If a setting shows a lock with a reason, say "S-xx known: locked".

## How to run each step

1. **One setting at a time.** Find it in Dashboard → Settings by the name in bold. Write down the old value before you change it.
2. **Check the effect at both outlets** on the screens the step names, with the standard orders in `TEST-RESTAURANT.md`. A figure that differs is a bug.
3. **Change it back** and check the old behaviour is back before anyone touches the next setting. Never leave a setting changed overnight, and never take the day end while one is changed.
4. **Cloud Outlet and guest phones** see a change at once (reload the page). **The till** picks it up on its next refresh: wait about a minute and reopen the screen. If the till still shows the old behaviour after a few minutes, that is a finding, not a pass.
5. Settings that change money must give **the same figure at the till and at the cloud**.
6. Where two settings must both allow something, change only the one named.
7. At Cloud Outlet a discount can only be an amount (KG-3): use the rupee figure the step gives.

## 1. Ordering and approvals

| Step | Do this | Check |
|---|---|---|
| S-01 | **Order types this outlet takes**: turn off "Counter and takeaway", keep dine-in. | POS has no Takeaway (or shows it locked). Dine-in tables, the waiter app and table QR ordering are unaffected. Back on: all return. |
| S-02 | **Minimum order value**: ₹200 instead of none. | A takeaway of 1 Masala Chai is refused with a "below minimum order" message. **Order T1** goes through. A table order is not affected. |
| S-03 | **Largest bill discount without approval**: 5% instead of no limit. | On **order E**: 5% off (₹71) needs no manager; 10% off (₹142) asks for one (manager PIN at the till; a manager signs in at Cloud Outlet). |
| S-04 | Put S-03 back first. **Discounts above this amount need a manager**: ₹100 instead of ₹500. | Order E with ₹142 off asks for a manager; ₹50 off doesn't. |
| S-05 | **Voids above this amount need a manager**: ₹100 instead of ₹500. | Voiding the **order K** bill (₹139) asks for a manager. Voiding an unpaid takeaway of 1 Masala Chai (₹74) doesn't. |
| S-06 | **Cancelling after the kitchen ticket needs a manager**: off instead of on. | On **order A**, a cashier cancels a dish already sent without a manager; the kitchen still gets the cancel. Back on: it asks for a manager. |
| S-07 | **Largest item discount without approval**: 5% instead of no limit. | On one Butter Chicken (₹360): 5% off (₹18) needs no manager; 10% off (₹36) asks for one, at the till and in POS. |
| S-08 | **Combine a table's orders into one bill**: off instead of on. | At the till, orders B and K on one table, then Print bill: two separate bills. Back on: one bill. At Cloud Outlet, tell your AI what you see. |

## 2. Tax, charges and rounding

| Step | Do this | Check |
|---|---|---|
| S-09 | **Service charge**: 5% instead of 10%. | Order A on a table: service charge ₹34.00, GST ₹35.70, round off +₹0.30, **To pay ₹750**. Takeaway T1 has none. The till, POS, waiter app and customer's phone agree. |
| S-10 | **Service charge applies to**: dine-in and takeaway, instead of dine-in only. | Order T1: service charge ₹45.00, packaging ₹10, GST ₹25.25, round off −₹0.25, **To pay ₹530**. Table orders are unchanged. |
| S-11 | **Charge GST on the service charge**: off instead of on. | Order A: service charge ₹68.00, GST only on the dishes (₹34.00), **To pay ₹782**, no round-off line. |
| S-12 | **Menu prices include GST**: on instead of off. | Order A: dishes still ₹680, with GST shown as included, so To pay is less than ₹785. The same figure at the till and the cloud. Back off: ₹785. |
| S-13 | **Packaging charge**: ₹20 instead of ₹10. | Order T1: packaging ₹20.00, GST ₹23.50, round off +₹0.50, **To pay ₹494**. Order A unchanged. |
| S-14 | **Round off the bill total**: off instead of on. | Order A **₹785.40** with no round-off line; order K **₹138.60**. Back on: ₹785 and ₹139. |
| S-15 | **Round the total**: "always up" instead of nearest rupee. | Order A **₹786** (+₹0.60); order B **₹434** (+₹0.86). Back: ₹785 and ₹433. |
| S-16 | **GST composition scheme**: on instead of off. | Order A has no GST lines and is a bill of supply, not a tax invoice: ₹680 + ₹68 service charge = **₹748**. Back off: ₹785. |

## 3. Bills, receipts and printing

At Main Outlet, check the till's printer. At Cloud Outlet bills print from the browser and there is no receipt printer.

| Step | Do this | Check |
|---|---|---|
| S-17 | **(Tech)** **Print the receipt automatically**: off instead of on. | Paying order K prints nothing by itself; Print bill prints it. Back on: it prints after payment. |
| S-18 | **(Tech)** **Print the bill only once it is paid**: on instead of off. | On a table, Print bill prints nothing until it is paid; paying prints it. Back off: the unpaid bill prints when it is cut. |
| S-19 | **(Tech)** **Receipt layout**: footer "Thank you, visit again", address hidden, kitchen ticket number shown. | The printed bill and the bill on screen show the footer and ticket number and no address. GSTIN, FSSAI and invoice number still print. Back: the old layout. |
| S-20 | **(Tech)** **Copies of each bill**: 2 instead of 1. | At the till, paying order K prints two copies. Back: one. |

## 4. Kitchen

| Step | Do this | Check |
|---|---|---|
| S-21 | **Warn about a ticket after**: 2 minutes instead of 15. | Send order A and wait. At Main Outlet the ticket on the kitchen display turns "Aging" after 2 minutes. At Cloud Outlet the Kitchen screen card turns amber by 2 minutes. |
| S-22 | **Mark a ticket late after**: 3 minutes instead of 20. | At Main Outlet the ticket turns "Late" (red, with a sound) at 3 minutes. At Cloud Outlet, tell your AI what the Kitchen screen does. |
| S-23 | **(Tech)** **Reprint the whole ticket on a change**: on instead of off. | Add a dish to an order whose ticket has printed: the kitchen printer prints the whole order again. Off: only the new dish. |

## 5. Guest QR ordering

| Step | Do this | Check |
|---|---|---|
| S-24 | **Who can order from a table**: first "Anyone at the table can order", then "Staff only", instead of "A waiter pairs the table". | Anyone: a customer orders with no pairing. Staff only: the customer can read the menu but not order; the waiter app still can. Back: a waiter must pair first. |
| S-25 | **Waiter reviews guest orders**: off instead of on. | A customer's round goes straight to the kitchen, with no waiting and no accept step. Back on: it waits for the waiter. |
| S-26 | **Guest request buttons**: remove "Bring water". Then remove all. | The customer's phone no longer shows "Bring water"; "Call the waiter" still alerts the waiter app. With all removed, no request buttons. Put them back. |
| S-27 | **Guest sign-in**: "Required before ordering" instead of "Optional". | The customer is asked for a phone number and code before adding to the cart. Optional: they can skip it. |
| S-28 | **How guests prove they are seated**: "Table PIN" instead of "Waiter shows a QR code". | At Main Outlet **(till runs tables)** the customer types the 4-digit table PIN instead of scanning the waiter's QR. At Cloud Outlet there is no PIN option: waiter QR only (OQ-5). |

## 6. Tables

| Step | Do this | Check |
|---|---|---|
| S-29 | **Cleaning time**: 1 minute instead of 5. | Pay order A: the table shows Cleaning on the till, waiter app and dashboard for about a minute, then free. Back to 5: Cleaning for 5 minutes. |
| S-30 | **Release a booked table after**: 2 minutes instead of 15. Needs bookings on (script 13). | Book a table a few minutes ahead and don't arrive: about 2 minutes after the time the table is freed and the booking is a no-show. Back to 15. |

## 7. Bookings

These need bookings and the online booking page switched on (script 13, "Before you start").

| Step | Do this | Check |
|---|---|---|
| S-31 | **Take reservations**: off instead of on. | Reservations won't create a booking; the online booking page says bookings are not being taken. Back on: both work. |
| S-32 | **Booking slots every**: 60 minutes instead of 30. | The booking page and Availability show hourly times only. Existing bookings are unaffected. Back to 30. |
| S-33 | **Largest party**: 6 instead of 12. | A booking for 8 is refused with a clear message on the booking page and in the dashboard; 6 works. |

## 8. Hours and the business day

| Step | Do this | Check |
|---|---|---|
| S-34 | **Opening hours** for one weekday: close 2 hours earlier. | The booking page shows the new hours and no slots after the new closing time; Availability agrees. Back: the old hours. |
| S-35 | **Business day starts at**: 11 pm instead of 5 am. Do it mid-day, before any day end is taken. | Today's paid orders show under yesterday's date in Day end and the reports. Back to 5 am: they show under today. Never take the day end while it is changed. |
| S-36 | **Holiday or special closing**: mark tomorrow closed. | The booking page and Availability show no slots tomorrow; other days are normal. Remove it: the slots return. |

## 9. Payments and tips

| Step | Do this | Check |
|---|---|---|
| S-37 | **Payment buttons on the till**: remove Card, keep Cash and UPI. | The Settle dialog at the till and in POS shows only Cash and UPI. Put Card back: it returns. Leave "Payment methods offered" alone. |
| S-38 | **Allow paying one bill several ways**: off instead of on. | On order A, Settle offers no split step: one method only. On: ₹400 cash plus the rest by UPI settles it. |
| S-39 | **Ask for a tip**: on instead of off. | The Settle dialog at the till and in POS suggests 5%, 10% and 15%. Off: no tip step. |
| S-40 | **Who gets the tip**: "To the table's waiter" instead of "Into the shared tip pool". | A ₹50 tip on order A shows under that waiter in the staff tips report, not in the pool. Back: the pool. (The tip pool is locked in this release: if the setting shows a lock, say "known: locked".) |
| S-41 | **Tip suggestions**: 10, 15, 20 instead of 5, 10, 15. | The tip step shows 10%, 15% and 20% at the till and in POS. |

## 10. Stock

| Step | Do this | Check |
|---|---|---|
| S-42 | **Use up stock when an order is confirmed**: off instead of on. | Sell order A and open stock levels: its ingredients are not reduced. Back on: sell order K and the stock drops by its recipe (script 11). |
| S-43 | **Purchase orders above this need approval**: ₹1,000 instead of no limit. | A ₹2,000 purchase order can't be approved by the person who made it; a ₹500 one needs no second person. Back: no limit. |

## 11. Staff

| Step | Do this | Check |
|---|---|---|
| S-44 | **Lock the till after**: 30 seconds instead of 5 minutes. | The till locks after 30 seconds untouched and asks for a PIN. POS in a browser stays signed in (it never locks for being idle). Back to 5 minutes. |
| S-45 | **Most hours in a week**: 20 instead of 48. | A third 8-hour shift for one person in a week is refused with a message; two work. Back to 48. |

## 12. Receipts for guests

| Step | Do this | Check |
|---|---|---|
| S-46 | **(Tech)** **How guests get receipts**: remove "Printed receipt", leave the rest. | Paying order K prints nothing by itself; the bill prints only when staff ask. Put it back: it prints by itself again. |

**Not tested here:** the settings listed in `MANUAL-TEST-STRATEGY.md` under "Not tested now" and "Not tested: nothing uses them yet", and every setting for a feature that is locked (`KNOWN-LIMITS.md`).

**Done?** Tell your AI: "Finished settings script, S-xx to S-yy." Mention any steps you skipped or that were blocked.

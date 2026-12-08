# Script 6: Manager

**You are:** Meera, the outlet manager. Staff call you when something needs your approval, when a card payment has to be recorded, when a bill has to be corrected, and at the end of the day.
**You need:** your own till PIN, the manager login for the dashboard on a laptop, the test UPI app, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a cashier (script 2) for sections 1 and 2, and a waiter (script 3) for M-09. Do section 5 at the end of a testing day, after scripts 2 and 8.
**Time:** about 2.5 hours.

Do each step in order. **Check** says what should happen. If it doesn't, screenshot and tell your AI the step number. If an option isn't on your screen, say "M-xx not there". If you can't do a step, say "M-xx blocked".

Sections 1 to 4 are at **Main Outlet**. Ask the tech lead which way it runs this round: checks marked **(till runs tables)** or **(Cloud runs tables)** apply only in that mode. Section 5 covers both outlets.

**There is no cash drawer.** You approve no drawer differences. At the end of the day you may enter one cash count.

**Cash sheet.** When a refund is paid in cash, tell your AI, e.g. *"Cash: refund 115.50, T1 lassi."*

## 1. Approvals at the till

The cashier stays signed in. You type your PIN only when the till asks for a manager.

| Step | Do this | Check |
|---|---|---|
| M-01 | Ask the cashier to seat table 8, send 2 Tandoori Chicken (Full), make the bill (₹1,340) and try a flat discount of ₹600. **(till runs tables)** When the pop-up asks for a manager, type a wrong PIN. | **(till runs tables)** The pop-up says what is being approved and the amount, once. The wrong PIN is refused; the discount is not applied. **(Cloud runs tables)** No pop-up: it says a manager must sign in and do it (KG-3). |
| M-02 | **(till runs tables)** Type your own PIN. **(Cloud runs tables)** Lock the till, unlock it with your PIN, and apply the ₹600 discount yourself; lock it again. | The ₹600 discount is applied once. **To pay ₹647.** (If you see ₹710, report it once: open question OQ-1 in [known limits](../KNOWN-LIMITS.md).) **(till runs tables)** The till stays signed in as the cashier, not as you. |
| M-03 | The cashier tries a second discount on the same bill straight after, without you. | It needs a manager again. Your approval covered one action only. Cancel it. |
| M-04 | **(till runs tables)** Ask the cashier to type their own PIN in the manager pop-up. | Refused: a cashier cannot approve. Pay table 8 by the UPI QR. |
| M-05 | The cashier seats table 7 and sends 1 Tandoori Chicken (Full) and 1 Masala Chai, then cancels the Tandoori Chicken (₹580). | **(till runs tables)** It asks for a reason and your PIN. With it, the dish is cancelled and the kitchen is told. **(Cloud runs tables)** Only the whole round can be cancelled (KG-3): you cancel it, then the cashier sends the chai again. |
| M-06 | The cashier cancels the rest of that order. | It needs a reason and a manager. The table's total drops to nothing and the kitchen is told. |
| M-07 | The cashier's table with **order K** (2 Masala Chai, ₹139, from C-66): the guests have gone without paying. Open "Discount or void". | **(till runs tables)** Record a walk-out, with a reason: "Walk-out recorded. The table is closed." **(Cloud runs tables)** "a walk-out is not recorded here": void the bill with the reason "walked out" (KG-3). Either way the bill shows as void, not a sale. |
| M-08 | Ask the cashier to make one more unpaid bill (1 Masala Dosa). Use "Void bill" with a reason. | "Bill voided." A reason is required. The dishes do not come back onto the table as unbilled. |
| M-09 | The waiter cancels a sent dish from the waiter app (W-33). | **(till runs tables)** You type your PIN on the waiter's phone, and the dish is cancelled. Without it, the waiter cannot. **(Cloud runs tables)** The waiter app offers no manager override: you do it yourself from the till or POS (KG-3). |

## 2. Card payments and credit notes

| Step | Do this | Check |
|---|---|---|
| M-10 | The cashier needs a card payment (C-15). Unlock the till with your PIN, choose Card, and try without a slip number; then with a slip number and an approval code. Lock the till. | Without a slip number it is refused. With it the bill settles in your name. |
| M-11 | Open Today's bills. Find the takeaway bill for **order T1** (₹483, paid in cash). Open **Credit note**. | A pop-up opens. You pick the dish and quantity. Confirm is refused while the reason is blank. |
| M-12 | Credit the Sweet Lassi only, with a reason, refunded in cash. | The refund total is **₹115.50**. The credit note gets its own number (e.g. `KOR-CN2627-00001`). Nothing mentions a drawer. Tell your AI the cash line. |
| M-13 | Open the original T1 bill again. | It is unchanged: same number, same ₹483. The credit note is shown against it. |
| M-14 | Try a second credit note on T1 for the lassi again, or for 2 Chicken Biryani. | Refused. A dish can only go back as often as it was sold, and credit notes never add up to more than the bill. |
| M-15 | Issue a credit note for the Filter Coffee on **T2** (paid by the UPI QR) and send the refund back to UPI. | The till says the refund was initiated (not "refunded"). No cash is involved. In the dashboard, the bill later shows the refund and its status. |
| M-16 | Tap Confirm twice very quickly on a credit note. | One credit note, one refund. |
| M-17 | Lock the till. Ask the cashier to unlock it and try to issue a credit note or void a bill. | The cashier cannot. It needs a manager. |

## 3. Running the floor

| Step | Do this | Check |
|---|---|---|
| M-18 | A guest's phone order is waiting on a waiter's table and the waiter is busy. Open Guest orders on the till and accept it yourself. | It goes to the kitchen. The waiting flag on the table clears. |
| M-19 | Wait until a guest order is more than 90 seconds old without anyone accepting it. | You are alerted that an order is waiting, with the table (on the dashboard's bell, the till, or your phone). The alert stops once it is accepted or declined. |
| M-20 | On the floor, seat a table that shows Cleaning or Paid without waiting. | The table's card offers "Seat anyway", below the main button, and asks for a reason. The table opens. (A Reserved table may not show as reserved: OQ-2.) |
| M-21 | In the till's manager area, open Staff. Pick a `TEST` staff member and revoke their access now. | "Access revoked." Their PIN is refused at once on this till, and their waiter app stops working at their next action. Ask the owner to restore them afterwards. |
| M-22 | If the cashier could not record a pay out (C-67): on the till, open Pay out and pay out ₹150 for milk, with an expense head. | Recorded as an expense paid in cash. Tell your AI the cash line. |
| M-23 | In the dashboard, open Staff & Access. Set a new till PIN for a `TEST` staff member. | The new PIN works on the till within a minute or two. The old one does not. |
| M-24 | In the dashboard, open Staff & Management. Approve the waiter's leave request (W-74). Correct one attendance entry, with a reason. | Both are saved. The correction shows who made it; the original punch is still visible. |
| M-25 | Open Reservations. Find tomorrow's 8 pm booking for 4 (G-39). Change it to 8:30 pm. Add a walk-in party to the waitlist. | Both save and stay after a refresh. |

## 4. POS in a browser (when you are away from the till)

Use a laptop browser, signed in to the dashboard as the manager, at Main Outlet. The till must be on.

| Step | Do this | Check |
|---|---|---|
| M-26 | Open POS in the dashboard. | You see the same floor and tables as the till. No PIN screen: you are signed in as yourself. |
| M-27 | Open a free table, add 1 Filter Coffee and send it. | The kitchen display shows it. The till's floor shows the table as seated. |
| M-28 | Make the bill (₹81) and pay in **cash**, ₹100 given. | Cash is accepted (it used to be refused). Give back ₹19. Tell your AI the cash line. |
| M-29 | Sell a takeaway **T1** from the browser, paid by the UPI QR. Then try to issue a credit note on it. | The sale works and its ticket prints at the till. The credit note is not possible: **KG-1**. Report it once. |
| M-30 | **(till runs tables)** Ask the tech team to close the till app. Try to add a round to a table, and to sell a takeaway, from the browser. **(Cloud runs tables)** Do the same. | **(till runs tables)** The round: the till can't be reached, nothing written. The takeaway: "Kitchen printer offline — use the waiter app". **(Cloud runs tables)** The table can still be read. A round or takeaway whose kitchen has no reachable printer or screen is refused, naming the station. Nothing is written. When the till is back, both work again. |
| M-31 | Leave the POS page untouched for 6 minutes. | You are signed out of it, as the till would lock. |

## 5. Closing the day (both outlets)

Do this last, when everyone has finished for the day. Do it at Main Outlet, then at Cloud Outlet.

| Step | Do this | Check |
|---|---|---|
| M-32 | Leave one table seated with an unpaid order (**order J**). In the dashboard, open Orders & Billing → **Day end** for Main Outlet. | "Close the day" says the day cannot be closed yet, and lists why: the open table, and anything else open (an unpaid bill, a guest order waiting, sales the till has not sent yet). **(Cloud runs tables)** Also any rounds from an outage still to be sorted out. |
| M-33 | Look for a way to carry the table forward to tomorrow. | There is none (removed on 5 Dec; OQ-6). Settle the table by the UPI QR. The list clears. |
| M-34 | Read the Sales breakdown and Payment methods. Ask your AI for the testers' figures for today at Main Outlet. | Sales by cash, card and UPI match the testers' sheets. Card shows how much of it is **unconfirmed** (typed slips). Voids, walk-outs, discounts and credit notes each show as their own figure. |
| M-35 | Read the **Cash summary**, "Cash taken by staff member" and "Cash taken by where it was taken". | Cash taken, cash refunded (the ₹115.50 credit note), cash expenses (the ₹150 pay out) and expected cash. Each person's cash is under their name. Cash from the till and cash from the waiter app are listed apart. No drawer block, and no "every drawer is closed". |
| M-36 | Read "Invoices by series". | The till's bills and the cloud's bills (the browser takeaway) are listed as separate series. No number repeats. |
| M-37 | Count the cash box. Take away the ₹2,000 float. Enter the rest as **Counted cash (optional)**. Press **Take Z report** and confirm. | It says Balanced, or shows the exact difference. "Close the business day?" warns that the Z is final. After confirming: "Day closed". |
| M-38 | Open Day end again, and try Take Z report again. | The day shows as closed with the same figures. It cannot be closed twice. |
| M-39 | Switch to **Cloud Outlet** and close its day the same way (after script 8). | Its own blockers, its own figures and its own cash summary. Nothing from Main Outlet is mixed in. |

## 6. Checking the day in the dashboard

| Step | Do this | Check |
|---|---|---|
| M-40 | Open Orders & Billing → Bills. Type the order A bill's number in the search box; then a customer's name; then a phone number. Filter by date. | Each search finds the right bills, including bills from earlier days. |
| M-41 | Open the order D bill, then the T3 bill. | Order D: same dishes and ₹3,107 as on the till, with both payments (₹2,000 cash, ₹1,107 UPI). T3: the slip number and approval code (M-10). Each payment says who took it and where (the till, the browser, the waiter app). |
| M-42 | Open Credit notes. | The T1 credit note is listed with ₹115.50, its reason, who issued it, and the bill it belongs to. |
| M-43 | Open Expenses. | The ₹150 milk expense is listed as paid in cash, with its head and who recorded it. There is no Shifts tab. |
| M-44 | Open Day end. | Any UPI payment that reached no bill, or a bill paid twice, is listed for you to refund ("Refund extra"). |
| M-45 | Open Audit. Find the ₹600 discount, the walk-out or void, the credit note and the expense. | Each shows what was done, when, who did it and who approved it. |

**Done?** Tell your AI: "Finished manager script." Mention any steps you skipped or that were blocked.

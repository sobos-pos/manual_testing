# Script 7: A full day at Main Outlet

The whole team runs one day at Main Outlet together, from opening to closing. It ends with a check that every rupee is accounted for. Cloud Outlet's day is script 9.

**Run it last,** after everyone has finished their own script. **Run it on a day when nobody does any other testing at Main Outlet,** and start with a clean day (`SETUP.md` section 7). Then the day's figures must match the table at the end exactly.

**Ask the tech lead which way Main Outlet runs this round,** and write it at the top of your notes. Checks marked **(till runs tables)** or **(Cloud runs tables)** apply only in that mode. The money at the end differs only where scene 5 is skipped.

**Time:** about 3 hours.

## The team

| Role | Who | Uses |
|---|---|---|
| **Owner** | Rohan | Dashboard on a laptop |
| **Manager** | Meera | Till PIN, dashboard. Takes every card payment |
| **Cashier** | Priya | Till |
| **Waiter** | Wasim | Waiter app |
| **Kitchen** | Farhan | Kitchen display |
| **Guest 1, Guest 2** | Two testers | Their own phones |
| **Tech lead** | | Says which mode, and cuts and restores the internet in scene 8 |

Each person tells their own AI the step number if something goes wrong: it checks the problem and gives them the text for a GitHub issue. The cashier, the waiter and the manager tell their AI every cash line, with who took it. One person reads the steps aloud.

Keep a ₹2,000 change float in a box; the system does not know about it.

## Scene 1: Opening

| Step | Who | Do this | Check |
|---|---|---|---|
| D-01 | Waiter, Kitchen | Sign in and clock in. | Both show as on shift, with the right time. |
| D-02 | Cashier | Unlock the till with your PIN. Put the ₹2,000 float in the box. | The till opens on Dine in at once. |
| D-03 | Kitchen | Open the kitchen display. | Empty and connected. |
| D-04 | Owner | Open the dashboard: home, Node & Devices and Staff attendance, for Main Outlet. | The till is online. No table is open. Today's sales are zero. The clock-ins are listed. |

## Scene 2: The takeaway rush

| Step | Who | Do this | Check |
|---|---|---|---|
| D-05 | Cashier | Sell **T1** for `TEST Ravi`: cash, ₹500 given. | To pay ₹483, change ₹17. A pickup token is shown. *Cash: T1 483, Priya.* |
| D-06 | Cashier | Sell **T2** for `TEST Anita`: UPI by the QR, paid with the test UPI app. | To pay ₹284. The QR is for ₹284 and the sale completes by itself. It gets the next token and its own bill number. |
| D-07 | Cashier, Manager | Ring up **T3** for `TEST Office`. Lock the till. The manager unlocks it with their PIN, takes it by card with a slip number, and locks it again. | To pay ₹2,783. The card needs a slip number. The payment is in the manager's name. |
| D-08 | Kitchen | Watch the three tickets. Bump each when "cooked". | Three takeaway tickets, in the order they were sold, each with the customer's name or token. None missing, none doubled. |

## Scene 3: A family of six

| Step | Who | Do this | Check |
|---|---|---|---|
| D-09 | Waiter | Seat table 7 with 6 guests and join table 8 to it. | Both tables show as one party, on the phone and on the till, in both modes (joining works where the cloud runs the tables since 15 December 2026). If it is refused **(Cloud runs tables)**, report it and carry on with table 7 alone. |
| D-10 | Waiter | Send round 1: 1 Paneer Tikka, 1 Chicken 65, 2 Butter Chicken (one Mild with the note "for a child"), 1 Dal Makhani, 6 Butter Naan, 2 Jeera Rice. | Kitchen: Paneer Tikka and the naan at Tandoor, the rest at Main Kitchen, the note visible. |
| D-11 | Waiter, Manager | Send round 2: 3 Gulab Jamun, and 1 Chicken 65 added by mistake. Then take the extra Chicken 65 off. | **(till runs tables)** The cancel needs a reason and the **manager's PIN** on the phone. Kitchen: round 2 is marked NEW; the cancelled dish is struck through. **(Cloud runs tables)** One dish can't come off a sent round (KG-3): the manager cancels the whole of round 2 with a reason, and the waiter sends 3 Gulab Jamun again. |
| D-12 | Kitchen, Waiter | Kitchen bumps both rounds. Waiter marks them served. | The waiter is told the food is ready each time. |
| D-13 | Cashier | On the till, make the bill for table 7. | One bill for **order D**: Subtotal ₹2,690.00, service charge ₹269.00, GST ₹147.96, round off +₹0.04, **To pay ₹3,107**. |
| D-14 | Cashier, Manager | Split the bill equally between 3 guests. The cashier takes share 1 by the UPI QR. The manager unlocks the till and takes share 2 by card with a slip number, then locks it. The cashier takes share 3 by the UPI QR. | Shares of ₹1,035.67, ₹1,035.67 and ₹1,035.66. One bill, one invoice number, three payments. The table shows Paid. |

## Scene 4: Guests order from their phones

| Step | Who | Do this | Check |
|---|---|---|---|
| D-15 | Waiter, Guest 1, Guest 2 | Waiter seats table 3 and shows the pairing code. Both guests scan table 3's QR, then pair. | The waiter's app shows 2 devices paired to table 3. Each guest sees the waiter's name. **(Cloud runs tables)** The QR only: no table PIN is offered (OQ-5). |
| D-16 | Guest 1, Waiter | Guest 1 orders 2 Masala Dosa and 2 Filter Coffee. The waiter accepts. | Nothing reaches the kitchen until the waiter accepts. Then one ticket appears. Guest 2's phone shows the same order. |
| D-17 | Guest 2 | Order 1 Rasmalai. The waiter does **not** accept it for 2 minutes. | After 90 seconds: the waiter's floor and the till's floor both show "Order waiting" on table 3, and the manager is alerted. |
| D-18 | Manager | Accept the waiting order from Guest orders on the till. | It goes to the kitchen. The waiting flag clears everywhere. Both guests see it as accepted. |
| D-19 | Guest 1, Waiter | Guest 1 asks for water, then for the bill. | The waiter gets each request within a few seconds, on table 3. |
| D-20 | Waiter, Cashier | The waiter prepares table 3's bill. The cashier takes it by the UPI QR on the till. | **Order G: To pay ₹681.** After payment, neither guest can order any more. |

## Scene 5: A party moves upstairs

**(Cloud runs tables)** Skip D-21 to D-23 and tell your AI "D-21 to D-23 skipped, Cloud runs tables". The day's figures for that mode were worked out without this scene; use the **(Cloud runs tables)** column at the end. Moving a table works in that mode since 15 December 2026 and is tested in C-50, W-37 and MT-59.

| Step | Who | Do this | Check |
|---|---|---|---|
| D-21 | Waiter | Seat table 4 with 2 guests. Send 1 Butter Chicken and 2 Butter Naan. | The running total is at Main Hall prices: ₹525 (₹500 plus GST). |
| D-22 | Waiter | Move the table to R3 on the Rooftop. Then send 2 Mango Lassi. | The lassis are ₹145 each (Rooftop price). The Butter Chicken stays ₹360 and the naan ₹70. |
| D-23 | Cashier | Make the bill for R3 and take it by the UPI QR. | **Order H: To pay ₹912.** Table 4 was released when the party moved. |

## Scene 6: The kitchen runs out

| Step | Who | Do this | Check |
|---|---|---|---|
| D-24 | Guest 1 | Scan table 5's QR and put a Paneer Tikka in the cart. | It is in the cart. |
| D-25 | Waiter | Mark Paneer Tikka sold out in the waiter app. | Within a few seconds it shows sold out on the till, the waiter app and the guest menu. The owner's dashboard shows it too. |
| D-26 | Guest 1, Cashier | Guest 1 looks at the cart. The cashier tries to add Paneer Tikka on the till. | Neither can order it. The guest is told clearly. |
| D-27 | Waiter | Bring Paneer Tikka back. | It can be ordered again everywhere. |

## Scene 7: Two awkward guests, and the milk

| Step | Who | Do this | Check |
|---|---|---|---|
| D-28 | Cashier | Seat table 5. Send **order A**. Make the bill (₹785). The guest refuses the service charge: waive it with a reason. Take ₹1,000 cash. | No manager needed. **To pay ₹714**, change ₹286. *Cash: Order A 714, Priya.* |
| D-29 | Manager | The takeaway guest from D-05 comes back: the lassi was sour. On the till, issue a credit note on the T1 bill for the Sweet Lassi, with a reason, refunded in cash. | Refund **₹115.50**. The T1 bill itself is unchanged. *Cash: refund 115.50, Meera.* If the till says the bill was made by the cloud and refuses, it is KG-1: report it once and leave the refund out of the cash sheet. |
| D-30 | Cashier, Manager | Seat table 6. Send **order K** (2 Masala Chai). Make the bill (₹139). The guests leave without paying. | **(till runs tables)** The manager records a walk-out with a reason. **(Cloud runs tables)** A walk-out is not recorded here (KG-3): the manager voids the bill with the reason "walked out". Either way the table closes and the bill shows as void, not as a sale. |
| D-31 | Manager | The milk man is paid ₹150 from the cash box. On the till, record it as a pay out, with an expense head. | Recorded as an expense paid in cash. *Cash: expense 150, Meera.* |

## Scene 8: The internet goes down at the busiest time

The tech lead cuts the internet but leaves the restaurant's own Wi-Fi on. Keep it off for 20 minutes. Everyone notes the time when it goes off and when it comes back.

| Step | Who | Do this | Check |
|---|---|---|---|
| D-32 | Waiter | **Before the cut:** seat table 1 and send **order B** (3 Garlic Naan, 2 Masala Chai). | It reaches the kitchen. |
| D-33 | Tech lead | Cut the internet. Tell everyone. | — |
| D-34 | Cashier, Waiter | Straight away, try to seat a free table on the till and on the phone. Try again a minute later. | **(till runs tables)** Both work at once; the till says it is offline and that sales stay on this till until it reconnects. **(Cloud runs tables)** For about half a minute a change is refused with "This outlet is switching between Cloud and the till…". Within about 40 seconds the till takes over, the waiter app switches to it by itself, and both work. Nothing done before the cut is lost. Close the table again. |
| D-35 | Cashier | Seat table 2. Send **order C**. Make the bill. Open the payment screen. | **To pay ₹1,086.** Cash is offered. The UPI QR is greyed out with "Needs internet". Take ₹1,086 cash. *Cash: Order C 1086, Priya.* |
| D-36 | Waiter | On the phone, prepare table 1's bill (**order B**). Settle it in cash. | **(Cloud runs tables)** Before the bill, the app asks you to review the rounds the table brought over from the cloud and give a reason. **(till runs tables)** No review. **To pay ₹433.** Take ₹433 cash. *Cash: Order B 433, Wasim.* |
| D-37 | Kitchen | Watch the display. | Both orders arrive as fast as before. |
| D-38 | Guest 2 | Scan a table QR and try to order. | A clear message says ordering from the phone is not available and the waiter will take the order. No spinner for more than about 5 seconds. |
| D-39 | Cashier | Open a back-office item on the till (e.g. Menu). | It says the page needs the internet, and that selling still works. |
| D-40 | Owner | Look at the dashboard from a phone on mobile data. | The till shows as offline. Orders B and C are not paid there yet. |
| D-41 | Tech lead | Restore the internet. | — |
| D-42 | Cashier, Waiter | For the next 2 minutes, watch the till and the phone. | **(till runs tables)** The till says it is online. **(Cloud runs tables)** The till keeps the tables for at least 60 seconds of steady internet, sends everything, then hands back. The phones switch back to the cloud by themselves. During the change a step may be refused with "switching"; it works a moment later. |
| D-43 | Owner, Cashier | Wait up to 5 minutes. Compare Today's bills on the till with Bills in the dashboard. | The till says everything has been sent. Order B and order C each appear in the dashboard **once**, with the same bill numbers and amounts as on the till. Order B's payment says Wasim took it in the waiter app. No bill number is repeated. |
| D-44 | Guest 2 | Try ordering from the phone again. | It works again. |

## Scene 9: A booking arrives

| Step | Who | Do this | Check |
|---|---|---|---|
| D-45 | Guest 1 | In the morning, book a table for tonight for 4 from the booking page. | Confirmed, or request sent. |
| D-46 | Manager | When the party "arrives", find the booking in Reservations and seat it at a table. | The booking shows as seated. The table shows as seated on the till and the waiter app. If the table showed Reserved beforehand, say so; if not, see OQ-2 in [known limits](../KNOWN-LIMITS.md). |
| D-47 | Waiter | Send 1 Filter Coffee (**order J**) to that table. Leave it unpaid. | It reaches the kitchen. |

## Scene 10: Closing

| Step | Who | Do this | Check |
|---|---|---|---|
| D-48 | Manager | In the dashboard, open Orders & Billing → **Day end** for Main Outlet. Read "Close the day". | The day cannot be closed yet. The booking's table (1 Filter Coffee, unpaid) is listed. Nothing else, unless the till still has sales to send. **(Cloud runs tables)** No rounds from the outage are left to sort out. |
| D-49 | Manager, Cashier | Look for a way to carry that table forward to tomorrow. Then the cashier settles it on the till in cash, ₹100 given. | There is none (OQ-6). **To pay ₹81**, change ₹19. *Cash: Order J 81, Priya.* The list clears. |
| D-50 | Manager | Read Payment methods, the **Cash summary**, "Cash taken by staff member" and "Cash taken by where it was taken". Ask your AI for the cash figures. | They match the table below. Card shows all of it as unconfirmed. Priya's cash and Wasim's cash are listed apart; so are the till and the waiter app. |
| D-51 | Manager | Count the cash box. Take away the ₹2,000 float. Enter the rest as **Counted cash (optional)**. | If the count is ₹2,531.50, it says Balanced. If the team made a cash mistake, the difference shown is exactly that mistake. |
| D-52 | Manager | Press **Take Z report** and confirm. | "Close the business day?" warns that the Z is final. Then "Day closed". Its figures match the table below. |
| D-53 | Waiter, Kitchen | Clock out. | The times are right. |

## The day must add up to this

Compare Day end, the sales summary in Analytics and your AI's totals. All three must agree with this table. Use the column for this round's mode.

| | **(till runs tables)** | **(Cloud runs tables)** |
|---|---|---|
| Paid bills | 10 | 9 (no order H) |
| Total collected | **₹10,564.00** | **₹9,652.00** |
| of which Cash | ₹2,797.00 (T1, order A, order B, order C, order J) | ₹2,797.00 |
| of which UPI, by the QR | ₹3,948.33 (T2, two shares of order D, order G, order H) | ₹3,036.33 (no order H) |
| of which Card, all unconfirmed | ₹3,818.67 (T3, one share of order D) | ₹3,818.67 |
| Cash taken by Priya, on the till | ₹2,364.00 (T1, A, C, J) | ₹2,364.00 |
| Cash taken by Wasim, in the waiter app | ₹433.00 (B) | ₹433.00 |
| Voided bills | 1 (order K, ₹139) | 1 |
| Credit notes | 1 (₹115.50, refunded in cash) | 1 |
| Service charge waived | 1 (₹68.00 plus its GST ₹3.40) | 1 |
| Cash expenses | ₹150.00 (milk) | ₹150.00 |
| **Expected cash** | **₹2,531.50** = ₹2,797.00 − ₹115.50 − ₹150.00 | **₹2,531.50** |
| The box should hold | ₹4,531.50 (with the float) | ₹4,531.50 |

If D-29 was refused (KG-1), expected cash is ₹2,647.00.

## The next morning

| Step | Who | Do this | Check |
|---|---|---|---|
| D-54 | Owner | Open the dashboard. Look at yesterday in Day end and the sales summary. | The same figures as the table above, and the counted cash. There is no Shifts tab. |
| D-55 | Owner | Open Audit. Find the cancelled Chicken 65 (or round 2), the waived service charge, the credit note, the walk-out or void, and the milk expense. | Each is there with who did it, who approved it, when and why. **(Cloud runs tables)** The review of table 1 during the outage is there too, with its reason. |
| D-56 | Cashier | Unlock the till. | No table is still seated. Yesterday's bills are not in Today's bills. Today's sales are zero. |

**Done?** Each person tells their own AI: "Finished full-day script, steps … passed."

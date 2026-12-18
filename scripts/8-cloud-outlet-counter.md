# Script 8: The counter at Cloud Outlet (no till)

**You are:** Priya, the cashier at Cloud Outlet, and for some steps Meera, the manager. Cloud Outlet has **no till**: the counter is POS in the dashboard, in a browser, and the kitchen reads the dashboard's **Kitchen screen**.
**You need:** a laptop (or tablet) with the dashboard link, the cashier login and the manager login (sent privately), the test UPI app the tech lead gave you, play money with a ₹2,000 change float, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** the kitchen (script 4, section 7) with a Kitchen screen open for each station, so the cooks see the tickets. A customer (script 5) and a waiter (script 3, section 9) for section 7. If nobody is free, open the three Kitchen screens yourself in other browser windows signed in as the kitchen.
**Time:** about 2.5 hours.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number and say **"Cloud Outlet"**: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "P-xx not there". If you can't do a step, say "P-xx blocked".

**The money must match the same answer sheet as Main Outlet.** If a Cloud Outlet bill differs from the till's by even ₹1, that is a bug.

**Cash sheet.** Every time you take or pay out cash, tell your AI, e.g. *"Cloud Outlet cash: T1, 483, given 500, change 17."*

## 1. Open the counter

| Step | Do this | Check |
|---|---|---|
| P-01 | Sign in to the dashboard as the cashier (email and password, or phone and code). Choose **Cloud Outlet**. Open **POS**. | POS opens in its own tab on **Dine in**: the floor, grouped by Main Hall and Rooftop. A dark bar runs down the left; the top bar has **Dine in**, **Takeaway**, **Guest orders** and **Bills**. There is no PIN pad, nothing about a till, and no red "Set up a counter" notice. |
| P-02 | Look at the sections in the top bar, then type `4` in the jump box and press Enter. | Dine in, Takeaway, Guest orders, Bills, and Pay out if your role may record one. No Staff. The jump box opens table 4. |
| P-03 | Ask the kitchen whether a Kitchen screen is open for Main Kitchen, Tandoor and Beverage Bar. | All three are open (script 4, K-30). Without a screen the station's cooks see nothing, but orders are still taken (section 3). |
| P-04 | Open POS on a phone's browser too, signed in as the cashier. | The same screen fits the phone: nothing is cut off, the dishes and the ticket can both be reached, and the total is always visible. Close the phone's POS. |
| P-05 | Leave POS untouched for 6 minutes. | You are **still signed in**: POS in a browser has no idle lock (owner, 13 December 2026). The ticket in progress is still there. |

## 2. Takeaway

| Step | Do this | Check |
|---|---|---|
| P-06 | Takeaway: add **order T1** (1 Chicken Biryani, 1 Sweet Lassi). Try to charge with no name. | It asks for the name. Then with `TEST Ravi`: Subtotal ₹450.00, packaging ₹10.00, GST ₹23.00, **To pay ₹483**. |
| P-07 | Pay in cash, ₹500 given. | Give back **₹17**. The sale completes with a bill number. If the outlet has no receipt printer, a note says "This outlet has no receipt printer. The receipt is digital." as information, not as an error. Tell your AI the cash line. |
| P-08 | Ask the kitchen to look at their screens. | The ticket appears **once**: Chicken Biryani on Main Kitchen, Sweet Lassi on Beverage Bar. It does not come back when they refresh. |
| P-09 | Sell **order T2** (1 Masala Dosa with Cheese, 1 Filter Coffee) for `TEST Anita`. Pay by the UPI QR with the test UPI app. | **To pay ₹284.** The QR is for ₹284. The sale completes by itself once paid. |
| P-10 | Sell **order T3** (4 Chicken Biryani, 2 Veg Biryani, 6 Gulab Jamun) for `TEST Office` and open Settle as the cashier. | **To pay ₹2,783.** Card says **Needs a manager** and can't be chosen: taking a card by slip needs the manager's right to mark a payment by hand. No bill, no order, nothing in the kitchen (see OQ-4). |
| P-11 | Ask the manager to sign in to POS in their own browser and take T3 by Card, first **without** a slip number, then with one. | Without a slip number it can't be confirmed: it asks for the number from the card machine's slip. With it, the sale completes. |
| P-12 | As the manager, sell 1 Masala Chai and mark UPI paid by hand, with the slip or UTR number. | It completes. Without the number it asks for it first. (It shows as unconfirmed in the day end, P-46.) Sign the manager out. |
| P-13 | As the cashier, tap **Charge** twice very quickly on a small takeaway paid by the UPI QR. | One bill, one ticket. Check in Bills. |

## 3. A Kitchen screen is closed

| Step | Do this | Check |
|---|---|---|
| P-14 | Ask the kitchen to close the **Tandoor** Kitchen screen. Wait 3 minutes. Sell a takeaway with 2 Butter Naan, paid by the UPI QR. | The sale goes through: a Cloud only outlet never refuses an order because a kitchen screen is closed (owner decision, 15 December 2026). One bill in Bills. |
| P-15 | Sell a takeaway with only 1 Masala Chai (Beverage Bar), paid by the UPI QR. | It works, and the Beverage Bar screen shows it at once. |
| P-16 | Ask the kitchen to open the Tandoor screen again and wait until it has loaded. | The 2 Butter Naan from P-14 are on it, **once**. A ticket sent while the screen was closed is never lost and never shown twice. |

## 4. A table on the cloud

| Step | Do this | Check |
|---|---|---|
| P-17 | Tables: tap free table 4, set 2 guests and seat them. Send **order A**. | The kitchen screens each show their part once. Table 4's tile shows it as seated with a running total of ₹714 (the dishes with GST; the service charge comes with the bill). |
| P-18 | Send a second round: 1 Gulab Jamun, with the note "warm". | It arrives on Main Kitchen as a new ticket with the note. The table panel lists both rounds. |
| P-19 | Try to remove the Gulab Jamun as a single dish. | Refused: "one dish can't come off a sent round yet. Cancel the whole round" (KG-3). |
| P-20 | Cancel the whole second round, with a reason. | The kitchen is told. The running total is back to ₹714. |
| P-21 | Cut the bill. | Subtotal ₹680.00, service charge ₹68.00, GST ₹37.40, round off −₹0.40, **To pay ₹785**. The same figures as the dashboard's bill. |
| P-22 | Tap **Settle**, choose Cash, ₹800 given. | The Settle dialog shows give back **₹15**. The table shows Paid. In Bills the bill shows as paid at ₹785, not ₹800. Tell your AI the cash line. |
| P-23 | Open table 6, send nothing, and tap Close table. | The table closes with no bill. |
| P-49 | Back on table 4 (P-22): tap **Guests left**, then **Mark clean & available**. | Table 4 goes Paid → Cleaning → Available at once, without waiting out the 5-minute cleaning time (17 December 2026). A table you don't release frees by itself after about 5 minutes. |
| P-50 | Open the paid order A bill from Bills. Print it, then tap **Share bill**. | Print opens the browser's print window with the bill: restaurant name, GSTIN, dishes, ₹785. Share bill makes a PDF of the same bill (on a phone, the share sheet; on a laptop, a download). An unpaid bill offers no PDF. |

## 5. Discounts, waivers and voids

| Step | Do this | Check |
|---|---|---|
| P-24 | Seat table 3. Send **order E**. Cut the bill (₹1,640). Try a 10% discount. | Refused: "enter the discount as an amount" (KG-3). |
| P-25 | Apply a discount of ₹142, with a reason. | **To pay ₹1,476** (service charge ₹127.80, GST ₹70.30). If ₹1,491, it is OQ-1. Pay by the UPI QR. |
| P-26 | Seat table 5. Send **order A**. Cut the bill. Waive the service charge, with a reason. | No manager needed. **To pay ₹714.** Pay by the UPI QR. |
| P-27 | Seat table 8. Send 2 Tandoori Chicken (Full). Cut the bill (₹1,340). As the cashier, try a flat discount of ₹600. | Refused with a plain message that a manager must sign in and do it. No PIN pad opens. Nothing changes. |
| P-28 | The manager signs in to POS and applies the ₹600 discount, with a reason. | **To pay ₹647** (service charge ₹56.00, GST ₹30.80). If ₹710, it is OQ-1. The manager takes payment by the UPI QR and signs out. |
| P-29 | Seat table 6. Send **order K** (2 Masala Chai). Cut the bill (₹139). Try "Guest walked out". | Refused: "a walk-out is not recorded here. Void the bill and give the reason" (KG-3). |
| P-30 | The manager voids that bill with the reason "walked out". | The bill shows as void, not as a sale. The table frees. |

## 6. Splitting

| Step | Do this | Check |
|---|---|---|
| P-31 | Seat table 2. Send **order C**. Cut the bill. Split it 3 ways. | Three shares of **₹362**, adding up to ₹1,086. |
| P-32 | Pay the shares: one in cash, two by the UPI QR. | One bill, three payments. The table frees only after the third. Tell your AI: *"Cloud Outlet cash: Order C share, 362."* |
| P-33 | Seat table 1. Send 1 Masala Chai and 1 Filter Coffee. Cut the bill **by items**: one dish on each bill. | Two bills, each with its own number, service charge, GST and round off. Every dish is on exactly one. Pay both by the UPI QR. |
| P-34 | Seat table 1 with 1 Masala Chai sent. Open its **Table actions** menu: **Move table** to free table 8; then **Join or unjoin tables** with table 7 and unjoin again; then **Move items to another table** to move the chai to a seated table. | Each works: the party, its dishes and the running total move with it, nothing is lost or doubled (Cloud outlets can since 15 December 2026). Merging two bills into one is still refused: "Table operations are managed by the till" (KG-2). |

## 7. Guests ordering from their phones

Needs the customer (script 5, section 8) and the waiter (script 3, section 9).

| Step | Do this | Check |
|---|---|---|
| P-35 | The waiter opens table 7 and shows the pairing QR. The customer pairs and places a round. Open **Guest orders** in POS. | The round is listed with table 7 and its dishes. Nothing is on the kitchen screens yet. |
| P-36 | Decline it, with a reason. | You must pick a reason first. The guest's phone shows it was declined, with the reason. |
| P-37 | The customer orders again. Ask the kitchen to close the Main Kitchen screen and wait 3 minutes. Accept the round. | It is accepted: a closed Kitchen screen no longer stops a round (15 December 2026). |
| P-38 | The kitchen opens Main Kitchen again. | The accepted round's ticket appears once on the right screens, and the round has left Guest orders. |

## 8. Corrections

| Step | Do this | Check |
|---|---|---|
| P-39 | As the manager, try to issue a credit note for the Sweet Lassi on T1, from POS → Bills and from the dashboard's bill. | Today there is no way to: POS says "Credit notes are issued from the till", the dashboard says to use the POS terminal. Report it once: **KG-1**. |
| P-40 | As the manager, open the T2 bill in the dashboard (Orders & Billing → Bills) and refund ₹50 of its UPI QR payment, with a reason. | A reason is required. The refund shows as initiated, then processed. You cannot refund more than was paid. |

## 9. Internet trouble

| Step | Do this | Check |
|---|---|---|
| P-41 | With POS open on the laptop, switch the laptop's Wi-Fi off. | POS is covered by **"No internet"**: nothing can be ordered or paid until the connection is back, and it suggests the backup connection, such as a phone hotspot. |
| P-42 | Switch the Wi-Fi back on. | The cover lifts by itself. Nothing was lost. |
| P-43 | Start a takeaway paid by the UPI QR. Pay it, and switch the laptop's Wi-Fi off the moment the QR shows paid. Switch it on again. | POS shows it is checking, then shows the sale as paid once. Bills has one bill, not two. Never "charge again" without checking. |
| P-44 | Ask the tech lead to cut the **outlet's** internet (Wi-Fi stays up). Connect only the laptop to a phone hotspot. Sell a takeaway with 1 Masala Chai. | The sale goes through on the hotspot. The Beverage Bar screen, still on the outlet's Wi-Fi, shows a lost-connection notice and gets the ticket once its connection is back or it joins the hotspot. Ask the tech lead to restore the internet. |

## 10. Paying out, and the day end

| Step | Do this | Check |
|---|---|---|
| P-45 | Record ₹150 paid out in cash for milk: POS → Pay out, or (as the manager) Orders & Billing → Expenses with "paid in cash". | It is saved as an expense paid in cash, with its head. Tell your AI the cash line. |
| P-46 | As the manager, open Orders & Billing → **Day end** for Cloud Outlet. | It lists sales, payment methods and corrections for today. Card shows how much of it is **unconfirmed** (P-11, P-12). There is a **Cash summary**: cash taken, cash refunded, cash expenses, expected cash. |
| P-47 | Leave one table seated with food on it. Read "Close the day". | "The day cannot be closed yet", listing the open table. Settle it by the UPI QR. |
| P-48 | Ask your AI what cash you took at Cloud Outlet today. Compare with the cash summary's "Cash taken". | They match. If you did every cash step once: **₹1,630** taken (T1 483, order A 785, order C share 362), ₹150 expenses, expected **₹1,480**. |

Leave closing the day to the manager (script 6, M-32) unless the tech lead says otherwise.

**Done?** Tell your AI: "Finished Cloud Outlet counter script." Mention any steps you skipped or that were blocked.

# Script 2: Cashier at the till (Main Outlet)

**You are:** Priya, the cashier at Main Outlet's Front Counter. You take takeaway orders, bill the tables and take the money.
**You need:** the till PC with the till app (the tech team sets it up), your own till PIN, play money with a ₹2,000 change float in a box, the test UPI app the tech lead gave you, and [the test restaurant page](../TEST-RESTAURANT.md) open beside you.
**Teammates:** the manager (Meera) for C-14, C-15 and C-40. A customer and a waiter for section 7.
**Time:** about 3 hours.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "C-xx not there". If you can't do a step because something isn't set up, say "C-xx blocked".

**Ask the tech lead which way Main Outlet runs this round**, and tell your AI: *"Main Outlet: till runs tables"* or *"Main Outlet: Cloud runs tables"*. Checks marked **(till runs tables)** or **(Cloud runs tables)** apply only in that mode ([the test restaurant page](../TEST-RESTAURANT.md) explains them).

Keep the ₹2,000 change float in your box; the system does not know about it.

**Printing is the tech team's job.** You don't check the paper. But if the till says a slip did not print, the sale must still go through, and the message must be clear.

**Cash sheet.** Every time you take or pay out cash, tell your AI in one line, e.g. *"Cash: T1, 483, given 500, change 17."*

**Free the tables as you go.** After a table is paid, mark the guests as left and the table clean (step C-31), so it is free for later steps.

## 1. Start of the day

| Step | Do this | Check |
|---|---|---|
| C-01 | Start the till. Look at the lock screen. | It shows the outlet's name, the time and date (Indian time), whether the till is online, and the PIN pad. |
| C-02 | Type a wrong PIN once. | The dots shake once and it is refused with a clear message. You are not let in. (Don't do this more than twice: five wrong PINs lock you out.) |
| C-03 | Type your own PIN. You can use the screen, the keyboard or the number pad. | "Welcome back" with your name, then the till opens on **Dine in** (the floor). |
| C-04 | Look at the top bar and the dark bar down the left. | The top bar has **Dine in** (F3), **Takeaway** (F2), **Guest orders** and **Bills**, Pay out if your role may record one, and a jump box. The left bar also reaches Kitchen. If you can change the menu's prices, staff, salaries or settings, report it. |
| C-05 | Lock the till, then unlock it with your PIN. | It locks at once and opens again for you. |
| C-06 | Leave the till untouched for 6 minutes. | It locks by itself after about 5 minutes. Nothing you were doing is lost when you unlock. |

## 2. Takeaway

| Step | Do this | Check |
|---|---|---|
| C-07 | Press **Takeaway** (or F2). Add **order T1** (1 Chicken Biryani, 1 Sweet Lassi). | Subtotal ₹450.00, a ₹10.00 charge for packaging, GST ₹23.00, **To pay ₹483**. No service charge. |
| C-08 | Try to charge without a customer name. | It asks for the name. Nothing is charged. |
| C-09 | Enter the name `TEST Ravi`, leave the phone empty. Choose Cash. Enter ₹500 as cash given. | "Give back" shows **₹17**. |
| C-10 | Confirm the payment. | The sale completes. You see a bill number and a pickup token. The ticket reaches the kitchen display (ask the kitchen teammate, or look at Kitchen). Tell your AI the cash line. |
| C-11 | Add **order T2** (1 Masala Dosa with Cheese, 1 Filter Coffee) for `TEST Anita`, with a 10-digit phone number. | Subtotal ₹260.00, packaging ₹10.00, GST ₹13.50, round off +₹0.50, **To pay ₹284**. |
| C-12 | Choose UPI. A QR appears. Pay it with the test UPI app. | The QR shows exactly ₹284 and a 5-minute countdown. Within a few seconds of paying, the sale completes **by itself** with a new bill number and token. Nobody pressed "mark paid". |
| C-13 | Add **order T3** (4 Chicken Biryani, 2 Veg Biryani, 6 Gulab Jamun) for `TEST Office`. | **To pay ₹2,783.** |
| C-14 | Choose Card. Leave the slip number empty and try to confirm. Then type a slip number and an approval code (any test values) and confirm. | The card machine is separate, so a card is "marked by hand": it needs a slip number **and** the manager's right. As a cashier you should be refused, with a message that says why. If the till accepts it from you, report it once: **KG-5**. Clear the payment. |
| C-15 | Ask the manager to unlock the till with **their** PIN, take the same T3 payment by Card with a slip number and an approval code, then lock the till. Unlock it again as yourself. | It reminds them to confirm only once the card machine has approved. The sale completes in the manager's name. |
| C-16 | Start a takeaway, add 1 Masala Chai and choose UPI, then "Guest paid by UPI · mark paid", as yourself. | The same rule as card: refused for a cashier, or **KG-5** if the till accepts it. Pay it by the UPI QR instead. |
| C-17 | Start a takeaway, add 2 dishes, and **hold** the ticket. Start another takeaway and pay it by the UPI QR. Then open Held tickets and recall the first. | The held ticket comes back with the same dishes, quantities and customer. Pay it by the UPI QR, or discard it. |
| C-18 | Type part of a dish name in the search box and press Enter. | The first match is added. Search finds dishes by any part of the name. |
| C-19 | If the owner has given `TEST Lemon Soda` the short code `TLS` (step O-18), type `TLS`. | That dish is listed first. |
| C-20 | Look at the Recent strip, if there is one. | It shows dishes that sell often. Tapping one adds it. |
| C-21 | Add a dish, change its quantity to 3, then remove it. Add a dish with a size (Tandoori Chicken: Half, then Full). | The total updates correctly each time: Half ₹320, Full ₹580. |
| C-22 | Tap **Charge** twice very quickly on a small takeaway order paid by the UPI QR. | Only one bill and one token are created. Check in **Bills** (titled Today's bills). |

## 3. A table, start to finish

| Step | Do this | Check |
|---|---|---|
| C-23 | Press **Dine in** (or F3). Look at the floor. | Main Hall (tables 1–8) and Rooftop (R1–R4) are shown. Each table shows its real state: free, seated, bill printed, paid or cleaning. A seated table's running total includes GST. |
| C-24 | Tap free table 4. Enter 2 guests. Seat them. | "Table opened." Table 4 now shows as seated, with 2 guests and how long ago. |
| C-25 | Add **order A** (1 Butter Chicken, 2 Butter Naan, 1 Jeera Rice). Don't send it yet. | The dishes sit under "New items". Under the ticket are **Add items**, **Print bill** and **Settle**; Settle is not available yet. Other table actions are in the **Table actions** menu. |
| C-26 | Send to the kitchen. | The dishes move to "Sent to the kitchen" with a kitchen ticket number. The kitchen display shows them: Butter Chicken and Jeera Rice at Main Kitchen, Butter Naan at Tandoor. |
| C-27 | Add 1 Gulab Jamun as a second round and send it. | It goes to the same table as a new kitchen ticket. Only the Gulab Jamun is new for the kitchen, not the whole order again. |
| C-28 | Take the Gulab Jamun off again. **(till runs tables)** remove that one dish. **(Cloud runs tables)** cancel that round. | It asks for a reason. The kitchen is told. The table's total drops by ₹120 plus its GST. |
| C-29 | Add a kitchen note to a dish that was already sent: "less spicy". | The kitchen gets the note. The bill does not change. |
| C-30 | Make the bill (Print bill). Then Settle, choose Cash and enter ₹800. | The bill shows Subtotal ₹680.00, service charge ₹68.00, GST ₹37.40, round off −₹0.40, **To pay ₹785**. "Give back" shows **₹15**. |
| C-31 | Confirm. Then follow the table's card: mark the guests as left, then the table clean. | "Bill settled" with an invoice number. Table 4's card shows Paid → Cleaning → Available, with the next step as its main button. The table ends free. Tell your AI the cash line. |

## 4. Discounts and the service charge

| Step | Do this | Check |
|---|---|---|
| C-32 | Seat table 3 with 3 guests. Add **order E** (2 Mutton Biryani, 1 Chicken Tikka, 2 Mango Lassi). Send it. Make the bill. | **To pay ₹1,640** (Subtotal ₹1,420.00, service charge ₹142.00, GST ₹78.10). |
| C-33 | Open "Discount or void" on the bill. **(till runs tables)** apply a 10% discount with a reason. **(Cloud runs tables)** apply ₹142, with a reason. | "Discount applied." The discount is ₹142.00. No manager is needed (it is under ₹500). **(Cloud runs tables)** a % discount is refused with "enter the discount as an amount" (KG-3). |
| C-34 | Read the new total. | **To pay ₹1,476** (service charge ₹127.80, GST ₹70.30). If you see ₹1,491, report it once: it is open question OQ-1 in [known limits](../KNOWN-LIMITS.md). |
| C-35 | Try a discount of 150%, a discount bigger than the bill, and a minus amount. | Each is refused with a clear message. The bill never goes below zero. |
| C-36 | Pay order E by the UPI QR. | Settled once the QR is paid. |
| C-37 | Seat table 5. Add **order A** again. Send it. Make the bill (₹785). The guest refuses the service charge: use "Waive service charge" with a reason. | No manager is needed. The service charge and its GST both go. **To pay ₹714.** |
| C-38 | Pay it in cash: ₹1,000 given. | Give back **₹286**. Settled at ₹714. Tell your AI the cash line. |
| C-39 | Seat table 7 with 6 guests. Add **order D** and send it. Make the bill (**₹3,107**). Try a flat discount of ₹600. | It needs a manager. **(till runs tables)** a pop-up asks for a manager's PIN; without it, nothing changes. **(Cloud runs tables)** it says a manager must sign in and do it (KG-3). Cancel the discount. |

## 5. Paying in parts

| Step | Do this | Check |
|---|---|---|
| C-40 | Tap **Settle** on order D, table 7, and use the split step inside the Settle dialog to pay with two methods: ₹2,000 cash, then the rest by the UPI QR. | After the cash, "Still to pay" shows **₹1,107**, and the QR is for ₹1,107. After the QR is paid, the bill is settled once, with one invoice number, and both payments are listed. Tell your AI: *"Cash: Order D, 2000."* |
| C-41 | Seat table 2 with 3 guests. Add **order C** (1 Paneer Butter Masala with Extra butter, 1 Dal Makhani, 4 Tandoori Roti, 2 Fresh Lime Soda). Send it. Make the bill. | **To pay ₹1,086.** The Extra butter adds ₹30. |
| C-42 | Tap **Settle** and split the payment equally between 3 guests in the Settle dialog. | Three shares of **₹362** each. They add up to ₹1,086. |
| C-43 | Pay the three shares: one in cash, two by the UPI QR. | One bill, three payments. Each QR is for ₹362. The table shows Paid only after the third. Tell your AI: *"Cash: Order C share, 362."* |
| C-44 | Seat table 6. Add **order B** (3 Garlic Naan, 2 Masala Chai). Send it. Make the bill. | Subtotal ₹375.00, service charge ₹37.50, GST ₹20.64, round off −₹0.14, **To pay ₹433**. |
| C-45 | Choose Cash and enter ₹400. | It says the cash is less than the bill and shows ₹33 still to pay. It does not settle. |
| C-46 | Change the cash to exactly ₹433 and confirm. | Settled, with nothing to give back. Tell your AI the cash line. |

## 6. Table changes and guests

| Step | Do this | Check |
|---|---|---|
| C-47 | Seat table 5, send **order J** (1 Filter Coffee) and make the bill. | **To pay ₹81.** |
| C-48 | Before paying, use "Add guest" and enter a test phone number and name. | "Guest added." The guest's name shows on the bill. Removing and adding them again works. **(Cloud runs tables)** if "Add guest" is not offered, it is KG-4. |
| C-49 | Pay it by the UPI QR. | The bill settles. |
| C-50 | Seat table 1 with 2 guests and send 2 Masala Chai. Then **move the table** to free table 8. | Everything moves to table 8. Table 1 becomes free (or Cleaning). The running total is unchanged. Use **Table actions → Move table**. Since 15 December 2026 it works the same in both modes. |
| C-51 | With table 8 seated, **join** it with free table 7. Then un-join table 7. | Both tables show as seated, as one party with one bill, then table 7 is released (Table actions → Join or unjoin tables, both modes). |
| C-52 | Seat table 1 again (mark it clean first if it shows Cleaning) and send 1 Filter Coffee. **Move items**: move 1 Masala Chai from table 8 to table 1. | The chai leaves table 8's total and appears on table 1's. Nothing is lost or doubled (Table actions → Move items to another table, both modes). |
| C-53 | Seat table R2 (Rooftop) with 2 guests. Add **order F** (1 Butter Chicken, 2 Garlic Naan, 2 Mango Lassi). Send. Make the bill. | Rooftop prices are used: Butter Chicken ₹400, Garlic Naan ₹95, Mango Lassi ₹145. **To pay ₹1,016** (not ₹912). |
| C-54 | Settle tables 1, 8 and R2 by the UPI QR. | All three close. |
| C-55 | Seat a table, send 2 different dishes, make the bill, then **Table actions → Split by items**: one dish on each bill. | Two bills. Every dish is on exactly one of them. Each bill has its own number and its own service charge, GST and round off. Together the two totals are within ₹1 of what one bill would have been. Pay both by the UPI QR. |

## 7. Orders from guests' phones

Needs a teammate playing the customer (script 5) and one playing the waiter (script 3).

| Step | Do this | Check |
|---|---|---|
| C-56 | Ask the customer to place an order from their phone at a table. Watch the floor and the side menu. | The table shows that a QR order is waiting, and Guest orders shows a count. |
| C-57 | Open **Guest orders**. Read the waiting order. | It shows the table, the dishes, any notes and how long it has waited. |
| C-58 | Accept it. | "Sent to the kitchen." It leaves the list and the kitchen display shows it. |
| C-59 | Ask the customer to order again. This time **decline** it. | You must pick a reason first. The customer's phone shows it was declined, with your reason. Nothing reaches the kitchen. |
| C-60 | Ask the customer to order once more. Wait 2 minutes without accepting. | The table on the floor shows "Order waiting" with the minutes. It clears when you accept. |

## 8. After the sale

| Step | Do this | Check |
|---|---|---|
| C-61 | Open **Today's bills**. | The counts and amounts at the top (All, Paid, Waiting to pay, Open orders, Void) match what you did today. |
| C-62 | Find the table 4 order A bill: type its number in the one search box, then search by table. Open it. | Same dishes, amounts and bill number as when you settled it: ₹785. |
| C-63 | Reprint that bill's receipt. | The till says the receipt went to the printer (or clearly that it did not). The bill number and amounts do not change. |
| C-64 | Try to change, void or delete that paid bill. | You cannot. At most it offers a credit note, and that needs a manager. |
| C-65 | Look at every bill number you made today. | No number appears twice. Each looks like `KOR-2627-000042`: letters and digits with dashes, 16 characters or fewer. |
| C-66 | Seat a table, send 2 Masala Chai and make the bill (**order K**, ₹139). Try "Void bill" or "Record walk-out" from "Discount or void". | It needs a manager. Leave the table for the manager (script 6, M-07), or pay it by the UPI QR. |

## 9. Cash paid out, and your cash at the end

| Step | Do this | Check |
|---|---|---|
| C-67 | Open **Pay out**. Pay out ₹150 for milk: pick an expense head, add a note. | "Recorded" as an expense paid in cash. Tell your AI: *"Cash: pay out 150, milk."* If Pay out is not in your menu, say "C-67 not there" and ask the manager to do it (M-22). |
| C-68 | Try a pay out with no expense head, and with ₹0. | Each is refused clearly. Nothing is recorded. |
| C-69 | Look for an X report or a Z report on the till. | There is none. The day is closed by the manager in the dashboard (script 6). |
| C-70 | Ask your AI: *"How much cash did I take today, and how much did I pay out?"* Count your box. | If you did every cash step in this script exactly once and nobody else used your box: cash taken **₹4,777** (T1 483, order A 785, order A waived 714, order D 2,000, order C share 362, order B 433), paid out ₹150. Your box holds the ₹2,000 float plus **₹4,627**. |

## 10. Mistakes a real cashier makes

| Step | Do this | Check |
|---|---|---|
| C-71 | Tap **Settle** twice very quickly on a table bill paid by the UPI QR. | One invoice, one payment. |
| C-72 | Close the till app in the middle of an order on a table, then start it again and unlock. | The table, its sent dishes and its total are all still there. |
| C-73 | Type strange amounts in "Cash given": 0, letters, 10.555, 1,00,000. | Clear messages. No wrong totals or change. |
| C-74 | Open a back-office item in the side menu (e.g. Menu) with your cashier PIN. | You see only what a cashier may see, or a clear "no access" message. |
| C-75 | Add 30 different dishes to one takeaway ticket, with quantities above 10. | The ticket scrolls and stays readable. The total is right and written the Indian way (e.g. ₹1,00,000). Clear it. |

**Done?** Tell your AI: "Finished cashier script." Mention any steps you skipped or that were blocked.

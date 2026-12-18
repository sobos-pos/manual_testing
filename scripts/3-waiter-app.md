# Script 3: Waiter app

**You are:** Wasim, a waiter on the floor, using the waiter app on an Android phone.
**You need:** the waiter app, your waiter login (your phone number), a phone on Main Outlet's Wi-Fi, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a customer (script 5) for sections 4 and 9, the kitchen (script 4) for sections 5 and 9, the manager for W-33, W-34 and W-44, and the cashier for W-44. If nobody is free, mark those steps blocked.
**Time:** about 3 hours. Sections 1 to 8 are at Main Outlet; section 9 is at Cloud Outlet.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "W-xx not there". If you can't do a step, say "W-xx blocked".

**Ask the tech lead which way Main Outlet runs this round.** Checks marked **(till runs tables)** or **(Cloud runs tables)** apply only in that mode.

**Payments from the phone.** The waiter app has no UPI QR. A card, or UPI marked paid by hand, needs the manager's right and a slip number, so a waiter takes **cash**, or asks the cashier or manager.

**Cash sheet.** When you take cash from a guest, tell your AI, e.g. *"Cash: Order A table 4, 785, taken by me in the app."*

## 1. Start of shift (Main Outlet)

| Step | Do this | Check |
|---|---|---|
| W-01 | Open the app. Enter your phone number and ask for a code. | On the test server the code shows under the code box ("Test code: …") and no SMS arrives. On a server with SMS set up it arrives within about a minute and is never shown. The message on screen does not say whether the number is staff or not. |
| W-02 | Enter a wrong code once, then the right one. | The wrong code is refused clearly. The right one signs you in. |
| W-03 | Choose Main Outlet, if asked. | You see only this restaurant's outlets. |
| W-04 | **(till runs tables)** Connect to the till: Profile → Settings → Find till. **(Cloud runs tables)** Just wait on the home screen. | **(till runs tables)** The till is found by itself within a few seconds. It shows Connected and names the main computer. **(Cloud runs tables)** The app works through the cloud and finds the till by itself in the background. Either way you type no address. |
| W-05 | Before clocking in, try to open a table. | You are told to clock in first. |
| W-06 | Clock in. | It shows you are on shift, with the right time (Indian time). |
| W-07 | Look at the tabs and the profile menu. | Floor, Orders, Kitchen, Requests and Profile. Nothing for menu prices, staff or settings. **No "Cash shift"**. |

## 2. The floor

| Step | Do this | Check |
|---|---|---|
| W-08 | Open Floor. Compare it with the till's floor. | The same tables, in Main Hall and Rooftop, with the same states (available, occupied, cleaning) as the till shows. A table changed on the till changes here within a few seconds. |
| W-09 | Switch between your own tables and all tables. | "Mine" shows only tables assigned to you or that you opened. All shows every table. |
| W-10 | Open free table 4. Enter 2 guests. | The table opens. It shows as occupied here and on the till. |
| W-11 | Open a table that is still Cleaning. | You are asked whether to seat anyway, and for a reason. With a reason the table opens. Without one it does not. |

## 3. Taking an order

| Step | Do this | Check |
|---|---|---|
| W-12 | On table 4, add **order A** (1 Butter Chicken, 2 Butter Naan, 1 Jeera Rice). Use search for one dish and the Veg filter for another. | Search finds dishes by part of the name. The Veg filter hides non-veg dishes. Prices match the price list. |
| W-13 | On the Butter Chicken, choose a spice level and add the note "less oil". | The choice and the note show on the line. |
| W-14 | Open the cart. | Three lines, right quantities, total before tax ₹680. |
| W-15 | Send to Kitchen. | "Sent to the kitchen." The kitchen display shows the order with the spice level and your note. Butter Naan shows at the Tandoor. |
| W-16 | Tap Send twice very quickly on a second round (1 Masala Chai). | The chai goes once, not twice. |
| W-17 | Open the table. Look at its rounds. | Both rounds are listed under "In the kitchen", with a running total. |
| W-18 | Open table R2 on the Rooftop and add 1 Butter Chicken. | The price is ₹400, not ₹360. Remove it from the cart, and close the table again. |
| W-19 | Hold a dish on the menu (e.g. Rasmalai) and mark it sold out. | It is marked sold out here, on the till and on the customer's menu within a few seconds, and cannot be added. |
| W-20 | Bring it back from the Sold out list. | It can be ordered again everywhere. |

## 4. Guests ordering from their phones

Needs a teammate playing the customer (script 5).

| Step | Do this | Check |
|---|---|---|
| W-21 | Open table 3 with 2 guests. Open "Pair a guest device". Show the code to the customer. | A QR is shown clearly, and **(till runs tables)** a table PIN too. **(Cloud runs tables)** No PIN, the QR only (OQ-5). The QR refreshes by itself while the screen is open. |
| W-22 | The customer scans the QR (or types the PIN). | Your app says a device was paired to table 3 and shows how many devices are paired. |
| W-23 | Wait 3 minutes with the pairing screen closed, then ask a second customer to use a photo of the old QR. | It is refused: the code has expired. A fresh code from your screen works. |
| W-24 | Rotate the code while a customer is about to scan the old one. | The old code stops working at once. |
| W-25 | The customer places **order G round 1** (2 Masala Dosa, 2 Filter Coffee). | You get a notification for your table. The round is under "Awaiting your review". **Nothing is on the kitchen display yet.** |
| W-26 | Open the round and accept it. | The kitchen ticket fires now. The customer's phone shows it was accepted. |
| W-27 | The customer orders again. Reject this round with a reason ("out of stock"). | A reason is required. The customer's phone shows it was not accepted, with your reason. Nothing reaches the kitchen. |
| W-28 | The customer orders **round 2** (1 Rasmalai). Do not accept it for 2 minutes. | After 90 seconds the table on your floor shows "Order waiting" with the minutes. It clears when you accept. Accept it. |
| W-29 | The customer taps Call server, Ask for water and Ask for the bill. | Each arrives in Requests within a few seconds, with the right table. You can mark it in progress, then completed. |
| W-30 | The customer taps "Ready to order". | Requests shows "Table 3 is ready to order". |
| W-31 | Unpair all guest devices, with a reason. | The customer can no longer order until paired again. |

## 5. Serving and changing

Needs the kitchen teammate (script 4) for W-32.

| Step | Do this | Check |
|---|---|---|
| W-32 | Ask the kitchen to mark your order ready. Open "Ready to serve". | You are notified. The order is listed as ready. Mark it served, and confirm. It moves to Served. |
| W-33 | On table 4, cancel the Masala Chai that already went to the kitchen. | You must pick a reason. **(till runs tables)** It asks for a **manager's PIN** on your phone; with it the chai is cancelled and the kitchen is told; without it nothing changes. **(Cloud runs tables)** The app offers no manager override (KG-3): the manager cancels it from the till or POS. |
| W-34 | Try to cancel table 4's whole order. | It also needs a reason and a manager. Don't complete it. |
| W-35 | Add a kitchen note to a sent dish. | The kitchen sees the note. The bill does not change. |
| W-36 | Open the Kitchen tab. | You can see the kitchen's tickets but cannot change them. |
| W-37 | Open table 1 with 2 guests and send 2 Masala Chai. From table options, move the table to free table 8. | The order and total move to table 8. Table 1 is released. The same in both of Main Outlet's modes (since 15 December 2026). |
| W-38 | Join free table 7 to table 8, then un-join it. | Both show as one party while joined. Table 7 is released after. The same in both of Main Outlet's modes (since 15 December 2026). |
| W-39 | Open table 2 and send 1 Filter Coffee. Move 1 Masala Chai from table 8 to table 2. | The chai leaves table 8's total and appears on table 2's. Nothing is lost or doubled. The same in both modes. |

## 6. The bill and the payment

| Step | Do this | Check |
|---|---|---|
| W-40 | Table 4 now holds exactly **order A** (the chai was cancelled). Prepare its bill while some food is still not marked served. | You are warned that some food is not served yet, and can go back or carry on. |
| W-41 | Prepare the bill. | Subtotal ₹680, service charge ₹68, tax ₹37.40, round off −₹0.40, **To pay ₹785**. The same figures as on the till. |
| W-42 | Choose Cash, ₹800 given, and settle. | Give back ₹15. The table closes. The till shows the bill as paid. The payment is recorded as taken by you, in the waiter app. Tell your AI the cash line. |
| W-43 | Prepare table 3's bill (**order G**: the two rounds you accepted). Look at it, then choose Card and try to settle. | **To pay ₹681** (Subtotal ₹590, service charge ₹59). The rejected round is not on it. The card needs the manager's right and a slip number, so you are refused (OQ-4). If it goes through without them, report it once: **KG-5**. |
| W-44 | Settle table 3 in cash instead: ₹700 given. Then prepare the bills for tables 2 and 8 and choose UPI. | Table 3: give back ₹19. Tables 2 and 8: no QR is shown on the phone, and "mark paid" by hand is refused for a waiter (or KG-5). Ask the cashier to settle tables 2 and 8 at the till by the UPI QR. |
| W-45 | Look at the payment methods offered. | Only Cash, Card and UPI. Nothing the outlet doesn't take. |
| W-46 | Tap Settle twice very quickly on a cash bill. | The bill is paid once. |
| W-47 | Reprint the kitchen ticket for a table's last round. | "Reprint sent to the till." |
| W-48 | After the guests leave, mark Guests left, then Mark clean & available. | The table goes to Cleaning, then free, here and on the till. |
| W-49 | Open table 5, add nothing, and close the table. | It closes with no bill. |

## 7. Takeaway from the phone

| Step | Do this | Check |
|---|---|---|
| W-50 | Start a takeaway. Add **order T1** (1 Chicken Biryani, 1 Sweet Lassi). Try to pay without a guest name. | It asks for the name. The pay button stays off until a name is entered. |
| W-51 | Enter `TEST Suresh`, no phone. Review and pay in cash, ₹500 given. | **To pay ₹483**, with ₹10 packaging and no service charge. Give back ₹17. After payment you see Paid, an invoice number, and the kitchen gets the order. Tell your AI the cash line. |
| W-52 | Repeat with a phone number of 9 digits, then 10 digits. | 9 digits is refused clearly. 10 digits is accepted. Cancel the order. |

## 8. Real life (Main Outlet)

| Step | Do this | Check |
|---|---|---|
| W-53 | Lock the phone for 5 minutes in the middle of an order, then unlock. | The app is where you left it. Nothing is lost or sent twice. |
| W-54 | Turn the phone's Wi-Fi **and** mobile data off. Build a round and send it. Turn them on. | A clear message says the phone can reach neither the cloud nor the till. The round stays on the phone as a draft; nothing is promised. After reconnecting you send it, and it goes once. |
| W-55 | **(Cloud runs tables)** Turn only the Wi-Fi off, keep mobile data on, and send a round. **(till runs tables)** Skip: say "W-55 not there". | It goes through the cloud, once, and prints at the till as usual. |
| W-56 | Walk to a weak-signal corner and send a round. | It either goes, or clearly waits. Never a spinner with no message, never a double order. |
| W-57 | Ask the tech team to switch the till off for a minute. Send a round. | **(till runs tables)** The app says it can't reach the restaurant computer. **(Cloud runs tables)** The round is refused with a message naming the station whose printer or screen can't be reached, unless another one can take it. Either way, when the till is back it works again and the floor is right. |
| W-58 | Use the app on the smallest phone you have, and turn it sideways. | Everything is readable. Buttons are easy to tap. |
| W-59 | Close the app completely and open it again. | You are still signed in and on shift. The floor loads within a few seconds. |

The internet going down at Main Outlet, and the till taking over, are tested by the whole team in script 7, scene 8.

## 9. Cloud Outlet

Cloud Outlet has no till. The tech lead must have given you access to it. Needs the kitchen (script 4, section 7) and a customer (script 5, section 8).

| Step | Do this | Check |
|---|---|---|
| W-60 | Sign out. Sign in again with your phone and code, and choose **Cloud Outlet**. Don't connect to any till. Clock in. | The app shows "Cloud ordering". It works on mobile data alone. It never asks for a till. |
| W-61 | On Floor, open a free table with 2 guests. | The table is occupied, with its real name, section and you as its waiter. A pairing QR and code appear, with an expiry time in Indian time. |
| W-62 | Look for move table, join tables and move items on that table. | Offered, and they work as at Main Outlet (W-37 to W-39), since 15 December 2026. If one is missing or refused, report it. |
| W-63 | Have the customer scan the QR and pair. Refresh the code, then rotate it. | The new QR works. The rotated-out QR no longer lets a new phone join. |
| W-64 | Add a dish with a required choice and a kitchen note. Save the round, then send it to the kitchen. | It appears **once** on the right Kitchen screen. The table's rounds show its order number and status. |
| W-65 | The customer places a round from their phone. Open the review list. Accept it. Have them order again and reject it with a reason. | The accepted round fires one ticket. The rejected one never reaches the kitchen. |
| W-66 | If a second waiter is free, ask them to sign in at Cloud Outlet and look at your table's guest rounds. | They cannot accept or reject your table's rounds. |
| W-67 | Ask the kitchen to close every Kitchen screen for the dish's station and wait 3 minutes. Send a new round. | It is sent: at Cloud Outlet a closed Kitchen screen no longer stops a round (15 December 2026). When the kitchen reopens the screen, the ticket is there once. |
| W-68 | Open the ticket status for a round. Ask the kitchen to press Ready on it. | The status changes to ready in the app. |
| W-69 | Request the table's bill. Leave the screen and come back. | Only accepted rounds are on it, with the same figures as the answer sheet. The bill is still there when you come back; you don't request it twice. |
| W-70 | Settle in cash. | The bill shows as settled, with an invoice number. The floor updates. |
| W-71 | On another table's bill, try Card and hand-marked UPI. | Refused for a waiter (no right to mark payments by hand). If the manager signs in on your phone, each needs a slip number and then works, marked unconfirmed. |
| W-72 | Turn mobile data and Wi-Fi off. Try to send a round and to settle. | Both are blocked with the offline message. Turn them on again. If an action lost its answer, the app checks it and shows one result; it never sends a second order or payment. |

## 10. Your own things

| Step | Do this | Check |
|---|---|---|
| W-73 | Open your roster, shift details and performance. | They show your own information only. |
| W-74 | Apply for a day's leave. | It is saved and shows as waiting for approval. |
| W-75 | Open notifications and Help. | Your notifications are listed, newest first. Help opens. |
| W-76 | Try to sign out while still clocked in. | You are warned that you're still clocked in, and offered to clock out and sign out. |
| W-77 | Clock out and sign out. | The clock-out time is right. You cannot see tables or orders until you sign in again. |

**Done?** Tell your AI: "Finished waiter script." Mention any steps you skipped or that were blocked.

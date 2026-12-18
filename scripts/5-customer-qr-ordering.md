# Script 5: Customer ordering and table booking

**You are:** a guest sitting at table 3, ordering from your own phone.
**You need:** your own phone on mobile data (not the restaurant's Wi-Fi), the printed QR for table 3 at each outlet, the booking link from the tech lead, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a waiter (script 3, steps W-21 to W-31, or W-60 to W-66 at Cloud Outlet) for sections 2 to 4 and 8. A second customer with their own phone for section 5.
**Time:** about 2 hours.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "G-xx not there". If you can't do a step, say "G-xx blocked".

Sections 1 to 7 are at **Main Outlet**. Ask the tech lead which way it runs this round: checks marked **(till runs tables)** or **(Cloud runs tables)** apply only in that mode. Section 8 is at Cloud Outlet.

**Never pay real money** unless the tech lead tells you to.

## 1. Look at the menu

No waiter is needed yet. Anyone can look.

| Step | Do this | Check |
|---|---|---|
| G-01 | Scan table 3's QR with your phone camera. | The menu opens in about 2 seconds, with the restaurant's name and "table 3". You did not have to install anything or sign in. |
| G-02 | Browse every category. | All seven categories and their dishes load, with prices that match the price list (Main Hall prices). Veg dishes carry the veg mark. Photos show where the owner added them. |
| G-03 | Use search and the vegetarian filter. | Search finds dishes by part of the name. The filter hides non-veg dishes. |
| G-04 | Tap a dish (not its Add button). | A dish page opens with its name, price and description, and "More from" its section below. Your phone's Back button returns you to the menu, where you were. |
| G-05 | Ask the waiter to mark Rasmalai sold out (W-19), then look at it. | It is shown as sold out and cannot be added. When the waiter brings it back, you can add it again. |
| G-06 | On Masala Dosa, tap Add. In the options pop-up, add Cheese, set the quantity to 2, and add the note "less spicy". | The price shows ₹150 + ₹40 for each, ₹380 for 2. The note is kept. A short message confirms it was added. |
| G-07 | Open a dish with a choice you must make (Paneer Butter Masala has a spice level; or `TEST Lemon Soda` if the owner made it, O-16). Try to add it without choosing. | It stops you and shows what is required. With the choice made, it adds. Escape or the backdrop closes the pop-up without adding. |
| G-08 | Open the cart. Edit the Masala Dosa line, change a quantity, remove a dish, then clear the cart. | The total updates correctly each time. Removing offers Undo. Clearing asks you to confirm. |

## 2. Get permission to order

| Step | Do this | Check |
|---|---|---|
| G-09 | Put 1 Masala Chai in the cart and try to place the order before any waiter has paired you. | You cannot. You are asked to have your server start the order. Nothing reaches the restaurant. |
| G-10 | Tap "Ready to order". | You are asked to scan your server's code, or told that your server has been told. It never places an order by itself. |
| G-11 | The waiter shows their pairing code (W-21). Scan it from the app's own scanner. | You are connected to table 3. The screen names your server. |
| G-12 | **(till runs tables)** If your camera does not work, type the table PIN the waiter reads out. Type a wrong PIN once first. **(Cloud runs tables)** Look for a PIN option. | **(till runs tables)** The wrong PIN is refused clearly and tells you how many tries are left. The right one connects you. (Don't try more than twice: five wrong PINs lock the table's PIN.) **(Cloud runs tables)** No PIN is offered; only the waiter's QR works (OQ-5). |
| G-13 | If asked for your phone number, enter it, then the code shown under the code box ("Test code: …"). Enter a wrong code once. | The code shows at once on the test server; no SMS arrives. The wrong code is refused. |

## 3. Order, round after round

This is **order G** on the test restaurant page.

| Step | Do this | Check |
|---|---|---|
| G-14 | Clear the cart. Place round 1: 2 Masala Dosa, 2 Filter Coffee. | You see it was sent to your server and is waiting. It is **not** shown as being cooked yet. |
| G-15 | Ask the waiter to accept it (W-26). | Within a few seconds your screen shows the round as accepted. |
| G-16 | Tap Place order twice very quickly on a second order of 1 Gulab Jamun. | One order is sent, not two. |
| G-17 | Ask the waiter to reject that order with a reason (W-27). | Your screen shows it was not accepted, with the waiter's reason. |
| G-18 | Place round 2: 1 Rasmalai. You do not scan anything again. | It is sent without pairing again. After the waiter accepts it (W-28), it shows as accepted. |
| G-19 | Open My orders. | Both accepted rounds are listed. The running total covers only accepted rounds: ₹590 of dishes (it may be shown with GST added). The rejected Gulab Jamun is not counted. |
| G-20 | Tap Call server. Then Ask for water. Then Ask for the bill. Then Ready to order, if it is shown. | Each shows as sent, then "On their way" when the waiter picks it up (W-29, W-30). Asking for the same thing again says you already asked. |
| G-21 | Ask the waiter to prepare the bill. Look for a way to pay on your phone. | The table shows the bill is being settled. There is no pay button: you are told your server will take payment at the table. The bill is **₹681**. |

## 4. Real-life problems

| Step | Do this | Check |
|---|---|---|
| G-22 | Before the bill is paid, refresh the page. Then close the browser and scan table 3's QR again. | You are still connected to your table and your orders are still there. You did not need the waiter again. |
| G-23 | Lock your phone for 5 minutes, then come back. | The page still works. Your orders are right. |
| G-24 | Switch between Wi-Fi and mobile data, or go to a weak-signal spot, and place an order. | It either goes once, or you get a clear message (a banner says you are offline). Never a spinner for more than about 5 seconds. Never a double order. |
| G-25 | When the team cuts Main Outlet's internet (script 7 scene 8, or the tech lead), try to order. | A clear message says ordering from the phone is not available now and the waiter will take the order. **(Cloud runs tables)** After the internet is back and the till has handed back (a minute or two), order again **without pairing again**: it works. |
| G-26 | After the waiter has taken payment and the table is closed, try to order again. | You cannot. A new visit needs the waiter to pair you again. |
| G-27 | Scan the QR of a **different** table (table 4). | You see the menu, but none of table 3's orders. You cannot order on table 4 without that table's waiter pairing you. |
| G-28 | Open the page in a private (incognito) window using table 3's link. | You see the menu only. You are not connected to any table. |

## 5. Two guests at one table

Needs a second customer with their own phone. Start a new visit on table 3 with the waiter.

| Step | Do this | Check |
|---|---|---|
| G-29 | You pair and order 1 Masala Chai. The second customer scans table 3's QR and tries to order without pairing. | They can browse but not order. |
| G-30 | Use "Invite your table" to share the table, or have the waiter show the code to the second customer. | The second customer joins the same table. |
| G-31 | The second customer looks at My orders. | They see your Masala Chai and the same running total as you. |
| G-32 | Both of you place a different dish at the same moment. | Both orders reach the waiter, once each. After the waiter accepts both, both phones show the same list and the same total. |
| G-33 | Ask the waiter to prepare the bill. A third phone now tries to join. | It is refused: the bill is in progress. The two of you can still add a dessert. |
| G-34 | Ask the waiter to unpair the devices (W-31). | Neither of you can order any more. |

## 6. Takeaway from a QR

**Not in this release.** Guest takeaway by QR is switched off on the test server (`KNOWN-LIMITS.md`, "Not in this release"). Skip G-35 to G-37 and tell your AI "G-35 to G-37 skipped: not in this release". Run them only if the tech lead says it has been switched on.

| Step | Do this | Check |
|---|---|---|
| G-35 | Open the takeaway link. Add **order T1** (1 Chicken Biryani, 1 Sweet Lassi). | No waiter is needed. The total is **₹483**, with ₹10 packaging and no service charge. |
| G-36 | Pay with the test payment the tech lead gave you. | You see Paid and your collection number. The kitchen gets the order only after the payment went through. |
| G-37 | Start another takeaway and cancel the payment half-way. | You are told the payment did not go through. No order reaches the kitchen. You are not charged. |

## 7. Book a table

| Step | Do this | Check |
|---|---|---|
| G-38 | Open the booking link. Choose tomorrow, 4 people, and look at the available times. | Times are offered in 30-minute steps, only while the restaurant is open. |
| G-39 | Book 8:00 pm with your name and phone number. | You see either "Your table is confirmed" or that the request was sent and the restaurant will confirm. Any SMS arrives. |
| G-40 | Try to book: a date in the past, 0 people, 13 people, a phone number with letters, no name. | Each is stopped with a clear message. Nothing is booked. |
| G-41 | Tap the Book button twice very quickly on a second booking. | One booking is made, not two. |
| G-42 | Ask the owner or manager to look in Reservations. | Your booking is there once, with the right date, time, party size, name and phone. |

## 8. Cloud Outlet

Use Cloud Outlet's printed QR for table 3. Needs the waiter (script 3, section 9) and, for G-47, the counter (script 8) or the kitchen (script 4, section 7).

| Step | Do this | Check |
|---|---|---|
| G-43 | Scan Cloud Outlet's table 3 QR. | The menu opens with Cloud Outlet's name and "table 3", at the same prices as Main Outlet. |
| G-44 | Try to order without pairing. Then look for a table PIN option. | You cannot order. There is no PIN: only the waiter's QR (OQ-5). |
| G-45 | The waiter opens table 3 and shows the pairing QR. Scan it and place 1 Masala Chai. | You are connected. The round waits for the waiter. Nothing reaches a kitchen screen until it is accepted. |
| G-46 | Ask the waiter to accept it. Then place 1 Filter Coffee and ask the waiter to decline it with a reason. | The first shows as accepted. The second shows as not accepted, with the reason. |
| G-47 | Ask the kitchen to close the Beverage Bar screen and wait 3 minutes. Place 1 Sweet Lassi. Ask the waiter or cashier to accept it. | It is accepted and your phone shows it as accepted, once. (A closed Kitchen screen no longer stops a round, 15 December 2026.) |
| G-48 | Turn your phone's Wi-Fi on and connect to Cloud Outlet's Wi-Fi while the tech lead has cut its internet (script 9 scene 9). Try to order. Then switch to mobile data. | On the outlet's Wi-Fi: an offline message, nothing sent. On mobile data: the page works again; an order you place waits for the waiter as usual. |
| G-49 | Ask for the bill. Look for a way to pay. | No pay button: your server takes payment. After it is paid, you cannot order any more. |

## 9. Ordering from the restaurant's own website

Only if the tech lead set up a test website for the outlet (Dashboard → Tables & Floor → Website). Otherwise say "G-50 to G-53 not there".

| Step | Do this | Check |
|---|---|---|
| G-50 | Open the test website on your phone. Find its ordering section. | The outlet's menu shows inside the website, looking like part of it. |
| G-51 | Scan the waiter's pairing QR from inside the website (or with your camera, as the tech lead says). Place 1 Masala Chai. | You are connected to the table, and the round reaches the waiter as usual. |
| G-52 | Refresh the website. | You are still connected to your table, with your order. |
| G-53 | Ask the tech lead to try the same ordering page inside a website that is **not** on the outlet's list. | It does not show inside that website. |

**Done?** Tell your AI: "Finished customer script." Mention any steps you skipped or that were blocked.

# Script 9: A full day at Cloud Outlet

The whole team runs one day at Cloud Outlet together, from opening to closing. Cloud Outlet has **no till**: the counter is POS in a browser, the kitchen reads Kitchen screens, the waiter app talks to the cloud. It ends with a check that every rupee is accounted for.

**Run it after scripts 3 (section 9), 4 (section 7), 5 (section 8) and 8.** Run it on a day when nobody does any other testing at Cloud Outlet, and start with a clean day (`SETUP.md` section 7). It can follow script 7 on the same day, with the same team.

**Time:** about 2.5 hours.

## The team

| Role | Who | Uses |
|---|---|---|
| **Owner** | Rohan | Dashboard on a laptop |
| **Manager** | Meera | POS in their own browser, dashboard. Takes every card payment |
| **Cashier** | Priya | POS in a browser on a laptop |
| **Waiter** | Wasim | Waiter app, signed in at Cloud Outlet |
| **Kitchen** | Farhan | Three Kitchen screens, one per station (tablets or browser windows) |
| **Guest 1, Guest 2** | Two testers | Their own phones |
| **Tech lead** | | Cuts and restores the outlet's internet in scene 9 |

Each person tells their own AI the step number if something goes wrong, and says **"Cloud Outlet"**: it checks the problem and gives them the text for a GitHub issue. The cashier, the waiter and the manager tell their AI every cash line, with who took it. One person reads the steps aloud.

Keep a ₹2,000 change float in a box; the system does not know about it.

## Scene 1: Opening

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-01 | Waiter | Sign in to the waiter app, choose Cloud Outlet, clock in. | "Cloud ordering". No till to find. On shift with the right time. |
| CD-02 | Kitchen | Open a Kitchen screen for Main Kitchen, one for Tandoor and one for Beverage Bar. | Each names its station, is empty and shows it is connected. |
| CD-03 | Cashier | Sign in to the dashboard, choose Cloud Outlet, open POS. Put the ₹2,000 float in the box. | POS opens on **Dine in**, the floor. No PIN pad, nothing about a till, no red "Set up a counter" notice. |
| CD-04 | Owner | Open the dashboard: home and Node & Devices for Cloud Outlet. | Home shows the outlet as **Cloud only**. Node & Devices lists no till: the till, print-route and printer parts are greyed out with a reason, and the Conflicts and Alerts tabs can't be opened. The kitchen screens show as connected. No table is open. Today's sales are zero. |

## Scene 2: The takeaway rush

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-05 | Cashier | Sell **T1** for `TEST Ravi`: cash, ₹500 given. | To pay ₹483, change ₹17. *Cloud Outlet cash: T1 483, Priya.* |
| CD-06 | Cashier | Sell **T2** for `TEST Anita` by the UPI QR. | To pay ₹284. The sale completes by itself once paid. |
| CD-07 | Kitchen | Watch the screens. Mark each item Ready. | T1: Chicken Biryani on Main Kitchen, Sweet Lassi on Beverage Bar. T2: Masala Dosa on Main Kitchen, Filter Coffee on Beverage Bar. Each once. |

## Scene 3: Lunch for two

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-08 | Waiter | Open table 4 with 2 guests. Send **order A**. | Each station's screen shows its part once. Butter Naan is on Tandoor. |
| CD-09 | Kitchen, Waiter | Kitchen marks it ready. | The waiter sees the round as ready. |
| CD-10 | Cashier | In POS, cut table 4's bill. Tap **Settle**, Cash, ₹800 given. When the guests have gone, tap **Guests left**, then **Mark clean & available**. | **To pay ₹785** (Subtotal ₹680, service charge ₹68, GST ₹37.40). Give back ₹15. The table goes Paid → Cleaning → Available. *Cloud Outlet cash: Order A 785, Priya.* |

## Scene 4: A discount and a card

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-11 | Cashier | Seat table 2. Send **order E**. Cut the bill. Apply a discount of ₹142, with a reason. | Before the discount ₹1,640. After: **To pay ₹1,476** (service charge ₹127.80, GST ₹70.30). If ₹1,491, it is OQ-1: write down the figure. |
| CD-12 | Cashier, Manager | The guest pays by card. The cashier opens Settle. Then the manager signs in to POS in their own browser and takes it by card with the slip number. | For the cashier, Card says **Needs a manager** (OQ-4). The manager can't confirm without the slip number; with it, the payment settles. The table shows Paid. |

## Scene 5: The Rooftop

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-13 | Waiter | Open table R2 with 2 guests. Send **order F** (1 Butter Chicken, 2 Garlic Naan, 2 Mango Lassi). | The dishes are at Rooftop prices: ₹400, ₹95, ₹145. |
| CD-14 | Cashier | Cut R2's bill and take it by the UPI QR. | **To pay ₹1,016.** If ₹912, the Rooftop prices were not used. |

## Scene 6: Guests order from their phones

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-15 | Waiter, Guest 1, Guest 2 | The waiter opens table 3 and shows the pairing QR. Both guests scan it and pair. | Both pair. There is no table PIN. The waiter sees 2 devices. |
| CD-16 | Guest 1, Waiter | Guest 1 orders 2 Masala Dosa and 2 Filter Coffee. The waiter accepts in the app. | Nothing reaches a kitchen screen until the waiter accepts. Then one ticket on Main Kitchen and one on Beverage Bar. |
| CD-17 | Guest 2 | Order 1 Rasmalai. Nobody accepts it for 2 minutes. | After 90 seconds the waiter's floor shows "Order waiting" on table 3. POS → Guest orders lists it. |
| CD-18 | Cashier | Accept it from POS → Guest orders. | It reaches Main Kitchen once. Both guests see it as accepted. It leaves the list. |
| CD-19 | Guest 1, Waiter | Guest 1 asks for the bill. | The waiter gets the request within a few seconds, on table 3. |
| CD-20 | Waiter, Cashier | The waiter requests the bill in the app. The cashier takes it by the UPI QR in POS. | **Order G: To pay ₹681.** After payment, neither guest can order any more. |

## Scene 7: A Kitchen screen goes dark

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-21 | Kitchen | Close the **Tandoor** screen. Everyone waits 3 minutes. | — |
| CD-22 | Cashier | Seat table 7 with 3 guests. Send **order C** (it has 4 Tandoori Roti). | It is sent: a Cloud only outlet never refuses an order because a Kitchen screen is closed (owner decision, 15 December 2026). Main Kitchen and Beverage Bar show their parts at once. |
| CD-23 | Kitchen | The kitchen opens the Tandoor screen again and waits until it has loaded. | The 4 Tandoori Roti are on it, **once**. Nothing is missing on any station and nothing is shown twice. |
| CD-24 | Cashier | Cut the bill. Split it 3 ways. Take one share in cash, the other two by the UPI QR. | Three shares of **₹362**. One bill, three payments. The table frees after the third. *Cloud Outlet cash: Order C share 362, Priya.* |

## Scene 8: A walk-out, and the milk

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-25 | Cashier, Manager | Seat table 6. Send **order K** (2 Masala Chai). Cut the bill (₹139). The guests leave without paying. The cashier tries "Guest walked out"; then the manager voids the bill with the reason "walked out". | "A walk-out is not recorded here" (KG-3). The void needs a reason. The bill shows as void, not as a sale. The table frees. |
| CD-26 | Cashier | The milk man is paid ₹150 from the cash box. Record it in POS → Pay out, with an expense head. (If Pay out isn't there, the manager records it in Orders & Billing → Expenses as paid in cash.) | Saved as an expense paid in cash. *Cloud Outlet cash: expense 150.* |

## Scene 9: The internet goes down

The tech lead cuts the **outlet's** internet; the Wi-Fi stays up. Keep it off for 10 minutes.

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-27 | Waiter | **Before the cut:** open table 1 with 2 guests and send **order B** (3 Garlic Naan, 2 Masala Chai). | It reaches Tandoor and Beverage Bar. |
| CD-28 | Tech lead | Cut the outlet's internet. Tell everyone. | — |
| CD-29 | Cashier | Look at POS on the laptop. | It is covered by **"No internet"**: nothing can be ordered or paid. It suggests the backup connection. |
| CD-30 | Kitchen | Look at the Kitchen screens. | Each shows clearly that it has lost the connection (or when it last updated). Write down what you see. |
| CD-31 | Waiter | On the outlet's Wi-Fi, try to request table 1's bill. Then switch the phone to mobile data, Wi-Fi off, and try again. Settle it in cash. | On the Wi-Fi: the offline message, nothing sent. On mobile data: **To pay ₹433**. Settled once. *Cloud Outlet cash: Order B 433, Wasim.* |
| CD-32 | Cashier | Connect the laptop to a phone hotspot. | The cover lifts. Don't sell anything until the internet is back. |
| CD-33 | Tech lead | Restore the internet. | — |
| CD-34 | Everyone | Put the laptop and the phone back on the outlet's Wi-Fi. Wait 2 minutes. | The Kitchen screens reconnect by themselves, or after one reload. Order B is in POS → Bills **once**, paid, with Wasim's cash. Nothing from before the cut is missing. |

## Scene 10: Closing

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-35 | Manager | In the dashboard, open Orders & Billing → **Day end** for Cloud Outlet. Read "Close the day". | Nothing is blocking: every table is paid or closed. |
| CD-36 | Manager | Read Payment methods, the **Cash summary**, "Cash taken by staff member" and "Cash taken by where it was taken". Ask your AI for the cash figures. | They match the table below. Card shows all of it as unconfirmed. Priya's and Wasim's cash are listed apart; POS and the waiter app are listed apart. Nothing from Main Outlet. |
| CD-37 | Manager | Read "Invoices by series". | One series, all from the cloud. No number repeats. |
| CD-38 | Manager | Count the cash box. Take away the ₹2,000 float. Enter the rest as **Counted cash (optional)**. Press **Take Z report** and confirm. | If the count is ₹1,913, it says Balanced. Then "Day closed". |
| CD-39 | Waiter | Clock out. | The time is right. |

## The day must add up to this

Compare Day end, the sales summary in Analytics and your AI's totals. All three must agree.

| | Amount |
|---|---|
| Paid bills | 8 |
| Total collected | **₹6,244.00** |
| of which Cash | ₹2,063.00 (T1, order A, one share of order C, order B) |
| of which UPI, by the QR | ₹2,705.00 (T2, order F, order G, two shares of order C) |
| of which Card, all unconfirmed | ₹1,476.00 (order E) |
| Cash taken by Priya, in POS | ₹1,630.00 (T1, A, C share) |
| Cash taken by Wasim, in the waiter app | ₹433.00 (B) |
| Discounts | 1 (₹142.00 on order E) |
| Voided bills | 1 (order K, ₹139) |
| Cash expenses | ₹150.00 (milk) |
| **Expected cash** | **₹1,913.00** = ₹2,063.00 − ₹150.00 |
| The box should hold | ₹3,913.00 (with the float) |

If order E came to ₹1,491 (OQ-1), the total is ₹6,259.00 and card is ₹1,491.00. Cash does not change.

## The next morning

| Step | Who | Do this | Check |
|---|---|---|---|
| CD-40 | Owner | Open yesterday's Day end and the sales summary for Cloud Outlet. Then for Main Outlet. | Cloud Outlet's figures match the table above. Each outlet shows only its own sales. |
| CD-41 | Owner | Open Audit. Find the ₹142 discount, the manager's card payment, the void and the milk expense. | Each is there with who did it, when and why. |

**Done?** Each person tells their own AI: "Finished Cloud Outlet day, steps … passed."

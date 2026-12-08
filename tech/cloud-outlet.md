# Cloud Outlet checklist

Cloud Outlet has **no till**. Everything runs on the cloud: POS in a browser, the Kitchen screen in the dashboard, an optional Star CloudPRNT kitchen printer, and the waiter app in cloud mode. An outlet counts as having no till whenever it has no active paired till; nothing is switched.

**Setup:** Cloud Outlet built as in `../SETUP.md` section 3, with Main Kitchen, Tandoor and Beverage Bar stations; three tablets or browser windows for Kitchen screens; a Star CloudPRNT printer if you have one; a phone hotspot; Razorpay in test mode.

## 1. Kitchen destinations (owner decision 15)

The cloud takes an order only if every station on it has a working destination: a Kitchen screen that checked in recently, or a cloud printer that polled recently. A screen checks in every 30 seconds; the window is the outlet's "offline after" setting (about 90 seconds).

| ID | Check | Pass when |
|---|---|---|
| CO-01 | All three Kitchen screens open; sell a takeaway with one dish from each station | One ticket on each station's screen within about 5 seconds, once. |
| CO-02 | Close the Tandoor screen. Try a takeaway with Butter Naan at once, then after 3 minutes | Straight away it may still go (the screen is still inside its window): the ticket waits on the cloud and shows when a Tandoor screen opens. After 3 minutes it is refused **before payment**, naming Tandoor. No bill, no order, no payment. |
| CO-03 | The same with a table round from POS, from the waiter app, and a guest round being accepted | Each is refused the same way, naming the station. The draft or the waiting guest round is kept. |
| CO-04 | Two screens open on the same station; close one | Orders still go. |
| CO-05 | Reopen the closed station's screen | Orders for it go through as soon as it has loaded and checked in. |
| CO-06 | Change the outlet's "offline after" setting to 60 seconds and repeat CO-02 (then set it back) | The refusal starts about 60 seconds after the screen closed. |
| CO-07 | A station with neither a screen nor a cloud printer, ever | It is listed in Node & Devices as having no destination. Orders for its dishes are refused from the start. |

## 2. Kitchen screen

| ID | Check | Pass when |
|---|---|---|
| CO-08 | A ticket shown on two screens of the same station | It is acknowledged the first time it shows. A reload does not acknowledge it again or show it twice. |
| CO-09 | Ready on a card; Ready again from another screen at the same moment | Marked ready once. The waiter app shows the round as ready. |
| CO-10 | The card's colour and minutes against the outlet's "warn" and "late" settings | Amber at the warn time, red at the late time, with the minutes always shown. |
| CO-11 | What a card says: ticket number, order number, minutes, dishes, quantities, notes, extras | No prices. **The card shows no table or "Takeaway" label today: KG-7.** |
| CO-12 | An add-on round, and a cancelled round | The add-on is labelled as an add-on. The cancellation is shown clearly (record how). |
| CO-13 | Network loss on a screen for 1 minute | An error with Retry, or a clear lost-connection notice. It catches up after. Count it against CO-02: a screen that is offline longer than the window stops orders for its station. |

## 3. Cloud printer (Star CloudPRNT), if you have one

| ID | Check | Pass when |
|---|---|---|
| CO-14 | Node & Devices → register a cloud printer for Cloud Outlet | It is registered with no till. Its set-up details are shown **once**. It is listed as "Cloud printer (Star CloudPRNT) · never polled" until the printer first asks for work. |
| CO-15 | Set the printer up with those details; route Beverage Bar's kitchen tickets to it | The listing shows when it last polled. A Beverage Bar ticket prints on it within a few seconds, once. |
| CO-16 | Close every Beverage Bar Kitchen screen, keep the printer on | Beverage Bar orders still go: the printer is a destination. |
| CO-17 | Switch the printer off for 3 minutes, no screen open | Beverage Bar orders are refused, naming the station. When it is back on, tickets print once and orders go again. |
| CO-18 | Look for a cloud printer for bills or receipts | Not offered (decision 16). |

## 4. The counter (POS in a browser)

| ID | Check | Pass when |
|---|---|---|
| CO-19 | A paid sale with no receipt printer | The bill on screen is the receipt: "This outlet has no receipt printer. The receipt is digital." (OQ-7). |
| CO-20 | Each standard order sold in POS | Matches the answer sheet to the paisa (`money-and-tax.md` MT-01). |
| CO-21 | Things POS refuses here, with their messages | Move, join, move items, merge bills: "Table operations are managed by the till" (KG-2). Credit note: "Credit notes are issued from the till" (KG-1). A manager-only action: "This needs a manager. At an outlet with no till, a manager signs in and does it" (KG-3). Releasing a table early: "This outlet has no till. Do this from Tables in the dashboard." Add guest is not offered (KG-4). |
| CO-22 | Release a table from Dashboard → Tables (Status board) after POS sends you there | The table is freed. |
| CO-23 | Card and hand-marked UPI | Need the right to mark payments by hand and a slip number (decision 14). Unconfirmed in Day end. |
| CO-24 | The laptop loses the internet | POS is covered by "No internet" and nothing can be ordered or paid. The cover suggests the backup connection. It lifts by itself. |
| CO-25 | The internet drops the moment a payment or order is sent | POS shows it is checking, then one result. Never "try again" that could charge or order twice. |
| CO-26 | The outlet's internet cut; only the laptop on a phone hotspot | POS works. Orders for a station whose screens are still on the outlet's Wi-Fi are refused after about 2 minutes (CO-02). Move those screens to the hotspot: orders go. |
| CO-27 | A pay out in POS | Saved as an expense paid in cash; it is in Day end's cash expenses. |

## 5. The waiter app in cloud mode

| ID | Check | Pass when |
|---|---|---|
| CO-28 | Sign in at Cloud Outlet | "Cloud ordering". No till search. Works on mobile data. |
| CO-29 | Open a table, pair a guest, send a round, request and settle the bill in cash | Each works through the cloud, once. The table's waiter is recorded. |
| CO-30 | A round sent, then the phone goes into airplane mode before the reply | When back, the app checks the round and shows one result. It never sends it twice. |
| CO-31 | Card or hand-marked UPI from the app | Refused for a waiter (decision 14). |

## 6. Day end

| ID | Check | Pass when |
|---|---|---|
| CO-32 | Day end for Cloud Outlet | Its own sales, Payment methods with unconfirmed amounts, Corrections, Cash summary (taken, refunded, expenses, expected; by staff member and by where taken), and Invoices by series, all from the cloud. |
| CO-33 | Close the day with a table open, a guest round waiting, or an unpaid bill | Refused, listing each. |
| CO-34 | Script 9's day | ₹6,244.00 collected, ₹2,063.00 cash, ₹2,705.00 UPI, ₹1,476.00 card (all unconfirmed), expected cash ₹1,913.00. |

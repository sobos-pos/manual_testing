# Cloud Outlet checklist

Cloud Outlet has **no till**. Everything runs on the cloud: POS in a browser, the Kitchen screen in the dashboard, and the waiter app in cloud mode. The outlet is **Cloud only** because that mode was chosen when it was made (stored on the outlet since 12 December 2026; only the platform operator can change it, with a reason). A Cloud only outlet cannot register a till.

**Setup:** Cloud Outlet built as in `../SETUP.md` section 3, with Main Kitchen, Tandoor and Beverage Bar stations; three tablets or browser windows for Kitchen screens; a phone hotspot; Razorpay in test mode.

## 1. Kitchen destinations (decision 15 reversed for Cloud only, 15 December 2026)

A Cloud only outlet **never refuses an order for kitchen reasons**. A ticket for a station with no screen open waits on the cloud and shows once when a screen for that station opens. Decision 15 (refuse when no destination) now applies only where a till runs: there the cloud asks the till (`till-and-offline.md` XO-18).

| ID | Check | Pass when |
|---|---|---|
| CO-01 | All three Kitchen screens open; sell a takeaway with one dish from each station | One ticket on each station's screen within about 5 seconds, once. |
| CO-02 | Close the Tandoor screen. Sell a takeaway with Butter Naan at once, then again after 3 minutes | Both go through and are paid. The tickets wait on the cloud and show once each when a Tandoor screen opens. |
| CO-03 | The same with a table round from POS, from the waiter app, and a guest round being accepted | Each goes through. No message names the station or blocks the order. |
| CO-04 | Two screens open on the same station; close one | Orders still go, and the open screen shows each ticket once. |
| CO-05 | Reopen the closed station's screen | Every ticket sent while it was closed is on it, once, oldest first. |
| CO-06 | (removed) | No refusal to time since 15 December 2026 |
| CO-07 | A station that has never had a screen open | Orders for its dishes still go through; its tickets show once when a screen is first opened. |

## 2. Kitchen screen

| ID | Check | Pass when |
|---|---|---|
| CO-08 | A ticket shown on two screens of the same station | It is acknowledged the first time it shows. A reload does not acknowledge it again or show it twice. |
| CO-09 | Ready on a card; Ready again from another screen at the same moment | Marked ready once. The waiter app shows the round as ready. |
| CO-10 | The card's colour and minutes against the outlet's "warn" and "late" settings | Amber at the warn time, red at the late time, with the minutes always shown. |
| CO-11 | What a card says: ticket number, order number, minutes, dishes, quantities, notes, extras | No prices. **The card shows no table or "Takeaway" label today: KG-7.** |
| CO-12 | An add-on round, and a cancelled round | The add-on is labelled as an add-on. The cancellation is shown clearly (record how). |
| CO-13 | Network loss on a screen for 1 minute | An error with Retry, or a clear lost-connection notice. It catches up after. Orders kept going while it was offline. |
| CO-37 | Chef view on a Kitchen screen: choose a station and a layout, switch the sound off, reload; sign in as a kitchen-only user | After the reload the station, layout and sound setting are kept. A kitchen-only user lands on the Kitchen screen, not the dashboard home. |

## 3. Cloud printer (Star CloudPRNT): hidden at Cloud only outlets since 15 December 2026

| ID | Check | Pass when |
|---|---|---|
| CO-14 | (removed) | Node & Devices offers no cloud printer at a Cloud only outlet (`scripts/1-owner-dashboard.md` O-52) |
| CO-15 | (removed) | As CO-14 |
| CO-16 | (removed) | As CO-14 |
| CO-17 | (removed) | As CO-14 |
| CO-18 | (removed) | As CO-14. Bills print from the browser instead (CO-35) |

## 4. The counter (POS in a browser)

| ID | Check | Pass when |
|---|---|---|
| CO-19 | A paid sale with no receipt printer | The bill on screen is the receipt: "This outlet has no receipt printer. The receipt is digital." (OQ-7). |
| CO-20 | Each standard order sold in POS | Matches the answer sheet to the paisa (`money-and-tax.md` MT-01). |
| CO-21 | Things POS refuses here, with their messages | Merging bills: "Table operations are managed by the till" (KG-2). Credit note: "Credit notes are issued from the till" (KG-1). A % discount, a walk-out, one dish off a sent round: the KG-3 messages. A manager-only action: "This needs a manager. At an outlet with no till, a manager signs in and does it". Add guest is not offered (KG-4). Move table, join or unjoin, and move items **work** since 15 December 2026 (CO-36). |
| CO-22 | Release a paid table in POS: **Guests left**, then **Mark clean & available** (17 December 2026) | Paid → Cleaning → Available at once; `POST /pos/tables/<id>/release/` answers once per step and a repeat does not fail. A table left alone frees itself after the cleaning time. |
| CO-23 | Card and hand-marked UPI | Need the right to mark payments by hand and a slip number (decision 14). Without the right the Settle dialog shows them as **Needs a manager**; the slip rule comes from Cloud (`hand_marked_tenders` in the POS context), so a stale browser cannot skip it. Unconfirmed in Day end. |
| CO-24 | The laptop loses the internet | POS is covered by "No internet" and nothing can be ordered or paid. The cover suggests the backup connection. It lifts by itself. |
| CO-25 | The internet drops the moment a payment or order is sent | POS shows it is checking, then one result. Never "try again" that could charge or order twice. |
| CO-26 | The outlet's internet cut; only the laptop on a phone hotspot | POS works and orders go. Screens still on the outlet's Wi-Fi show a lost-connection notice and catch up, once each ticket, when they reconnect. |
| CO-27 | A pay out in POS | Saved as an expense paid in cash; it is in Day end's cash expenses. |
| CO-35 | Print and share a bill from POS and from the dashboard's bill drawer (15–16 December 2026) | Print fetches the bill as HTML and prints it once in the browser's print window; a double click prints once. **Share bill** is offered only for settled bills: a PDF on a phone's share sheet, or a download on a laptop. A void bill's PDF is headed VOID; an unpaid bill has no PDF. Switching off "share bill" in POS settings hides Share bill and keeps Print. No message is sent by SMS or WhatsApp. |
| CO-36 | Table actions menu on a seated table: Move table, Join or unjoin tables, Move items to another table, Split by items (15–17 December 2026) | Each answers once and survives a reload; the party, rounds and running total move whole; the kitchen tickets are not sent again. Two staff doing it to the same table at once: one wins, the other gets a plain message. Merging bills is still refused (KG-2). |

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

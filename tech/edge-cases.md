# Edge cases checklist

Try each on the till, the waiter app, POS in a browser (both outlets), the dashboard, the Kitchen screen and the guest pages where it applies.

## Doing things twice, or half-way

| ID | Check | Pass when |
|---|---|---|
| EC-01 | Double-tap every "save", "send", "pay", "settle", "charge", "accept", "ready" and "close" button | Only one action happens. One order, one bill, one payment, one expense, one ticket marked ready. |
| EC-02 | Refresh, or kill the app, in the middle of every multi-step flow (order, pay, split, credit note, invite, onboarding, import) | No duplicates and no half-saved records. The user can continue or restart cleanly. |
| EC-03 | A slow network (browser developer tools → "Slow 3G"; a weak Wi-Fi spot for the phones) | Loading states show. Write buttons wait. There is no way to submit twice. A request with an unknown result shows "checking" and resolves to one outcome. |
| EC-36 | Block the dashboard's live connection (websocket) in the browser's developer tools with the home page open | It falls back to refreshing about every 10 seconds and shows the same figures. |
| EC-04 | Browser Back after saving or paying | No re-submission. The page shows the current state. |
| EC-05 | Session expiry while a form is half-filled | The user is told. The input is not lost silently. |
| EC-06 | **(Cloud runs tables)** Start a table change, and cut the internet just before pressing the button | Refused with the "switching" message, or done once by whichever side held the outlet. Never done twice, never done by both. |

## Two people at once

| ID | Check | Pass when |
|---|---|---|
| EC-07 | The cashier on the till (or in POS) and a waiter on the phone settle the same bill at the same moment | It is paid once. The other gets a clear message that it is already settled, and their app does not keep retrying. |
| EC-08 | Two waiters add different dishes to the same table at the same moment | Both dishes are on the table once each. |
| EC-09 | Two waiters open the same free table at the same moment | One session, not two. |
| EC-10 | The same dish or setting open in two dashboard tabs, edited and saved in both | The second save is warned about the newer version, or wins cleanly. No silent mix of the two. |
| EC-11 | The owner marks a dish sold out, or changes its price, while a waiter and a guest have it in a cart | Sold out: neither can send it; both are told. Price: the new price shows clearly before the order is sent. |
| EC-12 | **(till runs tables)** A waiter moves a table while the cashier is making its bill | One of them wins cleanly. The bill is never left pointing at an empty table. |
| EC-13 | Two guests on one table place orders at the same moment | Both rounds reach the waiter, once each. |
| EC-35 | Two people book the last seats of one slot at the same moment, from two devices (needs bookings on, `scripts/13-bookings-and-guests.md`) | Exactly one booking is made. The other is told the slot is full. |
| EC-14 | Two Kitchen screens on the same station at Cloud Outlet; both press Ready on one card at once | Marked ready once. Both screens agree. |

## Odd input

| ID | Check | Pass when |
|---|---|---|
| EC-15 | Text fields: empty, spaces only, 500 characters, emoji, `<b>bold</b>`, quotes and apostrophes, Hindi or Telugu | Clear validation. Text is shown as typed, never run as code, and looks the same on screen, on the kitchen display, the Kitchen screen, on paper and in exports. |
| EC-16 | Phone numbers: 9 digits, 11 digits, starting with 0 or +91, letters | Only a valid Indian mobile number is accepted, and it is stored one way however it was typed. |
| EC-17 | Numbers and money: 0, negative, decimals, very large, commas | Clear validation. No wrong maths. A dish price above ₹1,00,000 is refused. |
| EC-18 | Dates: past dates, far-future dates, 29 February, the last day of the financial year (31 March) and the first (1 April) | Handled sensibly, in Indian time. Bill numbers start a new series for the new financial year; from 1 April 2027 in the new `C` / `L` form (`money-and-tax.md` MT-49). |
| EC-19 | Party size for a booking: 0, 1, 12, 13, 100 | 1 to 12 accepted. Others refused clearly. |
| EC-20 | Counted cash at day end: letters, a negative amount, paise | Letters and negatives refused ("Enter an amount in rupees"). Paise accepted. |

## Empty, large and in use

| ID | Check | Pass when |
|---|---|---|
| EC-21 | A brand-new outlet with no menu, no tables, no staff, no kitchen stations, no sales | Helpful empty messages on every page, POS, the Kitchen screen ("No kitchen stations: add a station under Node & Devices") and the waiter app. No errors or blank screens. |
| EC-22 | A menu of 500 dishes, 100 tables, 1,000 bills in a day (load the seeded history) | Pages load in a few seconds. Search and filters still work. The till, POS and waiter app stay quick. |
| EC-23 | Delete things that are in use: a category with dishes, a dish on an open order, a table with an open order, a staff member with open tables, a role people hold, a supplier with unpaid bills, a kitchen station with open tickets | Blocked with a clear reason, or handled safely. Old bills still show the deleted dish's name and price. |
| EC-24 | Deactivate a `TEST` outlet the tech lead made for this (never Main Outlet or Cloud Outlet) while it has an open table and an unpaid bill | Refused, with the reasons in plain words (e.g. "2 tables open, 1 bill not settled"). After they are cleared it deactivates, and can be reactivated. |
| EC-25 | A dish's kitchen station is deleted or renamed | Its tickets still reach a display, a Kitchen screen or a printer. |
| EC-26 | A till retired (on a `TEST` outlet) while it has open tables | The outlet becomes one with no till: its tables come back to the cloud and can be run from POS. Nothing is left with no one able to change it. |

## Imports and exports

| ID | Check | Pass when |
|---|---|---|
| EC-27 | Import a menu sheet into a `TEST` outlet: new dishes, and dishes whose names already exist | The preview shows new ones as new and existing ones as updates. After confirming, there are no duplicates. A sheet with a bad row says which row and why, and imports nothing half-way. |
| EC-28 | Import customers and opening stock | Counts in the preview match the sheet. Phone numbers are stored one way. |
| EC-34 | Import a menu file with wrong column names, an empty file, and broken JSON | A clear message each time. Nothing is saved. |
| EC-29 | Export bills and a report for a month, with dish names containing commas, quotes and Hindi | The file opens correctly in Excel. Numbers match the screen. |
| EC-30 | Export a very large date range | It completes, or says clearly that it will be ready later. It never hangs the page. |

## Messages and alerts

| ID | Check | Pass when |
|---|---|---|
| EC-31 | Every notification (bell, waiter app, SMS, email) | Arrives once, with the right content, and opens the right place. |
| EC-32 | Low stock, a guest order waiting, a printer down, a till offline, a Cloud Outlet station with no screen or printer | The right person is told, once, and the alert clears when the cause is fixed. |
| EC-33 | Every error message you met during the round | Says what happened and what to do next, in plain words, with a short reference code. Never a raw code name alone. |

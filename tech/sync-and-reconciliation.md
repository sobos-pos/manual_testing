# Sync and reconciliation checklist

Main Outlet's till sells and sends everything to the cloud. The dashboard, the reports and the owner's phone all read the cloud. This checklist proves the two hold the same records. **(Cloud runs tables)** The cloud makes most records itself and the till only takes over during an outage, so the records to compare are the ones the till made during the outage and the hand-back after it.

Cloud Outlet has no till and nothing to sync; its checks are in `cloud-outlet.md`.

Run it **after every testing day**, and again after each outage in `till-and-offline.md`. The best day to run it is the full-day script (`../scripts/7-full-day.md`), because its totals are known in advance.

**Setup:** the till's Today's bills on one side, the dashboard (Orders & Billing, Analytics, Node & Devices) on the other.

## The till and the dashboard agree

| ID | Check | Pass when |
|---|---|---|
| SY-01 | Number of paid bills today | The same on the till and in Dashboard → Bills. |
| SY-02 | Every bill number on the till | Each appears in the dashboard exactly once. No number appears twice anywhere. |
| SY-03 | Open five bills on both sides, including one with a discount, one with the service charge waived and one split payment | Dishes, quantities, prices, discount, charges, each tax line, round off and total are identical to the paisa. Each payment has the same method and amount. |
| SY-04 | Totals by payment method | Cash, Card and UPI from the till's bills equal Day end's Payment methods and the dashboard's payment-method report for the same business day. |
| SY-05 | Voids, walk-outs and credit notes | Each one made on the till is in the dashboard with the same amount, reason and people. |
| SY-06 | Who took each payment | Each payment shows the same person, where it was taken (the till, the waiter app, the browser), the device, cash given and change. Day end's "Cash taken by staff member" and "by where it was taken" add up to its cash total. |
| SY-07 | Orders and kitchen tickets | Each order's dishes and each cancelled dish match. A guest order declined on the till is declined in the dashboard. |
| SY-08 | Customer names | A takeaway's customer name and phone, and a guest added at payment, show on the dashboard's order and bill. |
| SY-09 | Card slip number and approval code | Shown on the dashboard's bill for that payment. The payment counts as unconfirmed. |
| SY-10 | Tables | A table moved, joined or closed on the till shows the same in Dashboard → Tables within a few seconds. |
| SY-11 | Sold out | A dish marked sold out on the till or the waiter app shows as sold out in the dashboard and on the guest menu, and comes back everywhere when restored. |
| SY-12 | Stock | Selling 3 `TEST Lemon Soda` on the till lowers `TEST Lemons` by 6 in the dashboard. Cancelling one before it is sent to the kitchen moves no stock. |
| SY-13 | Attendance | Clock-ins and clock-outs made on the waiter app or the till are in the dashboard with the right times. |
| SY-14 | Pay outs | A pay out on the till is in Dashboard → Expenses once, as paid in cash, with its head and who recorded it. It is in Day end's cash expenses. |

## The dashboard reaches the till

| ID | Check | Pass when |
|---|---|---|
| SY-15 | Change a `TEST` dish's price in the dashboard | The till and both waiter phones show the new price within a minute or two, without restarting. |
| SY-16 | Add a `TEST` table and a `TEST` cancel reason | Both appear on the till and the waiter app. |
| SY-17 | Change a setting the till uses (e.g. "Lock the till after") | The till follows. Change it back. |
| SY-18 | Set a new till PIN for a `TEST` staff member | The new PIN works on the till; the old one does not. |
| SY-29 | Change a `TEST` dish's price three times in quick succession in the dashboard | The till ends on the last price. Every bill uses the price in force when it was made. |
| SY-30 | Main Outlet **(till runs tables)**: cut the till's internet, change a `TEST` dish's price in the dashboard, sell it on the till, then reconnect | Bills made offline keep the old price. Within a minute or two of reconnecting the till shows the new price. Restarting the till app after a menu change brings back the latest menu, not an old one. |

## Nothing is lost or doubled

| ID | Check | Pass when |
|---|---|---|
| SY-19 | Cut the internet in the middle of a busy minute (bills being settled), restore it after 5 minutes | Every bill made during the cut arrives once. |
| SY-20 | Kill the till app while it is sending the backlog, then restart it | It carries on from where it stopped. No bill, payment or expense arrives twice. |
| SY-21 | Dashboard → Node & Devices → Conflicts and Alerts, after each outage | Empty, or each entry is explained in plain words. Any sale the cloud refused is listed there, not silently dropped. |
| SY-22 | The till's lock screen after reconnect | It says all sales are sent only when that is true. Compare with SY-01. |
| SY-23 | **(till runs tables)** Try to edit an order or bill made on the till from the dashboard | Refused: the till owns it. The dashboard can watch it but not change it. |
| SY-24 | **(Cloud runs tables)** After a hand-back: the bills the till made during the outage and the bills the cloud made before and after | Each appears once. The till's and the cloud's bills are in separate series in "Invoices by series". A table opened on the cloud and settled on the till has one bill. |
| SY-25 | **(Cloud runs tables)** Ask the tech team to read the till's late-round and conflict lists after hand-back | Empty, or each entry is listed in the dashboard as a blocker for closing the day until it is sorted out. |

## The day adds up

| ID | Check | Pass when |
|---|---|---|
| SY-26 | Z report (Day end) against the bills | Sales on the Z equal the sum of the day's paid bills. Tax equals the sum of the bills' tax lines. |
| SY-27 | Dashboard sales summary against the Z | Net sales, tax, charges, discounts, round off and total collected match for the same business day. |
| SY-28 | The full-day script's final table | Day end, the sales summary and the testers' cash sheets all show, **(till runs tables)**, ₹10,564.00 collected (₹2,797.00 cash, ₹3,948.33 UPI, ₹3,818.67 card) or, **(Cloud runs tables)**, ₹9,652.00 (UPI ₹3,036.33), and expected cash **₹2,531.50** either way. |

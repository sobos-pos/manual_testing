# Guest ordering and security checklist

Guest phones are the only part of SOBOS that anyone on the internet can reach. These checks prove that only a guest a waiter has paired, at that table, can send food to the kitchen.

**Setup:** two phones for guests (on mobile data, not the restaurant's Wi-Fi), one waiter phone, printed QR stickers for tables 3 and 4 at both outlets. "How guests prove they are seated": Main Outlet **(till runs tables)** QR code or table PIN; Main Outlet **(Cloud runs tables)** and Cloud Outlet, QR code only (`../SETUP.md`). Run sections 1 and 3 at both outlets.

## 1. Pairing

| ID | Check | Pass when |
|---|---|---|
| GS-01 | Scan a table QR without any waiter | The menu opens. No order can be placed, by the app or by repeating its requests from developer tools. |
| GS-02 | The waiter's pairing QR, used after its screen was closed for 3 minutes | Refused as expired. The guest is told to ask the waiter for a new code. |
| GS-03 | The waiter's QR refreshes while the screen is open; a guest scans the previous one within about 15 seconds of the refresh | Accepted. After that grace it is refused. |
| GS-04 | The waiter taps Rotate; a guest uses the code shown just before | Refused at once. No grace. |
| GS-05 | A photo of the pairing QR sent to a phone elsewhere, used within its 2 minutes | It can pair, but the waiter's app shows the extra device at once, and Unpair removes it. Its orders could only ever land on that table's own bill. |
| GS-06 | Pair the same phone twice (re-scan after clearing the browser's data) | It counts as one device, not two. |
| GS-07 | Pair phones until the table's device limit is reached | The next phone is refused with a clear message. The waiter can still unpair one to make room. |
| GS-08 | The waiter opens table 3. The guest scans **table 4's** sticker for the menu, then pairs with the waiter's code | The guest's orders go to table 3, the table the waiter chose. The sticker only chose the menu. |
| GS-09 | Pair while the waiter is not clocked in | The waiter cannot show a pairing code until they clock in. A manager can. |
| GS-10 | The pairing page's address | The pairing QR opens `/pair?t=…`, the table sticker `/?t=…`. The code is removed from the address bar after the scan, and Back does not bring it back. |

## 2. Table PIN (Main Outlet, till runs tables only)

| ID | Check | Pass when |
|---|---|---|
| GS-11 | A wrong PIN | Refused, with the number of tries left. |
| GS-12 | Five wrong PINs within 10 minutes | PIN entry for that table locks for 10 minutes, with a countdown. The waiter and the manager are alerted. The QR still works. |
| GS-13 | Three lockouts on the same table | PIN entry is off until the waiter issues a new PIN. |
| GS-14 | The PIN after the waiter taps New PIN | The old PIN is refused. |
| GS-15 | More than 5 PIN tries in one minute from one phone | Further tries are refused as too many, whatever the PIN. |
| GS-16 | The table PIN in page addresses, the till's floor screen, logs and screenshots of the dashboard | It appears nowhere except the waiter's pairing screen. |
| GS-17 | "How guests prove they are seated" set to QR only (then back) | The PIN box is not offered and a PIN is refused. |
| GS-18 | A PIN tried at Cloud Outlet, and at Main Outlet **(Cloud runs tables)** | Not offered, and refused if sent by hand (OQ-5). |

## 3. Who can see and order what

| ID | Check | Pass when |
|---|---|---|
| GS-19 | A paired guest edits the page address to another table's code | They see that table's menu only. Never its orders, bill or guests. |
| GS-20 | After the bill is made (table is settling), a new phone tries to pair | Refused: the bill is in progress. Phones already paired can still add a dish. |
| GS-21 | After the bill is paid, a paired phone tries to order, and reloads | Refused. The page shows the visit is over. A new party at the same table sees none of the previous party's orders. |
| GS-22 | The waiter unpairs one device with a reason | That phone cannot order. The others on the table still can. |
| GS-23 | A guest's page addresses, and the links in "Invite your table" | No phone number, name or table number that could be guessed. Only random codes. |
| GS-24 | Guest order with 50 lines, a 2,000-character note, and `<b>` or emoji in the note | Accepted within sensible limits or refused clearly. The note is shown as plain text on the till, the kitchen display, the Kitchen screen and paper. |
| GS-25 | Place 10 orders in 10 seconds from one phone | Slowed down or refused as too many after a few. The kitchen is not flooded: nothing fires until the waiter accepts. |
| GS-26 | "Waiter reviews guest orders" turned off (then back **on**) | A paired guest's order goes straight to the kitchen. |
| GS-27 | "Who can order from a table" set to staff only (then back) | Guests can browse but never order, paired or not. |
| GS-28 | "Guest sign-in" set to required before ordering (then back to optional) | A guest must enter their phone and a code before building a cart. The code expires after about 5 minutes and after 5 wrong tries. |
| GS-29 | At Cloud Outlet, a second waiter tries to accept or decline another waiter's table's guest round | Refused. The table's own waiter, or someone allowed to accept any table, can. |

## 4. When the till and the cloud change places (Main Outlet, Cloud runs tables)

| ID | Check | Pass when |
|---|---|---|
| GS-30 | A guest paired while the cloud runs the tables; the internet is cut and the till takes over | The guest's page says ordering is not available now (the live feed closes); nothing they send is taken. |
| GS-31 | After the hand-back, the same guest orders without pairing again | It works: the pairing followed the tables back to the cloud. |
| GS-32 | A pairing revoked on the till during the outage | Still refused after the hand-back (`till-and-offline.md` XO-14). |
| GS-33 | A code made by the till, used against the cloud after hand-back, and a cloud code used while the till holds the outlet | Both refused, with the same message an unknown code gets. Nothing tells an attacker which codes are real. |

## 5. Ordering inside the restaurant's website

Only if a test website was added in Dashboard → Tables & Floor → Website.

| ID | Check | Pass when |
|---|---|---|
| GS-34 | The guest ordering page inside the outlet's verified website | It shows and works: pairing and ordering as usual. |
| GS-35 | The same page inside a website that is not on the outlet's list, and any dashboard page inside any website | Refused by the browser (it will not show inside the frame). The dashboard is never framable. |
| GS-36 | The website's embedding for another outlet of the same restaurant | Shows only for the outlet whose address it carries. |

## 6. Guests paying from their phones

**Off for this release** (owner decision O-5 keeps it off). On the test server it is the **Guest payment** feature, off by default and meant for outlets without a till. Run only if the owner asks: the platform admin switches it on for the test organisation in the console's Features page, then turn "Guests pay from their phones" on for this session, use Razorpay in test mode, and turn both **off** afterwards. Run it at Cloud Outlet. Never at Main Outlet while the cloud runs the tables.

| ID | Check | Pass when |
|---|---|---|
| GS-37 | A paired guest taps Pay on **order G** | The bill is made by itself: ₹681, with the service charge and GST shown. The table goes to settling. |
| GS-38 | The guest pays the full amount | The bill is settled, the table closes, the waiter and cashier are told, and the guest sees Paid. |
| GS-39 | Two guests each pay half | Two payments on one bill. The table closes only after the second. |
| GS-40 | The guest closes the browser straight after paying | The bill is still settled once the payment is confirmed. |
| GS-41 | Two guests pay the full amount at the same moment | The bill is settled once. The second payment is listed in Dashboard → Day end as an extra payment for a manager to refund. It is never refunded by itself and the bill is not changed. |
| GS-42 | The guest starts paying and abandons it | The bill stays open and unpaid. Staff can still take payment at the table. |
| GS-43 | Internet down at the outlet | The guest cannot pay from the phone and is told staff will take payment. |

## 7. Takeaway by QR

**Not in this release.** The guest takeaway QR feature is locked on the test server (`KNOWN-LIMITS.md`, "Not in this release"). Record GS-44 to GS-47 as Skipped unless the owner switches it on. Check only that the counter's takeaway in POS is unaffected.

| ID | Check | Pass when |
|---|---|---|
| GS-44 | Order and pay online | The kitchen gets the order only after the payment is confirmed. The guest gets a collection number. |
| GS-45 | The payment times out or the guest's bank is slow | The guest sees that the payment is being confirmed. There is no retry button that could charge twice. It ends as paid (order fires) or failed (nothing was ordered, nothing charged). |
| GS-46 | The guest closes the browser after paying but before the confirmation page | The order still fires and the kitchen cooks it. |
| GS-47 | A dish goes sold out after the guest paid for it | Staff can refund that dish back to the guest's payment method. The money never stays with food that was not made. |

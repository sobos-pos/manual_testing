# Money and tax checklist

Work every figure out yourself before you look at the screen. The standard orders and their totals are on [the answer sheet](../TEST-RESTAURANT.md). **Any difference, even one paisa on a tax line, is a P0 bug.**

Check each figure in every place it shows: the till's screen, the waiter app, the printed bill, Cloud Outlet's POS, and the dashboard's bill. **The till and the cloud must price the same order to the same paisa** (section 1).

The rules, in the order they apply: subtotal → discount → service charge (table bills) or packaging (takeaway) → GST on each line and on each charge, every component rounded on its own, half up → round off to the nearest rupee → to pay.

## 1. The till and the cloud agree

| ID | Check | Pass when |
|---|---|---|
| MT-01 | Price every standard order (A to K, T1 to T3) once on Main Outlet's till and once in Cloud Outlet's POS | Every line, charge, tax component, round off and To pay is identical, and matches the answer sheet. |
| MT-02 | **(Cloud runs tables)** The same order opened on the cloud and settled on the till during an outage | The bill the till makes equals what the cloud showed before the cut. |

## 2. GST and rounding

| ID | Check | Pass when |
|---|---|---|
| MT-03 | **Order A** | CGST ₹18.70 and SGST ₹18.70 shown separately (₹17.00 on the dishes plus ₹1.70 on the service charge, each). To pay ₹785. |
| MT-04 | **Order B**, with 3 Garlic Naan as **one** line | Tax on the naan line is ₹6.38 + ₹6.38 (2.5% of ₹255 is ₹6.375, rounded half up, on each component). Total GST ₹20.64. To pay ₹433. |
| MT-05 | 3 Garlic Naan added as **three separate rounds** | Tax on them is ₹12.78, not ₹12.76: each line rounds on its own. This is by design. |
| MT-06 | **T2** | ₹283.50 before round off. Round off +₹0.50. To pay ₹284 (a half rounds up). |
| MT-07 | **Order J** (1 Filter Coffee on a table) | Service charge ₹7.00; GST ₹1.75 + ₹1.75 on the coffee is ₹3.50 and ₹0.18 + ₹0.18 on the charge, so ₹3.86; round off +₹0.14; To pay ₹81. |
| MT-08 | Round off line on every standard order | It is its own visible line, never hidden inside tax. It matches the answer sheet, including the minus sign. |
| MT-09 | A `TEST` dish with a different tax rate on the same bill as standard dishes | Each rate's tax is worked out on its own lines and shown. |
| MT-10 | Menu prices include GST (turn the setting on for this check, then **off**) | A ₹100 dish costs the guest exactly ₹100: base ₹95.24, CGST ₹2.38, SGST ₹2.38. Butter Chicken at ₹360: base ₹342.86, tax ₹8.57 + ₹8.57. Same at both outlets. |

## 3. Charges

| ID | Check | Pass when |
|---|---|---|
| MT-11 | Service charge after a discount, **order E** with ₹142 off | Service charge ₹127.80 (10% of ₹1,278), not ₹142.00. To pay ₹1,476. If the charge stays at ₹142.00 (to pay ₹1,491), record it against open question OQ-1. Check at both outlets. |
| MT-12 | Service charge on takeaway | None. |
| MT-13 | Waive the service charge on order A as a **cashier** | No manager needed. A reason is required. The ₹68.00 and its ₹3.40 GST both go. To pay ₹714. The waiver is recorded with who and why, and counted in Day end. |
| MT-14 | "Charge GST on the service charge" turned off (then back **on**) | Order A: GST ₹34.00, to pay ₹782. |
| MT-15 | Service charge set to 0 (then back to **10**) | Order A: to pay ₹714. No service charge line. |
| MT-16 | Packaging on takeaway | ₹10.00 once per bill, however many dishes, with ₹0.25 + ₹0.25 GST. None on table bills. |

## 4. Discounts

| ID | Check | Pass when |
|---|---|---|
| MT-17 | 10% and a flat ₹142 on order E, on the till | Both give the same bill. The discount comes off before GST. Each line's share of a flat discount is in proportion to its price, and the shares add up to exactly ₹142.00. Where the cloud runs the tables, 10% is refused ("enter the discount as an amount", KG-3) and ₹142 gives the same bill. |
| MT-18 | A discount above ₹500 as a cashier (₹600 on 2 Tandoori Chicken, Full) | **(till runs tables)** It needs a manager's PIN in a pop-up. **Where the cloud runs the tables** it is refused; a manager signs in and does it. After approval: service charge ₹56.00, GST ₹30.80, to pay ₹647. The bill records both the cashier and the manager where a pop-up was used. |
| MT-19 | A discount of exactly ₹500 | No manager needed. |
| MT-20 | A discount bigger than the bill, a percentage above 100, a negative discount | Refused. Never a negative bill. |
| MT-21 | A 100% discount, approved by a manager | To pay ₹0. No service charge or GST is added. The bill can be settled with no payment, and reports show it as a ₹0 sale with its discount. |
| MT-22 | Two discounts on one bill | They add up; the second does not silently replace the first. |

## 5. Paying

| ID | Check | Pass when |
|---|---|---|
| MT-23 | Split **order D** equally between 3 | ₹1,035.67 + ₹1,035.67 + ₹1,035.66 = ₹3,107 exactly. Between 4: ₹776.75 each. **Order C** between 3: ₹362 each. |
| MT-24 | Split **order A** by items: Butter Chicken on one bill, the rest on another | Two full bills with their own numbers: ₹416 and ₹370. Before round off they are ₹415.80 and ₹369.60, which add up to the original ₹785.40. Every dish is on exactly one bill. |
| MT-25 | One bill paid by cash, card and UPI | The three amounts add up to the bill. The bill is settled only when fully covered. One invoice number. |
| MT-26 | Cash given less than the bill, equal to it, and more | Less: not settled, the rest shown as still to pay. Equal: no change. More: the right change, recorded with the payment. |
| MT-27 | A card or UPI amount larger than what is due | Refused, or capped at what is due. Change is only ever given for cash. |
| MT-28 | Part payment, then the till app (or the browser) is killed | After restart the first payment is still on the bill and only the rest is due. |
| MT-29 | "Ask for a tip" turned on (then **off**): a tip with a card payment, and with cash only | The card tip is recorded separately and is not in sales or GST. A tip on a cash-only payment is refused. A tip is never added to an online UPI QR amount. |

## 6. Payments marked by hand (owner decision 14)

| ID | Check | Pass when |
|---|---|---|
| MT-30 | At Cloud Outlet, as a cashier, record Card with a slip number; then UPI "mark paid" by hand | Both refused: the role lacks the right to mark payments by hand. |
| MT-31 | As the manager, the same two without a slip number, then with one | Without: refused, asking for the slip number. With: settled, marked unconfirmed. |
| MT-32 | A UPI payment by the QR | Needs no special right and no slip. It is confirmed by the provider and never counted as unconfirmed. |
| MT-33 | Day end's Payment methods after MT-31 | Card and UPI each show how much of them is unconfirmed. The QR payments are not in that figure. |
| MT-34 | On Main Outlet's till, as a cashier, record Card and hand-marked UPI | **KG-5:** the till lets it through today. Record the result once. When the till is fixed, it must behave like MT-30. |

## 7. Corrections

| ID | Check | Pass when |
|---|---|---|
| MT-35 | Void an unpaid bill, and record a walk-out | Each needs a reason; above ₹500 a manager. Neither counts as a sale. Day end shows voids, with walk-outs as their own figure inside them. Where the cloud runs the tables a walk-out is a void with the reason "walked out" (KG-3). |
| MT-36 | Try to void or edit a **paid** bill | Not possible. A credit note is the only correction. |
| MT-37 | Credit note for the Sweet Lassi on **T1**, on the till | A pop-up: pick the dish and quantity, a reason is required. ₹115.50: ₹110.00 plus ₹2.75 + ₹2.75 GST. It has its own number (e.g. `KOR-CN2627-00001`). The original bill is unchanged and shows the credit note against it. |
| MT-38 | A second credit note for the same lassi; one for more Chicken Biryani than was sold; credit notes that together exceed the bill | Each refused: a dish can only go back as many times as it was sold. |
| MT-39 | Confirm the same credit note twice quickly, or retry after a dropped connection | One credit note, one refund. |
| MT-40 | Change a dish's price or tax rate in the dashboard, then credit-note a bill made before the change | The credit note reverses the old price and the old rate. |
| MT-41 | Reprint, and open in the dashboard, a bill made before a price change | Same amounts as the day it was made. |
| MT-42 | Refund in cash, and back to UPI | Cash: Day end's cash refunded goes up and expected cash goes down by the refund. UPI: no cash leaves; the refund shows as initiated, then processed. |
| MT-43 | A credit note on a bill the cloud made (any Cloud Outlet bill) | **KG-1:** not possible today. A UPI QR payment on it can be refunded from the dashboard (Bills → the bill), with a reason, never more than was paid. |

## 8. Bill numbers

| ID | Check | Pass when |
|---|---|---|
| MT-44 | The format until 31 March 2027 | Outlet code, financial year, six digits, e.g. `KOR-2627-000042`. Only capital letters, digits, `-` and `/`. 16 characters or fewer. Credit notes: `KOR-CN2627-00042`. |
| MT-45 | Every bill number of the round, at both outlets, on the till and in the dashboard | **No number is ever repeated.** On one till the numbers only go up. |
| MT-46 | Gaps | A gap between the till's and the cloud's numbers, or after a returned block, is by design. A gap inside one series' own run of numbers is a bug unless the dashboard explains it. |
| MT-47 | A split-by-items bill, a credit note, a takeaway and a table bill | Each gets its own number. A voided unpaid bill never used an invoice number. |
| MT-48 | Number series settings | A format that could exceed 16 characters is refused with the reason. The outlet's 3-character invoice code is locked once the outlet has a bill, and a code used by another outlet is refused. |
| MT-49 | From 1 April 2027 (a test server with its date moved forward only) | Cloud bills `KOR2728-000042C`, the outlet's till `KOR2728-000042L`, another till `…L2` to `…L9`. Credit notes `KOR2728-CN00042C` and `KOR2728-CN0042L`. All 16 characters or fewer. Day end's "Invoices by series" lists each series apart. |
| MT-50 | A till that was replaced or has been offline at day end | Day end shows a **Till lost** section naming the till and the last number it sent: numbers after that have not reached the cloud. |

## 9. Cash and the day

Cash is an ordinary payment; Day end has a **Cash summary**.

| ID | Check | Pass when |
|---|---|---|
| MT-51 | Expected cash | Cash taken (after change) − cash refunded − cash expenses. Card and UPI never move it. Script 7's day gives ₹2,531.50; script 9's gives ₹1,913.00. |
| MT-52 | "Cash taken by staff member" and "by where it was taken" | Each adds up to Cash taken. A waiter's cash in the waiter app is under the waiter and the waiter app, not under the till. |
| MT-53 | Counted cash: enter the expected figure, then ₹400 short, then ₹600 over (re-open Day end between tries, before Take Z) | Equal: Balanced. Otherwise the exact difference, short or over. No manager approval step and no threshold. Only someone with the day-end right can close the day. |
| MT-54 | Take Z report | Sales equal the sum of the day's paid bills. Each payment method equals the sum of its payments. Tax equals the sum of the bills' tax lines. Voids, walk-outs, discounts, waivers and credit notes each have their own figure. |
| MT-55 | Try to take the Z with a table unpaid, an unpaid bill, a guest order waiting, sales the till has not sent, or **(Cloud runs tables)** an outage round still to sort out | Refused, listing each thing that blocks it. There is no way to force it and no carry forward. |
| MT-56 | A Z report once made | It cannot be changed or taken a second time for the same day. |
| MT-57 | Dashboard reports against bills | Gross, net, tax, charges, discounts and round off in Analytics equal the bills for the same dates, for each outlet and for both together. |

## 10. Other

| ID | Check | Pass when |
|---|---|---|
| MT-58 | Rooftop prices: **order F**, at both outlets | ₹1,016, using ₹400, ₹95 and ₹145. The same dishes in the Main Hall: ₹912. |
| MT-59 | A table moved from Main Hall to Rooftop mid-meal: **order H**, in both of Main Outlet's modes and at Cloud Outlet (table moves work where the cloud runs the tables since 15 December 2026) | Rounds sent before the move keep Main Hall prices; rounds after it use Rooftop prices. To pay ₹912. |
| MT-60 | A price changed in the dashboard while a table is open | Dishes already sent keep their price. Dishes added afterwards use the new price. |
| MT-61 | A very large order: 50 lines, above ₹1,00,000 | Totals are right. Amounts are written the Indian way. Nothing overflows on screen or paper. |
| MT-62 | Amounts typed as `250`, `1.15`, `1,000`, `10.555`, `-5`, letters | Valid amounts are read correctly to the paisa. Invalid ones are refused clearly. No amount is ever rounded silently. |
| MT-63 | A table's running total on the floor (till, POS, waiter app) | Includes GST, without the service charge: order A shows ₹714 before the bill is cut. |

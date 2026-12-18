# Script 11: Stock and purchasing

**You are:** Meera, the manager, keeping stock. For approvals you are Rohan (owner), and for a few steps Farhan (kitchen) or Priya (cashier): sign in as that tester's login when a step says so.
**You need:** the dashboard on a laptop with the manager, owner and kitchen logins (sent privately), the till or Cloud Outlet's POS to sell a few dishes, a spreadsheet program, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a cashier selling a few orders when a step says so, or do it yourself in Cloud Outlet's POS.
**Time:** about 5 hours. Run it after script 1 (section 6 makes `TEST Lemons`).

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "IN-xx not there". If you can't do a step, say "IN-xx blocked". If a page shows a lock with a reason, say "IN-xx known: locked".

**Rule:** build stock on items starting with `TEST`. Stock is kept per outlet: unless a step says otherwise, work at **Main Outlet**. Write down each starting figure before you test, so you know what to expect.

## 1. Ingredients, recipes and dish cost

| Step | Do this | Check |
|---|---|---|
| IN-01 | Inventory: add `TEST Milk` (litres), `TEST Tea Leaf` (kg) and `TEST Sugar` (kg), each with a unit cost and a re-order level. | They are listed at zero stock. |
| IN-02 | Add a prepared item `TEST Chai Mix` made of `TEST Milk`, `TEST Tea Leaf` and `TEST Sugar`. | It lists its parts and a cost per unit worked out from them. |
| IN-03 | Give **Masala Chai** a recipe: 0.1 litre `TEST Milk` and 0.005 kg `TEST Tea Leaf`. | The dish shows its food cost and cost percentage next to its ₹60 price. |
| IN-04 | Change `TEST Milk`'s unit cost. | Masala Chai's cost updates at once. |
| IN-05 | Give a dish with Half and Full sizes a different recipe amount for each. | Each size shows its own cost. |
| IN-06 | Give the add-on **Extra butter** a recipe, then sell a dish with Extra butter. | The butter's stock drops too. |
| IN-07 | Save a recipe with grams for an ingredient counted in kg. | It converts correctly, or refuses with a clear message. |
| IN-08 | Try to delete `TEST Milk` while it is in a recipe. | Refused, naming where it is used. |
| IN-09 | As Farhan (kitchen), open the stock list and the recipes. Look for a way to change a menu price. | Farhan can see stock and recipes but can't change prices. |

## 2. Stock moving with sales

| Step | Do this | Check |
|---|---|---|
| IN-10 | Count `TEST Milk` at 10 litres. Sell **order K** (2 Masala Chai) and send it to the kitchen. | **To pay ₹139.** Milk drops to 9.8 litres. |
| IN-11 | A customer places a phone order with 1 Masala Chai (script 5). Look at the milk before and after the waiter accepts it. | Milk drops only when the waiter accepts, not when the customer sends it. |
| IN-12 | Cancel order K's round after it was sent, with a reason. Try to cancel it again. | The milk comes back once. A second cancel gives nothing back. |
| IN-13 | Sell enough Masala Chai to take the milk below zero. | The sale still goes through. The stock shows a minus figure, and the manager gets a "negative stock" alert. |
| IN-14 | Sell 1 Masala Chai at Cloud Outlet. | Only Cloud Outlet's milk drops. Main Outlet's doesn't move. |
| IN-15 | Open `TEST Milk`'s stock history. | Every sale, cancel and correction is a line with who, when and the order it came from. |

## 3. Production and wastage

| Step | Do this | Check |
|---|---|---|
| IN-16 | Count `TEST Milk` at 10, `TEST Tea Leaf` at 1 and `TEST Sugar` at 1. As Farhan, record a production run of 5 litres of `TEST Chai Mix`. | The three raw items drop by the recipe amounts. `TEST Chai Mix` goes up by 5. |
| IN-17 | Try a production run bigger than the raw stock allows. | Refused, naming the short item. Nothing is taken out. |
| IN-18 | Record 0.5 litre of milk wasted, reason "spoiled". | Milk drops by 0.5. The entry shows who and why. |
| IN-19 | Try a wastage larger than what is in stock, then one with no reason. | The first is refused. The second is refused when "Ask for a reason when recording waste" is on. |

## 4. Counts and opening stock

| Step | Do this | Check |
|---|---|---|
| IN-20 | Count `TEST Milk` a little away from the system figure (a gap worth under ₹500). | The difference and its value show. It is accepted, or waits, as the outlet's rule says. |
| IN-21 | Count it with a large gap (₹500 or more, or more than 5%). Try to approve your own count. | It waits for approval. Approving your own count is refused: "a different person must approve". |
| IN-22 | Make a sale that uses milk, then, as Rohan, approve the count. Try to approve it again. | Rohan sees a warning that the stock moved meanwhile, and can still approve. Stock moves to the counted figure, with one adjustment line saying who approved. A second approval is refused. |
| IN-23 | As Farhan, try to submit a count. | Refused: no right. |
| IN-24 | Import an opening-stock file for a `TEST` outlet (ask the tech lead which). Import the same file again. | The check screen lists every row first; importing loads the stock. The second import adds nothing. |
| IN-25 | As Meera, import an opening-stock file worth ₹5,00,000 or more. | It waits for the owner's approval before anything goes in. |

## 5. Moving stock between outlets

| Step | Do this | Check |
|---|---|---|
| IN-26 | Send 2 litres of `TEST Milk` from Main Outlet to Cloud Outlet. Receive it at Cloud Outlet. | Main Outlet's milk drops when sent. Cloud Outlet's rises when received. |
| IN-27 | Look at the transfer's document. | If both outlets have the same GSTIN, a delivery challan you can print or download. If not, a branch-transfer invoice with GST that can't be skipped. Tell your AI which you saw. |
| IN-28 | Try to send more than is in stock. Cancel a transfer before it is sent. | The first is refused. The cancelled one moves no stock. |
| IN-29 | Send 2 litres and receive only 1.5. | The 0.5 shows as short. Nothing disappears quietly. |
| IN-30 | Open the transfer history and the milk's stock history at both outlets. | Both outlets show the same transfer and document number: one line out, one line in, with the same reference. |
| IN-31 | As Priya (cashier), try to start a transfer. | Refused. |

## 6. Suppliers, purchase orders and bills

Ask Rohan to set "Purchase orders above this need approval" to ₹1,000 in Settings → Stock for this section, and to set it back to no limit afterwards.

| Step | Do this | Check |
|---|---|---|
| IN-32 | Add a supplier `TEST Dairy` with a phone number and GSTIN. | It is listed and can be chosen on a purchase order. |
| IN-33 | Raise a purchase order to `TEST Dairy` for 10 litres of `TEST Milk` worth under ₹1,000. | It is approved at once and can be sent. |
| IN-34 | Raise one worth ₹2,000. Try to approve it yourself. As Rohan, raise one and try to approve that too. | Each waits for someone else: approving your own order is refused, for the owner too. |
| IN-35 | As Rohan, approve Meera's ₹2,000 order. As Meera, receive all of it. | It can be received once approved. Stock goes up, with the supplier and batch number recorded. |
| IN-36 | Receive part of another order and mark one line rejected. | Only the accepted part is added. The order stays open for the rest. |
| IN-37 | Receive goods in a different unit (cartons of milk). | Stock shows the converted amount in litres. |
| IN-38 | Return 2 litres to `TEST Dairy`. | Stock drops. A debit note is made, and what you owe the supplier falls. |
| IN-39 | Record the supplier's bill, then pay part of it, then the rest. | What you owe rises by the bill total, falls with the first payment and is cleared by the second. |
| IN-40 | Open the supplier's dues and ageing. | Bills are in the right age bucket (0–30 days, 31–60 and so on). |
| IN-41 | As Farhan, receive a delivery. Then try to approve a purchase order and to pay a bill. | Receiving works. Approving and paying are refused. |

## 7. Stock overview and reports

| Step | Do this | Check |
|---|---|---|
| IN-42 | Open the stock overview. | Stock, usage, wastage, low and out-of-stock items match the histories from this script. |
| IN-43 | Look at an item below its re-order level, and one at zero. | The first is under "low stock". The second shows "out of stock". |
| IN-44 | Open "expected against actual" after the count in IN-22. | It matches the difference that was posted. |
| IN-45 | Receive milk at two prices from two suppliers, then open the price trend. | Both prices show with their dates. |
| IN-46 | Open the FSSAI report for this month. | Each delivery shows the supplier, their FSSAI number, the batch and the dates. |
| IN-47 | Switch to Cloud Outlet. | Only Cloud Outlet's stock shows. |
| IN-48 | As Priya, try to open the stock overview. | Refused. |

**Not in this release:** tracking batches and best-before dates, the expiring-stock list and automatic write-off of expired stock (the feature is locked). If you meet them, say "known: locked".

**Done?** Tell your AI: "Finished stock script." Mention any steps you skipped or that were blocked.

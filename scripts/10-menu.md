# Script 10: Menu

**You are:** Meera, the manager, building and changing the menu. For a few steps you are Priya (cashier), Wasim (waiter) or Farhan (kitchen): sign in as that tester's login when a step says so.
**You need:** the dashboard on a laptop with the manager login (sent privately), the till at Main Outlet (or a teammate at it), Cloud Outlet's POS in a second browser window, a phone for the customer's menu (scan any table's QR), three or four photos on your laptop, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** none needed. A customer (script 5) helps with MN-29.
**Time:** about 5 hours. Run it after script 1, which makes `TEST Lemon Soda`.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "MN-xx not there". If you can't do a step, say "MN-xx blocked". If a page shows a lock with a reason, say "MN-xx known: locked".

**Rule:** never rename, reprice or delete the standard menu. Build everything on dishes whose names start with `TEST`. Section 9 tidies up.

**Prices on a takeaway** add a ₹10 packaging charge and 5% GST on dish plus packaging (`TEST-RESTAURANT.md`, "How a bill adds up").

## 1. Build a dish

| Step | Do this | Check |
|---|---|---|
| MN-01 | Menu & Recipe: add a category `TEST Specials`. Move it above another category. | It shows in that order on the till, in Cloud Outlet's POS, in the waiter app and on the customer's menu. |
| MN-02 | Add a dish `TEST Thali` in `TEST Specials`: ₹110, vegetarian, GST 5%, sent to **Main Kitchen**. Sell one as a takeaway at each outlet. | It can be ordered at both. **To pay ₹126** (₹110 + ₹10 packaging + ₹6 GST) at both. |
| MN-03 | Give `TEST Thali` two sizes: Half ₹110 and Full ₹230. Sell one Full as a takeaway. | POS asks for a size. Full: **To pay ₹252**. |
| MN-04 | Add a required add-on group `TEST Sauce`, pick exactly one: Mint ₹0, Cheese ₹30. Attach it to `TEST Thali`. | POS won't add the dish until a sauce is chosen. Cheese adds ₹30 to the line. |
| MN-05 | Under Cheese, add a follow-up group `TEST Cheese type` (Cheddar, Mozzarella), and one more level under that. Then try a fourth level. | The cashier and the customer are asked each follow-up in turn. The fourth level is refused with a clear message. |
| MN-06 | Make an add-on group with "pick at least 2, at most 1". | Refused with a clear message. Nothing is saved. |
| MN-07 | Mark one `TEST` dish non-vegetarian and give another two allergens (nuts, dairy). | The customer's menu shows the veg or non-veg mark and the allergens. |
| MN-08 | Rename `TEST Thali` to `TEST Thali Special`, change its description and move it within its category. Look at a bill opened before the rename. | The new name and order show everywhere. The bill opened before keeps the old name. |
| MN-09 | Try to save a size with no price, then with a negative price. | Each is refused. Nothing is half-saved. |

## 2. Prices and price lists

| Step | Do this | Check |
|---|---|---|
| MN-10 | Change `TEST Thali Special` Half from ₹110 to ₹130, with a reason if asked. Sell a Half takeaway. | **To pay ₹147** (₹130 + ₹10 + ₹7 GST). An order opened before the change keeps ₹110. |
| MN-11 | Open the dish's price history. | Both prices are listed with who changed it, when and why. The old entry cannot be edited or deleted. |
| MN-12 | Change the Cheese add-on from ₹30 to ₹40. | New orders charge ₹40. |
| MN-13 | Put ₹0 on a `TEST` dish and sell it. | It sells and bills at ₹0, plus packaging on a takeaway. |
| MN-14 | Make a price list `TEST Happy Hour` with `TEST Thali Special` Half at ₹90 and attach it to **Main Hall** only. | Main Hall tables charge ₹90. Rooftop tables and Cloud Outlet still charge ₹130. |
| MN-15 | Make `TEST Happy Hour` active only in the current day part. Then move it to a later day part. | Inside the window ₹90 shows. Moved out, ₹130 is back at once, with no restart. |
| MN-16 | Remove the override, then try to delete `TEST Happy Hour` while it is still attached to Main Hall. | The dish is back at its normal price. The attached list can't be deleted until it is detached. |
| MN-17 | Ask a teammate at the till to change a `TEST` dish's price while you change it in the dashboard. | The last saved price wins on both screens. No screen shows a mix. |

## 3. Photos

| Step | Do this | Check |
|---|---|---|
| MN-18 | Add three photos to `TEST Thali Special`. | All three show on the customer's dish page, in order. |
| MN-19 | Make the second photo the main one, then drag the photos into a new order. | The customer's menu list and the till's tile use the new main photo. The dish page follows the new order. |
| MN-20 | Delete the main photo. | The next photo becomes the main one by itself. The dish never has two main photos. |
| MN-21 | Add photos until there are 10, then try an 11th. | The 11th is refused with a clear message. |
| MN-22 | Upload a large photo from a phone, then a text file renamed to `.jpg`. | The phone photo saves and loads quickly on the customer's menu. The renamed file is refused and nothing is saved. |

## 4. Sold out

| Step | Do this | Check |
|---|---|---|
| MN-23 | As Priya at the till (Main Outlet), mark `TEST Thali Special` sold out. Look at Cloud Outlet's POS. | Main Outlet's till, waiter app and customer's menu show it sold out and it can't be ordered. At Cloud Outlet it is still on sale: sold out is per outlet. |
| MN-24 | As Wasim in the waiter app, mark it available again. | It can be ordered again at Main Outlet. |
| MN-25 | As Farhan (kitchen), mark a `TEST` dish sold out. Look for a way to change its price. | Farhan can mark it sold out but can't change prices. |
| MN-26 | Mark only the Half size sold out. | Half can't be ordered. Full still sells. |
| MN-27 | Mark the Cheese add-on sold out. | The dish still sells. Cheese can't be picked. |
| MN-28 | With `TEST Thali Special` already on a seated table, mark it sold out. | That table's order is untouched. New orders for it are blocked. |
| MN-29 | A customer puts the dish in their phone cart. Mark it sold out, then the customer tries to order. | The customer is told it is no longer available, and the order is not sent. |

## 5. Kitchen stations and tax

| Step | Do this | Check |
|---|---|---|
| MN-30 | Send an order with Masala Chai and Paneer Tikka. | Chai goes to Beverage Bar, Tikka to Tandoor, at both outlets. Never on the wrong screen or printer. |
| MN-31 | Move `TEST Thali Special` from Main Kitchen to Tandoor. Send one. | The new ticket goes to Tandoor. |
| MN-32 | Give `TEST Thali Special` a different GST group at Main Outlet only, and bill it. | The bill shows the new rate split into CGST and SGST. Cloud Outlet is unchanged. Put it back. |
| MN-33 | Try to delete a tax group a dish still uses. | Refused until the dish is moved to another group. |
| MN-34 | Look at any bill. | GSTIN, the tax split and the invoice number are on it. There is no setting to hide them. |

## 6. New dishes reaching every screen

| Step | Do this | Check |
|---|---|---|
| MN-35 | Add `TEST Quick Bite` at ₹60 with a photo. Time how long until the till at Main Outlet shows it. | It appears on the till within a minute or two with no restart, with its photo. Tell your AI how long it took. |
| MN-36 | Look for it in Cloud Outlet's POS and Kitchen screen after a refresh. | It is there. No till is involved. |

## 7. Importing a menu

Ask the tech lead for the sample import file, or download it from the import page.

| Step | Do this | Check |
|---|---|---|
| MN-37 | Fill the sample with two `TEST` dishes, one with Half and Full rows, all priced in rupees. Upload it. | The check screen lists every row as OK. Nothing has been added yet. |
| MN-38 | Press Import. | The dishes are in the menu. The Half and Full rows became one dish with two sizes. |
| MN-39 | Upload a file with an unknown GST group, a missing price and a price of ₹12.345. Switch to "show errors only". | Those rows are listed with their row numbers and a plain reason. Nothing can be imported until they are fixed. |
| MN-40 | Fix the file and upload it again; import it. Then upload the exact same file again. | The second time it adds nothing and points to the earlier import. |
| MN-41 | Upload a file that repeats an existing dish name, and one with a new dish under an existing category. | The first is refused as a whole, naming the row. The second puts the dish in that category, with no second copy of the category. |
| MN-42 | Start a check, then cancel before importing. Try to cancel a finished import. | The cancelled one adds nothing and shows as cancelled. A finished import can't be cancelled. |

## 8. Deleting

| Step | Do this | Check |
|---|---|---|
| MN-43 | Delete `TEST Quick Bite` after it has been sold once. Open that bill and today's report. | It leaves the menu, but the bill and the report still show it. |
| MN-44 | Try to delete `TEST Specials` while it still has dishes. | Refused. |

## 9. Tidy up

| Step | Do this | Check |
|---|---|---|
| MN-45 | Delete or hide the `TEST` dishes, add-on groups, price list and category you made here (not `TEST Lemon Soda` from script 1). Check one standard dish's price and station. | The standard menu is exactly as on the test restaurant page. |

**Not in this release:** holding menu changes for approval (the feature is locked), Swiggy and Zomato menu sync. If you meet them, say "known: locked".

**Done?** Tell your AI: "Finished menu script." Mention any steps you skipped or that were blocked.

# Script 14: Reports, history and outlet setup

**You are:** Rohan, the owner, and for some steps Meera (manager), Priya (cashier), Wasim (waiter) or Farhan (kitchen): sign in as that tester's login when a step says so.
**You need:** the dashboard on a laptop with the owner and manager logins (sent privately), a spreadsheet program, Cloud Outlet's POS, a phone for the customer's menu, a sample customer file from the tech lead, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a cashier and the manager for RA-01 (or do the sales yourself in Cloud Outlet's POS with both logins).
**Time:** about 6 hours.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "RA-xx not there". If you can't do a step, say "RA-xx blocked". If a page shows a lock with a reason, say "RA-xx known: locked".

**Rule:** new outlets, brands and imports have names starting with `TEST`. The standard outlets are only read, never changed, except where a step says to change something and put it back.

## 1. Reports

Do RA-01 on a **clean day at Cloud Outlet** (`SETUP.md` section 7), so its figures are only these three bills.

| Step | Do this | Check |
|---|---|---|
| RA-01 | At Cloud Outlet sell **order A** (cash), **order B** (UPI QR) and **order C** (card, taken by Meera with a slip number). Open the sales summary for today. | Total collected **₹2,304** (₹785 + ₹433 + ₹1,086). |
| RA-02 | Open the GST summary and the payment-method breakdown for today. | GST **₹109.74**, half CGST and half SGST. Cash ₹785, UPI ₹433, card ₹1,086 (shown as unconfirmed). |
| RA-03 | Try Today, Yesterday, last 7 days, last 30 days, month to date, quarter to date and a custom range. | Each shows the right dates. |
| RA-04 | Turn on "compare with the previous period", then "compare with last year". | Changes are shown. A period with no earlier data shows blank, not a wrong number. |
| RA-05 | View the same report for Main Outlet, Cloud Outlet and both together. | The two outlets differ, and add up to the combined figure. |
| RA-06 | Open Peak hours, Top-selling items, Day-part revenue, Margin, and Reservations and waitlist. | Each opens and matches what was done (the reservation counts match script 13). Margin shows dish cost where recipes exist (script 11). |
| RA-07 | Sign in as a custom role with Reports but no right to money (ask the tech lead, or make one in script 12). | Peak hours and Reservations open. Sales, Payments, Margin and Day-part show no rupee figures, or are refused. |
| RA-08 | Sign in as Priya, Wasim and Farhan. | None of them can open Reports. |
| RA-09 | As Meera (sales but no payroll), look for payroll cost. Then as Rohan. | Meera can't see it; Rohan can. |
| RA-10 | Save a report view and pin it to the dashboard. Reopen it. | It opens with the same dates and filters. |

## 2. The live dashboard

| Step | Do this | Check |
|---|---|---|
| RA-11 | Open the dashboard home for Cloud Outlet. Ask a teammate to settle **order K** (₹139). Don't refresh. | Today's sales go up within about 10 seconds. |
| RA-12 | Settle one bill in cash and one by UPI. Then void one, or issue a credit note at Main Outlet. | The payment mix follows. A void or credit note brings sales down by the right amount. |
| RA-13 | Pin a report as a tile, move it, reload. Then unpin it. | It stays where you put it. Unpinned, it is gone. |
| RA-14 | Sign in as the role with no right to money. Then switch outlet as Rohan. | Money tiles are absent, not zero. After switching, the tiles show that outlet only. |

## 3. Exports

| Step | Do this | Check |
|---|---|---|
| RA-15 | Export a report as Excel, then as PDF, then as CSV. Open each. | Each has the same figures as the screen. The PDF prints the report's name, dates and notes. The CSV shows rupees, not paise. |
| RA-16 | Tap Export twice quickly. | One file. |
| RA-17 | Export with a custom range and a comparison. Then export a 30-day range. | The first matches the screen. The second finishes without an error. |
| RA-18 | Export as the role with no right to money; then sign in as a role without the export right. | The first file has no money in it. The second sees no Export button. |

## 4. History of changes

| Step | Do this | Check |
|---|---|---|
| RA-19 | As Meera, change a `TEST` dish's price, void a bill, edit a `TEST` role and change a setting (and put it back). Open Audit → Audit trail. | Each is there with who, what, which record and when. |
| RA-20 | Filter by person, action, record type and date. As Rohan, with no outlet chosen. | Results match each filter. Rohan sees every outlet. |
| RA-21 | Open one bill's history, then a dish's and a guest's. | The whole story in order (created, discounted, paid, voided), each with who. Changes to the dish and the guest are listed. |
| RA-22 | Read the entries for a staff invite, a key change and a sign-in. | No password, key or one-time code appears. |
| RA-23 | Sign in as Priya and as Wasim. | Neither can open the audit trail. |

## 5. Business and outlets

| Step | Do this | Check |
|---|---|---|
| RA-24 | Open the business profile. Edit one detail and save; then put it back. | Name, legal details, brands and restaurant type are shown. Saving asks for a fresh code first. |
| RA-25 | Add a brand `TEST Brand`. | It is listed and an outlet can be placed under it. |
| RA-26 | Add an outlet `TEST Outlet` with an address, time zone, a valid 15-character GSTIN and an FSSAI number. | It saves and appears in the outlet picker, as **Cloud only** (outlets added here start Cloud only). |
| RA-27 | Give it the invoice code `T01`. Then try a 2-character code, symbols, and Main Outlet's code. Try a GSTIN that is too short and one too long. | `T01` saves. The others are refused with clear messages. |
| RA-28 | Make the first bill at `TEST Outlet` (POS works there with no till; if it has no dishes, ask the tech lead to add one). Try to change its invoice code. | Refused: the code is locked after the first bill. |
| RA-29 | As Meera, edit an outlet's address (and put it back). Then try to add an outlet or brand, edit the legal details and open bank details. | The address edit works. The others are refused: owner only. |
| RA-30 | As Rohan, open bank details. Start changing them, and stop at the code. | Only the last digits of the account number show. A fresh code is needed first; without it the old details stay. |
| RA-31 | Open the audit trail. | The profile, outlet and bank changes are there with who and when. |

## 6. Hours and day parts

Work on **`TEST Outlet`** from RA-26, so the real outlets' hours don't change.

| Step | Do this | Check |
|---|---|---|
| RA-32 | Set weekly hours 11:00 to 23:00, closed Monday. Open `TEST Outlet`'s customer menu outside those hours (or set the hours so that now is closed). | The hours save. The customer can't order and sees the opening hours. |
| RA-33 | Add a holiday closure for tomorrow, and a special opening time for the day after. | Tomorrow shows closed; the day after uses the special time; other days are normal. |
| RA-34 | Add day parts Lunch 11:00–15:00 and Dinner 15:00–23:00. | They save: they exactly cover the hours. |
| RA-35 | Try day parts that leave a gap, overlap, or run past closing. Then change the hours so the day parts no longer fit. | Each is refused, naming the time that is uncovered or overlapping. |
| RA-36 | Set hours 18:00 to 02:00 with a day part 22:00 to 02:00. | Accepted: a day part may pass midnight. |

## 7. The bill's layout

Work at Main Outlet on the till's printer and at Cloud Outlet with the browser's print and PDF. Put every setting back when you are done.

| Step | Do this | Check |
|---|---|---|
| RA-37 | Turn the logo and address on the bill off, then on. | The next printed bill and PDF follow each change. |
| RA-38 | Add the footer "Thank you, visit again". Print a bill and a reprint. | The footer is on both. The reprint has the same invoice number and is marked as a duplicate. |
| RA-39 | Turn on the UPI QR on the bill. | It prints, and scanning it with a UPI app opens a payment to the outlet. |
| RA-40 | Look for a way to turn off the GSTIN, FSSAI number, invoice number and tax split. | There is none: they always print. |
| RA-41 | Choose the tax breakup "summary", then "per line", and print **order A** each time. | GST ₹37.40 in one block, then per line; both **To pay ₹785**. |
| RA-42 | Print order A on 58 mm and 80 mm paper at the till (if the printer allows), and as an A4 PDF from Cloud Outlet. | The text wraps and fits, with nothing cut off. The tax figures match. |

## 8. Importing customers

| Step | Do this | Check |
|---|---|---|
| RA-43 | As Meera, upload the customer file with 3 good rows and 1 repeated phone number. | The check marks the repeat as an error and the rest as OK. Nothing is added yet. |
| RA-44 | Fix the repeat and import. | The 3 customers appear with their consent answers. |
| RA-45 | Import a file where one phone number already exists. Then import the same file again. | The existing guest is updated, not copied. The second import adds nothing and points to the earlier one. |
| RA-46 | Upload a file with a missing column, blank rows and a wrong phone format. | Clear messages row by row. No row goes in while any row blocks the file. |
| RA-47 | Open the import list; switch to "errors only". Cancel an import after the check. Try to cancel a finished one. | Each import shows its kind, who, when, row counts and status. The cancelled one adds nothing; a finished one can't be cancelled. |

**Not in this release:** the Tally export, importing gift-card balances, khata (pay-later) opening balances (locked or not built). If you meet them, say "known: locked".

**Done?** Tell your AI: "Finished reports and setup script." Mention any steps you skipped or that were blocked.

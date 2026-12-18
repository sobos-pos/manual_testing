# Roles and security checklist

**Setup:** one login for each role (Owner, Manager, Cashier, Waiter, Kitchen), both outlets (Main Outlet and Cloud Outlet), a second organisation with its own data, and a platform admin login. Use a separate browser profile (not just a tab) for each login, so sessions don't mix.

## 1. What each role can do

Sign in as each role and try each action, on the till, in the waiter app, in POS in a browser (both outlets) and in the dashboard. A refused action must show a clear message and change nothing. The seeded roles are the standard; don't change them.

| ID | Action | Owner, Manager | Cashier | Waiter | Kitchen |
|---|---|---|---|---|---|
| RS-01 | Take an order, send it to the kitchen | Yes | Yes | Yes | No |
| RS-02 | Accept or decline a guest's phone order | Yes, any table | Yes | Own tables only | No |
| RS-03 | Cancel a dish after it went to the kitchen | Yes | Yes, with a manager at ₹500 or more | Only with a manager | No |
| RS-04 | Mark a dish sold out | Yes | Yes | Yes | Yes |
| RS-05 | Mark a kitchen ticket ready (till display or Kitchen screen) | Yes | No | No | Yes |
| RS-06 | Take payment in cash or by the UPI QR, and settle a bill | Yes | Yes | Cash only (no QR in the app) | No |
| RS-07 | Record a card payment or UPI marked paid by hand (with a slip number) | Yes | No (OQ-4; the till lets it through: KG-5) | No (KG-5 on the till) | No |
| RS-08 | Give a discount | Yes | Yes, up to ₹500 | No | No |
| RS-09 | Remove the service charge | Yes | Yes | No | No |
| RS-10 | Split a bill into separate bills | Yes | Yes | No | No |
| RS-11 | Void an unpaid bill, record a walk-out | Yes | No | No | No |
| RS-12 | Issue a credit note, refund a payment | Yes | No | No | No |
| RS-13 | Record a pay out (a cash expense) | Yes | Yes | No | No |
| RS-14 | Close the day (Take Z report, counted cash) | Yes | No | No | No |
| RS-15 | Move or join tables, close an empty table | Yes | Yes | Yes | No |
| RS-16 | Change the menu or a price | Yes | No | No | No |
| RS-17 | See reports, the audit trail, staff and payroll | Yes | No | No | No |
| RS-18 | Invite staff, edit roles, set till PINs | Yes | No | No | No |
| RS-19 | Change settings, printers, kitchen stations, the floor plan | Yes | No | No | No |
| RS-20 | (removed) | | | | |

## 2. Narrower roles and limits

| ID | Check | Pass when |
|---|---|---|
| RS-21 | Create a role "TEST Outlet Manager" that manages one outlet but cannot edit bank details, plan, integrations or payroll. Sign in as it | Those pages are absent or refused. Everything else a manager needs works. |
| RS-22 | As that outlet manager, create a role and try to give it a permission you do not hold | Refused. A person can never hand out more than they have. |
| RS-23 | As that outlet manager, invite someone as Owner, or to the other outlet | Refused. |
| RS-24 | As that outlet manager, edit the built-in Owner or Manager roles, or a role used at the other outlet | Refused. |
| RS-25 | Change a role's permissions while a person with it is signed in | Dashboard and POS: applies at their next action. Till and waiter app: applies within a few minutes, without signing in again. |
| RS-26 | Give a `TEST` cashier role the right to mark payments by hand, then take a card at Cloud Outlet as that person | It works with a slip number and shows as unconfirmed. Take the right away again. |

## 3. Getting in where you shouldn't

| ID | Check | Pass when |
|---|---|---|
| RS-27 | As a cashier, paste the address of an owner-only dashboard page (settings, staff, reports, audit) | Blocked with a clear message. No data flashes on screen first. The data is not in the network responses either. |
| RS-28 | As staff of Main Outlet only, open Cloud Outlet's pages and records by address, and by changing an ID in the address | No access to Cloud Outlet's orders, bills, staff, stock or customers. |
| RS-29 | As the owner of organisation A, open a record from organisation B by its ID | Not found. Nothing from B is shown, counted or hinted at, in any list, search, report or export. |
| RS-30 | Search customers, bills and staff for a name that exists only in organisation B | No results. |
| RS-31 | Customers across outlets of one organisation | One shared customer list, by design. A guest of Main Outlet is found at Cloud Outlet. |
| RS-32 | As a restaurant owner, open the platform console | Refused. |
| RS-33 | Every record ID seen in page addresses and network responses | Random-looking with a prefix. Never 1, 2, 3. |
| RS-34 | A Kitchen screen opened by a role without the kitchen display right | It says the kitchen screen needs the kitchen display permission. No tickets in the page or its network responses. |

## 4. Signing in

| ID | Check | Pass when |
|---|---|---|
| RS-35 | Wrong password or code many times | Limited after about 5 tries, with a wait that grows. The message never reveals whether the account exists. |
| RS-36 | A one-time code used twice, and after it expires | Both refused. |
| RS-37 | Owner sign-in | A code from an authenticator app is required. It cannot be skipped. Recovery codes work once each. |
| RS-38 | As the owner, long after signing in: change bank details, export customers, erase a customer, edit a role, change Razorpay keys | Each asks you to confirm it's you again first. |
| RS-39 | Account → Devices | Every signed-in device is listed. Signing one out ends it at once. "Sign out everywhere" works. |
| RS-40 | Sign out, then Back and refresh; open a saved link | No data is shown. Old links need sign-in. |
| RS-41 | Leave the dashboard's POS page idle for 20 minutes, with a dashboard tab open beside it | Both are still signed in. Only the till locks itself. |
| RS-42 | A till PIN typed into the dashboard's sign-in | It does not work. A PIN only ever unlocks a till. |
| RS-43 | Two staff with the same till PIN | The second is refused when it is set. |
| RS-44 | Remove a staff member while they are signed in to the dashboard, POS, the waiter app and the till | Dashboard and POS: refused at the next action. Waiter app and till: refused within a few minutes, and at once when a manager revokes them on the till itself. |

## 5. Traces

| ID | Check | Pass when |
|---|---|---|
| RS-45 | Sensitive actions: discount, void, walk-out, credit note, refund, waiver, price change, role change, staff removal, a card or UPI marked by hand, a pay out, closing the day, a carried-table review | Each is in the audit trail with what, when, who did it and who approved it. |
| RS-46 | The audit trail itself | No entry can be edited or deleted by anyone, including the owner. |
| RS-52 | Ask the backend team to run the audit trail's tamper check on a day's entries, then on a test copy with one row changed; and the monthly archive on test data older than 24 months | The check passes, then fails on the changed copy. Archived entries can still be found; none are deleted. |
| RS-47 | Page addresses, error messages and exported files | No phone number, email or token in an address. No technical stack trace or internal name in a message shown to a user. Every error shows a short reference code. |
| RS-51 | Open a report export's download link in a private window while signed out; ask the backend team to age the export past 30 days | Refused while signed out: only a signed-in person with the right opens it. After 30 days the file is gone and the entry says it expired. |
| RS-48 | Customer data: export all customers, and erase one customer | Owner only. Erasing removes the person's name and phone everywhere but leaves their bills intact and unnamed. |
| RS-50 | After erasing a `TEST` customer (`scripts/13-bookings-and-guests.md` BG-42): fetch the erasure proof; double-click Erase on another `TEST` customer | The proof shows the erasure was done, who and when, without the phone number. A double click erases once. |
| RS-49 | A staff member with no customer access (a waiter) | Never sees a guest's full phone number. |

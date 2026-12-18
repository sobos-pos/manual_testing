# Platform console checklist

**You are:** a SOBOS platform admin, the person who brings restaurants onto the system.
**You need:** the platform console link and an admin login. Use `TEST` in the name of every tenant, plan and template you create. Never suspend or change the standard test restaurant while others are testing it.

## Signing in

| ID | Check | Pass when |
|---|---|---|
| PC-01 | Sign in: a wrong one-time code, then the right one | On the test server the code shows on screen (PC-03). Elsewhere it arrives by email where the platform has email set up, otherwise by SMS or WhatsApp, the same code on every channel. The screen says where it went, with the address masked. The wrong code is refused. There is no way in without the code. |
| PC-25 | **Forgot password** on the console's sign-in | A code is sent (shown under the code box on the test server); a new password can be set and works; the old one stops working. The page never says whether an email has an account. |
| PC-02 | An operator with no phone number | Can sign in with the code by email. |
| PC-03 | On the test server, the code in every app: console, dashboard (sign-in and the fresh code for sensitive actions), waiter app, guest pages, booking page, the till's setup | "Test code: …" shows under the code box and is never typed in for you; no SMS or email is sent. A code missing in one app is a bug there; missing in all of them is the server's setting (`../SETUP.md` section 1). On a production server it is never shown. |
| PC-04 | Leave the console idle | A countdown warns you, then signs you out. |
| PC-05 | A restaurant owner's login on the console; the console's address from a network that is not allowed | Both refused. |
| PC-29 | Sign out, press Back; stay signed in for 8 hours | The console doesn't reopen after Back. A session ends after 8 hours. |

## Bringing a restaurant on

| ID | Check | Pass when |
|---|---|---|
| PC-06 | Create a tenant with the wizard: organisation `TEST Spice Garden`, a brand, an outlet, an owner, a role template, a settings template and a tax preset | One tenant is created. The owner receives their invitation. |
| PC-07 | Refresh or double-click on the wizard's last step | No duplicate tenant, outlet or owner. |
| PC-08 | The new owner signs in to the dashboard | They are made to set up an authenticator app. They see their own empty restaurant, with helpful first steps, and nothing of any other tenant. |
| PC-09 | The new tenant's roles, settings and taxes | They match the templates and the tax preset chosen. GST 5% is two parts of 2.5%. The Manager role holds the right to mark payments by hand; Cashier and Waiter do not. |
| PC-10 | The outlet's mode in the wizard: make one `TEST` outlet **Cloud only** and one **Local + Cloud** | The mode is required and stored. The Cloud only outlet works with POS in a browser, Kitchen screens and digital receipts; a till cannot register to it (`outlet_cloud_only`) and the till download link is not offered. The Local + Cloud outlet offers the till download and pairing. |
| PC-11 | The new outlet's invoice code | Suggested from the outlet's name, 3 characters, unique in the organisation, and editable until the outlet's first bill. |
| PC-12 | Wizard validation: a wrong PAN or GSTIN, a phone with letters, an owner email already used | Each is refused with a clear message. |

## Managing tenants

| ID | Check | Pass when |
|---|---|---|
| PC-13 | Search tenants by organisation name, legal name and PAN, in any letter case | The right tenants are found, including ones not on the first page of the list. |
| PC-14 | Open a tenant; search its outlets | Its outlets (with their mode and till count), plan, status and owner are right. No customer names, bills or sales are shown. |
| PC-26 | Edit `TEST Spice Garden`'s organisation, a brand and an outlet; then delete a `TEST` outlet, a `TEST` brand and the `TEST` tenant | Edits save and show in the tenant's dashboard. Each delete asks for a clear confirmation and names what goes with it. Never delete anything that is not `TEST`. |
| PC-27 | Change a `TEST` outlet's mode, first without a reason, then with one | Refused without a reason. With it, the change is saved and recorded with your name. Note what happens to a Local + Cloud outlet that still has an active till. |
| PC-15 | Suspend `TEST Spice Garden` | Its dashboard sign-in shows a clear "suspended" message. Note what its till does: record it. Other tenants are unaffected. |
| PC-16 | Reinstate it | Everything works again, with its data intact. |
| PC-30 | Suspend without a reason; deactivate a `TEST` tenant with a reason; try moves that are not allowed (trial or active straight to a state the lifecycle forbids) | Suspending needs a reason. Deactivation works; only the platform can reactivate. Forbidden moves are refused. Every move is in the tenant's history. |
| PC-17 | Record a subscription payment, and look at what is due | The balance and the next due date update. |
| PC-31 | Open a tenant's subscription invoices; record a part payment, then the rest | Each invoice shows number, period, amount and due date, and the owner sees the same in their dashboard. The part payment lowers the balance and the invoice stays due; the rest clears it, moves the due date on, and reactivates a tenant that was suspended for not paying. |
| PC-32 | Leave a `TEST` invoice unpaid past its due date and advance the clock (backend team); run the reminder job twice in one day | Reminders go to the billing contact on days 1, 3 and 6 of the 7-day grace, once each. After 7 days the tenant is suspended by itself; 30 days later it is deactivated. Each is in the reminder history. |
| PC-33 | End a `TEST` trial | The first invoice is due on or after the trial end, never before. |
| PC-34 | Upgrade a `TEST` tenant's plan mid-month, then downgrade it | The upgrade is charged pro rata at once. The downgrade starts at the next renewal. |
| PC-18 | Start support access to a tenant, with a reason | A reason is required. Access is time-limited. The tenant's own audit trail shows that SOBOS support looked, who and when. |
| PC-35 | Support access: without a fresh code; then revoke one session early and let another run out | A fresh code (within the last 10 minutes) is required and the owner is notified. Revoked, access stops at once; otherwise after 2 hours. |
| PC-19 | Request a data export for a tenant | It completes, and is available only to the people allowed. |
| PC-36 | Offboarding export for a `TEST` tenant | It completes with download links that expire, the owner is told, and it holds guests, menu, suppliers and financials but no sign-in codes or keys. A signed-out person, or one without the right, can't open the links. |

## Platform-wide settings

| ID | Check | Pass when |
|---|---|---|
| PC-20 | Plans: view, create `TEST Plan`, edit | Saved. A new tenant on that plan gets its features. |
| PC-21 | Features page: switch one feature off for `TEST Spice Garden` (per organisation), then one for the whole platform | The feature shows in that tenant's apps with a lock and the reason, **never hidden**: e.g. Takeaway off shows a lock on POS's Takeaway; online booking off makes the booking page ask the guest to call or walk in. Other tenants are unaffected by the per-organisation switch. Switch both back. |
| PC-28 | AI controls: the AI feature for a tenant, its credit balance and packs | The AI feature is off by default. Switched on, the tenant's Ask AI works and spends credits; purchases show with their status. Switch it back off. |
| PC-22 | Tax presets, role templates, settings templates: view, create a `TEST` one, edit | Saved. A tenant created afterwards starts with them. Existing tenants do not change. |
| PC-23 | Platform config and fleet health | Current, readable information: which tills are online, their versions, when each was last seen. No secrets shown. |
| PC-37 | Switch off Main Outlet's till and watch fleet health | After the freshness time the till shows offline and one alert is raised, not many. Outdated till versions are flagged. |
| PC-38 | Use up a `TEST` tenant's AI limit | The next AI request is refused with a clear message, and usage matches what was used. |
| PC-24 | Everything you changed | Recorded with your name and the time. |

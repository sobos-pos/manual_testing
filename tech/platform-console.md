# Platform console checklist

**You are:** a SOBOS platform admin, the person who brings restaurants onto the system.
**You need:** the platform console link and an admin login. Use `TEST` in the name of every tenant, plan and template you create. Never suspend or change the standard test restaurant while others are testing it.

## Signing in

| ID | Check | Pass when |
|---|---|---|
| PC-01 | Sign in: a wrong one-time code, then the right one | The code arrives by email where the platform has email set up, otherwise by SMS or WhatsApp, the same code on every channel. The screen says where it went, with the address masked. The wrong code is refused. There is no way in without the code. |
| PC-25 | **Forgot password** on the console's sign-in | A code is sent (or shown, on the test server); a new password can be set and works; the old one stops working. The page never says whether an email has an account. |
| PC-02 | An operator with no phone number | Can sign in with the code by email. |
| PC-03 | On the test server, the code in every app (console, dashboard, waiter app) | The code is shown under the code box (since 12 December 2026). If it is not, the tech lead reads it from the server's shell for ten minutes. On a production server it is never shown. |
| PC-04 | Leave the console idle | A countdown warns you, then signs you out. |
| PC-05 | A restaurant owner's login on the console; the console's address from a network that is not allowed | Both refused. |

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
| PC-17 | Record a subscription payment, and look at what is due | The balance and the next due date update. |
| PC-18 | Start support access to a tenant, with a reason | A reason is required. Access is time-limited. The tenant's own audit trail shows that SOBOS support looked, who and when. |
| PC-19 | Request a data export for a tenant | It completes, and is available only to the people allowed. |

## Platform-wide settings

| ID | Check | Pass when |
|---|---|---|
| PC-20 | Plans: view, create `TEST Plan`, edit | Saved. A new tenant on that plan gets its features. |
| PC-21 | Features page: switch one feature off for `TEST Spice Garden` (per organisation), then one for the whole platform | The feature shows in that tenant's apps with a lock and the reason, **never hidden**: e.g. Takeaway off shows a lock on POS's Takeaway; online booking off makes the booking page ask the guest to call or walk in. Other tenants are unaffected by the per-organisation switch. Switch both back. |
| PC-28 | AI controls: the AI feature for a tenant, its credit balance and packs | The AI feature is off by default. Switched on, the tenant's Ask AI works and spends credits; purchases show with their status. Switch it back off. |
| PC-22 | Tax presets, role templates, settings templates: view, create a `TEST` one, edit | Saved. A tenant created afterwards starts with them. Existing tenants do not change. |
| PC-23 | Platform config and fleet health | Current, readable information: which tills are online, their versions, when each was last seen. No secrets shown. |
| PC-24 | Everything you changed | Recorded with your name and the time. |

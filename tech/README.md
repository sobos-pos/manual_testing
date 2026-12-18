# Tech team checklists

These cover what non-tech testers can't: the real printer, the till's installation and offline behaviour, the till handing tables to and from the cloud, sync, exact money rules, Cloud Outlet's kitchen set-up, security, and the platform console. Many need setup (printers, a till PC, a way to cut the internet, tablets, a phone hotspot).

Non-tech testers use the till's and POS's screens in their own scripts. **The printers, the cash box kick, the server-side switch-over and everything on this page are yours.**

## How to use them

- Each line has an ID (e.g. `PR-07`). Report bugs the same way as everyone else: a GitHub issue with the bug form, with the ID as the step. Your AI can check it and write the text first.
- Fill the issue's **Tech details** box every time: the failing request's address and status code, the response message, the reference code on the error, and for the till the lines from its log around that time. **Never include tokens, cookies, keys or PINs.**
- Test by hand in the app. These checklists are for people, not for automation.
- Use the standard test restaurant (`../SETUP.md`). Where a check needs a setting changed, change it, run the check, and **change it back** before non-tech testers continue.
- Expected money figures come from [the answer sheet](../TEST-RESTAURANT.md). Any difference, even one paisa on a tax line, is a bug.
- Known gaps (KG) and open questions (OQ) are in `../KNOWN-LIMITS.md`. Report each once.

## Checklists

| File | IDs | Area |
|---|---|---|
| [printer.md](printer.md) | PR | Bills, kitchen tickets, tickets sent from the cloud, printer failures, the cash box kick |
| [till-and-offline.md](till-and-offline.md) | TL, OF, XO, AL, TM, CL | Installing the till, PINs, internet down, the till taking over and handing back, alerts, dates |
| [sync-and-reconciliation.md](sync-and-reconciliation.md) | SY | The till and the cloud holding the same records |
| [money-and-tax.md](money-and-tax.md) | MT | Till and cloud pricing, rounding, GST, charges, discounts, splits, hand-marked payments, credit notes, bill numbers, cash and day end |
| [kitchen-screen.md](kitchen-screen.md) | KD | The till's kitchen display and its paper fallback |
| [cloud-outlet.md](cloud-outlet.md) | CO | Cloud Outlet: kitchen readiness, Kitchen screen and Chef view, browser print and PDF, POS and table actions, waiter app in cloud mode, day end |
| [guest-ordering-security.md](guest-ordering-security.md) | GS | Pairing codes, table PINs, who can order on which table, the hand-over between till and cloud, website ordering, guest payment |
| [payments-and-messages.md](payments-and-messages.md) | PM | Razorpay QR and refunds, OTP, email and other messages, photos |
| [roles-and-security.md](roles-and-security.md) | RS | Who can see and do what, sign-in, data isolation |
| [edge-cases.md](edge-cases.md) | EC | Double clicks, refreshes, two users at once, odd inputs, large data, imports |
| [devices-and-browsers.md](devices-and-browsers.md) | DB | Browsers, screen sizes, phones, tablets, keyboard |
| [platform-console.md](platform-console.md) | PC | Platform admin: sign-in codes, tenants, plans, flags, templates, support access |

## Your daily part

1. Before testers start: the round checklist in `../SETUP.md` section 7, including the answer check at both outlets, and tell everyone which way Main Outlet runs.
2. Run your checklist items.
3. Re-check the non-tech issues you can reproduce. Add tech details in a comment.
4. Tech lead: triage the new issues and update progress (`../TRIAGE.md`, `../HOW-IT-WORKS.md`).
5. When a fix is deployed, re-check it and the features next to it.

## Finding which part is at fault

Who prices and writes a table bill depends on the outlet and the mode:

| Outlet | Who runs the tables | Who prices and numbers the bill |
|---|---|---|
| Main Outlet **(till runs tables)** | The till | The till, always |
| Main Outlet **(Cloud runs tables)** | The cloud while the internet is up; the till during an outage | Whoever ran the table when the bill was made |
| Cloud Outlet | The cloud | The cloud |
| POS in a browser, takeaway (either outlet) | — | The cloud |

| Where the tester was | First look |
|---|---|
| Dashboard, POS in a browser, Kitchen screen, guest menu, booking page, console | Browser developer tools (F12) → Network. A wrong or failed response is the backend; a right response shown wrongly is the web app. |
| Till, Billing screens | The till's own log (This device → logs) and its local server. Where the till made the bill, a wrong total is the till, not the backend. |
| Waiter app | At Main Outlet **(till runs tables)** it talks to the till: check the till's log first. At Cloud Outlet, and **(Cloud runs tables)** while the internet is up, it talks to the cloud: check the backend. |
| Till and dashboard disagree | Sync. Start with `sync-and-reconciliation.md` and Node & Devices → Conflicts. |
| A Cloud Outlet order refused for kitchen reasons | A bug since 15 December: a Cloud only outlet never refuses for that (`cloud-outlet.md` section 1). At Main Outlet **(Cloud runs tables)** a refusal means the till's kitchen check is stale: is the till on and online? |
| A ticket never shows on a Kitchen screen | Is a screen for that station open, awake and online? The ticket should show once one opens (`cloud-outlet.md` section 1). |
| A feature shows a lock | Not in this release or switched off for the organisation: the console's Features page (`platform-console.md` PC-21). Hidden instead of locked is a bug. |
| A change refused with "switching between Cloud and the till" | `till-and-offline.md` section 3. Normal for about half a minute after the internet drops or a minute after it returns. |
| Paper wrong, screen right | Printer or print template. |

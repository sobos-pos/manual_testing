# SOBOS manual testing: start here

You test the SOBOS restaurant system by hand, the way a real owner, manager, cashier, waiter, cook or customer would use it. When something is wrong, you open a **GitHub issue** in this repo. Your AI assistant checks the problem first and gives you the text to put in it.

This is the last round of testing before real restaurants use the system. Be strict: if money is off by one rupee, report it.

**This is kit version 3 (18 December 2026).** It brings in the feature checklist and the manual test strategy, adds the back-office scripts, follows the platform as it is on the test server on 17 December, and moves bug reports to GitHub issues. [What changed](WHAT-CHANGED.md) lists every change. Step IDs from version 2 are unchanged.

The product was renamed from SoBoss to **SOBOS** on 14 December. The test server may still show "SoBoss" in places; that is not a bug.

## What you get from us

- **Links and logins**, sent to you privately. Never put them in this repo or in an issue.
- **An invite to this GitHub repo.** Accept it from your email. You need your own GitHub account.
- **Your script**, in the `scripts/` folder.
- **The round name and which way Main Outlet runs this round** (the tech lead tells everyone at the start of each round).

## What you need

- **A GitHub account**, to open issues.
- **An AI tool that can open a folder on your computer**, using your own account: Codex, Cursor, Claude Code, Gemini CLI, or GitHub Copilot in VS Code. It checks each problem against the answer sheet and known limits, writes the issue text for you, and keeps your progress and cash sheet in this repo. A normal chat website cannot save files, so it won't work here. Your AI only writes reports: you test the app yourself, in an ordinary browser or app.

## First day (15 minutes, the tech team helps)

1. Download this repo to your computer. Your AI can do it if you give it the repo link: "clone this repo".
2. Open the folder in your AI tool.
3. Type: **"Read AGENTS.md. I'm a tester."**
4. Tell it your first name, your GitHub username, your team (non-tech or tech), the round name (e.g. `R1 2026-12-22`) and which way Main Outlet runs.
5. Read [what the product does](FEATURE-CHECKLIST.md), [the test restaurant](TEST-RESTAURANT.md) and [known limits](KNOWN-LIMITS.md). Keep the test restaurant page open while you test: it has the prices and the right total for every standard order, at both outlets.

## Every testing day

1. Open your script in `scripts/` and do the steps one by one in the real app.
2. **Something wrong?**
   - Take a screenshot. Draw a red circle on the problem if you can.
   - Put the screenshot file into `bugs/<your-name>/inbox/` so your AI can see it. (That folder stays on your computer; it is never uploaded.)
   - Tell your AI in one line, with the outlet, e.g. *"Step C-30, Main Outlet, Order A on table 4, bill says 790 not 785."*
   - Answer its one or two questions. It tells you whether it is a real bug, a known limit or already reported, and gives you the **title and the answers for each box** of the issue.
   - Open [New issue → Bug report](https://github.com/sobos-pos/manual_testing/issues/new?template=bug.yml), fill in the boxes, **drag your screenshot into the Screenshots box**, tick the last box and press **Create**.
   - Tell your AI the issue number, e.g. *"Opened #42."* It records the step as failed with that number.
3. **Already reported by someone?** Your AI or the issue search will tell you. Add a comment to that issue with your round, step, outlet and screenshot. Don't open a second one.
4. **Steps worked?** Tell your AI, e.g. *"C-01 to C-30 passed."*
5. **Option not on your screen?** *"C-21 not there."*
6. **Can't do a step because something isn't set up?** (no printer, no teammate, login doesn't work) *"P-14 blocked, no teammate."*
7. **Took cash, gave change, paid cash out or refunded cash?** Tell your AI, with who took it, e.g. *"Cash: Order A, 785, given 800, change 15, taken by me."* It keeps your cash sheet, so the day's cash can be checked at the end.
8. **A step itself is wrong** (a screen has a new name, an option moved)? Open [New issue → A step in the kit is wrong](https://github.com/sobos-pos/manual_testing/issues/new?template=script-problem.yml).

You can fill in an issue without your AI too. Then tell your AI the step failed and the issue number.

## When a bug is fixed

The tech team labels your issue **status: fixed** and writes the build in a comment. [Your fixed issues](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22status%3A+fixed%22) are listed there (add `author:<your-username>` to the search to see only yours). Do the step again and add a comment: *"Retest R2 2026-12-29: passed"* or *"…: failed, still shows ₹790"*. Tell your AI too, so your progress shows it. Don't close the issue yourself; the tech team does.

## The two outlets

| | Main Outlet | Cloud Outlet |
|---|---|---|
| Kind of outlet (set when the restaurant is set up) | **Local + Cloud**: a till at the counter | **Cloud only**: no till |
| Counter | The till | POS in a browser |
| Kitchen | The till's kitchen display and printers | A Kitchen screen per station, in a browser |
| Waiter app | Talks to the till on the restaurant's Wi-Fi | Talks to the cloud |

At Main Outlet, some steps are marked **(till runs tables)** or **(Cloud runs tables)**. Do only the part for this round's mode.

## Which script is yours

| Script | You are | You use | Time |
|---|---|---|---|
| [1: Owner](scripts/1-owner-dashboard.md) | The owner, setting up and watching both outlets | Dashboard on a laptop | 3 hours, over two days |
| [2: Cashier at the till](scripts/2-cashier-till.md) | The cashier at Main Outlet | The till | 3 hours |
| [3: Waiter](scripts/3-waiter-app.md) | A waiter on the floor, at both outlets | Waiter app on an Android phone | 3 hours |
| [4: Kitchen](scripts/4-kitchen-screen.md) | A cook, at both outlets | The kitchen display; the Kitchen screen | 1.5 hours |
| [5: Customer](scripts/5-customer-qr-ordering.md) | A guest at a table, at both outlets | Your own phone | 2 hours |
| [6: Manager](scripts/6-manager.md) | The outlet manager | The till, POS in a browser, the dashboard | 2.5 hours |
| [7: A full day at Main Outlet](scripts/7-full-day.md) | The whole team together | Everything at Main Outlet | 3 hours |
| [8: The counter at Cloud Outlet](scripts/8-cloud-outlet-counter.md) | The cashier (and the manager) at Cloud Outlet | POS in a browser | 2.5 hours |
| [9: A full day at Cloud Outlet](scripts/9-cloud-outlet-day.md) | The whole team together | Everything at Cloud Outlet | 2.5 hours |
| [10: Menu](scripts/10-menu.md) | The manager, building and changing the menu | Dashboard, till, POS, a phone | 5 hours |
| [11: Stock and purchasing](scripts/11-stock-and-purchasing.md) | The manager keeping stock, with the owner for approvals | Dashboard | 5 hours |
| [12: Staff and payroll](scripts/12-staff-and-payroll.md) | The owner and manager running the team | Dashboard, waiter app | 4 hours |
| [13: Bookings and guests](scripts/13-bookings-and-guests.md) | The manager taking bookings and keeping the guest list | Dashboard, the booking page, the till | 6 hours, over two days |
| [14: Reports and setup](scripts/14-reports-and-setup.md) | The owner checking reports and setting up an outlet | Dashboard, a spreadsheet | 6 hours |
| [15: Settings](scripts/15-settings.md) | The manager changing one setting at a time | Dashboard, till, POS, a phone | 8 hours, over several days |
| [Tech checklists](tech/README.md) | Tech team | Printer, offline, takeover, money, Cloud Outlet, security | — |

Scripts 3, 4, 5 and 8 need a teammate for some steps; each step says so. Run scripts 7 and 9 last, after everyone has finished their own. Scripts 10 to 15 are the back office: run them after script 1. [The test plan](MANUAL-TEST-STRATEGY.md) says who runs which script, in what order, and how long a round takes.

## What counts as a bug

Report anything that is:

- **Wrong money:** a price, total, tax, change or cash figure that does not match the test restaurant page. Even ₹1. Also a bill that differs between Main Outlet and Cloud Outlet.
- **Broken:** an error, a button that does nothing, a crash.
- **Wrong:** a name, table, time, date or status that doesn't match what really happened.
- **Lost or doubled:** an order, bill or payment that disappears or appears twice.
- **Slow:** a tap at the till or in the waiter app that takes more than about 2 seconds, or a page that takes more than about 5 seconds.
- **Confusing:** you didn't know what to do next, or a message didn't tell you what went wrong.
- **Looks bad:** cut-off text, overlapping parts, spelling mistakes.

When in doubt, report it. A wrong report costs nothing.

A feature that is switched off for this release shows a **lock and a reason** instead of disappearing. That is meant to be so; [known limits](KNOWN-LIMITS.md) lists them.

## Always put these in the issue

- The **step number** and the **outlet**.
- The **bill number, table or order** it happened on, and the **amount you expected and the amount you saw**.
- Whether the **internet was on or off** at the time.
- Any **reference code** shown in the error message.

## Screenshots

- **Windows:** `Win + Shift + S`, then select the area. It saves to `Pictures\Screenshots`.
- **Phone or tablet:** take a screenshot, then send it to your computer (WhatsApp Web, email or Drive). Or open the issue on your phone and attach it there.
- **Recording:** a short screen recording helps when the problem only happens while moving. Keep it under 20 MB, or share a link.
- Drag the file into the issue's Screenshots box. Put a copy in `bugs/<your-name>/inbox/` if you want your AI to look at it.

## Rules

- **Test by hand.** Never ask your AI to click, open or test the app for you, and never use a browser with an AI agent in it. Your AI only writes reports.
- **Don't change the standard menu.** Never rename, reprice or delete a dish, table or setting from the test restaurant page. Anything you create starts with `TEST` (e.g. `TEST Lemon Soda`).
- **Change one setting at a time, and change it back** before anyone else carries on (script 15).
- **Pay only the way the tech lead tells you.** Never use real money unless they say so.
- **Don't capture secrets.** Never put a password, one-time code or PIN in an issue, a comment or a screenshot. The repo's issues are seen by everyone on the team.
- **One person, one login.** Never share a login or a till PIN with another tester.
- **Ask for help.** If you're stuck because of setup, tell the tech lead, and tell your AI the step is blocked.

## For the manager and tech lead

[The test plan](MANUAL-TEST-STRATEGY.md) · [How this works](HOW-IT-WORKS.md) · [Setup](SETUP.md) · [What changed](WHAT-CHANGED.md) · [Bug triage](TRIAGE.md) · [What is tested where](COVERAGE.md) · [Go-live sign-off](GO-LIVE.md) · [What the product does](FEATURE-CHECKLIST.md)

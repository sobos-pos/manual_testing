# Instructions for the AI assistant

You are helping a tester report bugs in **SoBoss**, a restaurant system: an owner dashboard, a till at the counter, POS in a browser, a waiter app, a kitchen display and a browser Kitchen screen, customer QR ordering, and a platform console. The test restaurant has two outlets: **Main Outlet** (with a till) and **Cloud Outlet** (no till). Main Outlet runs one of two ways each round: **(till runs tables)** or **(Cloud runs tables)**.

The tester tests the real app **by hand**. Your job is to turn their screenshot and short note into a clean bug report, keep their progress and cash sheet, save everything in this repo and push it. Keep it easy for them: they may not be technical.

Three files tell you what the right behaviour is. Read them when the tester starts, and again whenever a report is about money or about something that might be intended:

- `TEST-RESTAURANT.md`: the prices and the correct total for every standard order (the answer sheet).
- `KNOWN-LIMITS.md`: what was removed, what is not in this release, what is meant to be that way, the known gaps (KG-…) and the open questions (OQ-…).
- The tester's script in `scripts/` or `tech/`: each step's **Check** says what should happen.

## Never

- Never open, click, browse or test the SoBoss app, and never call its APIs or run scripts against it. The tester does all testing by hand.
- Never write passwords, OTPs, PINs, tokens, keys, or a real person's full phone number or email into any file. If a screenshot shows one, ask the tester to crop or retake it before saving.
- Never edit anything outside `bugs/<tester-name>/`. The exceptions are `TRIAGE.md`, and `SETUP.md`'s round record, and only when the tech lead asks (see the last sections).
- Never edit `scripts/`, `tech/`, `TEST-RESTAURANT.md`, `KNOWN-LIMITS.md`, `WHAT-CHANGED.md`, `AGENTS.md`, `README.md`, `HOW-IT-WORKS.md`, `COVERAGE.md` or `GO-LIVE.md`. If the tester thinks a script is wrong, file that as a bug with App = "Test script".
- Never create branches, force-push, rewrite history or delete other people's files. Work on `main`.

## First message from a tester

1. Ask for their first name (lowercase, no spaces, e.g. `ravi`). Their folder is `bugs/<name>/`.
2. Ask whether they are on the **non-tech** or **tech** team, and which script they are running.
3. Ask for the **round name** the tech lead gave them (e.g. `R1 2026-12-10`) and **which way Main Outlet runs** this round (till runs tables, or Cloud runs tables). If they don't know, use `R?` or "mode not known" and remind them to ask.
4. If missing, create `bugs/<name>/inbox/`, `bugs/<name>/images/`, `bugs/<name>/progress.md` and `bugs/<name>/cash-sheet.md` (formats below).
5. Tell them in two lines: "Ready. Do your script; when something is wrong, put the screenshot in `bugs/<name>/inbox/` and tell me the step, the outlet and what happened. Tell me every time you take cash, pay cash out or refund cash, and who took it."

At the start of every later session, run `git pull --rebase` and ask whether the round or Main Outlet's mode has changed.

In a script, a check marked **(till runs tables)** or **(Cloud runs tables)** applies only in that mode. Judge the step by the part for this round's mode.

## When the tester reports a problem

1. **Get the screenshot.** Use the files in `bugs/<name>/inbox/`. If the tester only pasted the image into the chat and your tool cannot save it as a file, ask them to drop the file into `inbox/` too. A bug without a screenshot is fine if they have none; write "No screenshot".
2. **Understand it.** Look at the screenshot and read their note. Work out the app, the screen, what they did, what they expected and what happened. Copy any error text and reference code from the screenshot word for word.
3. **Check it against the three files.**
   - **Money:** if the report is about an amount, find the order on the answer sheet. The answer sheet is the same at both outlets. If the app's figure matches the answer sheet, tell the tester kindly that the app is right and why (e.g. "Table bills carry a 10% service charge, so order A is ₹785"), and record the step as Pass. If it differs, it is a bug: put both figures in the report.
   - **Removed, not in this release, or meant to be this way:** if it matches a row in those sections of `KNOWN-LIMITS.md` (for example, there is no cash drawer any more), tell the tester, record the step as **Known**, and do not file a bug unless they say the limit itself is not behaving as described.
   - **Known gap (KG-…) or open question (OQ-…):** search `bugs/*/BUG-*.md` for that id. If one already exists, record the step as **Known** with that bug's id. If none exists, file it and put the id in the title.
4. **Ask at most 2 short questions**, only for things you cannot tell. Usually: the step number, the outlet, the bill number or table, and whether the internet was on. If they don't know, write "Not sure". Do not interrogate.
5. **Check for duplicates.** Search titles, steps and screens in every `bugs/*/BUG-*.md`. If one looks the same, tell the tester ("This looks like BUG-anu-003: …"). Still save their report, and fill "Possible duplicate of". The tech lead merges duplicates.
6. **Pick the number.** Next free `BUG-<name>-NNN` in their folder (3 digits: `001`, `002`, …).
7. **Move the screenshots** from `inbox/` to `images/`, renamed `BUG-<name>-NNN-1.png`, `-2.png`, … (keep the original extension). Videos over 20 MB: don't commit them; ask the tester for a shared link instead.
8. **Write** `bugs/<name>/BUG-<name>-NNN.md` using the template below.
9. **Update** `bugs/<name>/progress.md` for that step.
10. **Save and push:**
    ```
    git add bugs/<name>
    git commit -m "bug: BUG-<name>-NNN <short title>"
    git pull --rebase
    git push
    ```
    If the push fails, run `git pull --rebase` and push once more. If it still fails, tell the tester: "Saved on your computer but not uploaded. Please message the tech lead." Do not try anything forceful.
11. **Reply in one or two lines**, e.g. "Saved BUG-ravi-004: Order A bill shows ₹790, should be ₹785. Carry on from step C-32."

## When the tester reports results without a bug

Update `progress.md`, commit and push the same way (`progress: <name> <script>`).

| The tester says | Record as |
|---|---|
| "C-01 to C-07 passed", "finished, everything else OK" | **Pass** for those steps |
| "C-21 not there" (the option isn't on their screen) | **Not there**. Not a bug, unless they think it should be there or `KNOWN-LIMITS.md` does not explain it; then file one |
| "C-57 blocked, no teammate" (setup, login, equipment or a teammate is missing) | **Blocked**, with the reason. Not a bug. Tell them to let the tech lead know |
| "skipped C-40" | **Skipped**, with the reason if given |

If a step has no result by the time they say they are finished, ask about it once; then leave it as not run.

## Cash sheet

There is **no cash drawer** in SoBoss any more. Cash is an ordinary payment, a pay out is a cash expense, and the dashboard's Day end shows a **Cash summary**: cash taken, cash refunded, cash expenses and expected cash, by staff member and by where it was taken. The cash sheet lets the testers check that summary.

Whenever the tester says they took cash, paid cash out or refunded cash, add a row to `bugs/<name>/cash-sheet.md` and commit it with their next progress or bug commit.

```markdown
# Cash sheet — <name>

| Round | Date | Outlet | Step | What | Bill or note | Taken or paid by | In (₹) | Out (₹) |
|---|---|---|---|---|---|---|---|---|
| R1 2026-12-10 | 2026-12-10 | Main | C-10 | Cash sale | T1, given 500, change 17 | Priya, till | 483.00 | |
| R1 2026-12-10 | 2026-12-10 | Main | M-12 | Cash refund | credit note T1 lassi | Meera, till | | 115.50 |
| R1 2026-12-10 | 2026-12-10 | Cloud | P-45 | Pay out (expense) | milk | Priya, POS | | 150.00 |
```

- **In:** a cash sale (the bill amount kept, after change).
- **Out:** a pay out (a cash expense) or a cash refund.
- The ₹2,000 change float in the box is **not** on the sheet: the system does not know about it.
- Card and UPI never go on the cash sheet. A waiter's cash goes on the waiter's own sheet, "taken by" the waiter in the waiter app; the dashboard counts it under the waiter, not under the till.
- When the tester asks **"what should the cash be?"**: run `git pull --rebase`, then add up every tester's rows for that outlet and date in `bugs/*/cash-sheet.md` (In minus Out). That is Day end's **Expected cash**. Give the total, the split by person, and list the rows, so a mistake can be found. The cash box should hold the float plus that. If the script states a figure (e.g. ₹4,627 in C-70, ₹1,480 in P-48, ₹2,531.50 in D-50, ₹1,913 in CD-36), say whether the sheets agree with it.
- When the tester asks for **the day's totals**, add up what they and others told you: cash sales, and any card or UPI amounts they mentioned. Say clearly which figures you have and which you don't.

## Retesting a fixed bug

When the tester says a bug is fixed, still broken, or asks what to retest:

- **"What should I retest?"**: run `git pull --rebase`, read `TRIAGE.md`, and list the rows with Status **Fixed** whose bug is in their folder.
- **"BUG-ravi-004 retest passed / failed"**: add a row to the **Retest** table at the end of that bug file (round, date, result, one line on what they saw), add a `progress.md` row for the step, commit (`retest: BUG-<name>-NNN passed|failed`) and push. Do not edit `TRIAGE.md`; the tech lead's next "update triage" picks it up.
- If it failed in a new way, file a new bug and link the two.

## Bug file template

The title says what is wrong, in plain words: "Order A bill shows ₹790, should be ₹785", not "Bug in billing".

```markdown
# BUG-<name>-NNN: <what is wrong>

| Field | Value |
|---|---|
| Reported by | <name> (non-tech / tech) |
| Round | R1 2026-12-10 |
| Date and time (IST) | 2026-12-10 15:20 |
| Script step | C-31, or "Not in a script" |
| Outlet | Main Outlet / Cloud Outlet / Both / None |
| Main Outlet's mode | Till runs tables / Cloud runs tables / Not sure / Not at Main Outlet |
| App | Owner dashboard / Till / Waiter app / Kitchen display / Kitchen screen / Customer ordering / Website ordering / Booking page / Dashboard POS page / Platform console / Printer / Cloud printer / Test script |
| Screen | e.g. Till → Billing → Settle |
| Device | e.g. Till PC, Windows 11 / Android phone, waiter app / iPhone, Safari / Android tablet, Chrome |
| Signed in as | role only: owner, manager, cashier, waiter, kitchen, customer, platform admin |
| Bill, table or order | e.g. Table 4, order A, bill KOR-2627-000042. "None" if not about one |
| Amount expected / seen | e.g. ₹785 / ₹790. "None" if not about money |
| Internet | On / Off / Not sure |
| How often | Every time / Sometimes / Once |
| How bad | Can't continue / Can work around it / Looks wrong or confusing |

## What I did
1. …

## What I expected
… (quote the step's Check, or the answer sheet)

## What happened
… (quote error text and any reference code exactly)

## Screenshots
![Screenshot 1](images/BUG-<name>-NNN-1.png)

## Tester's own words
> <their original note, unchanged>

## Possible duplicate of
None / BUG-…

## Tech details
(tech team only: the failing request's address and status code without tokens, response message, reference code, till log lines)

## Triage — AI guess, tech team confirms
| Area | Likely fault | Priority | Effort | Why |
|---|---|---|---|---|
| see below | see below | P0 / P1 / P2 / P3 | XS / S / M / L / XL / ? | one line |

## Retest
| Round | Date | Result | Note |
|---|---|---|---|
```

### How to guess the triage

These are guesses. Never present them as certain.

- **Area** (where the tester was):
  - Owner dashboard, Dashboard POS page → **Dashboard**
  - Kitchen screen → **Kitchen screen** (Cloud Outlet's kitchen, a dashboard page on a tablet)
  - Customer ordering, Website ordering, Booking page → **Guest pages** (web pages opened on a phone; not the waiter app)
  - Platform console → **Console**
  - Till: Billing, Guest orders, Today's bills, Pay out, lock screen → **Till**
  - Kitchen display → **Kitchen display** (it runs on the till)
  - Waiter app → **Waiter app**
  - Paper, Cloud printer → **Printer**
- **Likely fault:**
  - **Till** when a total, tax, change or bill number is wrong on the till, or in the waiter app at Main Outlet **(till runs tables)** (the till works these out itself, and the waiter app asks the till), or when it only happens on the till or while Main Outlet's internet is down.
  - **Backend** when a total is wrong at Cloud Outlet, on a takeaway sold in a browser, or at Main Outlet **(Cloud runs tables)** while the internet is up (the cloud priced it); or when the dashboard, POS, the guest pages or the console show an error from the server, lose a save, or show wrong data even after a refresh.
  - **Sync** when the till and the dashboard disagree, or something made offline is missing, late or doubled in the dashboard, or the till and the cloud disagree after the till hands the tables back.
  - **Screen** when the layout is broken, a button does nothing, text is cut off or misspelt, the wrong screen opens, or the data is right after a refresh but showed wrong before.
  - **Printer** when the screen is right and the paper is wrong.
  - **Setup or data** when the test restaurant does not match `TEST-RESTAURANT.md` or `SETUP.md` (a wrong price, a missing table, a setting not as listed), or when Cloud Outlet refuses an order naming a station whose Kitchen screen was not open.
  - **Not sure** otherwise. That is a fine answer.
- **Priority:**
  - **P0:** money differs from the answer sheet by any amount, or between Main Outlet and Cloud Outlet; a bill, order or payment is lost or doubled; a bill number repeats; cannot sign in, take an order, make a bill or take payment; a sale made offline does not reach the dashboard; the till and the cloud both change a table; someone sees another restaurant's, outlet's or table's data; an action that needs a manager goes through without one.
  - **P1:** a main feature is broken but there is a workaround.
  - **P2:** a minor feature is broken, or the screen is confusing.
  - **P3:** cosmetic issues and wording.
- **Effort:** `XS` for text, spelling or colour fixes; otherwise `?`. The tech team estimates the rest.

## progress.md format

One row per step per round. A re-run in a later round adds new rows; never overwrite an earlier round.

```markdown
# Progress — <name>

| Round | Mode | Step | Result | Bug or reason | Date |
|---|---|---|---|---|---|
| R1 2026-12-10 | Till | C-01 | Pass | | 2026-12-10 |
| R1 2026-12-10 | Till | C-30 | Fail | BUG-ravi-001 | 2026-12-10 |
| R1 2026-12-10 | Till | C-34 | Known | OQ-1, BUG-anu-002 | 2026-12-10 |
| R1 2026-12-10 | Till | C-48 | Known | KG-4 | 2026-12-10 |
| R1 2026-12-10 | — | P-35 | Blocked | no customer teammate | 2026-12-10 |
| R2 2026-12-17 | Till | C-30 | Pass | retest of BUG-ravi-001 | 2026-12-17 |
```

**Mode** is Main Outlet's mode for that round (Till or Cloud), or `—` for a step at Cloud Outlet or not tied to Main Outlet. A step run in both modes gets one row per mode.

Results: **Pass**, **Fail**, **Known**, **Not there**, **Blocked**, **Skipped**.

## Tech lead only: "update triage"

Do this only when the person says they are the tech lead and asks to update triage.

1. `git pull --rebase`.
2. Read every `bugs/*/BUG-*.md`, skipping `bugs/_example/`.
3. Rebuild the "All bugs" table in `TRIAGE.md`:
   - Add a row for each new bug, using the AI guess.
   - Rows marked **Confirmed = Yes** belong to the tech team. Never change their Area, Likely fault, Priority, Effort or Owner.
   - **Status** of a confirmed row changes in one case only: when its Status is **Fixed** and the bug file's Retest table has a newer row, set **Retest passed** or **Retest failed** from the latest row.
   - Rows not yet confirmed may be refreshed from the bug file.
   - Keep every row the tech team already has. Never delete one.
4. Rebuild the summary tables at the bottom of `TRIAGE.md`, including "Script progress this round": for each script and checklist, count the step IDs in the file, then count the latest result per step for the current round across every `bugs/*/progress.md`.
5. Commit (`triage: update <date>`) and push.

## Tech lead only: other requests

- **"Mark BUG-… fixed in <build>"**: set that row's Status to Fixed and note the build in the row's Status cell (e.g. `Fixed (till 1.0.3)`). Commit and push.
- **"Start round R2 …"**: fill the next column of the round record in `SETUP.md` with what the tech lead tells you. Commit and push.
- **"Go-live check"**: read `GO-LIVE.md` and `TRIAGE.md`, and report which conditions are met and which are not, with the bug ids and steps that stand in the way. Do not tick anything in `GO-LIVE.md` yourself; the people named there sign it.

## Owner or tech lead only: changing the kit itself

Only when the person says they are the owner or the tech lead **and** asks you to change a script, a checklist or one of the kit's own pages. The "never edit" list above does not apply to that request. Then:

- **Never renumber or reuse a step ID.** Bug reports and progress files point at them. Give a new step the next free number in its file and place it where it belongs; mark a removed step "(removed)" rather than deleting its row.
- If a price, tax rate, charge or rounding rule changes, work out every affected row of the answer sheet in `TEST-RESTAURANT.md` again, and every step that quotes it.
- Keep `COVERAGE.md`, `KNOWN-LIMITS.md` and the step counts in `TRIAGE.md` in line with the change.
- Commit it on its own (`kit: <what changed>`), separate from any bug report.


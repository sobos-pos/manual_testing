# How this works (for the manager and tech lead)

## The flow

```
Tech lead sets up both outlets, picks Main Outlet's mode and names the round   (SETUP.md)
        ↓
Testers follow scripts by hand on the real app
        ↓  screenshot + one line
Their own AI checks it against the answer sheet and known limits,
writes bugs/<name>/BUG-<name>-NNN.md, keeps progress and the cash sheet, and pushes
        ↓  every day
Tech lead asks an AI to "update triage" → TRIAGE.md gets new rows
        ↓
Tech team confirms each row: area, likely fault, priority, effort, owner
        ↓
Developer fixes → tech lead marks it "Fixed" → same tester re-checks → "Retest passed"
        ↓
GO-LIVE.md is signed when its conditions are met
```

## Who does what

| | Non-tech team | Tech team |
|---|---|---|
| Tests | Scripts 1 to 9: the owner's dashboard, the till, the waiter app, the kitchen display and Kitchen screen, customer ordering, the manager's work, Cloud Outlet's counter, and a full day at each outlet | `tech/` checklists: the real printers, installing the till, offline and the till taking over, sync, exact money rules, Cloud Outlet's kitchen set-up, security, devices, the platform console |
| The till | Uses its screens as a cashier, manager and cook | Installs it, connects the printers, switches Main Outlet's mode on the server, and tests the hardware |
| Reports | Screenshot and one line to their AI | Same, plus request and log details |
| Triage | — | Confirms every row in `TRIAGE.md` daily |
| Re-check | Re-tests their own fixed bugs | Re-tests tech bugs; checks fixes didn't break nearby things |

The non-tech team never decides where the fault is, or the priority. They only describe what they saw.

## The files

| File | For | What it is |
|---|---|---|
| `README.md` | Testers | Start here |
| `TEST-RESTAURANT.md` | Everyone | The two outlets, the prices, and the right total for every standard order |
| `KNOWN-LIMITS.md` | Everyone | What was removed, what is not in this release, what is intended, known gaps, open questions |
| `WHAT-CHANGED.md` | Manager, tech lead | Product changes since the first version of the kit, and what each changed in the kit |
| `scripts/` | Non-tech testers | Nine scripts |
| `tech/` | Tech team | Twelve checklists |
| `SETUP.md` | Tech lead | Which build and mode, building both outlets, the settings, the round record, the pre-round check |
| `AGENTS.md` | The testers' AI tools | How to write reports, progress and cash sheets |
| `TRIAGE.md` | Tech team | Every bug, its owner and status |
| `COVERAGE.md` | Manager, tech lead | Which script or checklist tests which part of the product |
| `GO-LIVE.md` | Owner, manager, tech lead | The conditions for going live, and the sign-off |

## Rounds

Name each round by its start date, e.g. `R1 2026-12-10`. Testers tell their AI the round name and Main Outlet's mode, so every result is recorded against them.

| Round | What runs | Purpose |
|---|---|---|
| **R1** | Every tester runs their own script (1 to 6 and 8). Tech team runs every checklist. Main Outlet **(till runs tables)**. | Find the bugs. |
| **R2** | Retest every Fixed bug. Re-run any script section that had a P0 or P1. Then the whole team runs scripts 7 and 9. | Prove the fixes, and prove a day adds up at each outlet. |
| **R2-C** (only if Main Outlet may go live with the cloud running its tables, OQ-8) | Scripts 2, 3, 6 and 7 again with Main Outlet **(Cloud runs tables)**, plus `tech/till-and-offline.md` section 3 and `tech/guest-ordering-security.md` section 4. | Prove the till takes over and hands back without losing or doubling anything. |
| **R3** (final) | Scripts 7 and 9 again on the release build, in the mode Main Outlet goes live in, plus `tech/sync-and-reconciliation.md`, `tech/money-and-tax.md`, `tech/printer.md` and `tech/cloud-outlet.md`. | The build that goes live is the build that passed. |

Add rounds if R3 finds a P0 or P1. A new build, or a change of Main Outlet's mode, always means a new round name.

## Before the first round (tech team)

Everything is in `SETUP.md`. In short:

- Choose the build. On `main`, every Cloud Outlet step is blocked (`SETUP.md` section 1).
- Build Main Outlet with the seed and Cloud Outlet by hand; set the listed settings at both.
- One login per tester, each with their own till PIN and access to both outlets. Send links and logins privately.
- Invite each tester's GitHub account with **write** access, so their AI can push.
- Till PC with printers, kitchen display, three tablets for Cloud Outlet's Kitchen screens, two waiter phones, table QR stickers for both outlets, a phone hotspot.
- Decide how testers pay: play money for cash, Razorpay in test mode for UPI.
- **Trial run:** one tester runs one script section for 15 minutes. Fix whatever confused them, then start everyone.

## Daily routine (about 30 minutes)

1. Before testers start: the pre-round check in `SETUP.md` section 7. The answer check at both outlets (order A is ₹785, T1 is ₹483) takes five minutes and saves a day of false reports.
2. After testers finish: open this repo in an AI tool: *"Read AGENTS.md. I'm the tech lead. Update triage."*
3. Go through new rows in `TRIAGE.md`. For each, open the bug and reproduce if unsure. Correct the columns, set **Owner**, and set **Confirmed = Yes**.
4. Merge duplicates: set the copy's Status to `Duplicate of BUG-…`.
5. Look at "Script progress this round": chase steps that are **Blocked** (they are yours to unblock) and steps not run.
6. Push. Developers pick up the P0 rows first, then P1.
7. When a fix is deployed: *"Mark BUG-… fixed in <build>."* The tester's AI then lists it when they ask what to retest.

## Deciding where the fault is

`tech/README.md` has the table. The short version: whoever made the bill priced it. At Main Outlet **(till runs tables)** that is the till, and the waiter app asks the till, so a wrong total there is the **till**. At Cloud Outlet, for a takeaway sold in a browser, and at Main Outlet **(Cloud runs tables)** while the internet is up, it is the **backend**. A wrong or missing record in the dashboard after a till sale is **sync**. A refusal that names a kitchen station is Cloud Outlet's **kitchen set-up** first. Right data shown wrongly is the **screen**. Right screen, wrong paper is the **printer**.

## Definitions

| Priority | Meaning | Fix when |
|---|---|---|
| P0 | Money differs from the answer sheet, or between the till and the cloud; a bill, order or payment lost or doubled; a bill number repeated; can't sign in, order, bill or pay; an offline sale missing from the dashboard; the till and the cloud both changing a table during a change-over; data seen across restaurants, outlets or tables; a manager-only action done without a manager | Before going live |
| P1 | Main feature broken, workaround exists | Before going live |
| P2 | Minor feature broken, or confusing | After going live, unless the owner says otherwise |
| P3 | Cosmetic issues, wording | When convenient |

| Effort | Meaning |
|---|---|
| XS | under 1 hour |
| S | up to half a day |
| M | about 1 day |
| L | 2–3 days |
| XL | needs a design or owner decision first |

| Status | Meaning |
|---|---|
| New | not looked at yet |
| Confirmed | tech team reproduced it |
| In progress | developer working on it |
| Fixed | fix deployed, waiting for re-check |
| Retest passed | tester confirmed the fix |
| Retest failed | still broken, goes back to In progress |
| Not a bug | works as designed (explain in the bug file, and add it to `KNOWN-LIMITS.md` if others will hit it) |
| Known gap | a listed KG in `KNOWN-LIMITS.md`; kept open until it is built |
| Needs owner decision | the product rule itself is in question |
| Duplicate of BUG-… | same as another bug |

Step results in a tester's `progress.md`: Pass, Fail, Known (a listed limit, known gap or open question), Not there, Blocked, Skipped.

## Release rule

`GO-LIVE.md` holds the full conditions and the sign-off. The core of it: no open P0 or P1, every P0 has **Retest passed**, every known gap and open question has an owner's answer, and a full day of service adds up to the rupee at each outlet on the release build.

## Keeping the kit true

- **Version 2 renumbered every step (8 December 2026).** No result had been recorded against version 1 (`bugs/` held only the example), so nothing pointed at the old IDs. From now on the rule in `AGENTS.md` holds: never renumber or reuse a step ID.
- **When the product changes,** update the script step, `KNOWN-LIMITS.md` and `WHAT-CHANGED.md` in the same week. A script that expects old behaviour produces false bugs.
- **When a tester reports "the script is wrong",** it arrives as a bug with App = "Test script". Fix the script, or mark it Not a bug.
- **The answer sheet** in `TEST-RESTAURANT.md` was worked out with the backend's own pricing rules (`backend_api/backend/src/apps/operations/orders/services/pricing.py`): GST rounded half up on each component of each line, the service charge after discounts, round off to the nearest rupee. The till must give the same paise. If a price, a tax rate, the service charge or the packaging charge changes, work every row out again before the next round.
- **An open question that gets decided, or a known gap that gets built,** moves out of `KNOWN-LIMITS.md`, and the steps that mention it are updated.

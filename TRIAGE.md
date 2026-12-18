# Bug triage

Bugs are **GitHub issues** in this repo, opened by testers with the issue forms. The tech team triages them with labels; nothing about a bug's status is kept in this file. This page has the saved searches, the label rules, and each round's step progress (rebuilt from `bugs/*/progress.md` when the tech lead asks an AI to "update progress", see `AGENTS.md`).

Last updated: —
Current round: —
Main Outlet's mode this round: —

## Saved searches

| What | Search |
|---|---|
| New, not triaged | [needs triage](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22needs+triage%22) |
| Open P0 | [P0](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3AP0) |
| Open P1 | [P1](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3AP1) |
| Open P2 and P3 | [P2](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3AP2) · [P3](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3AP3) |
| Fixed, waiting for a retest | [status: fixed](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22status%3A+fixed%22) |
| Retest failed | [status: retest failed](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22status%3A+retest+failed%22) |
| Waiting for the owner | [status: needs owner decision](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22status%3A+needs+owner+decision%22) |
| Known gaps | [known gap](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+label%3A%22known+gap%22) |
| The kit is wrong | [test script](https://github.com/sobos-pos/manual_testing/issues?q=is%3Aissue+is%3Aopen+label%3A%22test+script%22) |
| One round | add the round name to any search, e.g. `"R1 2026-12-22"` |
| One area or outlet | add `label:"area: Till"`, `label:"outlet: Cloud"` and so on |

## Labels

The bug form adds `bug` and `needs triage` by itself; the script form adds `test script` and `needs triage`. The tech team adds the rest. Create them once with the commands in `SETUP.md` section 5.

| Group | Labels | Rule |
|---|---|---|
| Priority | `P0` `P1` `P2` `P3` | Exactly one, once confirmed. Meanings in `HOW-IT-WORKS.md` |
| Area | `area: Till` `area: Kitchen display` `area: Kitchen screen` `area: Waiter app` `area: Dashboard` `area: Guest pages` `area: Console` `area: Printer` | Where the tester was |
| Outlet | `outlet: Main (till runs tables)` `outlet: Main (Cloud runs tables)` `outlet: Cloud` `outlet: both or neither` | From the form |
| Likely fault | `fault: Till` `fault: Backend` `fault: Sync` `fault: Screen` `fault: Printer` `fault: Setup or data` | Set by the tech team; leave off when unsure |
| Effort | `effort: XS` `effort: S` `effort: M` `effort: L` `effort: XL` | Developer's estimate |
| Status | `status: confirmed` `status: in progress` `status: fixed` `status: retest passed` `status: retest failed` `status: needs owner decision` | One at a time; remove `needs triage` when you confirm |
| Other | `known gap` | A KG from `KNOWN-LIMITS.md`; the KG id is in the title |

**Owner** is the issue's assignee. **Round** is in the issue body; use a milestone per round if you want a board.

## Daily triage

1. Open **needs triage**. For each issue: reproduce if unsure, set priority, area, outlet, likely fault and effort, assign an owner, swap `needs triage` for `status: confirmed`.
2. **Duplicate:** comment "Duplicate of #n" and close it as a duplicate. **Not a bug:** explain in a comment, close it as "not planned", and add the case to `KNOWN-LIMITS.md` if others will hit it. **The kit is wrong:** fix the step (`AGENTS.md`, last section) and close the issue with the commit.
3. When a fix is deployed: `status: fixed`, and a comment naming the build (e.g. "Fixed in test, frontend a1b2c3d, till 1.0.4"). The tester retests and comments.
4. Retest comment says passed: `status: retest passed`, then close. Failed: `status: retest failed`, back to the owner.
5. Ask an AI to "update progress" and chase the **Blocked** and not-run steps below.

## Script progress this round

Steps counted from each file (kit version 3, 18 December 2026); results are the latest per step for the current round, across all testers. A step run in both of Main Outlet's modes counts once per mode in the round it was run. A step marked "(removed)" is not counted.

| Script or checklist | Steps | Pass | Fail | Known | Not there | Blocked | Skipped | Not run |
|---|---|---|---|---|---|---|---|---|
| 1 Owner (O) | 79 | 0 | 0 | 0 | 0 | 0 | 0 | 79 |
| 2 Cashier at the till (C) | 75 | 0 | 0 | 0 | 0 | 0 | 0 | 75 |
| 3 Waiter (W) | 77 | 0 | 0 | 0 | 0 | 0 | 0 | 77 |
| 4 Kitchen (K) | 42 | 0 | 0 | 0 | 0 | 0 | 0 | 42 |
| 5 Customer (G) | 53 | 0 | 0 | 0 | 0 | 0 | 0 | 53 |
| 6 Manager (M) | 45 | 0 | 0 | 0 | 0 | 0 | 0 | 45 |
| 7 Full day at Main Outlet (D) | 56 | 0 | 0 | 0 | 0 | 0 | 0 | 56 |
| 8 Counter at Cloud Outlet (P) | 48 | 0 | 0 | 0 | 0 | 0 | 0 | 48 |
| 9 Full day at Cloud Outlet (CD) | 41 | 0 | 0 | 0 | 0 | 0 | 0 | 41 |
| 10 Menu (MN) | 45 | 0 | 0 | 0 | 0 | 0 | 0 | 45 |
| 11 Stock and purchasing (IN) | 48 | 0 | 0 | 0 | 0 | 0 | 0 | 48 |
| 12 Staff and payroll (SF) | 35 | 0 | 0 | 0 | 0 | 0 | 0 | 35 |
| 13 Bookings and guests (BG) | 48 | 0 | 0 | 0 | 0 | 0 | 0 | 48 |
| 14 Reports and setup (RA) | 47 | 0 | 0 | 0 | 0 | 0 | 0 | 47 |
| 15 Settings (S) | 46 | 0 | 0 | 0 | 0 | 0 | 0 | 46 |
| Printer (PR) | 40 | 0 | 0 | 0 | 0 | 0 | 0 | 40 |
| Till, offline and takeover (TL, OF, XO, AL, TM, CL) | 62 | 0 | 0 | 0 | 0 | 0 | 0 | 62 |
| Sync and reconciliation (SY) | 28 | 0 | 0 | 0 | 0 | 0 | 0 | 28 |
| Money and tax (MT) | 63 | 0 | 0 | 0 | 0 | 0 | 0 | 63 |
| Kitchen display (KD) | 21 | 0 | 0 | 0 | 0 | 0 | 0 | 21 |
| Cloud Outlet (CO) | 34 | 0 | 0 | 0 | 0 | 0 | 0 | 34 |
| Guest ordering and security (GS) | 47 | 0 | 0 | 0 | 0 | 0 | 0 | 47 |
| Payments and messages (PM) | 28 | 0 | 0 | 0 | 0 | 0 | 0 | 28 |
| Roles and security (RS) | 49 | 0 | 0 | 0 | 0 | 0 | 0 | 49 |
| Edge cases (EC) | 33 | 0 | 0 | 0 | 0 | 0 | 0 | 33 |
| Devices and browsers (DB) | 29 | 0 | 0 | 0 | 0 | 0 | 0 | 29 |
| Platform console (PC) | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 24 |

## Failed steps this round

| Step | Issues | Tester |
|---|---|---|

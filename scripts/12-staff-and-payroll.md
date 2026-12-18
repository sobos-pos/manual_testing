# Script 12: Staff and payroll

**You are:** Rohan (owner) and Meera (manager), running the team. Some steps are done as Priya (cashier), Wasim or Arjun (waiters) or Farhan (kitchen): sign in as that tester's login when a step says so.
**You need:** the dashboard on a laptop with the owner and manager logins (sent privately), a phone with the waiter app, the test phone numbers and email addresses the tech lead gave you for new staff, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** one person to accept invites on their phone (SF-01 to SF-04). The test server sends no SMS, so an invite to a phone number never arrives: ask the tech lead whether invites by email work, and if not, record SF-01 to SF-05 as **Blocked** (`KNOWN-LIMITS.md`). The waiters' shifts in section 3 can be on the testers' own phones.
**Time:** about 4 hours. Run it after script 1 (section 5).

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "SF-xx not there". If you can't do a step, say "SF-xx blocked". If a page shows a lock with a reason, say "SF-xx known: locked".

**Rule:** new people and roles have names starting with `TEST`. Never change the six standard staff's roles.

## 1. Inviting and placing staff

| Step | Do this | Check |
|---|---|---|
| SF-01 | As Meera, invite `TEST Sunil` by phone as a waiter at Main Outlet, and `TEST Neha` by email. | Each gets the invite and can accept it with a code. |
| SF-02 | Resend `TEST Neha`'s invite before she accepts. Try the old link, then the new one. | The old link no longer works; the new one does. |
| SF-03 | Paste a list of four invites at once, one of them with a wrong phone number. | Each row is reported on its own: three sent, one refused with the reason. |
| SF-04 | Invite `TEST Ravi` to both outlets: cashier at Main Outlet, waiter at Cloud Outlet. He accepts. | After accepting, he sees each outlet with the right role. |
| SF-05 | Ask the tech lead to age an unused invite past 7 days, then try to accept it. | Refused as expired, with a clear message. |
| SF-06 | Move `TEST Sunil` from Main Outlet to Cloud Outlet. | He loses Main Outlet and gets Cloud Outlet. His history stays. |
| SF-07 | Set who `TEST Sunil` reports to (Meera). | His later leave requests go to Meera (SF-19). |
| SF-08 | Deactivate `TEST Sunil` while he is signed in to the waiter app. Then reactivate him. | He is refused at his next action. Reactivated, he gets back in with the same role. |
| SF-09 | At the till, enter a wrong PIN five times as `TEST Ravi`. Then Meera clears the lock-out with her PIN. | He is locked out after five. Meera's PIN clears it on the spot. |

## 2. What each role can do

Sign in as each person in turn and try these. A refusal must be a clear message, not an error page.

| Step | Do this | Check |
|---|---|---|
| SF-10 | As Priya (cashier): take an order with cash and the UPI QR. Then try to change a menu price, open Staff and open Payroll. | The order works. The other three are refused. |
| SF-11 | As Wasim (waiter): take an order, accept a guest round at his own table, mark a dish sold out. Then try a discount, a void and a card payment. | The first three work. The last three are refused. |
| SF-12 | As Farhan (kitchen): mark a ticket ready, mark a dish sold out, receive a delivery. Then try to take a payment and open the sales reports. | The first three work. The last two are refused. |
| SF-13 | As Rohan, open Payroll, bank details and the plan. Then as Meera. | Rohan can open all three. Meera can't. |
| SF-14 | As Meera, try to approve a stock count or a large purchase order (script 11). | Refused: only the owner can. |
| SF-15 | Create a role `TEST Outlet Manager` with only some rights, and give it to `TEST Ravi`. As him, try what it allows and something it doesn't; then try to give another role a right he doesn't hold, and to invite someone as Owner. | He can do exactly what the role allows. Giving away a right he doesn't hold is refused ("you cannot give what you do not have"), and so is inviting an Owner. |
| SF-16 | Change `TEST Outlet Manager`'s rights while `TEST Ravi` is signed in. | The dashboard applies it at his next action; the till and the waiter app within a few minutes. |

## 3. Attendance, rosters and leave

| Step | Do this | Check |
|---|---|---|
| SF-17 | As Wasim, clock in, then try to clock in again. Clock out. | Both punches are saved with the times; hours show in "My shifts". The second clock-in is refused. |
| SF-18 | As Meera, roster Wasim on two back-to-back shifts (one ends as the next starts). Then add shifts until his week passes the weekly hours limit. | Back-to-back shifts are allowed and show in his "My shifts". The one past the limit is refused. (An overlapping shift is checked in O-38.) |
| SF-19 | As `TEST Sunil`, apply for leave. As Meera, approve it. Then try to roster him on that day, and he applies for the same day again. | The request goes to Meera; approved, it shows on the roster. Rostering him that day and applying again are both refused. |
| SF-20 | As Meera, apply for your own leave and try to approve it. | Refused. |
| SF-21 | Apply for leave as someone with no reports-to person. | It goes to the outlet's manager. With neither, a clear message says there is no one to approve it. |
| SF-22 | As Meera, correct a wrong punch of Wasim's, with a reason. | The corrected time is used for hours, and the original stays on record. |
| SF-23 | If the outlet limits where staff can clock in, try clocking in from outside that area. | Refused with a message. If there is no such limit, say "SF-23 not there". |

## 4. Payroll

Payroll is the owner's: do this section as Rohan unless a step says otherwise.

| Step | Do this | Check |
|---|---|---|
| SF-24 | Give `TEST Sunil` a monthly pay rate and `TEST Ravi` an hourly rate, each starting this month. Change `TEST Ravi`'s rate from next month. | Saved. This month uses the old rate; next month the new one. |
| SF-25 | Run payroll for this month as a draft. | Each person shows hours, overtime and gross. Hours match attendance, including the correction in SF-22. |
| SF-26 | Read the PF, ESI and professional tax lines. | They are marked "indicative", and so is the export. |
| SF-27 | Correct a punch and recalculate the draft. | The figures update. |
| SF-28 | Review and finalise the run. Then try to edit, recalculate or delete it. | It is locked: each is refused. A change needs a new run, and the old one stays as it was. |
| SF-29 | Export the finalised run. Try to export a draft. | The file has the same totals. Exporting a draft is refused. |
| SF-30 | As Meera, try to run, finalise or export payroll. | Refused: owner only. |

## 5. Staff performance

| Step | Do this | Check |
|---|---|---|
| SF-31 | After a day when Wasim served orders A, B and C and Arjun served G (script 7), open the staff performance list for that day. | Each waiter shows the right number and value of orders. |
| SF-32 | Move a table from Wasim to Arjun during service; Arjun sends another round. | Earlier orders stay with Wasim; later ones go to Arjun. |
| SF-33 | Choose a date range with no orders. | An empty list with a clear message, not an error. |
| SF-34 | As Priya and as Wasim, try to open it. | Refused: managers and owners only. |
| SF-35 | Compare Main Outlet and Cloud Outlet. | Each shows only its own staff and sales. |

**Not in this release:** shift swaps between staff and the shared tip pool (both locked). If you meet them, say "known: locked".

**Signing in and role security** are covered by the tech team (`tech/roles-and-security.md`).

**Done?** Tell your AI: "Finished staff script." Mention any steps you skipped or that were blocked.

# Till and offline checklist

**Setup:** the till PC, two waiter phones on the same network, and a way to cut the internet without cutting the local network (e.g. unplug the router's internet cable). For OF-12 and OF-13 you also need to be able to change things in the dashboard from a phone on mobile data while the outlet is offline. For section 3 you need the Cloud-first build with Main Outlet switched over (`../SETUP.md` section 1).

Record which way Main Outlet runs (till runs tables, or Cloud runs tables) with every result. Section 2 is for **(till runs tables)**; section 3 is for **(Cloud runs tables)**; the rest apply to both.

## 1. Installing and signing in

| ID | Check | Pass when |
|---|---|---|
| TL-01 | Install the till app on a fresh PC | It installs and starts. The setup wizard asks a manager to sign in (with their authenticator code where one is set) and to choose the outlet. Cloud Outlet is not offered, or is refused: it has no till. |
| TL-02 | Finish the wizard: this till takes payments, bills print on the receipt printer | The till is paired to Main Outlet as the Front Counter. It appears in Dashboard → Node & Devices as online within a minute. |
| TL-03 | Run the wizard on a second PC and choose to replace the first till while the first is still running | Refused, with the message that the till is still running: shut it down, wait until it shows offline, then replace it. |
| TL-04 | Shut the first till down, wait until the dashboard shows it offline, then replace it | The new PC takes over the same till. Its name and history stay the same. The old PC can no longer sell. |
| TL-05 | Unlock with a correct PIN, then a wrong PIN five times | The correct PIN opens the till as that person. After five wrong PINs that person is locked out with a countdown. Another person's PIN still works. |
| TL-06 | Leave the till untouched for 5 minutes | It locks. Change "Lock the till after" to 60 seconds in the dashboard: the till follows within a few minutes. Change it back. |
| TL-07 | Unlock as a cashier, then as a manager, and open the back office | Each sees only what their role allows. The back office opens signed in as that person, with Main Outlet only. Locking the till signs the back office out. |
| TL-08 | Open This device as a cashier, then as a manager | The cashier cannot change device settings. A reset or un-pair asks for a manager's PIN and a clear confirmation. |
| TL-09 | Kill the till app during a settle, then start it again | The bill is either fully paid or not paid. Never half: no payment without a bill, no bill number used twice. |
| TL-10 | Restart the PC | The till starts by itself and returns to the lock screen. Open tables and unpaid bills are still there. |
| TL-11 | Waiter phones find the till | "Find till" finds it within a few seconds with no address typed. After the till's IP address changes, the phones reconnect by themselves or after one tap. |
| TL-12 | Look for an X report or a Z report on the till | None is there (removed 5 Dec). Pay out records an expense paid in cash. |
| TL-13 | Run the till setup wizard and choose a **Cloud only** outlet (Cloud Outlet) | The wizard says the outlet runs on Cloud only and can't have a till. Nothing is paired. |

## 2. Internet down (till runs tables)

| ID | Check | Pass when |
|---|---|---|
| OF-01 | Cut the internet. Take table orders from the waiter app and the till | Ordering, kitchen tickets, the kitchen display and billing keep working on the local network, as fast as before. |
| OF-02 | Open the payment screen while offline | Cash, Card and UPI marked by hand are offered. The online UPI QR is greyed out with "Needs internet". Trying an online method by any other route is refused with the same reason. |
| OF-03 | Settle order A in cash as the cashier, and order B by card as the manager with a slip number, while offline | Both settle, with bill numbers that continue from the last online bill. The card is in the manager's name. (A cashier recording card here is KG-5.) |
| OF-04 | Look at the till's lock screen and top bar while offline | It says the till is offline and that sales stay on this till until it reconnects. A back-office page says it needs the internet and that selling still works. |
| OF-05 | A guest tries to order from their phone while the outlet is offline | A clear message within about 5 seconds: ordering is unavailable, the waiter will take the order. No order appears later. |
| OF-06 | A waiter who is already signed in keeps working. A waiter who signs in fresh during the outage | The signed-in waiter works normally. The fresh sign-in is refused with a message that signing in needs the internet. |
| OF-07 | Clock a waiter in and out during the outage | Both punches are taken. After reconnect they are in the dashboard with the right times. |
| OF-08 | Restart the till while offline | It comes back with all open tables, unpaid bills and every unsent sale. |
| OF-09 | Bring the internet back | The till says it is online and that all sales are sent, within a few minutes. See `sync-and-reconciliation.md` for the comparison. |
| OF-10 | Stay offline for 1 hour or more, selling at least 30 bills, then reconnect | The full backlog arrives. No bill number repeats. Nothing is missing or doubled. |
| OF-11 | In the till's manager area, revoke a staff member's access while offline | Their PIN is refused at once and their waiter app stops at its next action. After reconnect, the dashboard shows the person removed from the outlet, and the audit trail records who did it and why. |
| OF-12 | Remove a staff member in the dashboard while the outlet is offline, then reconnect | Their PIN and waiter app stop working on the till within a few minutes of reconnecting. |
| OF-13 | Change a `TEST` dish's price in the dashboard while the outlet is offline | The till keeps the old price until it reconnects, then takes the new one. Bills already made keep the price they were made at. |
| OF-14 | Mark a dish sold out on the till while offline | It is sold out on the till and the waiter app at once. After reconnect it is sold out in the dashboard and on the guest menu too. |
| OF-15 | Record a ₹150 pay out and a credit note refunded in cash while offline. Then, still offline, open Day end in the dashboard from a phone on mobile data | Both are taken on the till. Day end says the day can't close while the till has sales still to send. After reconnect both appear in the dashboard once (Expenses, Credit notes) and the Cash summary includes them. |
| OF-16 | Offline bill numbers when the till has used up its block of numbers (only if you can force it, e.g. by a small block size on a test build) | The till never refuses to bill. It carries on with numbers in the fallback form (outlet code, year, till code, four digits, e.g. `KOR-2627-T1-0001`), 16 characters or fewer, never repeating. |
| OF-17 | Switch the till off with the internet up, then use POS in a browser and the waiter app | Table actions say the till can't be reached; nothing is written. A browser takeaway says "Kitchen printer offline — use the waiter app" or is refused, naming the station. Till-off mode (view-only tables, a counter order labelled with the table) is not built: record what you see. |

## 3. Internet down (Cloud runs tables)

Main Outlet must have been switched over on the server first (`../SETUP.md` section 1: PostgreSQL 17, a fresh outlet, QR verification `waiter_qr`, guest self-pay off). Note wall-clock times for every step, and keep the till log and screenshots.

| ID | Check | Pass when |
|---|---|---|
| XO-01 | Before any cut: Dashboard → Node & Devices (or the execution status the tech lead reads) | The cloud runs the tables, with no handback blockers. The till is online and holds a standby lease. |
| XO-02 | Phone 1 opens table 7, pairs a guest with the waiter QR, sends a round of 2 dishes. Time it with a stopwatch from tap to paper | The kitchen ticket prints or shows on the kitchen display. The till's floor shows the table. Write down the commit-to-paper time. |
| XO-03 | Pull the router's internet cable (LAN and Wi-Fi stay up). Watch the till's status | The till takes over **never sooner than 30 seconds after its last answered grant offer**: roughly 25 to 40 seconds after the cut. Anything under 25 seconds is a **fail**. The phones switch to the till without anyone touching them. |
| XO-04 | During the change-over, try a table change on the phone and on the till | Refused with "This outlet is switching between Cloud and the till…", not a generic error, and nothing is written. It works once the till has taken over. |
| XO-05 | From a phone on mobile data (not the shop Wi-Fi), try a table change through the cloud during the outage | Refused: the cloud does not write while the till holds the outlet. |
| XO-06 | Phone 2 adds a round to table 7 | Sent to the till; the ticket prints once; round 1 is not repeated. |
| XO-07 | Settle table 7 in cash during the outage | The waiter app asks for a review of the rounds carried over from the cloud, with a reason, before the bill (on the till's own POS there is no review screen: KG-6). The bill settles. Cash is counted once. |
| XO-08 | Reconnect the internet | The till reports its term to the cloud. The dashboard shows the till holding the outlet, read-only, with any handback blockers in plain words. |
| XO-09 | Wait for the handback | Only after **at least 60 seconds of steady internet** and once the till has sent everything. The cloud runs the tables again with no blockers; the phones are back on the cloud's screens by themselves. |
| XO-10 | A handback blocker (e.g. a money conflict): read its text | It says what to do (for money conflicts: Dashboard → Till → Conflicts). It clears only by doing that, never by editing the server. |
| XO-11 | After handback: the day's bills, payments, stock and Day end's "Close the day" | Table 7's invoice and cash payment appear **once**; totals exact to the paisa. Late rounds from the outage, if any, are listed as blockers until sorted out. |
| XO-12 | Lost answer: phone 1 sends a round and goes into airplane mode before the reply. Bring it back online | The app shows the round as unresolved and checks it. It never re-sends to the other side. One order. |
| XO-13 | Phone-only internet failure: block phone 1's internet at the router while the till still has internet | Phone 1 sends through the till on the local network; the round reaches the cloud once. |
| XO-14 | During a second cut, revoke the guest phone's pairing on the till. Restore the internet; after handback the guest tries to order | Refused after handback: the revocation survived. **If the guest can still order, it is a release blocker for this mode.** |
| XO-15 | A guest paired before the cut orders after the handback, without pairing again | It works. During the outage the guest was told ordering is not available. |
| XO-16 | Complete LAN loss: switch the Wi-Fi access point off (phone mobile data off) | The phone says neither the cloud nor the till can be reached, keeps unsent work as a draft and promises nothing. No order appears anywhere. |
| XO-17 | A ticket that reaches the till more than 15 minutes after the cloud sent it (only if you can cause it, e.g. till off while the cloud still counted it reachable) | It is not printed and not on the board. The kitchen display lists it under "reached this till late"; **Print now** or **Already handled**, each with a reason, by someone allowed to reprint. A void from the POS removes it. |
| XO-18 | Main Outlet (Cloud runs tables): the till switched off, internet up | Within about 20 seconds new orders are refused with "ordering unavailable" (`kitchen_delivery_uncertain`, or the tables have moved), never taken and lost. Opening a Kitchen screen in the dashboard does **not** let them through any more: since 15 December 2026 the cloud asks the till at a Local + Cloud outlet, and only a Cloud only outlet ignores the kitchen. |
| XO-19 | A manager-only action (discount above ₹500, void) while the cloud runs the tables | No PIN pop-up. "While Cloud runs this outlet's tables, a manager signs in and does it" (KG-3). |
| XO-20 | Merge bills, Add guest, % discount, walk-out, remove one dish from a sent round; then move, join and move items | The first five are refused or not offered (KG-2, KG-3, KG-4): record the message for each. Move, join and move items work (since 15 December 2026). |

## 4. Alerts on the till

| ID | Check | Pass when |
|---|---|---|
| AL-01 | Printer off for over a minute | A banner on the till screen names the problem. It clears by itself when fixed. |
| AL-02 | A kitchen ticket waiting more than 2 minutes to be sent | A banner says a kitchen ticket was not sent. |
| AL-03 | Internet off for over 30 seconds | The till shows it is offline. Dashboard → Node & Devices → Alerts shows the till as offline once another device can see it. |
| AL-04 | Each alert while the internet is down | The banners still work. They do not depend on the cloud. |
| AL-05 | The same problem lasting 10 minutes | One banner, not a new one every few seconds. |
| AL-06 | Printer off at Main Outlet (Local + Cloud) during opening hours, for longer than the outlet's "Wait before alerting" setting | The till reports the printer's state with its heartbeat. Managers get one alert after the wait, not before. Outside opening hours, and at a Cloud only outlet, no alert. A till itself still counts as offline after 90 seconds. |

## 5. Time and dates

| ID | Check | Pass when |
|---|---|---|
| TM-01 | Sell just before and just after midnight | Both sales belong to the same business day: the day changes at 5 am, not at midnight. |
| TM-02 | Sell just before and just after 5 am (or set "Business day starts at" to the next hour for the test, then set it back) | Each sale lands on the right business day in Day end and in the reports. |
| TM-03 | Set the till PC's clock 10 minutes wrong | Bills still carry a sensible time, or the till warns. Timers on the kitchen display do not go negative. |
| TM-04 | A table still dining when the manager tries to close the day | The day cannot close until the table is paid or voided. There is no carry forward (OQ-6). Two Z reports in a row add up with no gap and no double count. |
| TM-05 | Every time shown on the till, waiter app, dashboard, Kitchen screen and paper | Indian time, in one format. Never UTC. |

## 6. Two tills

**Not part of this release.** Every pilot outlet has one till. Run these only if a second till is installed, and record results as information, not as release blockers.

| ID | Check | Pass when |
|---|---|---|
| CL-01 | Two tills at one outlet | Both see the same tables and orders. Each has its own counter. |
| CL-02 | Both tills bill different tables at the same time | Bill numbers never clash. |
| CL-03 | The main till is switched off during service; the tech team promotes the backup by hand | Note what happens. Automatic takeover by a second till is not in this release. |

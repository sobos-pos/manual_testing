# Setup (tech lead)

The scripts only work on the standard test restaurant in `TEST-RESTAURANT.md`: its totals are written into every money step. This page is how you make the environment match it, and what to check before each round.

Never put a link, login, PIN, key or token in this repo. Send them to each tester privately.

## 1. Which build, and which mode

Test on the **test server**. It is built from the `test` branch of both product repositories and redeploys by itself when that branch moves, so write the exact commits in the round record (section 2) at the start of every round. As of 18 December 2026:

| Build | What it has |
|---|---|
| `test` (backend `f12cfdd`, frontend `a0f371ba`, 17 Dec) | Everything the kit tests: both outlets; Cloud runs tables (merged 9 Dec, switched per outlet by a shell step); the stored outlet mode (12 Dec); no cash drawer (13 Dec); POS design A and one Settle dialog (9 and 17 Dec); feature switches (15 Dec); AI credits; browser bill print and PDF share |

`dev` is ahead of `test` and changes daily: never test on it. `prod` is the live server: never test on it either.

**Sign-in codes.** The test server has no SMS, so it shows every one-time code under the code box ("Test code: …"). The server's settings were corrected for this on 18 December. It needs `SOBOS_OTP_SERVER_FALLBACK` on and the SMS, WhatsApp and code-email values left empty: any value there, even a placeholder, hides the code. After changing them, recreate the containers; a restart doesn't read them again. The waiter app must be a build from 12 December 2026 or later, or it can't show the code. Keep the test server's address private and never put real customers' details on it.

**Outlet mode.** Every outlet stores its mode: **Local + Cloud** (a till may be paired) or **Cloud only** (it never has a till). It is chosen when the outlet is made, and only the platform operator can change it, in the console, with a reason. The test server may still show the old labels in places.

**Feature switches.** The test server locks features that are not finished: they show with a lock and a reason, never hidden. Check the console's Features page for the test organisation before each round: the kit expects the defaults (`KNOWN-LIMITS.md`, "Not in this release"). Switch a feature on only when a step says so (AI credits in `tech/platform-console.md`, guest payment in `tech/guest-ordering-security.md` section 6), and switch it back off after.

**Main Outlet's mode.** Each round runs Main Outlet one way:

- **(till runs tables):** the default. Nothing to do.
- **(Cloud runs tables):** only on a server you control, such as the test server. Follow `backend_api/implementation_docs/runbooks/cloud-first-first-device-drill.md` sections 1 to 4: PostgreSQL 17 or later; QR verification `waiter_qr`; guests paying from their phones off. **The runbook switches only a fresh till outlet that has never traded**, so for these rounds build a fresh till outlet exactly like Main Outlet (section 3), pair the till to it, switch it, and use it as "Main Outlet" for the round. Never switch an outlet while the till holds it.

## 2. Round record

Fill this in at the start of every round and keep it with the results. It holds no secrets.

| | Round 1 | Round 2 | Round 3 |
|---|---|---|---|
| Round name (e.g. `R1 2026-12-10`) | | | |
| Backend branch and commit | | | |
| Dashboard, POS and guest app branch and commit | | | |
| Till app version | | | |
| Waiter app version | | | |
| Main Outlet's mode (till runs tables / Cloud runs tables) | | | |
| Cloud Outlet built and checked (yes / blocked) | | | |
| PostgreSQL version (Cloud runs tables only) | | | |
| Internet at the test site (provider, speed); backup hotspot | | | |
| Till PC, printer models, connection type | | | |
| Kitchen screen tablets | | | |
| Phones used for the waiter app | | | |
| Answer check passed at both outlets (section 7) | | | |

## 3. Build the test restaurant

Use a dedicated test organisation, never a live one.

**Main Outlet.** The demo seed builds exactly the restaurant in `TEST-RESTAURANT.md`: 33 dishes, three kitchen stations, Main Hall and Rooftop (with the Rooftop price list), the Front Counter and six staff. From `backend_api/backend`:

```bash
python manage.py seed_demo
```

It prints demo logins and till PINs. Keep that output private. Pair the till to Main Outlet.

**Cloud Outlet.** There is no seed for it yet. Build it by hand in the same organisation:

1. Add an outlet named `Cloud Outlet` with its own 3-character invoice code, as **Cloud only**: in the console's onboarding, or in Business & Branches (outlets added there start Cloud only). Check the console shows it as Cloud only and Main Outlet as Local + Cloud.
2. The same menu, prices, extras and Rooftop price list as Main Outlet. Check every price against `TEST-RESTAURANT.md`.
3. Tables & Floor: Main Hall (tables 1 to 8) and Rooftop (R1 to R4), with the same seats.
4. Node & Devices → Kitchen stations: Main Kitchen, Tandoor, Beverage Bar, with the same dishes going to each. There is no cloud printer at a Cloud only outlet.
5. Give every tester's login access to Cloud Outlet as well.
6. A till can't be paired to it: registering one is refused (`outlet_cloud_only`). Don't change its mode.

If you build anything by hand, match every name and price exactly. One wrong price makes every tester report a wrong total.

For the owner's pages to have history (bills, reports, stock, bookings, rosters), also run:

```bash
python manage.py seed_dashboard --days 14 --bills-per-day 18
```

```bash
python manage.py seed_dashboard_extras
```

```bash
python manage.py seed_dashboard_more
```

## 4. Server and settings the scripts rely on

**Server:** Razorpay must be bound in **test mode**: Cloud Outlet has no other way to take UPI.

Set these in Dashboard → Settings (search for the name), **at both outlets**. Everything not listed stays at its default.

| Setting, as the dashboard names it | Set to | Default | Why |
|---|---|---|---|
| Service charge | 10 | 0 | Table bills carry a service charge; the waiver is tested |
| Service charge applies to | Dine-in | Dine-in | Takeaway bills must have none |
| Charge GST on the service charge | On | Off | The charge and its GST must leave together when waived |
| Packaging charge | ₹10 | 0 | Takeaway bills carry a charge |
| Menu prices include GST | Off | Off | Prices are before GST |
| Round off the bill total | On, nearest rupee | On | A visible round-off line |
| Payment buttons | Cash, Card, UPI | Cash, Card, UPI | |
| How guests prove they are seated | Main Outlet **(till runs tables)**: QR code or table PIN. Main Outlet **(Cloud runs tables)** and Cloud Outlet: waiter shows a QR code | Waiter shows a QR code | The PIN lives on the till (OQ-5) |
| Waiter reviews guest orders | On | On | A guest order waits for the waiter |
| Time to accept a guest order | 90 | 90 | "Order waiting" flag |
| Guests pay from their phones | Off | Off | Off for this release (owner decision O-5) |
| Lock the till after | 300 | 300 | Also POS in a browser |
| Discounts above this amount need a manager | ₹500 | ₹500 | |
| Voids above this amount need a manager | ₹500 | ₹500 | |
| Cancelling after the kitchen ticket needs a manager | On | On | |
| Time to void a paid bill | 0 | 0 | A paid bill is corrected by credit note only |
| Take reservations | On | Off | Booking steps |
| Online booking page | On | Off | Booking steps |
| Keep a waitlist | On | Off | Waitlist steps |
| Use up stock when an order is confirmed | On | On | Stock falls after a sale |
| Print a payment QR on the bill | Off | Off | `tech/printer.md` turns it on for its own checks |
| Offers, Loyalty points | Off | Off | Not in this release (`KNOWN-LIMITS.md`) |

**If the pilot outlets charge no service charge,** keep these settings anyway. The takeaway orders prove the no-charge arithmetic, and the table orders prove the charge is right when an outlet turns it on.

## 5. People and logins

- **One login per tester.** Two people on one login hide the bugs that only show with two people.
- Give every tester who uses the till their own **till PIN** (Dashboard → Staff & Access → the person → till PIN). The lock screen has no username: the PIN is the person.
- Roles needed: Owner, Manager, Cashier, Waiter (two), Kitchen. Every tester needs access to both outlets. The kitchen login must have the kitchen display right (for the Kitchen screen). Add `TEST` to the name of any extra staff you create.
- The seeded **Manager** holds the right to mark payments by hand; **Cashier** and **Waiter** do not (decision 14, OQ-4). Don't change the seeded roles.
- The seeded Manager otherwise has the same access as the Owner. `tech/roles-and-security.md` RS-21 creates a narrower outlet-only role to test the difference.
- For `tech/roles-and-security.md` you also need a second organisation and a platform admin login. `tech/edge-cases.md` needs a third, `TEST` outlet it may deactivate.

**GitHub.** Keep this repo private. Settings → General → Features: **Issues** on. Invite each tester's GitHub account with **Write** access (they open issues, and their AI pushes their progress). Developers who fix bugs need at least **Triage** so issues can be assigned to them.

Create the labels once, with the [GitHub CLI](https://cli.github.com/) signed in as someone with admin access (`gh auth login`). The issue forms add `bug`, `test script` and `needs triage` by themselves, but only if those labels exist.

```bash
gh label create "bug" -c d73a4a -R sobos-pos/manual_testing
gh label create "test script" -c c5def5 -R sobos-pos/manual_testing
gh label create "needs triage" -c fbca04 -R sobos-pos/manual_testing
gh label create "P0" -c b60205 -R sobos-pos/manual_testing
gh label create "P1" -c d93f0b -R sobos-pos/manual_testing
gh label create "P2" -c e99695 -R sobos-pos/manual_testing
gh label create "P3" -c f9d0c4 -R sobos-pos/manual_testing
gh label create "area: Till" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Kitchen display" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Kitchen screen" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Waiter app" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Dashboard" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Guest pages" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Console" -c 1d76db -R sobos-pos/manual_testing
gh label create "area: Printer" -c 1d76db -R sobos-pos/manual_testing
gh label create "outlet: Main (till runs tables)" -c 0e8a16 -R sobos-pos/manual_testing
gh label create "outlet: Main (Cloud runs tables)" -c 0e8a16 -R sobos-pos/manual_testing
gh label create "outlet: Cloud" -c 0e8a16 -R sobos-pos/manual_testing
gh label create "outlet: both or neither" -c 0e8a16 -R sobos-pos/manual_testing
gh label create "fault: Till" -c 5319e7 -R sobos-pos/manual_testing
gh label create "fault: Backend" -c 5319e7 -R sobos-pos/manual_testing
gh label create "fault: Sync" -c 5319e7 -R sobos-pos/manual_testing
gh label create "fault: Screen" -c 5319e7 -R sobos-pos/manual_testing
gh label create "fault: Printer" -c 5319e7 -R sobos-pos/manual_testing
gh label create "fault: Setup or data" -c 5319e7 -R sobos-pos/manual_testing
gh label create "effort: XS" -c bfdadc -R sobos-pos/manual_testing
gh label create "effort: S" -c bfdadc -R sobos-pos/manual_testing
gh label create "effort: M" -c bfdadc -R sobos-pos/manual_testing
gh label create "effort: L" -c bfdadc -R sobos-pos/manual_testing
gh label create "effort: XL" -c bfdadc -R sobos-pos/manual_testing
gh label create "status: confirmed" -c 006b75 -R sobos-pos/manual_testing
gh label create "status: in progress" -c 006b75 -R sobos-pos/manual_testing
gh label create "status: fixed" -c 0e8a16 -R sobos-pos/manual_testing
gh label create "status: retest passed" -c 0e8a16 -R sobos-pos/manual_testing
gh label create "status: retest failed" -c b60205 -R sobos-pos/manual_testing
gh label create "status: needs owner decision" -c 000000 -R sobos-pos/manual_testing
gh label create "known gap" -c 7057ff -R sobos-pos/manual_testing
```

If `bug` already exists (GitHub creates it with new repos), that line fails harmlessly.

## 6. Equipment

| Station | What it needs |
|---|---|
| Till (Main Outlet) | A PC with the till app installed and paired to Main Outlet as the Front Counter. Receipt printer, kitchen printer and any cash box kick are yours to connect and test (`tech/printer.md`). Non-tech testers use the till's screens; they do not test the printer. |
| Kitchen (Main Outlet) | The till's kitchen display, on a second screen if you have one. |
| Kitchen (Cloud Outlet) | Three tablets or browser windows, one Kitchen screen per station, **with screen sleep turned off** (a sleeping screen still lets orders through, but the cooks don't see them until it wakes). |
| Counter (Cloud Outlet) | A laptop or tablet with the dashboard link, for POS. |
| Waiters | Two Android phones with the waiter app, on Main Outlet's Wi-Fi, with mobile data for Cloud Outlet. |
| Owner and manager | A laptop each, with the dashboard link. |
| Customers | Their own phones, on mobile data. Printed QR stickers for tables 3, 4, 7 and R2 at **each** outlet. |
| Internet drill | A way to cut the internet without cutting the local network, e.g. unplug the router's internet cable. A phone hotspot for Cloud Outlet's backup. |

Links to send each tester privately: dashboard, platform console (tech only), the public booking page, and the takeaway QR link if an outlet takes guest takeaway orders.

## 7. Before every round

1. Deploy the builds, choose Main Outlet's mode (section 1) and fill in the round record.
2. **Start clean at both outlets:** yesterday's day closed in Day end, no table open, no guest order waiting, no bill unpaid.
3. The till shows "Online · all sales sent to Cloud" on its lock screen. Both waiter phones show Connected. **(Cloud runs tables)** The cloud runs the tables with no handback blockers.
4. Printers print a test slip. The kitchen display opens. At Cloud Outlet, a Kitchen screen is open for each station.
5. **Answer check, at both outlets.** On Main Outlet's till and in Cloud Outlet's POS, ring up **Order A** on table 4 and cut the bill: it must say **₹785**. Ring up takeaway **T1**: it must say **₹483**. If either differs, fix the setup before anyone starts. Void the table bills and cancel the takeaways.
6. Tell testers the round name and Main Outlet's mode. They tell their AI, so every result is recorded against them.

## 8. After every round

1. All tables closed at both outlets, and each outlet's day closed in Day end (Take Z report).
2. Triage every open issue, then ask an AI to "update progress" (`HOW-IT-WORKS.md`).
3. Before the next round, label fixed issues **status: fixed** with the build in a comment, so testers know what to re-check.
4. **(Cloud runs tables)** To stop, wait until the cloud holds the outlet with no open tables, then switch it back as the runbook says.

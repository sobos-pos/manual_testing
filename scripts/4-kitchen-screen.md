# Script 4: Kitchen

**You are:** Farhan, a cook. Orders arrive as tickets, and you mark them ready. At Main Outlet you use the till's **kitchen display**. At Cloud Outlet you use the dashboard's **Kitchen screen**, one per station (section 7).
**You need:** at Main Outlet, the kitchen display (it opens from the till: Kitchen → Open kitchen display; the tech team may put it on a second screen) and your till PIN. At Cloud Outlet, three tablets or browser windows and the kitchen login for the dashboard. And [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a cashier (script 2 or 8) or a waiter (script 3) to send you orders. Agree which orders they send and when.
**Time:** about 1.5 hours, of which 20 minutes is waiting for one ticket to turn late.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "K-xx not there". If you can't do a step, say "K-xx blocked".

Sections 1 to 6 are at **Main Outlet**. Ask the tech lead which way it runs this round: checks marked **(till runs tables)** or **(Cloud runs tables)** apply only in that mode. Either way the till's kitchen display shows the tickets.

## 1. Tickets arrive

| Step | Do this | Check |
|---|---|---|
| K-01 | Open the kitchen display. | It opens and shows it is connected. With no orders, it says so clearly instead of showing a blank screen. |
| K-02 | Ask the cashier to send **order A** from table 4 (1 Butter Chicken, 2 Butter Naan, 1 Jeera Rice). | The ticket appears within about a second of the cashier sending it. **(Cloud runs tables)** Within a few seconds. You do not need to refresh. |
| K-03 | Read the ticket. | It shows table 4, each dish with its quantity, and a timer counting up. It shows no prices. |
| K-04 | Ask the waiter to send a Butter Chicken with spice level "Hot" and the note "less oil". | The spice level and the note are on the ticket, easy to see. |
| K-05 | Ask the cashier to sell a takeaway (**order T1**). | The ticket says Takeaway, with the customer's name or the pickup token, not a table. |
| K-06 | Ask for a dish with an extra (Masala Dosa with Cheese). | The extra is listed under its dish. |

## 2. Stations

| Step | Do this | Check |
|---|---|---|
| K-07 | Look at the station filter. | Main Kitchen, Tandoor and Beverage Bar can be picked. |
| K-08 | Filter to **Tandoor**. | From order A you see only the Butter Naan. Paneer Tikka, Tandoori Chicken and all breads come here. |
| K-09 | Filter to **Beverage Bar**. Ask for 2 Mango Lassi and 1 Masala Chai. | Drinks appear here and not at Main Kitchen. |
| K-10 | Filter to **Main Kitchen**, then back to all stations. | Curries, rice, starters (except tandoor dishes) and desserts are at Main Kitchen. With all stations chosen, nothing is missing. |

## 3. Changes to an order

| Step | Do this | Check |
|---|---|---|
| K-11 | Ask the cashier to add a second round to table 4 (1 Gulab Jamun). | The new dish is marked **NEW**. The first round is not sent again. |
| K-12 | Ask the cashier to send 3 Butter Naan on a new table, then cancel one of them. | **(till runs tables)** The ticket shows the change: **3 → 2**. **(Cloud runs tables)** One dish can't come off a sent round (KG-3): say "K-12 known". |
| K-13 | Ask the cashier to cancel a whole dish that was sent (**(Cloud runs tables)** the whole round). | The dish is struck through on the ticket (or the round is marked cancelled), and the display makes a sound. |
| K-14 | Ask the cashier to add a kitchen note to a sent dish ("no onion"). | The note appears on the ticket. |

## 4. Timers

| Step | Do this | Check |
|---|---|---|
| K-15 | Leave one ticket untouched. Note the time it arrived. Carry on with other steps. | At 15 minutes it is marked **Aging**. |
| K-16 | Keep waiting on that ticket. | At 20 minutes it is marked **Late**, the display plays a sound once, and a "late" count shows at the top. |
| K-17 | Check the timer against a clock. | The minutes on the ticket match the real waiting time. |

## 5. Marking ready

| Step | Do this | Check |
|---|---|---|
| K-18 | Bump (mark ready) the order A ticket. | It shows as bumped and leaves the open tickets. The waiter's phone shows the order as ready to serve within a few seconds. |
| K-19 | Tap Bump twice very quickly on another ticket. | It is bumped once. No error. |
| K-20 | If you bump a ticket by mistake, bring it back, if there is a way, within a minute. | It returns to the open tickets with its timer still running. |
| K-21 | Ask the cashier to send 10 small orders one after another, as in a rush. | All 10 appear, in the order they were sent. None is missing or doubled. The display stays quick. |
| K-22 | Bump tickets on one station while another station's tickets for the same table are still open. | Only that station's ticket is cleared. The other station still sees its part. |

## 6. Things going wrong

| Step | Do this | Check |
|---|---|---|
| K-23 | Close the kitchen display window, then open it again from the till. | Every open ticket is back, with the right timers. |
| K-24 | Ask the tech team to lock the till, or open the display as someone who is not kitchen staff. | The display can be read but shows "Read only", and tickets cannot be bumped. |
| K-25 | Ask the tech team to cut the internet for 5 minutes (the restaurant's Wi-Fi stays on). Have the cashier send two orders. | Tickets keep arriving as normal. **(Cloud runs tables)** An order sent in the first half-minute may be refused with "switching"; after the till takes over, tickets arrive as normal. The kitchen does not depend on the internet. |
| K-26 | If a strip says a ticket **reached this till late and was not printed**, read it. (It happens only **(Cloud runs tables)**, when a ticket reaches the till more than 15 minutes after it was sent. Don't try to cause it.) | Each late ticket shows its table or token, its station and how long ago it was sent. **Print now** and **Already handled** each need a reason. Tell your AI what you chose. |
| K-27 | Look at the whole display from two metres away. | Table numbers, dishes and quantities can be read from where a cook stands. |

## 7. Cloud Outlet: the Kitchen screen

Cloud Outlet has no till. Each station has its own **Kitchen screen** in the dashboard. Cloud Outlet takes **no order** for a station whose screens (and printer) are all closed.

| Step | Do this | Check |
|---|---|---|
| K-28 | Sign in to the dashboard with the kitchen login. Choose **Cloud Outlet**. Open **Kitchen screen**. | "Choose a station", with Main Kitchen, Tandoor and Beverage Bar in the list. No tickets until a station is chosen. |
| K-29 | Ask the tech lead to open Kitchen screen as someone whose role has no kitchen display right. | It says the kitchen screen needs the kitchen display permission. No tickets are shown. |
| K-30 | Choose **Main Kitchen** on screen 1. Open screen 2 for **Tandoor** and screen 3 for **Beverage Bar**. | Each shows "No tickets" and "New tickets for this station appear here". Keep each open: a station with no screen open still takes orders, but its cooks see nothing until a screen is opened. |
| K-31 | Reload screen 1. | It comes back on Main Kitchen without choosing again. |
| K-32 | Ask the cashier (script 8) to send **order A** on table 4. | Within about 5 seconds: Butter Chicken and Jeera Rice on Main Kitchen, 2 Butter Naan on Tandoor. Each card shows a ticket number, the order number and the minutes. No prices. |
| K-33 | Read a card. Ask the cashier to sell takeaway **T1**. | The card should say where the food goes (the table, or Takeaway with a name or token). If it shows only the order number, it is **KG-7**: report it once. |
| K-34 | Ask the waiter to send a dish with a note, and a Masala Dosa with Cheese. | The note shows under its dish. The extra shows with its dish. |
| K-35 | Ask the cashier to send a second round on table 4 (1 Gulab Jamun). | It arrives as a new card, marked as an add-on. Round 1 is not shown again. |
| K-36 | Ask the cashier to cancel the whole second round. | The screen shows the cancellation clearly (a void card, or the card disappears). Tell your AI which. |
| K-37 | Leave one card untouched for 20 minutes. Check its minutes against a clock. | It turns amber, then red once it is late (15 minutes). The minutes match the real waiting time. |
| K-38 | Press **Ready** on a card. Then press Ready twice very quickly on another. | "Marking ready…", then the card leaves the screen. The waiter's app shows the round as ready. The second card is marked ready once, with no error. |
| K-39 | Ask the cashier to send 10 small takeaways one after another. | All 10 appear on the right screens, once each, oldest first. Nothing comes back after a reload. |
| K-40 | Close the **Tandoor** screen. Wait 3 minutes. Ask the cashier to send 2 Butter Naan. | The cashier's order goes through (Cloud Outlet never refuses an order because a screen is closed, 15 December 2026). Nothing appears on your other screens. Open the Tandoor screen again: after it loads, the 2 Butter Naan are on it, once. |
| K-41 | Switch one screen's Wi-Fi off for a minute, then on. | It says clearly that it lost the connection, or stops updating with an error and a Retry. After the Wi-Fi returns it catches up by itself or after Retry. Nothing is lost. |
| K-42 | Look at each screen from two metres away. | Dishes and quantities can be read from where a cook stands. |

**Done?** Tell your AI: "Finished kitchen script." Mention any steps you skipped or that were blocked.

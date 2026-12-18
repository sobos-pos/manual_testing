# Script 13: Bookings and guests

**You are:** Meera, the manager, taking bookings and looking after the guest list. Some steps are done as Priya (cashier), Wasim (waiter), Farhan (kitchen) or Rohan (owner): sign in as that tester's login when a step says so.
**You need:** the dashboard on a laptop, the online booking page link and test phone numbers from the tech lead (sent privately), a phone, and [the test restaurant page](../TEST-RESTAURANT.md).
**Teammates:** a cashier at the till for seating at Main Outlet, and the kitchen for BG-24 to BG-27.
**Time:** about 6 hours, over two days (some bookings are for tomorrow).

**Before you start:** bookings, the online booking page, the waitlist and pre-orders are **off by default** on the test server. The tech lead switches them on for the test organisation (console → Features) and turns on "Take reservations" for both outlets. If Reservations shows a lock, stop and tell the tech lead.

Do each step in order. **Check** says what should happen. If it doesn't, take a screenshot and tell your AI the step number: it checks the problem and gives you the text for a GitHub issue. If an option isn't on your screen, say "BG-xx not there". If you can't do a step, say "BG-xx blocked". If a page shows a lock with a reason, say "BG-xx known: locked".

**Rule:** guests you add have names starting with `TEST`. Use only the test phone numbers.

## 1. Bookings

| Step | Do this | Check |
|---|---|---|
| BG-01 | Settings → Reservations: 30-minute slots, party size 1 to 12. Open Reservations → Availability. | Times are offered in 30-minute steps, only while the outlet is open. |
| BG-02 | As Priya, book a table for 4 tomorrow at 8 pm for `TEST Kavya` with a test phone number. | One booking, Confirmed, with the right date, time, party size, name and phone. |
| BG-03 | Tap Create twice very quickly on another booking. | One booking, not two. |
| BG-04 | Keep booking 8 pm tomorrow until the slot is full, then try one more. | The extra one is refused as full, and Availability shows the slot full. Never more people than the slot allows. |
| BG-05 | Try a party of 0 and of 13. Lower the largest party to 6 and try 8. Put it back to 12. | Each is stopped with a clear message. Nothing is booked. |
| BG-06 | Set "Book at least" to 2 hours. Try a slot 1 hour away, a slot that has already started and a date past "Book up to". Put it back. | Each is refused with a clear message. |
| BG-07 | Move `TEST Kavya`'s booking to 9 pm and to 6 people. Try moving another booking into a full slot. | The 8 pm slot gets its seats back and 9 pm loses them. The move into a full slot is refused. |
| BG-08 | Cancel a booking with a reason. Try to cancel one that is already completed (after BG-11). | The seats come back. A completed booking can't be cancelled. |
| BG-09 | Make a booking for today, 30 minutes from now. At that time, check the party in and pick a free table. Try to check in again, and to pick a table in use. | It shows Seated and the table shows occupied (at Main Outlet, the till opens the table). The repeat check-in and the busy table are refused. |
| BG-10 | Mark a party that didn't come as a no-show. Try marking a seated party as a no-show. | The seats and the table are freed at once. A seated party can't be a no-show. |
| BG-11 | After the seated party has paid (order A, ₹785), mark the booking Completed. Try completing one that was never seated. | Completed, seats released. The never-seated one can't be completed. |

## 2. Waitlist

| Step | Do this | Check |
|---|---|---|
| BG-12 | Turn the waitlist on. With the floor full, add a party of 3 with a name and a test phone number. Add two more parties. | They are at positions 1, 2 and 3 in the order added, each with a wait in minutes. No number is repeated or missing. |
| BG-13 | Leave the page and come back after a few minutes. | Each party still shows the wait it was first quoted. |
| BG-14 | When a table is free, tap Notify on the first party, twice quickly. | It shows "Table ready, notified". The guest gets one message, not two. |
| BG-15 | Seat that party. Then try to seat the next on a table in use. | The first leaves the queue and the table opens for them (at Main Outlet, through the till); the others move up. The busy table is refused and the party stays in the queue. |
| BG-16 | Remove a party that walked away. Switch the filter to show seated and removed parties. | The ones behind move up with no gap. The history lists everyone with the right status. |
| BG-17 | Turn the waitlist off. | No party can be added, and the screen says the waitlist is off. |

## 3. Pre-orders

| Step | Do this | Check |
|---|---|---|
| BG-18 | Turn pre-orders on with "send to the kitchen when seated". Add 1 Butter Chicken and 2 Butter Naan to a booking for later today. | The pre-order shows as held. Nothing appears on any kitchen screen or printer. |
| BG-19 | Check the party in at a table. Check in again. | The pre-order goes to the kitchen once, on that table, at menu prices. Nothing is sent the second time. |
| BG-20 | Change the release to "30 minutes before the slot" on a booking 35 minutes away. Wait. | Nothing is sent at first; at the 30-minute mark the kitchen gets it once. |
| BG-21 | Try to add to a pre-order after its cut-off. | Refused with a clear message. |
| BG-22 | Cancel a booking with a pre-order, and mark another as a no-show. | Both pre-orders are cancelled. The kitchen never gets them. |

## 4. The booking page and the floor

| Step | Do this | Check |
|---|---|---|
| BG-23 | Open the online booking page link. Make a booking for 2 tomorrow as `TEST Online`. | It shows the outlet's name and free times. The booking appears in Reservations. |
| BG-24 | Settings → Reservations: "Cancel unconfirmed bookings after" 1 hour; reminders at 24 hours and 2 hours. Refresh. | Both are still saved. |
| BG-25 | Book table 3 for a time 40 minutes from now. Watch Tables & Floor and the till. | Table 3 shows Reserved from 30 minutes before. |
| BG-26 | Don't arrive. At 14 minutes late, then at 15. | At 14 minutes it is still Reserved; at 15 it is free again. Marking a late party as a no-show before then frees it at once. |
| BG-27 | At Main Outlet, seat a walk-in party at a Reserved table. Then seat the booked party at a different free table. | The booking is flagged "table taken" and you are warned; nothing moves by itself. The booked party checks in at the other table, and the first table is released. |
| BG-28 | Switch the online booking page off and open the link. Switch it back on. | Off: no booking is possible (not found, or a message to call or walk in). On: it works again. |
| BG-29 | Sign in as Wasim, Priya and Farhan and open Reservations. | Wasim and Priya can; Farhan can't. |

## 5. The guest list

| Step | Do this | Check |
|---|---|---|
| BG-30 | Customers → Guests: search by full phone number, by its last digits and by name. | The right guest is found each time. |
| BG-31 | At the till's POS, add a guest `TEST Meena` with a new test phone number to an order. Then add the same number with another name. | The first creates the profile and attaches it. The second returns the same guest, keeps the name and makes no copy. |
| BG-32 | Search for that number as +91 and 10 digits, as 10 digits, and with spaces. Try one with letters, and one too short. | All three formats find the one guest. The bad numbers are refused with a clear message. |
| BG-33 | Edit `TEST Meena`'s name, email and tags as Meera, then as Priya. As Wasim, try to open the guest list. | Meera and Priya can edit. Wasim can't open it. |
| BG-34 | Open `TEST Meena`. | Visits, total spend, last visit and past bookings are shown. |
| BG-35 | Tick marketing consent, untick it, tick it again. Open the consent history. | Each change is listed with the date and where it was made. Nothing earlier is overwritten. |
| BG-36 | Make a second profile of the same guest and merge the two. | One profile is left with the visits and spend of both, and the consent history kept. |
| BG-37 | Export the guest list as CSV. | Every guest is in the file. |
| BG-38 | Look up `TEST Meena` at Cloud Outlet. | The same guest is found. |

## 6. A guest's data: export and erase

These are owner-only and ask for a fresh code. Use only a `TEST` guest who has a paid bill.

| Step | Do this | Check |
|---|---|---|
| BG-39 | As Rohan, open `TEST Meena` and choose Export. Enter a wrong code, then the right one. | The wrong code is refused. The file has the profile, visits and consent history. |
| BG-40 | As Meera, open the same guest. | Export and erase are not offered, and trying is refused. |
| BG-41 | As Rohan, start Erase and cancel at the code. | Nothing is erased. |
| BG-42 | Erase `TEST Meena` and complete the code. | The name becomes "Deleted Customer", the phone and email are gone, and the guest shows as Erased. |
| BG-43 | Open her earlier bill, that day's Day end and the GST report. | The bill, its number and amounts, and the tax figures are unchanged. |
| BG-44 | Look for her in the guest list, in a segment and in the CSV export. Try to edit her, and to erase her again. | Shown as Erased with zero spend. She can't be edited; erasing again is refused. |
| BG-45 | Add a guest with the same phone number again. | A new profile with no old history. |

## 7. Guest segments

| Step | Do this | Check |
|---|---|---|
| BG-46 | Create segments "visited 3 or more times", "spent over ₹5,000" and "not visited in 60 days". | Each member list matches the guests who meet the rule. |
| BG-47 | Give a guest a third visit and refresh the first segment. | They join it. |
| BG-48 | Create a segment nobody fits. | It shows 0 members, without an error. |

**Not in this release:** booking deposits, offers and offer booklets, the guest feedback form and its settings, loyalty points, campaigns and referral rewards (all locked or not built). If you meet them, say "known: locked".

**Done?** Tell your AI: "Finished bookings and guests script." Mention any steps you skipped or that were blocked.

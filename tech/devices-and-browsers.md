# Devices and browsers checklist

Run the main flows on each combination. Record the device model, the operating system and the browser or app version in each bug.

Main flows: sign in → menu → order → bill → pay, using **order A** (₹785) so the figures can be checked.

## The till

| ID | Where | Pass when |
|---|---|---|
| DB-01 | Till PC at 1366×768, at 1920×1080, and on a touch screen | Nothing is cut off. The bill panel, the totals and the Settle button are always visible without scrolling sideways. Buttons are big enough to tap. No action needs a mouse hover. |
| DB-02 | Keyboard only at the till | F3 opens tables, F2 takeaway. `/` jumps to the dish search. Enter adds the first match. F8, F9 and F10 choose a payment method. Ctrl+B folds the side menu. A whole takeaway sale can be made without the mouse. |
| DB-03 | The oldest, slowest PC a pilot outlet will use | The till starts in under a minute, unlocks in under 2 seconds, and adding a dish feels instant. |
| DB-04 | Windows display scaling at 125% and 150% | Still usable. Text is not clipped. |
| DB-05 | The till left running for 12 hours with a full day of sales | No slowdown. No growing memory warning. |

## The kitchen display and the Kitchen screen

| ID | Where | Pass when |
|---|---|---|
| DB-06 | The till's kitchen display on a second monitor or TV, landscape, read from 2 metres | Table, dishes and quantities are readable. Colour is not the only sign that a ticket is late: the word is shown too. |
| DB-07 | A touch screen | Bump is easy to tap and hard to tap by accident. |
| DB-08 | Cloud Outlet's Kitchen screen on an Android tablet (Chrome) and an iPad (Safari), both orientations | Cards are readable from 2 metres and Ready is easy to tap. Colour is not the only sign a ticket is late: the minutes show too. |
| DB-09 | The tablet's screen goes to sleep, or the browser tab is in the background, for 5 minutes | Note what happens. If Cloud Outlet starts refusing orders for that station, the setup must keep the screen awake (`../SETUP.md`). It recovers by itself when woken. |

## The waiter app

| ID | Where | Pass when |
|---|---|---|
| DB-10 | Android 10, a mid-range current phone, and the newest Android | Installs, signs in, finds the till (Main Outlet) or works through the cloud (Cloud Outlet), and stays quick through a full service. |
| DB-11 | A small phone (5 inches) and a large one | Readable. Nothing overlaps. The Send and Settle buttons are never hidden by the keyboard. |
| DB-12 | Battery saver on; app in the background for 10 minutes | Notifications for a guest order, a guest request and food ready still arrive. The app resumes on the right screen. |
| DB-13 | Phone on mobile data instead of the restaurant's Wi-Fi | **(till runs tables)** It says clearly that it cannot reach the till. It does not pretend to work. **(Cloud runs tables)** and Cloud Outlet: it works through the cloud. |
| DB-14 | The phone's local-network permission refused | The app explains what to allow and why. At Cloud Outlet it is not needed. |
| DB-15 | Font size set to largest in Android settings | Still usable. |

## The dashboard and POS in a browser

| ID | Where | Pass when |
|---|---|---|
| DB-16 | Chrome, Edge and Firefox on Windows. Safari on Mac if available | Everything works and looks the same. |
| DB-17 | Laptop 1366×768, desktop 1920×1080, tablet in both orientations, phone | No cut-off content. No sideways scrolling. Tables of data are readable. |
| DB-18 | POS Billing on a phone | Dishes in two columns, the bill as one "View bill" bar at the bottom that opens the bill. A whole takeaway can be sold. |
| DB-19 | Browser zoom at 125% and 150% | Still usable. |
| DB-20 | Keyboard only: Tab, Enter, Escape | Every form and dialog can be completed and closed. Focus is always visible. |

## The guest pages

| ID | Where | Pass when |
|---|---|---|
| DB-21 | Android Chrome on a cheap phone and a new phone; iPhone Safari | Menu, dish page, options pop-up, cart, pairing (camera scan and typed code), one-time code and ordering all work. The keyboard never hides the button you need. Back returns to where you were. |
| DB-22 | A 360 px wide screen and a large phone | Readable. No overlapping parts. |
| DB-23 | Scan the table QR with the phone camera, Google Lens, a UPI app's scanner, and from inside WhatsApp | The menu opens each time. |
| DB-24 | Camera permission refused when scanning the waiter's code | The guest is offered the typed code, or **(till runs tables)** the table PIN. |
| DB-25 | Weak 4G, and public Wi-Fi with a sign-in page | The menu is usable within a few seconds on weak 4G. Clear messages when slow. Never a spinner past about 5 seconds. |
| DB-26 | Ordering inside the restaurant's website, on iPhone Safari and inside Instagram's or WhatsApp's own browser (if a test website was set up) | Pairing and ordering work inside the website. This has not been tried on iPhones or in-app browsers before. |
| DB-27 | The booking page on phone and laptop | Works on both. |

## Everywhere

| ID | Where | Pass when |
|---|---|---|
| DB-28 | Dark mode on the device | Text is readable, or the app stays in light mode cleanly. |
| DB-29 | Amounts, dates and times on every surface | Rupees written the Indian way (₹1,00,000.00). One date and time format. Indian time. |

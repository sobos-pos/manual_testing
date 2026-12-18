# The test restaurant and the answer sheet

Every script uses the same restaurant, the same menu and the same prices. That is what lets you check money to the rupee: the right total for each standard order is written below. If the app shows a different figure, that is a bug.

The tech lead builds this restaurant before testing starts (`SETUP.md`). **Never rename, reprice or delete anything on this page.** When a script asks you to create something, start its name with `TEST`.

## Two outlets, one menu

The restaurant has two outlets. They sell the same dishes at the same prices, so **every figure on this page is right at both**.

| | Main Outlet | Cloud Outlet |
|---|---|---|
| What it is | **Local + Cloud**: a PC at the counter running the till app, with printers and a kitchen display | **Cloud only**: no till. Everything runs on the cloud through a browser |
| The counter | The till ("Front Counter"). Its POS screen opens when you unlock it with your PIN | POS in the dashboard, in a browser on a laptop or tablet |
| The kitchen | The till's kitchen display and the kitchen printers | **Kitchen screen** in the dashboard, one browser or tablet per station. Bills print from the browser |
| The waiter app | Talks to the till over the restaurant's Wi-Fi | Talks to the cloud. No till to find; works on mobile data too |
| Guests' phones | Order through the cloud | Order through the cloud |
| When the restaurant's internet goes down | The till and the waiter app keep selling on the restaurant's Wi-Fi. Guests can't order from their phones | **Nothing can be ordered or paid** on a device that has lost the internet. The screen says so. The owner's backup is a phone hotspot |
| Guests prove they are seated by | The waiter's QR code, or the table PIN (see "Main Outlet's mode" below) | The waiter's QR code only |

### Main Outlet's mode

The tech lead tells you at the start of each round which way Main Outlet runs. Steps that behave differently say so with these two labels:

| Label | What it means |
|---|---|
| **(till runs tables)** | The till owns every table. The browser and the waiter app send their table actions to it. This is how a till outlet runs unless it has been switched over. |
| **(Cloud runs tables)** | While the internet is up, the cloud runs the tables and the till prints and drives the kitchen display. When the internet drops, the till **takes over by itself after about half a minute**, and the waiter phones switch to it. When the internet is steady again, the till hands the tables back. |

If a step has no label, it behaves the same either way.

## The place

Both outlets have the same floor.

| | |
|---|---|
| Main Hall | Tables 1, 2, 3, 4 (4 seats) · 5, 6 (2 seats) · 7, 8 (6 seats) |
| Rooftop | Tables R1 (2 seats) · R2, R3 (4 seats) · R4 (6 seats). Every dish costs more here. |
| Kitchen stations | Main Kitchen · Tandoor · Beverage Bar |
| Counter | Main Outlet: Front Counter (the till). Cloud Outlet: its own counter, with no till |

## The people

Each tester has their own login. These are the roles you play. The same people work at both outlets.

| Person | Role | Works on |
|---|---|---|
| Rohan Mehta | Owner | Dashboard on a laptop |
| Meera Iyer | Manager | Till (PIN), POS in a browser, dashboard, approvals. Takes card payments and hand-marked UPI (see "Payment methods") |
| Priya Nair | Cashier | The till at Main Outlet; POS in a browser at Cloud Outlet |
| Wasim Khan, Arjun Reddy | Waiters | Waiter app on a phone |
| Farhan Ali | Kitchen | Till kitchen display at Main Outlet; Kitchen screen at Cloud Outlet |
| You or a teammate | Customer | Your own phone |

## Price list

Prices are before GST. Every dish carries GST 5% (CGST 2.5% + SGST 2.5%).

| Dish | Main Hall and takeaway | Rooftop | Goes to |
|---|---|---|---|
| **Starters** | | | |
| Paneer Tikka | ₹280 | ₹310 | Tandoor |
| Hara Bhara Kebab | ₹240 | ₹265 | Main Kitchen |
| Chilli Paneer | ₹260 | ₹290 | Main Kitchen |
| Chicken 65 | ₹290 | ₹320 | Main Kitchen |
| Tandoori Chicken, Half | ₹320 | ₹355 | Tandoor |
| Tandoori Chicken, Full | ₹580 | ₹640 | Tandoor |
| Chicken Tikka | ₹320 | ₹355 | Tandoor |
| **Main Course** | | | |
| Paneer Butter Masala | ₹310 | ₹345 | Main Kitchen |
| Dal Makhani | ₹260 | ₹290 | Main Kitchen |
| Kadai Paneer | ₹300 | ₹330 | Main Kitchen |
| Palak Paneer | ₹290 | ₹320 | Main Kitchen |
| Chana Masala | ₹220 | ₹245 | Main Kitchen |
| Butter Chicken | ₹360 | ₹400 | Main Kitchen |
| Mutton Rogan Josh | ₹420 | ₹465 | Main Kitchen |
| **Breads** | | | |
| Tandoori Roti | ₹40 | ₹45 | Tandoor |
| Butter Naan | ₹70 | ₹80 | Tandoor |
| Garlic Naan | ₹85 | ₹95 | Tandoor |
| Lachha Paratha | ₹75 | ₹85 | Tandoor |
| **Rice & Biryani** | | | |
| Jeera Rice | ₹180 | ₹200 | Main Kitchen |
| Veg Biryani | ₹280 | ₹310 | Main Kitchen |
| Chicken Biryani | ₹340 | ₹375 | Main Kitchen |
| Mutton Biryani | ₹420 | ₹465 | Main Kitchen |
| **South Indian** | | | |
| Masala Dosa | ₹150 | ₹165 | Main Kitchen |
| Idli Sambar | ₹110 | ₹125 | Main Kitchen |
| Medu Vada | ₹120 | ₹135 | Main Kitchen |
| Onion Uttapam | ₹150 | ₹165 | Main Kitchen |
| **Desserts** | | | |
| Gulab Jamun | ₹120 | ₹135 | Main Kitchen |
| Rasmalai | ₹150 | ₹165 | Main Kitchen |
| Gajar ka Halwa | ₹140 | ₹155 | Main Kitchen |
| **Beverages** | | | |
| Masala Chai | ₹60 | ₹70 | Beverage Bar |
| Filter Coffee | ₹70 | ₹80 | Beverage Bar |
| Sweet Lassi | ₹110 | ₹125 | Beverage Bar |
| Mango Lassi | ₹130 | ₹145 | Beverage Bar |
| Fresh Lime Soda | ₹90 | ₹100 | Beverage Bar |

### Extras (all optional)

| Extra | On these dishes | Choices |
|---|---|---|
| Spice level | Curries and biryanis | Mild, Medium, Hot (free) |
| Extras | Paneer Butter Masala, Dal Makhani, Kadai Paneer, Palak Paneer, Butter Chicken | Extra butter ₹30, Extra cream ₹30 |
| Sides | Biryanis | Raita ₹50, Mirchi ka salan ₹40 |
| Add-ons | Masala Dosa, Onion Uttapam | Cheese ₹40, Ghee roast ₹30 |
| Sugar | Masala Chai, Filter Coffee | Regular, Less sugar, No sugar (free) |
| Style | Fresh Lime Soda | Sweet, Salted, Mixed (free) |

## How a bill adds up

1. **Subtotal:** the dishes and their extras.
2. **Discount,** if any, comes off before anything else is worked out.
3. **Service charge: 10%, on table bills only.** Takeaway has none. The guest may refuse it, and the cashier can remove it without a manager.
4. **Packaging: ₹10 on every takeaway bill.**
5. **GST 5%** on the dishes, on the service charge and on the packaging. It shows as CGST and SGST, half each.
6. **Round off** to the nearest rupee, shown as its own line.
7. **To pay.**

On a table, the service charge appears when the bill is made, not while the table is still ordering. A table's running total on the floor includes GST.

## The answer sheet

Enter each dish once and set its quantity. If the same dish is added in two separate rounds, GST may differ by a paisa or two; **To pay must still match.**

These totals are the same at Main Outlet and at Cloud Outlet. The till and the cloud must price every bill to the same paisa.

### Table orders (Main Hall unless it says Rooftop)

| Order | Dishes | Subtotal | Service charge | GST | Round off | **To pay** |
|---|---|---|---|---|---|---|
| **A** Lunch for two | 1 Butter Chicken, 2 Butter Naan, 1 Jeera Rice | ₹680.00 | ₹68.00 | ₹37.40 | −₹0.40 | **₹785** |
| **A, service charge removed** | same | ₹680.00 | none | ₹34.00 | none | **₹714** |
| **B** Tea-time | 3 Garlic Naan, 2 Masala Chai | ₹375.00 | ₹37.50 | ₹20.64 | −₹0.14 | **₹433** |
| **C** With an extra | 1 Paneer Butter Masala with Extra butter, 1 Dal Makhani, 4 Tandoori Roti, 2 Fresh Lime Soda | ₹940.00 | ₹94.00 | ₹51.70 | +₹0.30 | **₹1,086** |
| **D** Family dinner | 1 Paneer Tikka, 1 Chicken 65, 2 Butter Chicken, 1 Dal Makhani, 6 Butter Naan, 2 Jeera Rice, 3 Gulab Jamun | ₹2,690.00 | ₹269.00 | ₹147.96 | +₹0.04 | **₹3,107** |
| **E** Before the discount | 2 Mutton Biryani, 1 Chicken Tikka, 2 Mango Lassi | ₹1,420.00 | ₹142.00 | ₹78.10 | −₹0.10 | **₹1,640** |
| **E, with ₹142 off** (10%) | same, discount ₹142.00 | ₹1,420.00 | ₹127.80 | ₹70.30 | −₹0.10 | **₹1,476** |
| **F** Rooftop | 1 Butter Chicken, 2 Garlic Naan, 2 Mango Lassi at Rooftop prices | ₹880.00 | ₹88.00 | ₹48.40 | −₹0.40 | **₹1,016** |
| **G** Guest phone order | Round 1: 2 Masala Dosa, 2 Filter Coffee. Round 2: 1 Rasmalai | ₹590.00 | ₹59.00 | ₹32.46 | −₹0.46 | **₹681** |
| **H** Party moves upstairs | In Main Hall: 1 Butter Chicken, 2 Butter Naan. After moving to the Rooftop: 2 Mango Lassi | ₹790.00 | ₹79.00 | ₹43.46 | −₹0.46 | **₹912** |
| **J** One coffee | 1 Filter Coffee | ₹70.00 | ₹7.00 | ₹3.86 | +₹0.14 | **₹81** |
| **K** Two chai | 2 Masala Chai | ₹120.00 | ₹12.00 | ₹6.60 | +₹0.40 | **₹139** |

- **Order C split three ways:** ₹362 + ₹362 + ₹362.
- **Order D split three ways:** ₹1,035.67 + ₹1,035.67 + ₹1,035.66. The three parts must add up to exactly ₹3,107.
- **Order E's discount:** 10% and a flat ₹142 give the same bill. Where the cloud runs the tables (Cloud Outlet, and Main Outlet **(Cloud runs tables)**), a discount can only be entered as an amount: use ₹142.
- **Order F** in the Main Hall would be ₹912. If the Rooftop bill shows ₹912, the Rooftop prices are not being used.
- **Order H:** the first round keeps Main Hall prices (₹360, ₹70). Only the lassis ordered after the move cost the Rooftop price (₹145 each). It needs a table move, which works in both of Main Outlet's modes and at Cloud Outlet since 15 December.

### Takeaway orders

| Order | Dishes | Subtotal | Packaging | GST | Round off | **To pay** |
|---|---|---|---|---|---|---|
| **T1** | 1 Chicken Biryani, 1 Sweet Lassi | ₹450.00 | ₹10.00 | ₹23.00 | none | **₹483** |
| **T2** | 1 Masala Dosa with Cheese, 1 Filter Coffee | ₹260.00 | ₹10.00 | ₹13.50 | +₹0.50 | **₹284** |
| **T3** Office order | 4 Chicken Biryani, 2 Veg Biryani, 6 Gulab Jamun | ₹2,640.00 | ₹10.00 | ₹132.50 | +₹0.50 | **₹2,783** |

- **T1 paid with ₹500 cash:** change ₹17.
- **Credit note for the Sweet Lassi on T1:** ₹115.50 (₹110 plus ₹5.50 GST).

## Limits you will meet

| Rule | Value |
|---|---|
| The till locks itself after | 5 minutes without a tap. POS in a browser never locks or signs you out for being idle |
| Wrong PINs before a person is locked out | 5 |
| A discount, or a void, above this needs a manager | ₹500. At the till: the manager types their PIN in a pop-up. Where the cloud runs the tables: a manager signs in and does it |
| Card payments and UPI marked paid by hand | Need the right to mark payments by hand (the manager has it; cashiers and waiters do not) **and** a slip number. They show as "unconfirmed" in the day end |
| A guest's phone order must be accepted within | 90 seconds, then it shows "Order waiting" |
| The waiter's pairing code lasts about | 2 minutes |
| A UPI QR on the till or the POS lasts | 5 minutes |
| A ticket on the till's kitchen display turns "Aging" at, and "Late" at | 15 minutes, 20 minutes |
| A ticket on the Cloud Outlet's Kitchen screen turns late at | 15 minutes |
| Cloud Outlet stops taking orders for a station | Never for kitchen reasons (since 15 December). A ticket for a station with no screen open shows once a screen opens |
| Main Outlet **(Cloud runs tables)**: the till takes over after the internet drops | Not sooner than about 25 seconds, usually within 40 seconds |
| Main Outlet **(Cloud runs tables)**: the till hands back after the internet returns | At least 60 seconds of steady internet, and only once everything is sent |
| A table shows "Cleaning" for | 5 minutes after the guests leave |
| Largest party for a booking | 12 |
| The business day changes at | 5 am |

## Payment methods

Both outlets take **Cash**, **Card** and **UPI**. Pay only the way the tech lead tells you.

- **Cash:** play money. Cash is just a way to pay: nobody opens or closes anything for it. Keep a ₹2,000 change float in a box, but the system does not know about it. At the end of the day a manager may enter one cash count.
- **UPI by QR:** the till or the POS shows a test QR for the exact amount. The payment confirms itself. Anyone who can take payment can use it.
- **Card:** the bank's card machine is separate. On the screen you only record that the card was approved, with the **slip number**. Because no provider confirms it, it counts as "marked by hand": only someone with that right (the manager) can record it, and it shows as unconfirmed.
- **UPI marked paid by hand:** the same rule as card. Manager, with the slip or UTR number. In the Settle dialog, card and hand-marked UPI say **Needs a manager** for anyone without the right.

The waiter app shows no UPI QR. A waiter takes cash, or calls the manager for card.

Never pay real money unless the tech lead tells you to.

## Bill numbers

Until 31 March 2027 a bill number looks like `KOR-2627-000042`: the outlet's code, the financial year and six digits, 16 characters or fewer. Credit notes look like `KOR-CN2627-00042`. A number must **never repeat**.

From 1 April 2027 the last letter says who made the bill: `KOR2728-000042C` from the cloud, `KOR2728-000042L` from the outlet's till (`L2` to `L9` for any other till that year). Only the tech team can test this, on a test server whose date is moved forward.

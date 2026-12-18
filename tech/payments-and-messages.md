# Payments and messages checklist

Covers the parts that depend on an outside service: Razorpay for UPI, MSG91 for SMS and WhatsApp, email, and file storage for photos.

**Setup:** Razorpay bound in Dashboard → Integrations in **test mode**, with a UPI app or the test tool that can pay a test QR. Both outlets use it: Cloud Outlet's cashier has no other way to take UPI. Test phone numbers that really receive SMS. Before the pilot, the owner also runs one ₹1 live payment and one live refund; record that in `../GO-LIVE.md`.

## 1. UPI QR on the till and in POS

Run each at Main Outlet's till **and** in Cloud Outlet's POS.

| ID | Check | Pass when |
|---|---|---|
| PM-01 | Choose UPI on **order A** | A QR appears for exactly ₹785, with a countdown from 5 minutes. |
| PM-02 | Pay it | The bill is marked paid by UPI by itself within a few seconds. No one has to press "mark paid". The bill has one payment. |
| PM-03 | Let a QR expire without paying | "This QR has expired." The bill is still unpaid. "New QR" gives a fresh one, and the old one can no longer be paid. |
| PM-04 | Pay a QR after it has expired, or pay and then settle the bill another way | The money is not lost: it is listed in Dashboard → Orders & Billing → Day end as UPI money that reached no bill, for a manager to refund. It is never attached to a bill by a guess. |
| PM-05 | Pay the same bill twice (two phones) | The bill stays settled once. The extra payment is listed for a manager, with "Refund extra" for exactly the extra amount. It is never refunded automatically. |
| PM-06 | Split a bill three ways and show a QR for one share | The QR is for that share only (₹362 on order C). |
| PM-07 | In POS, lose the connection the moment the QR shows paid, then reconnect | POS checks and shows the payment once. It never offers to charge again before checking. One payment in Orders. |
| PM-08 | "Guest paid by UPI · mark paid" as a cashier, then as the manager with a slip number | At Cloud Outlet the cashier is refused; the manager's settles and shows as unconfirmed (decision 14). On the till the cashier gets through: **KG-5**. The bill records who marked it either way. |
| PM-09 | Internet off at Main Outlet, or Razorpay not bound | No QR is offered on the till. Cash still works. The till never fails at the moment of payment. |
| PM-30 | Block Razorpay's payment notification from reaching the server (ask the backend team), then pay a QR | Within a few minutes the server asks Razorpay itself and marks the bill paid, once. |
| PM-10 | Dashboard → Integrations and Payments & Tenders | Whether Razorpay is connected, and in test or live mode. No key or secret is ever shown, in the page or in its network responses. |
| PM-31 | As the owner, connect the outlet's Razorpay test keys; enter a wrong key once | Saved keys show only masked, in the page, its network responses and the audit trail. The wrong key is refused or flagged and never goes live. The other outlet is unaffected. A manager can't open or change Integrations. |
| PM-32 | Rotate the Razorpay key | The new key works at once. The old one keeps working for 24 hours, then is revoked by itself. |
| PM-33 | Disable Razorpay for the outlet, then enable it | Disabled: no UPI QR is offered, cash still works, the till doesn't fail. Enabled: the QR returns. |

## 2. Refunds

| ID | Check | Pass when |
|---|---|---|
| PM-11 | Credit note on a bill paid by the till's QR, refunded back to UPI | The till says the refund was initiated. In the dashboard the bill shows the refund as initiated, then processed. The test payment is refunded once. |
| PM-12 | Refund from the dashboard: open the bill, Refund on the Razorpay payment, with a reason (this is the only refund for a Cloud Outlet bill, KG-1) | Needs the manager or owner. A reason is required. The amount cannot exceed what is left to refund. |
| PM-13 | Two partial refunds that together exceed the payment | The second is refused or capped. |
| PM-14 | Refund while Razorpay cannot be reached | The refund waits and is sent later. It is never shown as processed until Razorpay says so, and never sent twice. |
| PM-15 | Refund a bill paid by card on the bank's machine | No online refund is offered: that money never went through Razorpay. Cash or the bank's own machine is the route. |

## 3. One-time codes and other messages

The test server has no SMS, WhatsApp or code email set up, so it shows codes on screen (`platform-console.md` PC-03). There, test the rules with the code on screen: works once, expires, five wrong tries, too many requests. The arrival part of PM-16, PM-18 to PM-20 and PM-23 is **Blocked** on it; prove it on a server with the real providers (`../GO-LIVE.md` section 6). Once a real provider is set up, codes stop showing.

| ID | Check | Pass when |
|---|---|---|
| PM-16 | Staff sign-in code | Arrives by SMS within a minute. Works once. Expires after about 5 minutes. Five wrong tries cancel it. |
| PM-17 | Ask for codes repeatedly for one number | After a few, further requests are refused for a while with a clear message. |
| PM-18 | SMS fails or is not set up, with WhatsApp set up | The same code arrives on WhatsApp instead. Never two different live codes. |
| PM-19 | Staff invite | The SMS or email arrives with a working link. The link works once and for 7 days. Sending again replaces the old link. |
| PM-20 | Guest sign-in code on the ordering page | Same rules as PM-16. |
| PM-21 | Booking confirmation, and reminders if switched on | Arrive once, with the right restaurant, date, time and party size. |
| PM-22 | Takeaway "ready" message, when the customer gave a phone number | Arrives once, when the kitchen marks the order ready. |
| PM-23 | Platform operator sign-in code by email (`platform-console.md`) | Arrives once within a minute, works once, expires. |
| PM-24 | Every message's wording | Correct spelling, the restaurant's real name, no placeholder text, no internal codes. |
| PM-25 | Logs and the audit trail | Never contain a one-time code, a full phone number or a message body. |

## 4. Photos and files

| ID | Check | Pass when |
|---|---|---|
| PM-26 | Upload a dish photo (JPG and PNG, small and 5 MB) | It saves and shows in the dashboard, on the guest menu, on the till and in POS within a minute or two. A file that is too large or not an image is refused clearly. |
| PM-27 | The photo's address, opened in a private window | It loads for the guest menu. A private file (an export, an import sheet) cannot be opened by anyone who is not signed in with the right role. |
| PM-28 | Replace and remove a photo | The old photo is no longer shown anywhere. |
| PM-29 | Upload a dish photo over 15 MB | Refused with a size message. No half-saved record. |

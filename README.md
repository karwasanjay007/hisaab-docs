# Hisaab: khata, made simple

This page describes version 1.8.0.0, the version on the live link.

Hisaab is a shop credit ledger for a small shop owner in India: who owes what, every payment, and a WhatsApp
reminder with a pay link in one tap. A shop that delivers on credit along routes, such as a tea agency, a milk
round or a wholesaler, can switch on delivery rounds: towns, routes, items with prices, and a list of who to
collect from on today's round. Every shop also keeps a note of what an entry was before it was edited or deleted.

| | |
| --- | --- |
| Live | https://hisaab-hazel.vercel.app |
| Documents | This repository; the map is under [Documents](#documents) |
| Code | Private |
| Built by | Sanjay Karwa, Smart AI for Business |
| Made with | Plain HTML, CSS and JavaScript. No server of its own: the ledger is kept in the browser of the device, and the app works offline after one visit |
| Versions | 1.7.0.0 is live; the first release is kept for comparison. See [what changed in each version](CHANGELOG.md) |
| Status | Live. Every requirement of the specification is met ([the specification check](SPEC-CHECK.md)) and all 58 test records from the live link end in a pass ([latest results](REPORT.md#latest-results-on-the-live-link)) |
| Test results | [Each requirement done on the live link](TEST-RESULTS.md), with the figures the page showed and a screen of each |

## Try it in two minutes

Open https://hisaab-hazel.vercel.app on a phone or a computer. No sign-in is asked for.

1. **Load the sample shop.** A first visit shows an empty shop called "My shop", and a line at the top of every
   view says the shop is empty. Press **Load sample shop** in that line, under Customers or, on a wide screen, in the top bar. The shop name
   becomes "Lakshmi Provision Store (fictional)" and eight customers appear. The status line at the bottom of the screen reads "Shop loaded. 8 Customers · Total
   outstanding ₹11,820" with an **Undo**, and stays until your next press.
2. **See the total and who is overdue.** **Total outstanding** at the top reads ₹11,820. Sunita Devi carries the
   badge "Owes the most" (₹3,470). Open **Overdue**: everyone who owes is listed, longest without paying first,
   and those at 30 days or more carry the badge "30+ days". To see the figures as on a fixed day, add
   `?today=2026-11-15` to the address; the date the figures are for shows under the total.
3. **Record a payment.** Tap **Ravi Kumar** (balance ₹670). On his page choose **You got (payment)**, type 200
   in **Amount (₹)** and press **Save entry**. "Saved." appears with a **Send receipt** link, the balance becomes
   ₹470, and the entry is first in "Entries, newest first".
4. **Send a WhatsApp reminder.** On the same page press **WhatsApp reminder**. WhatsApp opens with the message
   ready: his name, the balance in rupees and a line "UPI pay link:" that a customer can tap. Nothing goes until
   you press Send in WhatsApp. The sample numbers are not real, so the page says so and offers **Change phone
   number**; put in your own number to receive the message. **UPI QR code** shows the same payment as a code to
   scan, and **Statement (PDF)** prints the account.
5. **Try quick entry.** Go back to the first screen. In the box "Quick entry: type or speak it" type
   `Sunita 500 udhaar` and press the arrow at the end of the box. It becomes a credit of ₹500 for Sunita Devi,
   dated today, and her balance goes from ₹3,470 to ₹3,970. `Ravi paid 200` becomes a payment. The microphone
   button takes the same sentence by voice where the browser supports it.
6. **Change the language and the theme.** In the language box in the top bar (an icon button on a phone) choose
   हिंदी: every label changes and each name is also shown in Devanagari. Choose اردو and the page runs right to
   left. The button beside it switches light and dark.
7. **Go offline.** Turn on flight mode or switch the network off, then reload. The app opens with the shop
   as you left it, and the QR code still draws.

## Try delivery rounds

Delivery rounds are off until the owner turns them on, and a shop that leaves them off sees none of this. With
the sample shop loaded:

1. **Turn it on.** Open **Shop settings**. Under "Delivery rounds" tick **Use delivery rounds in this shop**. The
   message reads "Delivery rounds are on for this shop." and the lists for towns, routes, items and customer
   types appear.
2. **Load a starting set-up.** Under "Start from a set-up" choose **Tea agency**, **Milk round** or **General
   delivery** and press **Use this set-up**. The message says how many items and customer types were added. Give
   each item its price under "Items and prices".
3. **Add a town and a route.** Type a name in "New town" and press **Add**. Then type a name in "New route",
   choose its town and press **Add**.
4. **Put customers on the route.** Open a customer, open Customer details and choose the **Route** and the
   **Type**. The customer page then shows the town, the route and the type. Add a customer has the same two boxes.
5. **Open Today's round.** **Today's round** is in the side menu after Overdue, and under More on a phone. Choose
   the route under "Route for this round". The customers of the route who owe are listed, longest unpaid first,
   with a line such as "Market Road: 2 outlets owe ₹4,600". Those who owe nothing are below under "Nothing due".
6. **Collect, deliver or remind.** **Collect** opens the customer with a payment of the full balance ready.
   **Deliver** opens a credit entry: choose the **Item delivered**, type the quantity, and the amount is worked
   out, for example "5 kg × ₹240 = ₹1,200". **Remind** opens the WhatsApp reminder. After a save the app returns
   to the round with "Saved for {name}. On to the next outlet."

## What Hisaab supports

Hisaab was built against a written specification. R1 to R9 are its required items, B1 to B7 its optional
features and M its quality requirement. N/A is a feature beyond the specification.

| Requirement | Feature | Supported |
| --- | --- | --- |
| R1 | Add a customer with a name and a 10 digit phone number | Yes; a wrong or repeated number is refused with a message |
| R2 | Record what you gave on credit or what you got as payment, with amount, date and note | Yes; whole rupees, one entry up to ₹1,00,00,000 |
| R3 | See each customer's balance and the shop's total outstanding at the top | Yes; worked out from the entries each time |
| R4 | Open a customer and read the entries, newest first | Yes; each entry also shows the balance after it |
| R5 | Attach a payment screenshot and see it as a small picture on the entry | Yes |
| R6 | Send a WhatsApp reminder with the customer's name and the balance in rupees | Yes; one tap per customer |
| R7 | Find everything still there after a reload | Yes |
| R8 | Load another shop by pasting its file into the import box | Yes; JSON or a spreadsheet saved as CSV, pasted or chosen as a file, with Undo; amounts with paise are kept exactly; while the shop is empty the paste box is on the first screen |
| R9 | Use it on a phone 375 px wide | Yes; nothing scrolls sideways |
| B1 | See who is overdue, longest without paying first | Yes; 30 days or more is marked |
| B2 | Edit or delete an entry and see the balances follow | Yes; both with Undo |
| B3 | Export a CSV that matches the data | Yes; entries and balances |
| B4 | Search by name or phone | Yes; also by the name in Hindi or Telugu |
| B5 | Put a UPI pay link in the reminder | Yes; a tappable pay page link and the UPI link itself |
| B6 | Read the labels in Hindi or Telugu | Yes; both |
| B7 | Have the amount read from the payment screenshot | Yes, from a payment receipt or a bill: the amount, the date, who it is from or to, and the UTR or invoice number; you check them before saving |
| M | Read it in light and in dark | Yes; follows the device, with a button to switch |
| N/A | Twelve languages | English, Hindi, Telugu, Bengali, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi, Odia and Urdu; Urdu runs right to left |
| N/A | Customer names in the script of the chosen language | Yes; the owner can correct the Hindi and Telugu spelling |
| N/A | Quick entry by typing a sentence or speaking it | Yes; voice where the browser has speech recognition |
| N/A | A question typed in words, such as "How much does Ravi owe?" | Yes; answered in the status line with the total outstanding, the number of customers and that customer's balance |
| N/A | UPI QR code for the balance | Yes; on the customer page and on the statement |
| N/A | Statement of a customer's account as a PDF | Yes; through the browser's print |
| N/A | Remind every overdue customer in turn | Yes; one press per chat |
| N/A | A WhatsApp receipt after an entry | Yes; a link on the "Saved." message |
| N/A | Other ways to send a reminder | SMS, a contact chosen in WhatsApp, or copy the message |
| N/A | Check that a customer's number is on WhatsApp | Yes; the answer is remembered per number |
| N/A | Customer tools | Totals, days since the last payment, call, WhatsApp chat, change phone number, delete with Undo |
| N/A | Balance over time for a customer | Yes; a line on the customer page |
| N/A | Several shops on one device | Yes; add, switch, remove, import as a new shop |
| N/A | Shop profile | Owner name, address and logo, shown in the top bar and on statements |
| N/A | Overview figures beyond the total | Owes the most, collected and given in the last 30 days, longest without paying, total unpaid for 30 days or more |
| N/A | Note shortcuts | Six words to tap into the note |
| N/A | Backup file and a sample shop | A JSON backup to download; a sample shop in one tap, offered at the top of every view while the shop is empty |
| N/A | Backup with pictures | Yes; the button shows when the shop holds payment pictures |
| N/A | A check of the app in one press | Yes, on an empty shop: "Check this app against the brief" runs nine checks of the specification with the app's own controls on a copy, lists PASS or FAIL for each at the top of the page, then puts the shop and every box back as they were |
| N/A | Chat-style layout | Quick entry as one bar at the bottom with a "+" menu of every action; a right panel on wide screens |
| N/A | Works offline after one visit | Yes; fonts and the QR library come from the site itself |
| N/A | Backup reminder | After 7 days with entries and no backup, a notice on the home screen with "Backup now"; "Last backup: {date}" in Shop settings |
| N/A | Every language and the screenshot reader offline | All twelve languages from the first visit; the screenshot reader after its first use with a signal |
| N/A | Asks when a typed line can be read two ways | Who gave, or which of two amounts; a quantity or a date goes into the note |
| N/A | Says so when a change could not be kept | Notices for a full or blocked browser store, with a backup button; a stored ledger that cannot be read is kept, with a download |
| N/A | Change notes | Yes, in every shop; an edited entry shows "Changed from ₹500 on 6 Dec 2026", and a Changes card on the customer page lists edits and deleted entries, newest first. Undo removes the note |

### With delivery rounds switched on

These are off until the owner ticks "Use delivery rounds in this shop" in Shop settings. With the switch off the
ledger is as described above.

| Requirement | Feature | Supported |
| --- | --- | --- |
| N/A | Towns, routes, items with prices and customer types | Yes; each list is kept in Shop settings, with rename, Remove and Add. A row that is in use cannot be removed, and the page says why |
| N/A | A starting set-up | Tea agency, Milk round or General delivery, loaded with one button; it only adds rows |
| N/A | Route and type on a customer | Yes; chosen when adding a customer or in Customer details, and shown on the customer page |
| N/A | Customers and Overdue by town and route | Yes; a Town and Route filter above each list and a line such as "Market Road: 2 outlets, ₹4,600 owed" |
| N/A | Today's round | The customers of one route who owe, longest unpaid first, with Collect, Deliver and Remind on each; "Collect before delivering" marks those unpaid for 30 days or more |
| N/A | Delivery by item | Yes; item and quantity give the amount at that day's price, one item per entry, with "Save and add another" for the next item |
| N/A | How a payment was made | Paid by Cash or UPI; a payment larger than what is owed asks for a second press of Save |
| N/A | The last delivery in a reminder and a receipt | Yes; one line such as "Last delivery: Grain 5 kg on 5 Dec 2026" before the pay link |
| N/A | Words of these screens in other languages | English, Hindi, Telugu and Kannada. The Hindi, Telugu and Kannada words were not read by a native speaker. The other eight languages show these words in English |

Each feature with its acceptance criteria and the test that proves it is in [the epics](docs/epics.md).

## Documents

| Document | Read it for |
| --- | --- |
| [PRD.md](PRD.md) | Who it is for, the problem, the requirements, what is out of scope |
| [SPEC-CHECK.md](SPEC-CHECK.md) | Each requirement of the specification, whether it is met and the test that shows it |
| [TEST-RESULTS.md](TEST-RESULTS.md) | Each requirement done on the live link: what was expected, what the page showed, the screen |
| [REPORT.md](REPORT.md) | The latest results on the live link, known limits, what was not tested |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The parts, the files, hosting, offline |
| [TECH-STACK.md](TECH-STACK.md) | Each technology chosen, why, and what it costs |
| [IMPLEMENTATION-PLAN.md](IMPLEMENTATION-PLAN.md) | How to run it, test it and release it |
| [docs/epics.md](docs/epics.md) | Epics, features and acceptance criteria, each with its test |
| [docs/journeys.md](docs/journeys.md) | Sixteen journeys step by step, each with its diagram |
| [docs/data-model.md](docs/data-model.md) | Where every piece of data is kept and its fields |
| [docs/schema/](docs/schema/) | The shop file, the CSV exports and the links the app builds |
| [evidence/](evidence/) | The test records from the live link, one file per test |
| [CHANGELOG.md](CHANGELOG.md) | The two versions kept, what differs, and what changed in each version |

## Privacy

- **What is kept, and where.** The shop, its customers, entries, screenshots and settings are kept in the browser
  of the device you use. Hisaab has no server of its own, no account and no analytics
  ([where data is kept](docs/data-model.md#where-data-is-kept)).
- **Messages leave only when you send them.** A reminder, a receipt, an SMS, a call or a UPI payment is a link
  you tap. It opens WhatsApp, the phone's message app or a UPI app with the customer's name, the shop name, the
  balance and the pay link filled in, and you press Send there.
- **The screenshot reader comes from a CDN.** When you choose a payment screenshot, the browser fetches the
  reader from `cdn.jsdelivr.net` and keeps a copy, so it also works with no signal. The picture itself is read
  in the browser.
- **Voice uses the browser's speech service.** When you press the microphone, the browser handles the audio,
  and in most browsers that means it goes to the browser maker's service.
- **Clearing the browser's data removes the ledger.** So does removing the site's data on that device. Download
  the **Backup file (JSON)** first; it holds everything except the screenshots, which
  **Backup with pictures** adds when there are any. The home screen reminds you
  when no backup was made in 7 days.
- **The pay page keeps nothing.** The shop, the amount and the UPI ID travel in the part of the link after `#`,
  which a browser does not send to a server.

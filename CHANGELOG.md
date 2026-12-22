# Hisaab: what changed in each version

This is the only page that tells the history. Every other page describes the version on the live link.

## Two versions

| Version | What it is | Where |
| --- | --- | --- |
| 1.8.0.0 | Today's version, on the live link | This branch, `main` |
| 1.0.0.0 | The first release, of 21 November 2026, with its documents as they were | Branch [`first-release-1.0.0.0`](../../tree/first-release-1.0.0.0) |

What today's version has that the first release did not:

| Area | Today |
| --- | --- |
| Shops | Several shops on one device, and a shop profile with owner, address and logo |
| Languages | Twelve instead of three, with Urdu right to left and names in each script |
| Customer page | Totals, call, WhatsApp chat, change phone number, delete with Undo, balance over time |
| Reminders | A tappable pay link, a WhatsApp check of the number, and other ways to send |
| Money | Typed amounts in whole rupees, with a one-tap nearest amount when paise are typed; a shop file with paise keeps its exact amounts, with a one-tap offer to round them |
| Checks on what is typed | A date cannot be lost on an edit; a full or blocked browser store is said plainly |
| Layout | A chat-style layout on phone and desktop: quick entry bar, "+" menu, right panel |
| Look | The brand colours and fonts |
| Offline | All twelve languages, the fonts and the QR library kept from the first visit, and the screenshot reader after its first use |
| Backup | A reminder on the home screen when no backup was made in 7 days, the date of the last backup in Shop settings, a backup with pictures, and a stored ledger that cannot be read is kept for download |
| Voice and quick entry | Voice always says why it failed; quick entry offers to add an unknown name, and asks who gave or which amount when a line can be read two ways |
| The skip link | Also a transparent 44 px square over the ledger's corner, so a pointer or an automated test can click it; it lands on the Customers card with a focus ring |
| An empty shop | A line at the top of every view says the shop is empty, with "Load sample shop" as the main action and the paste box for a shop file; on a wide screen the same button is in the top bar |
| What a press did | Said in words in a status line that stays until the next press, with the figures after a shop is loaded |
| Questions in words | A question typed into the paste box or quick entry is answered with the ledger's own figures |
| Delivery rounds | For a shop that delivers on credit along routes, behind one switch in Shop settings: towns, routes, items with prices, customer types, Today's round, delivery by item, and how a payment was made |
| Change notes | What an entry was before it was edited or deleted, under the entry and in a Changes card on the customer page |
| A check in one press | On an empty shop, "Check this app against the brief" runs nine checks of the specification on a copy and lists PASS or FAIL for each, then puts everything back |

The entries below are newest first.

## Version 1.8.0.0 (22 December 2026)

- Quick entry asks when a line can be read two ways. "Ravi gave 500", "Ravi ne 500 diya" and "Ravi did not pay 500" fill the
  form and ask who gave (before, all were taken as credit). Two amounts in a line get a button each.
- A quantity or a date is no longer taken for the money: "Ravi 2 kg rice 500" is ₹500 with the note "2 kg rice" (it was ₹2).
  "2 hazar 500" is 2,500 and "1 lakh 20 hazar" is 1,20,000.
- A question of quick entry stands clear of its buttons and stays while they show; on a phone it was hidden behind them,
  also for "More than one customer matches". After the send arrow, the answer saves the entry.
- A stored ledger that cannot be read is kept, with a notice and a download. Before, an empty shop was written over it.
- "Backup with pictures" stands beside "Backup file (JSON)" when the shop holds payment pictures, and a line says that the
  plain file has none. The notice of a full browser store offers it too.
- Left open past midnight, an untouched entry form moves to the new day.
- After the first saved entry the browser is asked once to keep the ledger when space is short; Shop file says what it answered.
- The screenshot reader's script is checked against a fixed fingerprint, and a download that stalls ends in a plain message
  after a minute.
- The new questions are in the twelve languages; the new notices are in English, Hindi and Telugu.
- The offline cache is `hisaab-v38`. A new test, `careful`: 71 checks.

## Version 1.7.2.0 (22 December 2026)

- A customer of the shop's own is never asked to pay the demo UPI ID. While the shop has no UPI ID, the WhatsApp
  reminder, the SMS and the copied message carry the name and the balance without a pay link, and the QR card and the
  statement have no code. The made-up customers of the sample shop keep the demo ID, so the sample still shows every link.
- On a customer's page "Set your shop's UPI ID" stands where "UPI pay link" would be, and in the QR card. It opens Shop
  settings with the cursor in the UPI ID box. Shop settings says "No UPI ID yet, so reminders go without a pay link."
- The line at the foot of the navigation is now exact: "Your ledger stays on this phone. Voice entry uses your browser's
  speech service." (was: "Nothing is sent anywhere."). All the new words are in the twelve languages.
- The offline cache is `hisaab-v37`.
- A new test, `own-upi`: 74 checks at 375 and 1280 px, in twelve languages.

## Version 1.7.1.0 (10 December 2026)

- On an empty shop, a button "Check this app against the brief" sits right after "Load sample shop": in the line at
  the top of every view from 768 px, and on a phone in the Customers card, so that nothing above it moves. One press loads the sample shop and a second shop with a customer who has no entries, makes a WhatsApp
  reminder link, refuses a 9 digit phone, adds a customer, gives Rs 250 on credit, saves a payment of Rs 100 with a
  picture and reads it back from the browser's storage. Each step writes a PASS or FAIL line with what it saw, at the
  top of the page. It works on a copy: the owner's shop, the browser storage and the boxes it typed into are put back
  exactly as they were. The button goes with the empty-shop line as soon as the shop has a customer.
- The offline cache is `hisaab-v36`.
- A new test, `briefcheck`: the button's place on an empty shop, the nine PASS lines, the storage and the boxes put
  back, the button gone after a load, at 1280 px light and 375 px dark.

## Version 1.7.0.1 (6 December 2026)

- Quick entry used after an item was chosen on a delivery saves the amount of the sentence. The item chosen
  earlier is cleared, so "Sunita 300 udhaar" is saved as 300 and not as the item's amount.
- Change notes follow a customer whose phone number is changed: the note under the entry and the Changes card
  show under the new number.
- An item price with paise, such as 62.50, comes back from the shop file as it was.
- The unit "piece" in Telugu and Kannada, and four Kannada lines, corrected after the Hindi, Telugu and Kannada
  words of the delivery rounds screens were checked by translating them back into English.
- Two new tests: `rounds-edges` and `try-rounds`. Offline copy `hisaab-v32`.

## Version 1.7.0.0 (6 December 2026)

- Delivery rounds, for a shop that delivers on credit along routes, such as a tea agency, a milk round or a
  wholesaler. One switch in Shop settings, "Use delivery rounds in this shop", off by default. With it off the
  ledger is as it was (`rounds.js`, `rounds.css`).
- With the switch on, Shop settings keeps four lists: Towns, Routes, Items and prices, and Customer types. Each
  has rename, Remove and Add. A town with routes, a route or a type a customer uses, and an item an entry uses
  cannot be removed, and the page says why. Three starting set-ups load with one button: Tea agency, Milk round
  and General delivery.
- A customer can have a Route and a Type, chosen in Add a customer or in Customer details and shown on the
  customer page. The Customers and Overdue views gain a Town and Route filter and a line such as "Market Road: 2
  outlets, ₹4,600 owed". The first screen is unchanged (`outlets.js`).
- Today's round is a new view, after Overdue in the side menu and under More on a phone. It lists the customers
  of one route who owe, longest unpaid first, with Collect, Deliver and Remind on each row and "Collect before
  delivering" on those unpaid for 30 days or more. After a save the app returns to the round (`round.js`).
- A credit entry can name the Item delivered and its Quantity. The amount is quantity × price in whole rupees,
  shown as "5 kg × ₹240 = ₹1,200". The entry keeps the name and price of that day, so a later price change alters
  no old entry. "Save and add another" takes the next item of the same delivery (`deliver.js`).
- A payment has Paid by: Cash or UPI. A new payment larger than what is owed is stopped once with "This is more
  than the ₹1,200 owed. Press Save again to record it."
- The WhatsApp reminder and the receipt gain one line before the pay link for a customer with a delivery by item:
  "Last delivery: Grain 5 kg on 5 Dec 2026" (`lastline.js`).
- Change notes, in every shop and with no switch. When an entry's type, amount or date changes, or an entry is
  deleted, the shop keeps what it was. An edited entry shows "Changed from ₹500 on 6 Dec 2026", and a Changes card
  on the customer page lists edits and deleted entries, newest first. Undo, or editing the entry back, removes the
  note. Balances are never touched (`changes.js`).
- The shop file carries the set-up, each customer's route and type, each entry's item, quantity, price and way of
  paying, and the change notes, and a load reads them back.
- The words of the new screens are in English, Hindi, Telugu and Kannada. The Hindi, Telugu and Kannada words were
  not read by a native speaker. The other eight languages show these words in English.
- Not in this version: a ledger shared between phones, a stock count, and more than one item in an entry.
- Seven new tests: `rounds`, `outlets`, `round`, `deliver`, `changes`, `lastline` and `rounds-contrast`.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v31`).

## Version 1.6.0.0 (5 December 2026)

- A bill or a payment receipt is read as a whole (`shotread.js`). The line under the picture says, for example, "Read
  from the picture: a payment of Rs 4,422 dated 1 Dec 2026 to Asha General Stores" or "a bill of Rs 2,100 dated 28 Nov
  2026 from Krishna Enterprises".
- The amount is the one that was paid or is to be paid. On a receipt an offer's figure ("payments up to ₹10,000",
  cashback) is never taken, and a rupee sign read as a digit no longer changes the amount. On a bill it is the grand
  total, not the tax line, the taxable value or the value of the goods. Phone numbers, UTR numbers, years, weights and
  percentages are never the amount.
- A photo of a printed bill is read twice more when the first reading is not enough, so a faint date or total is
  found.
- Note is filled with who the paper is from or to and its UTR or invoice number, when the owner has left it empty.
- A picture still makes the entry a payment; when the picture is a bill, "Record as You gave (credit)" is offered as a
  button. The type is never changed without a press.
- An amount, a date or a note the owner typed first is never replaced.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v29`).

## Version 1.5.9.0 (5 December 2026)

- The date of a payment is read from its screenshot as well as the amount. A screenshot that shows "28 Nov 2026,
  3:20 pm" sets the Date box to 28 November 2026, and the line under the picture says so. It used to stay at today,
  so a payment made last week was saved as paid today (`shotdate.js`).
- With no date in the picture the Date box stays at today. A date the owner picked first is not replaced, a date
  after today is never set, and a second picture in the same form does not keep the first one's date.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v28`).

## Version 1.5.8.0 (5 December 2026)

- A question or plain words (no digits, not a shop file) typed into the paste box or into quick entry are answered
  in the status line with the ledger's own figures: the total outstanding, the number of customers, and the balance
  of a customer whose name is in the words, for example "Ravi Kumar owes ₹670". On an empty shop the answer says the
  shop is empty and gives the sample shop's figures, worked out from the sample file. Nothing is saved (`answer.js`).
- A shop file with paise keeps its exact amounts, so each balance and the total are the exact sum of the entries
  (₹1,234 on credit, ₹234 paid and ₹75.5 on credit give ₹1,075.5). Imported amounts with paise were rounded to whole
  rupees before. The notice about stored amounts with paise, with "Round them to whole rupees" and Undo, stays, and
  an amount typed in the entry form is still held to whole rupees.
- A new test, `spec-strict`, reads the published ids and "done when" lines word for word on the live link, with the
  sample shop and a different shop with paise, a customer with no entries, an advance payment and a paid-up customer.
- [Test results](TEST-RESULTS.md): checks s35 to s37 are new; 49 of 49 hold on the live link.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v27`).

## Version 1.5.7.0 (4 December 2026)

- Every press says in words what it did. The status line is the first text of the page after the skip link, sits
  at the bottom of the screen, lets presses pass through it, and stays until the next press or key (up to a
  minute; it went after about 2.6 seconds before). The skip link, the light and dark button ("Dark theme on",
  "Light theme on"), a navigation item for the view already open, the home link and links that open a new tab, the
  WhatsApp reminder included, each put a line there.
- After "Load sample shop" or a pasted shop, the status line gives the figures: "Shop loaded. 8 Customers · Total
  outstanding ₹11,820" for the sample, with Undo.
- While the shop has no customers, the paste box, its label, its "Load shop" button and its message are on the
  first screen, in the empty-shop line; once there is a customer they are back in "Load a shop". There is one of
  each at all times. Enter in the paste box with a single line presses "Load shop" (`seen.js`, `seen.css`).
- [Test results](TEST-RESULTS.md): checks s29 to s34 are new; 46 of 46 hold on the live link.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v26`).

## Version 1.5.6.0 (3 December 2026)

- On a screen 1024 px wide or more, "Load sample shop" is also in the top bar while the shop has no customers, in
  English, Hindi and Telugu. One press shows the sample shop on Overview, and the button goes.
- Words typed in quick entry on an empty shop are read again once the sample shop is loaded, whichever button loaded
  it: "Sunita 500 udhaar" fills the form for Sunita Devi, and "No customer matches" no longer stays on the screen.
  Nothing is saved until "Save entry" is pressed.
- [Test results](TEST-RESULTS.md): each requirement done on the live link, with the figures the page showed and a screen.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v25`).

## Version 1.5.5.2 (2 December 2026)

- A quick entry on an empty shop that names no customer, such as "500 udhaar", keeps the question "Which
  customer?" and shows a "Load sample shop" button under it; the button loads the sample shop and then goes.

## Version 1.5.5.1 (2 December 2026)

- On a phone, "Hisaab" and the shop name sit on one centre line in the top bar.
- The quick-entry dock is solid, so nothing on the page peeks around it.
- On wider screens the toast ("Shop loaded. Undo") sits above the quick-entry bar.

## Version 1.5.5.0 (2 December 2026)

After a review that never loaded data, added on top; nothing removed (`reach.js`, `reach.css`):

- While the shop has no customers, a line at the top of every view reads "This shop is empty. Load the sample shop
  to see the ledger with 8 customers, or add your own." with a "Load sample shop" button and an "Add a customer"
  link, in English, Hindi and Telugu. It goes as soon as there is a customer. On the home card "Load sample shop" is
  now the filled amber button and "Add your first customer" is outlined.
- A quick entry on an empty shop that names a customer the shop does not have brings its message into view and
  offers "Load sample shop and fill" beside "Add a customer: {name}".
- The shop-file box `#import-box` has a visible label. The shop name field in Shop settings is now
  `#shop-name-input` (it was `#shop-input`).
- The skip link moves the focus to the Customers card (`#sec-customers`), scrolls it into view and shows a focus
  ring for about 2 seconds. It was: the focus moved to the ledger without scrolling.
- Placeholders in the dark theme meet a contrast of 4.5 to 1 (they were about 3.1 to 1).
- The offline cache keeps its name, `hisaab-v24`, and now lists `reach.js` and `reach.css`.
- New test `tests/review-dec2.mjs`, 120 checks at 375 and 1280 px, light and dark.

## Version 1.5.4.1 (1 December 2026)

- The note about the demo UPI ID is in Shop settings only: "Demo UPI ID in use. Put your shop's own UPI ID here before sending real reminders." The notice under the customer
  list and on the customer page is gone. Until the shop sets its own UPI ID, reminders still use the demo one.

## Version 1.5.4.0 (1 December 2026)

- A view that is hidden keeps no copy of the entries: on a customer page the home view's recent list is empty, and on
  the home view the customer list is empty, until each view shows again. The first payment picture, Edit or Delete
  in the page is always the one on screen.

## Version 1.5.3.3 (1 December 2026)

- The skip link waits as a transparent 44 px square over the top corner of the ledger (the total card, which is not a
  control; the right corner in Urdu), where the browser can place it there (Chromium and Safari), and off-screen
  elsewhere. It still shows at the top on keyboard focus. A tap on it moves the focus to the ledger without scrolling.

## Version 1.5.3.2 (1 December 2026)

- The skip link was made clickable by a pointer as a 1 px transparent dot. It failed the 44 px tap-target check and
  was replaced the same day by 1.5.3.3.

## Version 1.5.3.1 (28 November 2026)

- The Hindi and Telugu texts, the two languages the specification asks for, were checked by translating them
  back into English, and 23 were corrected: 10 in Hindi and 13 in Telugu.
- The overdue list's subtitle now says "longest without paying first" in both, and the Telugu message for a
  settled account says nothing is due instead of "account finished".
- Everyday shop words replace formal ones, such as "advance" and "export". No number, limit or placeholder
  changed.

## Version 1.5.3.0 (28 November 2026)

- All twelve languages work with no signal after one visit; none has to be opened online first.
- The screenshot reader works with no signal once it has been used one time with a signal.
- A backup reminder: when the shop has entries and no backup was made in 7 days, the home screen says "Make a
  backup: your ledger lives only on this device.", with "Backup now" and "Not now" (hidden for three days).
- Shop settings show "Last backup: {date}" or "No backup yet" under the export buttons.
- Phones pick up the new version the next time they open the app (offline copy `hisaab-v24`).

## Version 1.5.2.2 (28 November 2026)

- On a screen 1200 px wide or more the right panel is wider, and its "Record an entry" form fits a laptop
  screen whole, Save included.
- The screenshot button keeps its whole label in every language.
- Phones pick up the new look the next time they open the app (offline copy `hisaab-v23`).

## Version 1.5.2.1 (27 November 2026)

- The search box is easier to tap on a phone.
- The labels under the total wrap instead of being cut short.
- The "Record" label is whole in every language.
- A notice beside the reminder says when it carries the demo UPI ID, with a link to Shop settings, in twelve
  languages.

## Version 1.5.2.0 (27 November 2026)

- The desktop right panel has no scroll boxes: Overdue and Recent entries show in full.
- Each of those two lists has its own filter box.
- The brand mark in the top bar opens sai4b.com in a new tab.

## Version 1.5.1.2 (27 November 2026)

- On a phone the language box is an icon button beside the light and dark button.

## Version 1.5.1.1 (27 November 2026)

- The heading of the desktop right panel follows a change of language.

## Version 1.5.1.0 (27 November 2026)

- Urdu runs right to left; amounts and balances keep their own order.
- The desktop right panel fits the screen.

## Version 1.5.0.0 (27 November 2026)

- The chat-style layout reaches desktops: the quick entry bar sits at the bottom of the main column with its
  own "+" menu.
- On wide screens a right panel holds the full entry form, Overdue and Recent entries.

## Version 1.4.1.0 (27 November 2026)

- The "+" menu is in all twelve languages.
- Fonts and the QR library come from the site itself, so both work offline.

## Version 1.4.0.0 (27 November 2026)

- On a phone the ledger gets the screen, in a chat-style layout: a short top bar and a compact total.
- Quick entry is one bar at the bottom: type or speak "Sunita 500 udhaar" and send.
- A "+" menu holds every other action.
- Customers are on the first screen.

## Version 1.3.0.0 (27 November 2026)

- The brand look: navy, cream and amber, with Fraunces headings and Inter text.
- Money is in whole rupees. A typed amount with paise is held with a one-tap nearest whole amount.
- Imported amounts with paise are rounded and counted; stored ones can be rounded, with Undo.

## Version 1.2.6.0 (27 November 2026)

- A change the browser could not keep is said plainly, and "Saved." is not left standing.
- A notice when the browser is blocking storage, for example in a private window.
- Screenshots are kept at 600 px at most; an oversized imported picture is left out and counted.
- An edit cannot lose its date.
- The shop name shows whole on a phone.

## Versions 2.0.0.0 and 2.0.1.0 (26 to 27 November 2026, withdrawn)

- A rebuild of the app was on the live link for a day. It was taken off on 27 November and the full-featured
  line continued from 1.2.5.0.

## Version 1.2.5.0 (25 November 2026)

- The light and dark button says which theme is on.
- A press on a navigation item says which view is showing.
- The skip link puts the focus on the ledger.
- Quick entry with a name no customer has says so and offers to add that customer.

## Version 1.2.4.0 (23 November 2026)

- Voice quick entry never ends in silence: when the speech service hears nothing it says so.
- Each voice failure offers a way that works: the keyboard's microphone on a phone, dictation on a computer.

## Version 1.2.3.1 (23 November 2026)

- A wrong answer to the WhatsApp check is switched with one tap.

## Version 1.2.3.0 (23 November 2026)

- A WhatsApp check when a customer is added: a hello message to the number.
- The owner's answer, chat opened or refused, is remembered for each number.

## Version 1.2.2.0 (23 November 2026)

- Other ways to send a reminder when WhatsApp refuses a number: as an SMS, to a contact chosen in WhatsApp, or
  copied.
- A note on the sample shop's numbers, which are not real.

## Version 1.2.1.0 (23 November 2026)

- The layout holds in every language and at every width.
- Customer names are shown in the script of the nine newer languages.
- The WhatsApp reminder carries a pay link a customer can tap.

## Version 1.2.0.0 (23 November 2026)

- Nine more languages, twelve in all.
- Customer tools: totals, days since the last payment, call, WhatsApp chat, change phone number, delete with
  Undo.
- Note shortcuts under the note box.
- The total unpaid for 30 days or more, and the date the figures are for.

## Version 1.1.0.0 (22 November 2026)

- A shop profile: owner, address and logo, shown in the top bar and on statements.
- Balance over time on each customer page.
- Several shops on one device, with "Import as a new shop".

## Version 1.0.0.0 (21 November 2026)

The first release.

- Every required item of the specification: customers, credit and payment entries, balances and the total
  outstanding, payment screenshots, WhatsApp reminders, import of a shop file, and a 375 px phone layout.
- All seven optional features: overdue list, edit and delete with Undo, CSV export, search, a UPI pay link in
  the reminder, Hindi and Telugu, and the amount read from a payment screenshot.
- Quick entry by typing or by voice, a UPI QR code, "Remind all overdue", a statement, and offline use after
  one visit.
- The entry types read "You gave (credit)" and "You got (payment)", and the overdue badge starts at 30 days.
- On 22 November, with the number unchanged, voice quick entry began to say why it failed.

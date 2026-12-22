# Hisaab: product requirements

This page describes version 1.8.0.0, the version on the live link.

Hisaab is a shop credit ledger, the khata a small shop keeps for who owes what. This page says what it must do
and for whom. How it is built is in [the architecture](ARCHITECTURE.md) and [the tech stack](TECH-STACK.md).

## In five lines

- **Problem.** The owner of a small shop does not know at a glance who owes what, so asking for money is put off.
- **Root cause.** The notebook holds every entry but no sums. Each balance has to be added by hand, and each message
  written by hand, while a customer waits.
- **Who.** The owner of a small shop in India, on a phone, alone.
- **What the product does, and what the owner does.** The product adds up, sorts, and writes the message. The owner says
  what was given and got, checks it, presses Save, and presses Send.
- **Done when.** Every line under [success measures](#success-measures) holds.

## Who it is for

- **The shop owner.** Runs a small shop in India, sells to regular customers on credit and writes it in a
  notebook. Works on a phone, often with a customer waiting, sometimes without signal. May prefer Hindi, Telugu
  or another Indian language to English.
- **The owner of a shop that delivers on credit along routes.** A tea agency, a milk round or a wholesaler. Goes
  out with goods, calls at the same outlets in the same order, and needs to know at each door what is owed and
  whether to collect before delivering more. Delivery rounds are switched on for this shop in Shop settings; a
  shop that does not deliver leaves them off.
- **The customer.** Receives a polite message with the exact amount owed and a way to pay it.

There is one kind of user of the app itself: the owner. Nobody signs in.

## The problem

A paper khata does not add itself up. The owner cannot see at a glance how much the shop is owed, who has not
paid for longest, or what one customer's balance is today. Asking for money means finding the page, adding the
figures and writing a message by hand, so it is put off. A notebook can also be lost, and it cannot be searched.

Hisaab keeps the same notebook on the owner's phone. It shows the total and every balance, records a sale on
credit or a payment in a few seconds, and opens a WhatsApp reminder with the name, the amount and a pay link
already written.

A shop that delivers has a second notebook problem: the pages are in the order customers were added, not the
order of the road. Hisaab groups customers by town and route, lists who owes on today's route with the longest
unpaid first, and works out the amount of a delivery from the item, the quantity and the price.

A corrected figure in a paper khata leaves a crossing-out that both sides can see. Hisaab keeps the same trace:
what an entry was before it was edited or deleted.

## Requirements

Each requirement is one line in the owner's words. The last column names the epic that holds its features and
acceptance criteria in [the epics](docs/epics.md).

### From the specification

The product was built against a written specification. Its nine required items keep their numbers. Its
optional features are marked "Optional", and its one rule about the date is marked "Quality".

| ID | Requirement | Epic |
| --- | --- | --- |
| 1 | I can add a customer with a name and a 10 digit phone number | Customers |
| 2 | I can add an entry for a customer, credit (I gave goods) or payment (the customer paid), with an amount, a date and a short note | Entries |
| 3 | I see each customer's balance, all credit minus all payments, and the shop's total outstanding at the top | Shop overview |
| 4 | A customer's page lists that customer's entries, newest first | Customer page, statement and tools |
| 5 | I can attach a screenshot to a payment, and it shows as a small picture on the entry | Payment screenshot |
| 6 | Each customer has a WhatsApp reminder button, and the message holds the customer's name and the balance in rupees | Reminders and getting paid |
| 7 | My data is still there after I reload the page | Shop data: load, export and the sample shop |
| 8 | I can paste a shop file in the sample's format into an import box and load a different shop | Shop data: load, export and the sample shop |
| 9 | It works well on a phone 375 px wide | Layout and themes |
| Optional | I see an overdue list, sorted by days since the last payment | Shop overview |
| Optional | I can edit and delete an entry, and the balances follow | Entries |
| Optional | I can export a CSV that matches the data | Shop data: load, export and the sample shop |
| Optional | I can search by name or phone | Customers |
| Optional | The reminder carries a UPI pay link | Reminders and getting paid |
| Optional | I can read the labels in Hindi or Telugu | Languages and names |
| Optional | The amount is read from the payment screenshot | Payment screenshot |
| Quality | Anything that depends on the date uses the date given in the page address when there is one | Links and robustness |

### Beyond the specification: the ledger and getting paid

| Requirement | Epic |
| --- | --- |
| I am warned when a phone number does not look like an Indian mobile number, and no two customers share a number | Customers |
| I can correct a customer's name and its Hindi and Telugu spellings | Customers |
| I can undo a delete, an edit or a load straight away, with no pop-up to answer | Entries |
| After saving an entry I can send the customer a receipt on WhatsApp | Entries |
| I see who owes the most, what was collected and given on credit in the last 30 days, and who has gone longest without paying | Shop overview |
| I see how much has been unpaid for 30 days or more, and from how many customers | Shop overview |
| I can remind every overdue customer one after another with one button | Reminders and getting paid |
| The customer gets a pay link they can tap, and I can show a UPI QR code to scan | Reminders and getting paid |
| If a number is not on WhatsApp I can send the same message by SMS, to a contact I choose, or copy it | Reminders and getting paid |
| When I add a customer I can check that the number is on WhatsApp, so reminders reach them | Reminders and getting paid |
| No customer of mine is ever asked to pay a UPI ID that is not my shop's; until I set it, reminders go without a pay link and one press takes me to the box | Reminders and getting paid |
| I can print or save a customer's statement as a PDF, with a QR to pay | Customer page, statement and tools |
| On a customer's page I see the totals, the days since the last payment and the balance over time, and I can call, open a chat, change the number or delete the customer with undo | Customer page, statement and tools |
| I can type an entry as one sentence, such as "Sunita 500 udhaar", and the form is filled for me to check | Quick entry, typed and by voice |
| I can speak the same sentence, and when voice does not work I am told why and what to do instead | Quick entry, typed and by voice |
| A name the app does not know is offered as a new customer | Quick entry, typed and by voice |
| When my line does not say who gave, or holds two amounts, I am asked, and a quantity such as "2 kg" is never taken for the money | Quick entry, typed and by voice |
| When I change an entry's type, amount or date, or delete an entry, I can see what it was, under the entry and in a list on the customer's page; a change I undo leaves no note, and no balance is touched | Change notes |

### Beyond the specification: delivery rounds

These apply only when the owner has ticked "Use delivery rounds in this shop" in Shop settings. With the switch
off, nothing of them shows and the ledger is the same.

| Requirement | Epic |
| --- | --- |
| I can turn delivery rounds on or off for my shop, and what I set up is kept when I turn them off | Delivery rounds |
| I can keep my towns, my routes, the items I sell with a unit and a price, and my types of customer, and rename or remove a row that is not in use | Delivery rounds |
| I can start from a set-up for a tea agency, a milk round or general delivery with one button | Delivery rounds |
| I can give a customer a route and a type, and see them on the customer's page | Delivery rounds |
| I can narrow the Customers and Overdue lists to one town or route and see how many outlets it has and what they owe | Delivery rounds |
| I can open Today's round, choose a route and see who owes, longest unpaid first, with the last payment and a mark on those to collect from before delivering | Delivery rounds |
| From the round I can collect the full balance, record a delivery or send a reminder for each outlet, and I am brought back to the round after saving | Delivery rounds |
| I can record a delivery as an item and a quantity, and the amount is worked out at today's price; an old entry keeps the price of its day | Delivery rounds |
| I can save one item and stay on the form for the next item of the same delivery | Delivery rounds |
| I can say whether a payment was in cash or by UPI, and I am asked once before a payment larger than what is owed is saved | Delivery rounds |
| The reminder and the receipt tell the customer what was last delivered and when | Delivery rounds |
| The shop file carries my set-up, routes, items, ways of paying and change notes, so a backup brings them back | Delivery rounds |

### Beyond the specification: the shop, languages and the device

| Requirement | Epic |
| --- | --- |
| I can load my ledger from a spreadsheet saved as CSV, and I am told what was skipped and why | Shop data: load, export and the sample shop |
| I can export entries and balances as CSV and keep a backup file of the shop | Shop data: load, export and the sample shop |
| On a first visit I can load a sample shop to look around | Shop data: load, export and the sample shop |
| I can keep more than one shop on one device, each with its own ledger | Several shops and the shop profile |
| I can set my shop's name, UPI ID, owner name, address and logo, and they show on statements | Several shops and the shop profile |
| I can use the app in twelve languages: English, Hindi, Telugu, Bengali, Marathi, Tamil, Gujarati, Kannada, Malayalam, Punjabi, Odia and Urdu | Languages and names |
| A customer's name is also shown in the script of my language, and Urdu reads right to left | Languages and names |
| I can show numbers in Hindi or Telugu digits | Languages and names |
| On a phone the ledger looks like a chat app: the customers on the first screen, a quick entry pill at the bottom and a "+" menu of all actions | Layout and themes |
| On a desktop the same pill and menu are there, with Overdue and Recent entries in a panel on the right on a wide screen | Layout and themes |
| I can switch between light and dark, and every screen is readable in both | Layout and themes |
| The app opens without signal after one visit, and I can install it on my phone | Offline and install |
| An amount I type is in whole rupees, and one with paise is not saved until I choose; a shop file keeps its exact amounts, so its balances add up | Checks on what is typed |
| I can type a question in plain words, such as "How much does Ravi owe?", and the answer comes back with the ledger's own figures | Quick entry, typed and by voice |
| I am told at once when an amount, a date, a phone number or a UPI ID is wrong, and nothing is saved until it is right | Checks on what is typed |
| I am told when a change could not be kept because the storage of the device is full or blocked | Links and robustness |
| If my saved ledger cannot be read, it is kept and I can download it; it is never written over in silence | Links and robustness |
| I can make a backup that holds the payment pictures too, and I am told that the plain one does not | Shop data: load, export and the sample shop |
| When the app is left open overnight, a new entry is dated today | Entries |
| A wrong or incomplete link, to a customer or to the pay page, does not leave me on a broken screen | Links and robustness |

## Where AI is used, and where it is not

| Question | Answer |
| --- | --- |
| Is the answer fixed? | Yes. A balance is a sum of entries, so code works it out. |
| Does a wrong answer harm someone? | Yes. A wrong balance asks a customer for money that is not owed. So nothing that guesses writes to the ledger. |
| Does what comes in vary? | Yes. A line is typed or spoken in many ways, and a payment picture has no fixed layout. |
| Can a person check it? | Yes, before it counts. A line and a picture only fill the form, and the owner presses Save. |

The verdict: no language model. Fixed rules read a typed line. Two recognisers help to fill the form, the browser's own
speech service and a text reader that runs on the device. When a line can be read two ways, the app asks.

## Out of scope

| Not in the product | Why |
| --- | --- |
| Sending reminders by itself | The owner presses Send in WhatsApp or SMS. Sending without the owner needs a messaging account and the customer's consent |
| Accounts, sign-in and staff logins | One owner, one device. There is no server to sign in to |
| The same ledger on two devices at once | Everything a shop records stays in the browser of one device ([where data is kept](docs/data-model.md#where-data-is-kept)). The backup file moves a shop to another device by hand |
| Taking the payment | The app builds a pay link and a QR code. The money moves in the customer's own UPI app, and the owner records the payment |
| Stock, billing and invoices | The specification asks for a credit ledger only. A delivery by item records what was given and its amount; it does not count stock |
| A ledger shared between phones on a round | One phone per round. The shop file hands the ledger from one phone to another |
| More than one item in an entry | Each entry holds one item. "Save and add another" records the next item of the same delivery as its own entry |
| The words of the delivery screens in all twelve languages | They are in English, Hindi, Telugu and Kannada; the other eight languages show these words in English. The Hindi, Telugu and Kannada words were not read by a native speaker |
| Paise in typed amounts | Typed amounts are whole rupees; paise in a shop file are kept |
| Looking up whether a number is on WhatsApp | No such lookup exists without a business account and a server. The owner answers after a hello message |

What the product does within its scope but only up to a point is listed under
[known limits](REPORT.md#known-limits).

## Success measures

| Measure | Target |
| --- | --- |
| The sample shop, with the date set to 15 November 2026 in the page address | Total outstanding 11,820 and every balance as the specification's sample gives it |
| A different shop loaded through the import box | Every total and balance correct |
| Every required item and every optional feature of the specification | Met, each shown by a test |
| Sideways scroll at 375 px | None, in every language |
| Light and dark | Every screen readable in both |
| A plain visit | No request to any host but the site itself |
| A visit without signal, after one visit with it | The app opens with its data |

The results on the live link are in [the report](REPORT.md#latest-results-on-the-live-link). Each
requirement is checked in [the specification check](SPEC-CHECK.md).

## Assumptions

- "Total outstanding" is the sum of every customer's balance, so money paid in advance lowers it. When some
  customers are in advance, a note under the total says how much is owed and how much is in advance. In the
  sample shop every balance is owed, so both readings give 11,820.
- A customer is identified by the 10 digit phone number. Numbers are Indian mobile numbers, and reminders are
  sent to +91.
- The owner has WhatsApp on the device, or can send an SMS.
- The owner sets the shop's own UPI ID to be paid by link or QR code. Until then reminders carry the balance
  only. The demo UPI ID is used for the made-up customers of the sample shop and for no one else.
- Voice entry and reading an amount from a screenshot need the internet. Everything else works without it.
- The browser keeps what the app stores, and is asked once to keep it when space is short; it may refuse. An owner who clears the browser's data, or uses a private window, loses
  the ledger unless a backup file was exported.

## Open questions

- Do shop owners type "Ravi gave 500" to mean a sale or a payment? Until this is watched in a real shop, the app asks.
- What is the credit unpaid, and the time spent on the notebook, before a shop starts using the app? Nobody has measured
  it yet, so no saving is claimed.

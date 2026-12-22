# Hisaab: report

This page describes version 1.8.0.0, the version on the live link.

## Status

| Part of the specification | Status |
| --- | --- |
| The nine required items | Met, all nine |
| The six ids kept stable for automated tests | In place, all six |
| Another shop loaded through the import box | Met; thirty other shops load and every figure matches |
| The seven optional features | Met, all seven |
| Phone at 375 px, and light and dark | Met |
| Live link | https://hisaab-hazel.vercel.app |

How each requirement is met is in [the specification check](SPEC-CHECK.md).

## Latest results on the live link

Version 1.8.0.0 was released on 22 December 2026. The full test, 58 suites, ran on a local copy first and all passed; the
last line of each is in [the record](evidence/last-full-local.txt). The short check of seven suites (`spec-strict`, `brief`,
`check`, `phone-import`, `offline`, `briefcheck`, `careful`) and the robot visit then passed on the live link. The `check`
estimate read 100 of 100. The full test was not run on the live link for this version.

Each test runs in a fresh browser and writes its result to a file in [evidence/](evidence/). The live results of the other
suites are from 20 December 2026, when 52 suites, the four phones, the robot visit at 1280 and 375 px and the results page
(54 of 54) ran on the live link and all passed. Delivery rounds are off until a shop switches them on, so the older suites
run with the switch off; they were also run once with the switch on for every shop, on a copy of the same files, and all
passed.

### The specification

| Test | What it covers | Result |
| --- | --- | --- |
| `brief` | Every required item of the specification | All pass |
| `spec-strict` | The published ids and "done when" lines read word for word, with the sample shop and a different shop with paise, a customer with no entries, an advance payment and a paid-up customer; a reload; a second fresh browser; a payment with a picture | All pass, 75 checks |
| `negative` | Wrong input and broken data: nine kinds of broken shop file over a loaded shop; a file with wrong rows inside (no phone, a short phone, a phone twice, an amount that is text, negative or missing, markup in a name and a note); the customer form with wrong names and phones; the entry form with zero, negative, missing and oversized amounts; a text file as the payment picture; a damaged stored ledger; wrong dates and addresses; quick entry with words it cannot use | All pass, 60 checks: the ledger and the total stay as they were, a message says why, no markup runs, the page stands |
| `check` | The stable ids, the optional features and the figures of generated shops | All pass; its estimate reads 100 of 100 |
| `single` | A hidden view keeps no copy of the entries: the first `img[data-shot]`, Edit or Delete in the page is the visible one, at 375 and 1280 px | All pass, 14 checks |
| `robot` | The live link as an automated test browser sees it, at 1280 and 375 px: no failed request, no console error, every displayed in-page link reached by a robot click | ROBOT OK |
| `run` | A second record of the same test | All pass |
| `sweep` | Other shops loaded and every figure compared | All pass, 30 shops |
| `final` | QR, remind all, undo of an import, search, CSV | All pass |
| `gaps` | Mobile and UPI checks, import of amounts and dates, CSV import | All pass |
| `critic` | A screenshot kept when Save is pressed at once; one clean balance per row | All pass, 14 checks |
| `contrast` | Text contrast after each action, in both themes | All pass |

### Features

| Test | What it covers | Result |
| --- | --- | --- |
| `quick` | Quick entry: the sentences it reads, fill and save | All pass |
| `voice` | Voice quick entry; each failure has its message | All pass, 15 checks |
| `voice-quiet` | Voice never ends in silence | All pass, 11 checks |
| `pay` | The tappable pay link in the reminder, and the pay page | All pass, 15 checks |
| `own-upi` | A shop with no UPI ID: no demo ID in any link, SMS, copied text, QR card or statement of its own customers; the button to the UPI ID box; both pay links back once an ID is saved; the line about privacy; twelve languages, 375 and 1280 px | All pass, 74 checks, on a local copy |
| `careful` | Quick entry that asks: quantities, dates, two amounts, who gave, the question readable at 375 and 1280 px, one save after the answer; a stored ledger that cannot be read; "Backup with pictures"; the date after midnight; the request to keep the ledger; a changed or stalled screenshot reader | All pass, 71 checks |
| `briefcheck` | "Check this app against the brief" on an empty shop: its place, nine PASS lines, the storage and the boxes put back, at 1280 px light and 375 px dark | All pass, 38 checks |
| `sendways` | SMS, pick a contact, copy the message | All pass, 16 checks |
| `wacheck` | The WhatsApp check of a new number | All pass, 19 checks |
| `customer` | Totals, call and chat links, change phone, delete with Undo | All pass, 36 checks |
| `profile` | Shop profile and the balance line | All pass, 36 checks |
| `shops` | Several shops on one device | All pass, 25 checks |
| `langs` | Nine languages loaded on demand; same figures in each | All pass, 25 checks |
| `names` | Names in the script of the nine newer languages | All pass, 33 checks |
| `rupees` | Typed amounts in whole rupees; imports with paise kept exactly | All pass |
| `guard` | Notices for a full or blocked browser store; picture limits | All pass, 48 checks |
| `assist` | Theme button, navigation, skip link, unknown name in quick entry | All pass, 38 checks |
| `offline` | One visit online, then offline: the app opens and the QR draws | All pass |
| `offline-all` | All twelve languages offline after one visit; the screenshot reader offline after one use | All pass |
| `backup` | The backup reminder: when it shows, "Not now", "Backup now", the last backup date, every language at 375 px | All pass |
| `local-assets` | Fonts and the QR library come from the site; no other host asked | All pass, 13 checks |
| `rounds` | The delivery rounds switch and its set-up: towns, routes, items with a unit and a price, customer types, the starting set-ups; with the switch off none of it shows | All pass, 42 checks |
| `outlets` | A route and a type on a customer; the Town and Route filter and the route total on Customers and Overdue; the first screen unchanged | All pass, 45 checks |
| `round` | Today's round: the owing outlets of a route longest unpaid first, "Collect before delivering", Collect, Deliver, Remind, back to the round after a save | All pass, 36 checks |
| `deliver` | A credit by item and quantity at the price of the day; "Save and add another"; Cash or UPI on a payment; a payment above the balance asked once; the shop file carries it | All pass, 38 checks |
| `changes` | Change notes: what an edited or deleted entry was, under the entry and in the Changes list; Undo removes the note; balances untouched | All pass, 24 checks |
| `lastline` | The last delivery line in the WhatsApp reminder, the receipt, SMS, pick a contact and Copy | All pass, 20 checks |
| `rounds-edges` | Delivery rounds beside the older features: quick entry after an item was chosen; a payment read from a picture with Paid by; change notes after a phone number change, a customer deleted and brought back, and a second shop; an item price with paise in the shop file | All pass, 26 checks |
| `try-rounds` | The README's "Try delivery rounds" steps, walked on the screen only in a fresh browser | All pass, 28 checks |
| `rounds-contrast` | Every text of the delivery rounds screens readable in light and dark, at 1280 and 375 px | All pass, 28 checks |

### Layout and look

| Test | What it covers | Result |
| --- | --- | --- |
| `phone-ledger` | The chat-style layout at four phone sizes | All pass, 147 checks |
| `desk-ledger` | The chat-style layout from 768 px up | All pass, 151 checks |
| `phone-import` | Nothing scrolls sideways at 375 px; a shop file without entries loads | All pass, 12 checks |
| `addons-width` | No sideways scroll with profile and shops, three languages, both themes | All pass, 54 checks |
| `layout` | The layout in every language and width | All pass, 7 checks |
| `nav` | Every navigation item opens its own view | All pass |
| `brand` | The look at 375 and 1280 px, light and dark; text size; tap targets | All pass, 184 checks |
| `review-fixes` | Search box, labels under the total, Record label, no demo UPI notice beside the reminders | All pass, 94 checks |
| `review-dec2` | An empty shop on every view, quick entry on an empty shop, the shop-file label and `#shop-name-input`, the skip link landing on the Customers card, placeholders in dark mode, at 375 and 1280 px, light and dark | All pass, 120 checks |
| `review-dec3` | Quick entry on an empty shop with no name typed: "Load sample shop" under the question loads the sample, at 375 and 1280 px, light and dark | All pass, 24 checks |
| `review-dec4` | Each of the first controls says what it did in the status line, still there 3 seconds later; the figures after "Load sample shop"; the paste box and its button on the first screen of an empty shop, one of each; every stable id, at 375 and 1280 px ([checks s29 to s34](TEST-RESULTS.md)) | All pass, 92 checks |
| `phones-live` | As four phones with touch taps, 320 to 412 px wide: light and dark, the skip link and "Load sample shop" each change the words on the page; the total and the balance of Ravi are on screen and still there after a reload; no sideways scroll; no failed request | All pass, 28 checks |
| `eye` | The browser window, not the whole page, shortly after each press from a fresh load: a screen and the first words on the page for each step | Screens kept for a look |
| `first-controls` | "Load sample shop" early on the page at five widths, light and dark; the top bar's button in three languages; words typed before loading filled afterwards; a first customer still starts at ₹0 | All pass, 76 checks |

Each record is the file `last-<test>-live.txt`. Which test proves which acceptance criterion is in
[the epics](docs/epics.md).

## Screens from the live link

Each requirement with its expected result, the figures the page showed and a screen is in
[the test results](TEST-RESULTS.md). The screens below follow a first visit.

Taken from the live link with `tests/screens-live.mjs` in the app repository, with `?today=2026-11-15`; each step is also
checked by the tests above.

| Step | Screen |
| --- | --- |
| A first visit: an empty ledger, with "Load sample shop" on the first screen | ![First visit](evidence/screens/hs-1-first-visit.png) |
| The sample shop: total outstanding ₹11,820, Ravi ₹670 | ![Sample shop](evidence/screens/hs-2-sample-shop.png) |
| Ravi's page: entries newest first, the reminder, the UPI link and QR code | ![Ravi's page](evidence/screens/hs-3-ravi-page.png) |
| The WhatsApp reminder the Remind link opens: name, balance, UPI pay link | ![Reminder](evidence/screens/hs-4-reminder-message.png) |
| A payment with a screenshot, still there after a reload | ![Payment screenshot](evidence/screens/hs-5-payment-with-screenshot.png) |
| Another shop pasted into the import box | ![Import](evidence/screens/hs-6-import-another-shop.png) |
| That shop after the import: its own customers and total | ![After import](evidence/screens/hs-7-after-import.png) |
| A phone at 375 px in the dark theme, with Hindi labels | ![Phone, dark, Hindi](evidence/screens/hs-8-phone-dark-hindi.png) |

## Requirement and feature map

Every requirement of the specification and every feature beyond it. R1 to R9 are required, B1 to B7 optional
and M is quality; N/A is a feature the specification does not ask for. "Pass" means a test record from the
live link proves it. "Yes" means the feature is there and no live record covers it by itself.

### Requirements of the specification

| Req | Feature | Result |
| --- | --- | --- |
| R1 | Add a customer with a name and a 10-digit phone | Pass |
| R2 | Add an entry: credit or payment, amount, date, note | Pass |
| R3 | Each balance, and the total outstanding at the top | Pass |
| R4 | Customer page lists entries, newest first | Pass |
| R5 | Payment screenshot shown on the entry | Pass |
| R6 | WhatsApp reminder with the name and the balance | Pass |
| R7 | Data still there after a reload | Pass |
| R8 | Import box for a shop file in the sample format | Pass |
| R9 | Works at 375 px | Pass |
| B1 | Overdue list sorted by days since the last payment | Pass |
| B2 | Edit and delete an entry | Pass |
| B3 | CSV export that matches the data | Pass |
| B4 | Search by name or phone | Pass |
| B5 | UPI pay link in the reminder | Pass |
| B6 | Hindi or Telugu labels | Pass |
| B7 | Reading the amount from the screenshot | Pass |
| M | Readable in light and dark | Pass |

### Features beyond the specification

| Req | Feature | Result |
| --- | --- | --- |
| N/A | Languages beyond Hindi and Telugu | Pass, twelve in all |
| N/A | Quick entry by typing or by voice | Pass |
| N/A | UPI QR code | Pass |
| N/A | Printable statement (PDF) | Yes |
| N/A | Remind all overdue customers in turn | Pass |
| N/A | Undo after a delete, an edit or an import | Pass |
| N/A | Works without signal after the first visit | Pass |
| N/A | Backup file (JSON) | Yes |
| N/A | Backup with pictures; an unread ledger kept for download | Yes |
| N/A | Import by choosing a file | Yes |
| N/A | Sample or demo shop in one tap | Yes |
| N/A | Overview figures beyond the total | Yes |
| N/A | Total unpaid for 30 days or more | Yes |
| N/A | The date the figures are for | Yes |
| N/A | Shop profile: owner, address, logo | Pass |
| N/A | Balance history line | Pass |
| N/A | More than one shop on the same phone | Pass |
| N/A | Customer page totals and days since the last payment | Pass |
| N/A | Call and WhatsApp chat links for a customer | Pass |
| N/A | Rename a customer and change the phone number | Pass |
| N/A | Delete a customer | Pass, with Undo |
| N/A | Note shortcuts | Yes |
| N/A | Initial of the name beside each customer | Yes |
| N/A | Names in the script of every language offered | Pass, twelve |
| N/A | Tappable pay link in the WhatsApp reminder | Pass |
| N/A | Other ways to send when WhatsApp refuses a number | Pass |
| N/A | WhatsApp check when a customer is added | Pass |
| N/A | A voice failure says why and offers another way to speak | Pass |
| N/A | Quick entry offers to add a name no customer has | Pass |
| N/A | Quick entry asks who gave, or which of two amounts | Yes |
| N/A | Typed money in whole rupees; a shop file's paise kept exactly | Pass |
| N/A | A question typed in words answered with the ledger's figures | Pass |
| N/A | A notice when the browser cannot keep a change | Pass |
| N/A | Chat-style layout on phone and desktop | Pass |
| N/A | Urdu right to left | Pass |
| N/A | Fonts and the QR library served from the site | Pass |
| N/A | Change notes: what an edited or deleted entry was | Pass |
| N/A | Delivery rounds: one switch per shop, with towns, routes, items and customer types | Pass |
| N/A | A route and a type on a customer; a Town and Route filter with the route total | Pass |
| N/A | Today's round, longest unpaid first, with Collect, Deliver and Remind | Pass |
| N/A | A delivery by item and quantity at the price of the day | Pass |
| N/A | Cash or UPI on a payment; a payment above the balance asked once | Pass |
| N/A | The last delivery in the reminder and the receipt | Pass |
| N/A | A check of the app in one press, on an empty shop | Pass |

## Known limits

- **Delivery rounds are for one phone at a time.** The round, like the ledger, is in one browser. A second
  person on the round needs the shop file handed over. A delivery does not count stock, and an entry holds one
  item; a delivery of two items is two entries, saved one after the other with "Save and add another".
- **The words of the delivery rounds screens are in four languages.** English, Hindi, Telugu and Kannada; the
  other eight languages show these words in English.
- **"Collect before delivering" is at 30 days.** There is no setting for it on the screen yet.

- **One browser, one ledger.** The data is in the browser of one device. It does not follow the owner to
  another phone, and it is lost if that browser's data is cleared, unless a backup file was exported first.
  The home screen reminds the owner when no backup was made in 7 days. The plain backup file does not hold
  the screenshots; "Backup with pictures" does. The browser is asked to keep the ledger when space is short, and may refuse.
- **Quick entry knows common words, not every sentence.** It reads figures, not number words such as "paanch sau", and asks when
  it cannot tell. The owner sees the filled form before "Save entry"; the send arrow saves a line it can read at once.
- **The screenshot reader needs one online use.** Until it has been used once with a signal, offline the
  picture is still attached and the amount is typed by hand.
- **Voice depends on the browser.** The microphone button shows only where the browser has speech
  recognition, and it needs the internet. Typing the same sentence always works.
- **Some features know three languages only.** Voice and screenshot reading work in English, Hindi and Telugu.
  Native digits are for Hindi and Telugu. The notices about a full browser store, an unread ledger, backups with pictures and whole rupees are
  in English, Hindi and Telugu, and show in English in the other nine languages.
- **No pay link without a UPI ID.** Until the shop saves its own UPI ID in Shop settings, reminders go with the
  balance only, and there is no QR code. The app says so and leads to the box.
- **The total is net of advances.** "Total outstanding" adds every balance, so a customer in advance lowers
  it; a note under it gives the amount owed and the amount in advance.
- **A reminder is opened, not sent.** The owner presses Send in WhatsApp for each one, also with "Remind all
  overdue".

## Not tested

- A real phone in a shop owner's hand; the tests run in a browser set to phone sizes.
- A real spoken entry. Voice is tested with a stand-in for the browser's speech service.
- Whether a real browser grants the request to keep the ledger. It is tested with a stand-in for the browser's answer.
- Reading the amount from a real UPI screenshot. It is tested on generated pictures only.
- A native speaker's read of the translations. The Hindi and Telugu texts were checked by translating them
  back into English and corrected, but no native speaker has read them yet; the other nine languages, and the
  newest notices such as the backup reminder, have had neither.
- Step 7 of the README's "Try it" (opening the app with no connection) was not tried again by hand on the
  live link; steps 1 to 6 were.
- Other browsers than the one the tests drive.
- The reminder with its last delivery line as it arrives in a chat. WhatsApp Web opened the link and offered
  its "Send message to" list, so the link is accepted; the message was not sent.
- A native speaker's read of the Hindi, Telugu and Kannada words of the delivery rounds screens. They were
  checked by translating them back into English, 105 lines in each language, and six were corrected; no native
  speaker has read them yet.

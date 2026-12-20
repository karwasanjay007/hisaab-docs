# Test results

Hisaab, checked at [hisaab-hazel.vercel.app](https://hisaab-hazel.vercel.app/) on 20 December 2026. **54 of 54 checks hold.**

Each check was done in a fresh browser on the live link. "What the page showed" is read from the page at that moment, and the screen was taken then.

- [The whole scope](#the-whole-scope): 18 items, each with the checks that show it.
- [The ledger in twelve languages](#the-ledger-in-twelve-languages).
- [Points raised, and what the page does now](#points-raised-and-what-the-page-does-now): 27 points, each checked again.
- [Each check with its screen](#each-check-with-its-screen).

To see the same shop yourself, press **Load sample shop** in the app.

## The whole scope

| No | What is asked | Shown by | Result |
| --- | --- | --- | --- |
| 1 | Add a customer with a name and a 10-digit phone number | [Add a customer](#add-a-customer), [A wrong phone number is refused](#a-wrong-phone-number-is-refused) | Holds |
| 2 | Add an entry, credit or payment, with amount, date and note | [Goods on credit](#goods-on-credit), [A payment](#a-payment) | Holds |
| 3 | Each customer's balance, and the total outstanding at the top | [Goods on credit](#goods-on-credit), [A payment](#a-payment), [The sample shop, in one click](#the-sample-shop-in-one-click), [A shop file with paise keeps its exact amounts](#a-shop-file-with-paise-keeps-its-exact-amounts) | Holds |
| 4 | A customer page with the entries, newest first | [Newest entry first](#newest-entry-first) | Holds |
| 5 | A payment can carry a screenshot, shown as a small picture | [A payment with its screenshot](#a-payment-with-its-screenshot) | Holds |
| 6 | A WhatsApp reminder for each customer with the name and the balance | [WhatsApp reminder](#whatsapp-reminder) | Holds |
| 7 | The data is still there after a reload | [Kept after a reload](#kept-after-a-reload), [A payment with its screenshot](#a-payment-with-its-screenshot) | Holds |
| 8 | A box that loads another shop from a JSON file | [Another shop](#another-shop), [The paste box](#the-paste-box) | Holds |
| 9 | It works on a phone 375 px wide | [On a phone](#on-a-phone) | Holds |
| 10 | Readable in light and dark | [Light and dark](#light-and-dark), [Text in the dark theme](#text-in-the-dark-theme) | Holds |
| 11 | An overdue list, sorted by days since the last payment | [Overdue list](#overdue-list) | Holds |
| 12 | Edit and delete an entry, with the balance worked out again | [Edit an entry](#edit-an-entry), [Delete an entry, and undo](#delete-an-entry-and-undo) | Holds |
| 13 | A CSV file that matches the data | [Entries as a CSV file](#entries-as-a-csv-file) | Holds |
| 14 | Search by name or phone | [Search](#search) | Holds |
| 15 | A UPI pay link in the reminder | [A UPI pay link in the reminder](#a-upi-pay-link-in-the-reminder) | Holds |
| 16 | Labels in Hindi and Telugu (twelve languages in all) | [The ledger in twelve languages](#the-ledger-in-twelve-languages) | Holds |
| 17 | The amount read from a payment screenshot | [The amount read from a payment screenshot](#the-amount-read-from-a-payment-screenshot) | Holds |
| 18 | Delivery rounds: today's round, and a delivery by item and quantity | [Today's round lists who to visit](#todays-round-lists-who-to-visit), [A delivery by item works out its amount](#a-delivery-by-item-works-out-its-amount), [An item price with paise is kept](#an-item-price-with-paise-is-kept) | Holds |

## The ledger in twelve languages

The sample shop, with each language chosen in turn from the list in the top bar. The words change; the figures must not.

| Language | Three of its labels | Figures | Result | Screen |
| --- | --- | --- | --- | --- |
| English | Record, Save entry, Shop settings | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-en.png) |
| Hindi | लिखें, एंट्री सेव करें, दुकान की सेटिंग | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-hi.png) |
| Telugu | రాయండి, ఎంట్రీ సేవ్ చేయండి, షాప్ సెట్టింగ్‌లు | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-te.png) |
| Bengali | লিখুন, এন্ট্রি সেভ করুন, দোকানের সেটিংস | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-bn.png) |
| Marathi | नोंदवा, नोंद सेव्ह करा, दुकानाची सेटिंग | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-mr.png) |
| Tamil | பதிவு, பதிவைச் சேமி, கடை அமைப்புகள் | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-ta.png) |
| Gujarati | લખો, એન્ટ્રી સેવ કરો, દુકાનનાં સેટિંગ | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-gu.png) |
| Kannada | ಬರೆಯಿರಿ, ಎಂಟ್ರಿ ಸೇವ್ ಮಾಡಿ, ಅಂಗಡಿ ಸೆಟ್ಟಿಂಗ್ | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-kn.png) |
| Malayalam | എഴുതുക, എൻട്രി സേവ് ചെയ്യുക, കട സെറ്റിംഗ്സ് | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-ml.png) |
| Punjabi | ਲਿਖੋ, ਐਂਟਰੀ ਸੇਵ ਕਰੋ, ਦੁਕਾਨ ਦੀ ਸੈਟਿੰਗ | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-pa.png) |
| Odia | ଲେଖନ୍ତୁ, ଏଣ୍ଟ୍ରି ସେଭ୍ କରନ୍ତୁ, ଦୋକାନ ସେଟିଂ | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-or.png) |
| Urdu | لکھیں, اندراج محفوظ کریں, دکان کی سیٹنگ | Total ₹11,820, Ravi ₹670, 8 customers | Holds | [Open](evidence/results/lang-ur.png) |

![The ledger in Hindi](evidence/results/lang-hi.png)

![The ledger in Telugu](evidence/results/lang-te.png)

## Points raised, and what the page does now

| No | Point | Shown by | Result |
| --- | --- | --- | --- |
| 1 | The link "Skip to the ledger" could not be clicked or reached | [The skip link](#the-skip-link) | Holds |
| 2 | The Overview button did nothing | [The Overview button](#the-overview-button) | Holds |
| 3 | The light and dark button did nothing | [Light and dark](#light-and-dark) | Holds |
| 4 | Text in the dark theme had not been checked on Record and Customers | [Text in the dark theme](#text-in-the-dark-theme) | Holds |
| 5 | Quick entry asked for a customer and did not fill the form | [Quick entry](#quick-entry), [Quick entry on an empty shop](#quick-entry-on-an-empty-shop) | Holds |
| 6 | After the sample shop was loaded, "No customer matches" stayed on screen | [Quick entry on an empty shop](#quick-entry-on-an-empty-shop) | Holds |
| 7 | The paste box was not found under its name | [The paste box](#the-paste-box) | Holds |
| 8 | A shop with a customer who has no entries had not been tried | [Another shop](#another-shop) | Holds |
| 9 | The sample shop, with ₹11,820 and Ravi at ₹670, was hard to find | [The sample shop, in one click](#the-sample-shop-in-one-click), [From any screen to the sample shop](#from-any-screen-to-the-sample-shop) | Holds |
| 10 | The note about the demo UPI ID stood beside the ledger | [The note about the UPI ID](#the-note-about-the-upi-id) | Holds |
| 11 | Adding a customer, saving an entry, a reminder and a screenshot had not been seen | [Add a customer](#add-a-customer), [Goods on credit](#goods-on-credit), [A payment with its screenshot](#a-payment-with-its-screenshot), [WhatsApp reminder](#whatsapp-reminder) | Holds |
| 12 | Entries kept after a reload had not been seen | [Kept after a reload](#kept-after-a-reload) | Holds |
| 13 | The UPI link, Overdue, search, the CSV file and the amount read from a screenshot had not been seen | [A UPI pay link in the reminder](#a-upi-pay-link-in-the-reminder), [Overdue list](#overdue-list), [Search](#search), [Entries as a CSV file](#entries-as-a-csv-file), [The amount read from a payment screenshot](#the-amount-read-from-a-payment-screenshot) | Holds |
| 14 | The labels in Hindi and Telugu had not been seen | [The ledger in twelve languages](#the-ledger-in-twelve-languages) | Holds |
| 15 | After "Load sample shop" the page changed but the figures were not shown | [The figures after "Load sample shop"](#the-figures-after-load-sample-shop) | Holds |
| 16 | "Skip to the ledger" and Overview showed no change when pressed | [A press says what it did: the skip link](#a-press-says-what-it-did-the-skip-link), [A press says what it did: Overview, already open](#a-press-says-what-it-did-overview-already-open) | Holds |
| 17 | The light and dark button showed no change when pressed | [A press says what it did: light and dark](#a-press-says-what-it-did-light-and-dark) | Holds |
| 18 | The paste box was not among the fields of the first screen | [The paste box on the first screen](#the-paste-box-on-the-first-screen) | Holds |
| 19 | The ids and attributes of the specification are all on the live link | [The ids of the specification](#the-ids-of-the-specification) | Holds |
| 20 | Words typed into the paste box changed nothing on the page | [Words typed into the paste box on an empty shop](#words-typed-into-the-paste-box-on-an-empty-shop) | Holds |
| 21 | A question typed into quick entry was not answered with the ledger's figures | [A question typed into quick entry](#a-question-typed-into-quick-entry) | Holds |
| 22 | A shop file with paise was rounded to whole rupees, so the balance was not the exact sum of its entries | [A shop file with paise keeps its exact amounts](#a-shop-file-with-paise-keeps-its-exact-amounts) | Holds |
| 23 | After "Load sample shop" the total and Ravi's row had not been seen on the page | [The sample shop, in one click](#the-sample-shop-in-one-click), [The figures after "Load sample shop"](#the-figures-after-load-sample-shop) | Holds |
| 24 | The WhatsApp link, the 9-digit refusal, an entry after a reload, the screenshot and the import box had not been seen | [WhatsApp reminder](#whatsapp-reminder), [A wrong phone number is refused](#a-wrong-phone-number-is-refused), [Kept after a reload](#kept-after-a-reload), [A payment with its screenshot](#a-payment-with-its-screenshot), [Another shop](#another-shop), [The paste box](#the-paste-box) | Holds |
| 25 | Quick entry used after an item was chosen saved the item's amount, not the typed one | [Quick entry after an item was chosen](#quick-entry-after-an-item-was-chosen) | Holds |
| 26 | A change note stayed with the old phone number | [A change note follows a new phone number](#a-change-note-follows-a-new-phone-number) | Holds |
| 27 | An item price with paise was rounded in the shop file | [An item price with paise is kept](#an-item-price-with-paise-is-kept) | Holds |

## Each check with its screen

### Add a customer

- **Done:** On an empty shop, add "Ravi Kumar" with the phone number 9000000101
- **Expected:** Ravi Kumar is on the list with a balance of ₹0
- **What the page showed:** The list holds 1 customer: R Ravi Kumar 9000000101 · 0 entries ₹0
- **Result:** holds

![Add a customer](evidence/results/s01.png)

### A wrong phone number is refused

- **Done:** Add a customer with the 9-digit number 900000010
- **Expected:** A message, and nobody is added
- **What the page showed:** Message: "Enter a 10 digit phone number, digits only.". Customers added: 0
- **Result:** holds

![A wrong phone number is refused](evidence/results/s02.png)

### Goods on credit

- **Done:** Add Ravi Kumar, then save ₹250 of goods on credit
- **Expected:** The balance of Ravi and the total both read ₹250
- **What the page showed:** Ravi: ₹250. Total outstanding: ₹250
- **Result:** holds

![Goods on credit](evidence/results/s03.png)

### A payment

- **Done:** In the sample shop, save a payment of ₹70 from Ravi
- **Expected:** Ravi goes from ₹670 to ₹600 and the total from ₹11,820 to ₹11,750
- **What the page showed:** Ravi: ₹670, then ₹600. Total outstanding: ₹11,750
- **Result:** holds

![A payment](evidence/results/s04.png)

### Kept after a reload

- **Done:** Save ₹250 on credit for Ravi, then reload the page
- **Expected:** Still ₹250
- **What the page showed:** After the reload, Ravi: ₹250
- **Result:** holds

![Kept after a reload](evidence/results/s05.png)

### The sample shop, in one click

- **Done:** Open the link and press "Load sample shop" in the top bar
- **Expected:** 8 customers, a total of ₹11,820, Ravi at ₹670
- **What the page showed:** Customers: 8. Total outstanding: ₹11,820. Ravi: ₹670
- **Result:** holds

![The sample shop, in one click](evidence/results/s06.png)

### Newest entry first

- **Done:** Open the page of Ravi Kumar in the sample shop
- **Expected:** The payment of ₹1,500 on 25 October is above the credit of ₹180 on 23 October
- **What the page showed:** The ₹1,500 payment is entry 1 and the ₹180 credit is entry 2 of 6
- **Result:** holds

![Newest entry first](evidence/results/s07.png)

### A payment with its screenshot

- **Done:** In the sample shop, save a payment of ₹100 from Ravi with a picture, then reload
- **Expected:** The picture is still there and Ravi owes ₹570
- **What the page showed:** After the reload, Ravi: ₹570. The picture is shown with the entry
- **Result:** holds

![A payment with its screenshot](evidence/results/s08.png)

### The amount read from a payment screenshot

- **Done:** Choose a payment picture that shows "₹ 500", with the amount box empty
- **Expected:** The amount box reads 500
- **What the page showed:** The amount box reads 500. The page says: "Read from the picture: a payment of Rs 500 to Lakshmi Provision Store. Check it before saving. Reading the picture more carefully…"
- **Result:** holds

![The amount read from a payment screenshot](evidence/results/s09.png)

### WhatsApp reminder

- **Done:** Read the Remind link of Ravi in the sample shop
- **Expected:** It opens WhatsApp to 91 9000000101 with the customer name and Rs 670 in the message
- **What the page showed:** https://wa.me/919000000101 with the message: Namaste Ravi Kumar, this is a reminder from Lakshmi Provision Store (fictional). Your balance is Rs 670. UPI pay link: (link) Pay by UPI: (link) Thank you.
- **Result:** holds

![WhatsApp reminder](evidence/results/s10.png)

### A UPI pay link in the reminder

- **Done:** Read the same reminder of every customer in the sample shop
- **Expected:** Each message has a upi://pay link with that customer's own balance
- **What the page showed:** 8 of 8 reminders carry a UPI link with the right amount: ₹3470, ₹2830, ₹2810, ₹1260, ₹670, ₹300, ₹250, ₹230
- **Result:** holds

![A UPI pay link in the reminder](evidence/results/s11.png)

### Another shop

- **Done:** Paste a different shop into Shop file: one customer who owes ₹300 and one with no entries
- **Expected:** Only that shop is shown: total ₹300, the second customer at ₹0
- **What the page showed:** Customers: 2. Total outstanding: ₹300. Kiran Das: ₹0
- **Result:** holds

![Another shop](evidence/results/s12.png)

### The paste box

- **Done:** Open Shop file and paste the sample shop into the box
- **Expected:** A text area with a visible label and a Load button; 8 customers after the press
- **What the page showed:** A text area (import-box) labelled "Paste a shop file (JSON, the format of the sample) and press Load" and a button (import-go) reading "Load shop". After the press: 8 customers. The page says: "Loaded Lakshmi Provision Store (fictional): 8 customers, 38 entries."
- **Result:** holds

![The paste box](evidence/results/s13.png)

### On a phone

- **Done:** Open the link at 375 px wide and press "Load sample shop"
- **Expected:** Nothing scrolls sideways on any of the main screens
- **What the page showed:** Widths: Record 375 px, Customers 375 px, Shop file 375 px, Ravi Kumar 375 px, Overview 375 px. Total outstanding: ₹11,820
- **Result:** holds

![On a phone](evidence/results/s14.png)

### Light and dark

- **Done:** Press the light and dark button in the sample shop
- **Expected:** The colours change
- **What the page showed:** The page went from rgb(246, 241, 231) to rgb(15, 28, 42)
- **Result:** holds

![Light and dark](evidence/results/s15.png)

### Text in the dark theme

- **Done:** Measure every piece of text on Record and on Customers in the dark theme
- **Expected:** The lowest contrast is 4.5 to 1 or more
- **What the page showed:** Record: 70 texts, lowest 5.5 to 1. Customers: 64 texts, lowest 5.5 to 1
- **Result:** holds

![Text in the dark theme](evidence/results/s16.png)

### Overdue list

- **Done:** Open Overdue in the sample shop, with the date set to 15 November 2026
- **Expected:** The people who owe, the longest without paying first
- **What the page showed:** 8 customers, days in order: 61, 44, 43, 42, 27, 27, 24, 21. First: 61 days Prakash Rao30+ days Last paid 15 Sept 2026 ₹230
- **Result:** holds

![Overdue list](evidence/results/s17.png)

### Edit an entry

- **Done:** In the sample shop, change the newest entry of Sunita to ₹1,000 and save
- **Expected:** The balance and the total are worked out again
- **What the page showed:** The entry was − ₹950. Sunita: ₹3,470, then ₹3,420. Total: ₹11,820, then ₹11,770
- **Result:** holds

![Edit an entry](evidence/results/s18.png)

### Delete an entry, and undo

- **Done:** Delete the newest entry of Sunita, then press Undo
- **Expected:** The balance is worked out again, and Undo brings the entry back
- **What the page showed:** Sunita: ₹3,470. After the delete: ₹4,420 ("Entry deleted."). After Undo: ₹3,470
- **Result:** holds

![Delete an entry, and undo](evidence/results/s19.png)

### Entries as a CSV file

- **Done:** Press Export entries in the sample shop
- **Expected:** A CSV file with every entry
- **What the page showed:** hisaab-lakshmi-provision-store-fictional-entries.csv, 38 entries (the shop has 38), first line: date,name,phone,type,amount,note,has_screenshot
- **Result:** holds

![Entries as a CSV file](evidence/results/s20.png)

### Search

- **Done:** Search the sample shop for "ravi", then for "0102"
- **Expected:** Only the matching customer shows, by name and by phone number
- **What the page showed:** "ravi" shows 9000000101. "0102" shows 9000000102
- **Result:** holds

![Search](evidence/results/s21.png)

### Quick entry

- **Done:** In the sample shop, type "Sunita 500 udhaar" and press Fill
- **Expected:** The form holds Sunita Devi, 500 and goods on credit, before anything is saved
- **What the page showed:** The form holds: Sunita Devi · 9000000102, 500, credit. The page says: "Filled: Sunita Devi, gave ₹500. Check it, then press Save entry." The total is still ₹11,820
- **Result:** holds

![Quick entry](evidence/results/s22.png)

### Quick entry on an empty shop

- **Done:** On an empty shop, type "Sunita 500 udhaar", press Fill, then "Load sample shop and fill"
- **Expected:** The page offers the sample shop, loads it and fills the form
- **What the page showed:** First: "Which customer? Say the name, for example: Sunita 500 udhaar." with the button "Load sample shop and fill". After it: Sunita Devi · 9000000102, 500, credit
- **Result:** holds

![Quick entry on an empty shop](evidence/results/s23.png)

### From any screen to the sample shop

- **Done:** On an empty shop, open Record, Customers, Overdue and Shop file
- **Expected:** Each offers "Load sample shop" on its first screen
- **What the page showed:** Record: offered, Customers: offered, Overdue: offered, Shop file: offered
- **Result:** holds

![From any screen to the sample shop](evidence/results/s24.png)

### The Overview button

- **Done:** From Shop file, press Overview in the menu
- **Expected:** The overview shows, with the total and the customers
- **What the page showed:** Shop file showed 0 customers. After the press: 8 customers, and the total reads ₹11,820
- **Result:** holds

![The Overview button](evidence/results/s25.png)

### The skip link

- **Done:** In the sample shop, press Tab, then Enter; then click the link with the mouse
- **Expected:** "Skip to the ledger" is the first stop and is shown; both ways lead to the customers
- **What the page showed:** Tab landed on "Skip to the ledger", shown on screen. After Enter the Customers card had the focus: yes. After a click: yes
- **Result:** holds

![The skip link](evidence/results/s26.png)

### The note about the UPI ID

- **Done:** Look for the UPI setup note on the overview, on a customer page and in the Shop settings card
- **Expected:** It is inside the Shop settings card and nowhere else
- **What the page showed:** Outside the Shop settings card: 0 on the overview, 0 on a customer page. Inside the card: "Demo UPI ID in use. Put your shop's own UPI ID here before sending real reminders."
- **Result:** holds

![The note about the UPI ID](evidence/results/s27.png)

### No failed request

- **Done:** A visit that loads the sample, saves an entry, opens five screens and changes the language, with every request and the browser log watched
- **Expected:** No request answered 400 or above, and no error in the log
- **What the page showed:** 54 requests, 0 failed or logged as errors
- **Result:** holds

![No failed request](evidence/results/s28.png)

### A press says what it did: the skip link

- **Done:** On a phone, press "Skip to the ledger" and read the page 3 seconds later
- **Expected:** The words on the page have changed: a status line, the first text of the page, names the place the link went to
- **What the page showed:** Status line, first on the page and still there after 3 seconds: "Skip to the ledger ✓ Customers". The keyboard focus is on the Customers card
- **Result:** holds

![A press says what it did: the skip link](evidence/results/s29.png)

### A press says what it did: light and dark

- **Done:** On a phone, press the light and dark button and read the page 3 seconds later
- **Expected:** The colours change, and the status line says which theme is on
- **What the page showed:** Status line, first on the page and still there after 3 seconds: "Dark theme on". Page colour rgb(246, 241, 231) became rgb(15, 28, 42); the button reads as pressed
- **Result:** holds

![A press says what it did: light and dark](evidence/results/s30.png)

### A press says what it did: Overview, already open

- **Done:** On a phone, press Overview while Overview is showing
- **Expected:** The status line says "Overview"
- **What the page showed:** Status line, first on the page and still there after 3 seconds: "Overview"
- **Result:** holds

![A press says what it did: Overview, already open](evidence/results/s31.png)

### The figures after "Load sample shop"

- **Done:** On a phone, open the link and press "Load sample shop" on the first screen
- **Expected:** The status line gives 8 customers and ₹11,820, and the screen shows the total, Ravi at ₹670 and 8 customers
- **What the page showed:** Status line, first on the page: "Shop loaded. 8 Customers · Total outstanding ₹11,820". Total outstanding ₹11,820, Ravi ₹670, 8 customers
- **Result:** holds

![The figures after "Load sample shop"](evidence/results/s32.png)

### The paste box on the first screen

- **Done:** On a phone, open the link with an empty shop; without scrolling, find the paste box and its button, paste the sample file and press the button
- **Expected:** #import-box and #import-go are inside the first screen, and the pasted shop loads
- **What the page showed:** Paste box inside the first screen: yes; its button: yes; one of each on the page. After the paste: "Shop loaded. 8 Customers · Total outstanding ₹11,820", total ₹11,820, 8 customers
- **Result:** holds

![The paste box on the first screen](evidence/results/s33.png)

### The ids of the specification

- **Done:** Load the sample shop and count each id and attribute the specification names
- **Expected:** Each is on the page
- **What the page showed:** #total-outstanding 1, customer rows 8 each with a balance, reminder links 8, #import-box 1, #import-go 1, #shot-input 1. Ravi's reminder link starts https://wa.me/919000000101?text=Na
- **Result:** holds

![The ids of the specification](evidence/results/s34.png)

### Words typed into the paste box on an empty shop

- **Done:** On a phone, open the link with an empty shop and type "What is the total outstanding?" into the paste box
- **Expected:** The status line answers with the sample shop's figures: 8 customers, ₹11,820, and Ravi Kumar owes ₹670
- **What the page showed:** Status line: "This shop is empty: total outstanding ₹0, 0 customers. The sample shop has 8 customers and a total outstanding of ₹11,820; Ravi Kumar owes ₹670. Press "Load sample shop" to open it.". Customers in the shop afterwards: 0
- **Result:** holds

![Words typed into the paste box on an empty shop](evidence/results/s35.png)

### A question typed into quick entry

- **Done:** Load the sample shop, type "How much does Ravi owe?" into quick entry and send it
- **Expected:** The status line answers that Ravi Kumar owes ₹670
- **What the page showed:** Status line: "Ravi Kumar owes ₹670 (9000000101). Total outstanding ₹11,820, 8 customers.". The total is still ₹11,820
- **Result:** holds

![A question typed into quick entry](evidence/results/s36.png)

### A shop file with paise keeps its exact amounts

- **Done:** Paste a shop with one customer: ₹1,234 on credit, a payment of ₹234 and ₹75.5 on credit
- **Expected:** The balance and the total both read ₹1,075.5
- **What the page showed:** Customers: 1. Anil Shah: ₹1,075.5. Total outstanding: ₹1,075.5
- **Result:** holds

![A shop file with paise keeps its exact amounts](evidence/results/s37.png)

### Today's round lists who to visit

- **Done:** Load the sample shop, switch delivery rounds on with a town, a route and three customers on it, then open Today's round
- **Expected:** The round lists those customers with what each owes, and its total
- **What the page showed:** The round shows 3 customers, among them Ravi Kumar, Sunita Devi, Mohd Irfan. Market Road: 3 outlets owe ₹6,950
- **Result:** holds

![Today's round lists who to visit](evidence/results/s38.png)

### A delivery by item works out its amount

- **Done:** With delivery rounds on, choose a customer, the item Grain at ₹240 a kg and 5 kg, and save
- **Expected:** The amount is 1200, worked out and not typed, and the balance rises by ₹1,200
- **What the page showed:** Amount box: 1200 (worked out). Ravi Kumar: ₹670 before, ₹1870 after. Saved as 5 kg at ₹240, note "Grain 5 kg"
- **Result:** holds

![A delivery by item works out its amount](evidence/results/s39.png)

### Quick entry after an item was chosen

- **Done:** With Grain and 5 kg chosen (amount 1200), type another customer's name with "300 udhaar" into quick entry
- **Expected:** The form takes 300 from the sentence and the item is cleared
- **What the page showed:** Before: 1200. After quick entry the form reads Sunita Devi · 9000000102, amount 300, item none
- **Result:** holds

![Quick entry after an item was chosen](evidence/results/s40.png)

### A change note follows a new phone number

- **Done:** Edit an entry of a customer, then change that customer's phone number
- **Expected:** The customer page under the new number still shows the Changes list and the note under the entry
- **What the page showed:** The page is #/c/9111111111. Changes list: 1 line ("Editedwas ₹250 credit of 27 Sept 2026 · groceries20 Dec 2026, 11:50"). Note under the entry: 1
- **Result:** holds

![A change note follows a new phone number](evidence/results/s41.png)

### An item price with paise is kept

- **Done:** With the item Green Tea at ₹62.50 a packet, save 2 packets, then download the shop file
- **Expected:** The entry is ₹125 and the shop file carries the price 62.5
- **What the page showed:** Amount box: 125. Saved: ₹125 for 2 packets at ₹62.5
- **Result:** holds

![An item price with paise is kept](evidence/results/s42.png)

# Hisaab: architecture

This page describes version 1.8.0.0, the version on the live link.

Hisaab is a shop credit ledger that runs as one web page in the browser. The site is a set of static files:
HTML, CSS and plain JavaScript, with no framework and no build step. Hisaab has no server of its own:
everything a shop records stays in the browser of the device, in `localStorage`
([where data is kept](docs/data-model.md#where-data-is-kept)). The hosting only hands out the files. Three
things do reach another party, each only when the owner uses that feature; they are listed under
[Security and privacy](#security-and-privacy).

## Context

![Hisaab system context](docs/diagrams/c4-context.svg)

The shop owner opens the site in a browser on a phone or a computer. The customer never opens the ledger: the
customer gets a message in WhatsApp or by SMS, and pays through a UPI app. Hisaab does not send a message
itself. It builds a link, the owner taps it, and the other app opens with the text or the payment filled in.

## Containers

![Hisaab containers](docs/diagrams/c4-container.svg)

Everything inside the boundary runs in the owner's browser.

- The ledger page: `index.html` with `app.js`, which holds the state, the sums, the routes and the forms.
- The add-on scripts, loaded after `app.js`, each adding one feature to the page.
- The pay page `pay.html`, a separate small page that a reminder links to.
- The service worker `sw.js` with its cache, for use offline.
- `localStorage`, the only place the shop's records are kept.

## Components

![Hisaab components](docs/diagrams/c4-component.svg)

`app.js` is one script. Its parts are: start, state and ledger, text and names, drawing, routes, the entry and
customer forms, quick entry and voice, reminders and pay links, QR, statement, import and export, screenshot,
theme, and the add-on hook.

### How add-ons hook into `app.js`

`app.js` ends by setting `window.Hisaab`. Every add-on begins by reading it and stops at once if it is not
there, so the ledger works without any of them.

- An add-on listens with `Hisaab.on(name, fn)`. The events are `render` (after every draw), `statement` (after
  a statement is built), `imported` (after a shop is loaded) and `export` (the backup object, before it is
  downloaded, so an add-on can add fields). Each listener runs inside `try/catch`, so a fault in one add-on
  does not stop the ledger.
- It reads and changes the shop through `state()`, `replace(next)`, `save` and `render()`.
- It reads the sums through `balances()`, `overdue()` and the frozen `ledger` object, and the text through
  `text(key, vars)`, `lang()`, `addLanguage(code, table)` and `quickWords(...)`.
- An add-on can offer its own functions to the others the same way: `rounds.js` sets `Hisaab.rounds` (`get()`,
  `tr()`, `units`, `on()`), and `outlets.js`, `round.js`, `deliver.js` and `lastline.js` read the delivery
  set-up through it. Delivery rounds and change notes use only the `render`, `imported` and `export` events,
  and `app.js` holds no line about them.
- `window.hisaabParseQuick(text)` returns what quick entry understood from a sentence
  ([its shape](docs/schema/quick-entry-result.schema.json)). `app.js` hands the sentence to `window.HisaabCareful.read()`
  first; without `careful.js` its own reader answers alone.

The routes are hash routes: `#/` for the overview, `#/s/<section>` for one section (`record`, `customers`,
`overdue`, `recent`, `add`, `data`, `settings`) and `#/c/<10 digits>` for one customer. `round.js` adds
`#/s/round` for Today's round; while delivery rounds are switched off that address opens the overview. What a
person does on each screen is in [the journeys](docs/journeys.md).

## Add-ons

![Hisaab add-ons](docs/diagrams/c4-addons.svg)

The add-on scripts are loaded after `app.js`. The picture shows what each one adds, which events it listens
to, and which of them touch `localStorage` or the language files.

## The files

`index.html` loads the style sheets in this order: `fonts/fonts.css`, `styles.css`, `profile.css`,
`shops.css`, `extras.css`, `customer.css`, `polish.css`, `brand.css`, `compact.css`, `backup.css`, `reach.css`,
`seen.css`, `rounds.css`, `briefcheck.css`. It loads the scripts at the end of the body in this order: `sample.js`, `app.js`, `profile.js`,
`shops.js`, `langs.js`, `extras.js`, `customer.js`, `names.js`, `sendways.js`, `wacheck.js`, `assist.js`,
`guard.js`, `compact.js`, `reach.js`, `seen.js`, `shotdate.js`, `shotread.js`, `answer.js`, `rounds.js`, `outlets.js`, `round.js`, `deliver.js`, `changes.js`, `lastline.js`,
`careful.js`, `backup.js`, `briefcheck.js`.

| File | Job |
| --- | --- |
| `index.html` | The one page: top bar, left navigation, home view, customer view, phone bottom bar, More sheet, the status line (`#toast`, the first text after the skip link), print area. An inline script sets the theme from `hisaab.theme` before the page draws |
| `pay.html` | The pay page a reminder links to. It has its own inline style and script, links `fonts/fonts.css` and `brand.css`, and builds a `upi://pay` link from the part of the address after `#` |
| `app.js` | The ledger: text in English, Hindi and Telugu, name transliteration, state, storage, import (JSON and CSV), balances, overdue, drawing, routes, quick entry, voice, screenshot, export, statement, theme, and `window.Hisaab` |
| `sample.js` | A copy of the sample shop, used when `sample-data.json` cannot be fetched |
| `sample-data.json` | The sample shop "Lakshmi Provision Store (fictional)": 8 customers, 38 entries |
| `profile.js`, `profile.css` | Shop profile (owner, address, logo) and the "Balance over time" chart on the customer page. Hooks: `render`, `statement`, `imported`, `export` |
| `shops.js`, `shops.css` | More than one shop on one device. Hooks: `render`, `imported`, and the browser's `storage` event |
| `langs.js` | Adds nine languages to the language box and fetches a language file from `i18n/` when one is chosen |
| `extras.js`, `extras.css` | Note shortcut chips, the overdue total line, the date the figures are for. Hook: `render` |
| `customer.js`, `customer.css` | "More for this customer": totals, call, WhatsApp chat, change phone number, delete with undo. Hook: `render` |
| `names.js` | A customer's name written in the script of the nine newer languages. It sets `Hisaab.nameIn`, which `app.js` calls |
| `sendways.js` | "Other ways to send" a reminder (SMS, choose a contact, copy), the sample number note. Hook: `render` |
| `wacheck.js` | The WhatsApp check of a customer's number. Hooks: `render`, `imported` |
| `assist.js` | The theme button says which theme is on, the navigation says which view, the skip link moves the focus to the Customers card, quick entry offers to add an unknown name; the skip link, the theme button, a navigation item for the view already open, the home link and links that open a new tab each put a line in the status line. It listens on the page after the app's own listeners |
| `seen.js`, `seen.css` | While the shop has no customers, the paste box (`#import-box`), its label, its button (`#import-go`) and its message move into the empty-shop line on the first screen; once there is a customer they move back to the "Load a shop" card. The same elements are moved, so each id stays single. Enter in the paste box with one line presses "Load shop". The status line's width, wrapping and pass-through. Hook: `render` |
| `answer.js` | A question or plain words (no digits, not a shop file) typed into the paste box (`#import-box`) or quick entry (`#quick-input`) are answered in the status line with the ledger's own figures: the total outstanding, the number of customers, and the balance of a customer whose name is in the words. On an empty shop the answer says so and gives the sample shop's figures, worked out from the sample file by the ledger's balance function. Nothing is saved. It listens to the boxes' input, the "Load shop" button and the quick-entry form |
| `shotdate.js` | The date picker for a picture's text: "28 Nov 2026", "Nov 28, 2026", "28/11/2026", "28-11-26", "2026-11-28", "28 Nov, 3:20 pm"; never a date after today. `shotread.js` uses it | Nothing |
| `shotread.js` | A bill or a payment receipt is read as a whole. It takes the reader's text from the page event `hisaab:shot-text`; unless that is a clear payment receipt it reads the picture twice more (scattered text, then one block) and keeps where each word is. It decides the kind (receipt or bill), the amount (receipt: the amount shown most often, never one in an offer line; bill: the number beside "Grand Total", else the amount with a rupee sign, else beside "Total"), the date, the other party and the UTR or invoice number, fills Amount, Date and Note where the owner has not typed, says what it read in one line, and offers "You gave (credit)" for a bill as a button | Nothing; it changes only the boxes of the open entry form |
| `rounds.js`, `rounds.css` | Delivery rounds for a shop that delivers on credit along routes. The block in Shop settings with the switch "Use delivery rounds in this shop", off by default; the lists of towns, routes, items with prices and customer types; three starting set-ups (tea agency, milk round, general delivery); the words of all six delivery files in English, Hindi, Telugu and Kannada. It sets `Hisaab.rounds`. `rounds.css` styles all six. Hooks: `render`, `imported`, `export` |
| `outlets.js` | Route and Type in "Add a customer" and in the customer's details, the place line on the customer page, and the Town and Route filter with the route's total on the Customers and Overdue views. The overview is left as it is. Hooks: `render`, `imported` |
| `round.js` | Today's round, the view at `#/s/round` with its item in the navigation and in the More sheet: the chosen route's customers who owe, longest unpaid first, each with Collect, Deliver and Remind, and the way back to the round after a save. Hook: `render` |
| `deliver.js` | On a credit: Item delivered and Quantity, the amount worked out as quantity times price, "Save and add another". On a payment: Paid by Cash or UPI, and one warning before a payment above the balance is saved. Hooks: `render`, `imported`, `export`, the entry form's submit |
| `changes.js` | Change notes, in every shop: what an entry was before its type, amount or date was edited or it was deleted, the line "Changed from ..." under an edited entry and the Changes card on the customer page. Hooks: `render`, `imported`, `export` |
| `lastline.js` | Adds the line "Last delivery: ..." before the pay link in the reminder and the receipt, on every link that carries them. Hook: `render` |
| `reach.js`, `reach.css` | The empty-shop line at the top of every view (`#reach-empty`) with "Load sample shop" and "Add a customer"; on an empty shop, quick entry's message brought into view with "Load sample shop and fill", or "Load sample shop" when no name was typed; "Load sample shop" in the top bar from 1024 px while the shop is empty (`#top-load-sample`); words typed before the sample was loaded read again after it; the visible label of the shop-file box; on a phone the one-line top bar and the solid quick-entry dock; the toast above the quick-entry bar. Hook: `render` |
| `guard.js`, `guard.css` | Storage full or blocked notices, the imported picture limit, the date kept on an edit, typed amounts in whole rupees, the one-tap offer to round stored amounts with paise (a shop file keeps its exact amounts). Hooks: `render`, `imported`, the entry form's submit. `guard.js` adds the link to `guard.css` itself |
| `compact.js`, `compact.css` | The compact chat layout: quick entry pill, the "+" menu, the summary strip on a phone, the right panel on a desktop, right to left for Urdu. Hook: `render` |
| `backup.js`, `backup.css` | The backup reminder: the notice at the end of the Customers card, "Last backup" under the export buttons, the key `hisaab.backup`. Hooks: `render`, `export` |
| `careful.js` | Quick entry: keeps quantities and dates out of the amount, adds up "2 hazar 500", and marks a line that needs a question (two amounts, or who gave). The notice and download for a stored ledger that could not be read (`app.js` keeps its text under `hisaab.v1.unread`), "Backup with pictures", the new day in an untouched entry form, and the one request to the browser to keep the ledger. Its notice is styled in `guard.css`. Hooks: `render`, the entry form's submit; it sends the `export` event |
| `briefcheck.js`, `briefcheck.css` | "Check this app against the brief", placed right after "Load sample shop": in the empty-shop line from 768 px, and below 768 px after the Customers card's `#load-sample-home`, so that on a phone nothing above it moves; and its results list (`#brief-check`), the first thing after the skip link, hidden until a press. One press keeps a copy of the browser storage and of the boxes it will type into, then drives the app's own controls: the paste box and "Load shop" with the sample shop and with a second shop, "Add customer" with a 9 digit phone and then a right one, a credit, a payment with a picture made in the page (`#shot-input`); it reads the rows, the total, the WhatsApp link and the stored shop (`hisaab.v1`) and writes one PASS or FAIL line per step. At the end it writes the copy back with `Hisaab.replace` and the storage, and checks that the storage is exactly what it was before the press. Hooks: none; it uses `window.Hisaab` |
| `styles.css` | Base styles, light and dark, print |
| `polish.css` | Layout fixes for long labels at every width |
| `brand.css` | Brand colours and fonts: Fraunces for headings, Inter for body text |
| `sw.js` | The service worker (offline) |
| `manifest.webmanifest` | The name, colours and icon used when the site is installed on a home screen |
| `icon.svg`, `brand-mark.svg` | The app icon and the brand mark in the top bar |
| `vendor/` | `qrcode.min.js`, the QR library, with its licence file. Loaded when a QR code or a statement is first drawn |
| `fonts/` | `fonts.css` and 16 `.woff2` files (Fraunces, Inter, Baloo 2, Noto Sans, Noto Sans Devanagari, Noto Sans Telugu), with their licence texts |
| `i18n/` | 12 JSON files, one per language: `en`, `hi`, `te`, `bn`, `mr`, `ta`, `gu`, `kn`, `ml`, `pa`, `or`, `ur` |

Why each technology was chosen is in [the tech stack](TECH-STACK.md#choices).

## Hosting

![Hisaab deployment](docs/diagrams/deployment.svg)

The site is served as static files from `https://hisaab-hazel.vercel.app`. There is no build step, no rewrite
rule, no function and no server code, and the code reads no environment variable. A `.vercelignore` file keeps
the specification, the brand folder, the tests and the notes out of the deploy. How to run and release it is in
[the implementation plan](IMPLEMENTATION-PLAN.md).

## Offline

`sw.js` is registered when the page loads on https or on localhost. Its cache is named `hisaab-v38`; older
caches are deleted when a new worker takes over, except the reader's cache `hisaab-reader-v1`.

- It answers every GET for the site's own files from the network first, keeps a copy of each good answer, and
  uses the last copy when the network fails. A page request with no copy gets `index.html`.
- On install it precaches 78 entries: the page, `pay.html`, every script and style sheet in the table above,
  `sample-data.json`, the manifest, the two SVG files, `vendor/qrcode.min.js`, `fonts/fonts.css`, the 16
  font files and the 12 `i18n/` files, so every language works offline from the first visit.
- The screenshot reader (Tesseract.js, its worker, its core and its language data, from `cdn.jsdelivr.net`)
  is asked for from the network first, and each good answer is kept in a second cache, `hisaab-reader-v1`. A
  new release does not delete it, so after one use with a signal the reader also works offline.

| Works offline after one visit online | Does not work offline |
| --- | --- |
| Opening the app with its data, recording, editing, search, balances, overdue | Reading the amount from a screenshot before the reader was used once with a signal. The picture is still attached |
| The QR code and the statement | Voice entry: the browser's speech service needs the internet |
| Import and export | Delivery of a reminder: WhatsApp and SMS need their own connection |
| All twelve languages, and reading a screenshot's amount once the reader was used with a signal | |

## Security and privacy

- There is no account, no sign-in, no analytics and no form posted anywhere. The code makes no request to
  another host except the one named below.
- What leaves the device, and when:
  1. When a screenshot is chosen, the browser fetches the screenshot reader (Tesseract.js 5.1.1) from
     `cdn.jsdelivr.net`, and the reader fetches its own engine and language data; the service worker keeps a
     copy for use offline. The browser checks the reader's script against a fixed fingerprint (`integrity`) and
     does not run a changed one. The picture itself is read in the browser.
  2. When the microphone button is pressed, the browser's speech service is used. In most browsers this sends
     the spoken audio to the browser maker.
  3. When the owner taps a link, another app or tab opens: WhatsApp (`https://wa.me/...`), SMS (`sms:`), the
     dialer (`tel:`), a UPI app (`upi://pay`) or `https://sai4b.com`. A reminder holds the customer's name,
     the shop name, the balance, the UPI ID and the pay links, and goes only when the owner presses Send in
     that app. [The link formats](docs/schema/links.md) are on their own page.
- The link to `pay.html` carries the shop, the customer's name, the UPI ID and the amount after `#`, a part of
  an address that a browser does not send to a server.
- Text from the owner and from imported files is escaped before it is drawn. Exported CSV cells that start
  with `=`, `+`, `-`, `@`, a tab or a return get a leading `'`, so a spreadsheet does not run them as a
  formula.
- Anyone who can open the browser on the device can read the ledger; there is no lock inside the app.

## Accessibility

A skip link moves the focus to the Customers card (`#sec-customers`), scrolls it into view (smoothly unless
reduced motion is set) and shows a focus ring there for about 2 seconds. It shows at the top on keyboard focus;
at rest, where the browser can anchor it, it is a transparent 44 px square over the ledger's top corner, so a
pointer can click it too. In the dark theme, placeholders meet a contrast of 4.5 to 1. Every press says in words what it did, in one status line (`#toast`, `role="status"`) that is the first text
of the page after the skip link. It is drawn at the bottom of the screen, lets presses pass through to the controls
under it, and stays until the next press or key, or for up to 60 seconds. `assist.js` puts a line there for the
skip link, the theme button ("Dark theme on" or "Light theme on"), a navigation item for the view already open, the
home link and links that open a new tab, the WhatsApp reminder included. The "+" menu is a menu for assistive tools, with arrow keys, Home, End and Escape.
The app follows the device's light or dark setting until the owner chooses, and respects reduced motion.

## Languages

Twelve languages. English, Hindi and Telugu are inside `app.js`; Bengali, Marathi, Tamil, Gujarati, Kannada,
Malayalam, Punjabi, Odia and Urdu are each one file in `i18n/`, fetched when chosen. Each language file has
265 text keys in seven groups: `core` 163, `profile` 15, `shops` 15, `customer` 38, `extras` 10, `compact` 19, `backup` 5.
A missing key falls back to English. The messages of `guard.js` and `careful.js` exist in English, Hindi and Telugu only. The
words of delivery rounds and change notes are in a table inside `rounds.js`, in English, Hindi, Telugu and
Kannada; the other eight languages show them in English.

Urdu is written right to left: `compact.js` sets `dir="rtl"` on the page, and mirrors the arrow keys and the
position of the "+" menu. Amounts and balances keep their left-to-right order. Hindi and Telugu digits are an
option in Shop settings. Voice entry and screenshot reading have language codes for English, Hindi and Telugu.

## Layout breakpoints

| Width | Layout (`compact.js`, `compact.css`) |
| --- | --- |
| Up to 767 px | Phone: the quick entry pill is fixed at the bottom with a "+" button and a send button, the bottom bar, a one-row summary under the total |
| 768 px and up | Desktop: left navigation, the quick entry pill at the bottom of the main column with its own "+" |
| 1200 px and up | A right panel holds the entry form, Overdue and Recent entries, each list with a filter box |

`styles.css` and `polish.css` add finer steps for very narrow phones, wide screens and print.

## Known risks

See [known limits](REPORT.md#known-limits).

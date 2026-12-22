# Hisaab: data model

This page describes version 1.8.0.0, the version on the live link.

## Where data is kept

Hisaab has no server of its own: everything a shop records stays in the browser of the device. There is no
database, no account, no IndexedDB, no session storage and no cookie.

| What | Where exactly | Who can read it | How long it stays | When the browser's storage is cleared |
| --- | --- | --- | --- | --- |
| The open shop: its name, UPI ID, profile, customers, entries and screenshots, its delivery set-up and its change notes | `localStorage` key `hisaab.v1`, in the browser on the device | Anyone who can open that browser on that device. Nobody else | Until the owner deletes it, loads another shop over it, or clears the browser | Lost. Only an exported file brings it back |
| The other shops, when the owner keeps more than one | `localStorage` key `hisaab.shops` | The same | Until the shop is removed | Lost |
| The owner's answer to the WhatsApp check, per phone number | `localStorage` key `hisaab.wa` | The same | Until the browser is cleared | Lost; numbers show as not checked |
| When the last backup file was made, and the backup notice | `localStorage` key `hisaab.backup` | The same | Until the browser is cleared | Lost; "No backup yet" shows and the 7 days count again |
| The text of a ledger that could not be read | `localStorage` key `hisaab.v1.unread` | The same | Until the owner has downloaded it and closes the notice | Lost |
| Whether the browser agreed to keep the ledger | `localStorage` key `hisaab.keep` | The same | Until the browser is cleared | Asked again after the next entry |
| The chosen language and theme | `localStorage` keys `hisaab.lang`, `hisaab.theme` | The same | Until changed | Back to English and the device's theme |
| Copies of the site's files, for offline use | The browser cache `hisaab-v38`, written by the service worker | The same; it holds no ledger data | Until a newer cache replaces it | Fetched again on the next visit online |
| The screenshot reader's files, after its first use | The browser cache `hisaab-reader-v1`, written by the service worker | The same; it holds no ledger data | A new release keeps it | Fetched again the next time the reader is used online |
| Exported files | The device's downloads folder, where the browser saves them | Whoever has the file | Until deleted | Not touched |

A private window, or a browser that blocks storage, keeps nothing after the page is closed; the app says so
at the top of the page. What reaches another party, and when, is under
[security and privacy](../ARCHITECTURE.md#security-and-privacy).

## Entities

![Hisaab data model](diagrams/data-model.svg)

### Shop (the value of `hisaab.v1`)

| Field | Type | Notes |
| --- | --- | --- |
| `shop` | text | Shop name, at most 60 characters typed. "My shop" on a first visit |
| `upi` | text | The shop's UPI ID, or empty. When empty, no pay link or QR code is made; only the made-up customers of the sample shop (phones 9000000100 to 9000000199) use the demo ID `hisaab.demo@upi` |
| `nativeDigits` | true or false, optional | Hindi or Telugu digits; present only after the tick box is used |
| `owner`, `address`, `logo` | text, optional | Shop profile: owner up to 60 characters, address up to 160, logo as a `data:image/` URL |
| `customers` | list of Customer | In the order added |
| `entries` | list of Entry | In the order added |
| `rounds` | Rounds, optional | The delivery set-up, written by `rounds.js`. Absent until the owner uses the switch "Use delivery rounds in this shop" |
| `changes` | list of Change, optional | What edited and deleted entries were, written by `changes.js`. Absent until the first change; newest last, at most 500 |

A stored value without `customers` and `entries` lists is ignored, and the app starts with an empty shop.
The diagram draws `shop`, `upi` and `nativeDigits` as Shop settings and `owner`, `address` and `logo` as Shop
profile; all six sit at the top level of the document.

### Customer

| Field | Type | Notes |
| --- | --- | --- |
| `phone` | 10 digits | The customer's identity; no two customers share one. Entries point to it. "Change phone number" moves the entries to the new number |
| `name` | text | At most 60 characters typed |
| `name_hi`, `name_te` | text, optional | The owner's own spelling in Hindi and Telugu; when absent the app works one out |
| `routeId`, `kindId` | text, optional | The id of the customer's route and of the customer's type in the delivery set-up. Each is stored only when chosen |

### Entry

| Field | Type | Notes |
| --- | --- | --- |
| `id` | text | `e`, the time and random letters |
| `phone` | 10 digits | The customer the entry belongs to |
| `type` | `credit` or `payment` | "You gave" or "You got" |
| `amount` | number | Rupees, above 0. A typed entry is whole rupees, at most ₹1,00,00,000; an amount from a shop file keeps its paise |
| `date` | `YYYY-MM-DD` | |
| `note` | text | Up to 80 characters typed, 200 from a file |
| `shot` | JPEG data URL or `null` | The payment screenshot |
| `seq` | whole number | Orders entries that share a date |
| `itemId`, `item`, `unit`, `qty`, `price` | text and numbers, optional | On a credit recorded as a delivery: the item's id, its name and unit, the quantity, and the price for one unit on that day. A later change of price alters no saved entry |
| `mode` | `cash` or `upi`, optional | On a payment saved while delivery rounds are in use: how it was paid |

### Rounds (the delivery set-up)

| Field | Type | Notes |
| --- | --- | --- |
| `on` | true or false | The switch in Shop settings. Off until the owner turns it on |
| `towns` | list of `{ id, name }` | |
| `routes` | list of `{ id, name, townId }` | Each route belongs to one town |
| `items` | list of `{ id, name, unit, price }` | The unit is one of kg, g, litre, ml, piece, packet, box, dozen. The price is in rupees for one unit, from 0 to 10,00,000; 0 means not set |
| `kinds` | list of `{ id, name }` | The customer types, for example "Hotel" |
| `collectDays` | whole number | From 1 to 365, 30 unless set. At this many days without paying, Today's round says "Collect before delivering" |

Each list holds at most 60 rows. A renamed row keeps its id, so customers and entries still point to it.

### Change

| Field | Type | Notes |
| --- | --- | --- |
| `id` | text | |
| `entryId` | text | The entry that was edited or deleted |
| `phone` | 10 digits | The customer of that entry |
| `kind` | `edit` or `delete` | |
| `was` | `{ type, amount, date, note }` | The entry as it stood before the change |
| `at` | text | When the change was made |

A change is written when an entry's type, amount or date is edited, or an entry is deleted. An edit of the note
alone writes none. Undo, or editing the entry back to what it was, removes the change. Changes never alter a
balance.

## Derived values

None of these is stored; each is worked out from the entries every time the page is drawn.

- **Balance** of a customer: all credit minus all payments. Above zero the customer owes; below zero the
  customer is in advance.
- **Balance after** each entry on the customer page: the customer's entries by date, then `seq`, oldest
  first, with the balance after each one.
- **Total outstanding**: the sum of every customer's balance, so an advance lowers it. When that differs
  from what is owed by those who owe, a note under the total shows both figures.
- **Days without paying**: for a customer who owes, the days from the last payment to today, or from the
  first credit when there was no payment.
- **Overdue**: 30 days or more without paying (`OVERDUE_DAYS = 30`). Only these customers carry the
  "30+ days" badge, count in the navigation, and are in "Remind all overdue".
- **Collected** and **given on credit, last 30 days**: entries dated 0 to 29 days before today.
- **Today**: the device's date, unless the address carries `?today=YYYY-MM-DD` with a valid date.

Money is rounded to two decimals in the sums and shown with Indian grouping (1,00,000).

## Storage keys

| Key | Written by | Holds |
| --- | --- | --- |
| `hisaab.v1` | `app.js` | The open shop, as one JSON document ([its shape](schema/stored-state.schema.json)). `rounds.js`, `outlets.js`, `deliver.js` and `changes.js` add their fields to the same document |
| `hisaab.shops` | `shops.js` | `{ active: id, list: [{ id, name, data }] }`, plus `pending: id` while a switch is under way. Each `id` is `s`, the time and random letters. The open shop's entry has `data: null`, because its ledger is under `hisaab.v1`; every other entry's `data` is a whole shop document. Not written until a second shop exists; removed when one shop is left |
| `hisaab.lang` | `app.js` | The language code, one of the twelve; `en` when absent |
| `hisaab.theme` | `app.js` | `light` or `dark`; absent means follow the device |
| `hisaab.wa` | `wacheck.js` | `{ "<10 digits>": { s: "ok" or "no", d: "YYYY-MM-DD" } }`. Keyed by number, outside the ledger, so it is in no shop file and no backup |
| `hisaab.backup` | `backup.js` | `{ last, since, snooze }`, each `YYYY-MM-DD` and left out when not set: `last` is the day the last backup file was made, `since` the first day this device held entries, `snooze` the day "Not now" hides the notice until. Outside the ledger, so it is in no shop file |
| `hisaab.guard` | `guard.js` | A test write of `1` when the page opens, removed at once, to find out whether storage works |
| `hisaab.v1.unread` | `app.js` | The stored text as it was, when it could not be read as a ledger. When two such texts turn up, the longer one stays. Removed by "I have it, close this" (`careful.js`) |
| `hisaab.keep` | `careful.js` | `yes` or `no`: what the browser answered when it was asked to keep this site's data |

The service worker's caches are named `hisaab-v38` (the site's files) and `hisaab-reader-v1` (the screenshot
reader). They are in the browser's Cache API, not in `localStorage`
([what it holds](../ARCHITECTURE.md#offline)).

## Storage limits and screenshots

- The code sets no total size. The limit is what the browser allows for `localStorage`. When a write is
  refused, a notice at the top of the page says the change was not kept and offers "Backup file (JSON)", and "Backup with pictures" when there are any.
- A screenshot is drawn on a canvas with its longest side at most 600 px, on white, and stored inside its
  entry as a JPEG data URL at quality 0.72. Screenshots are the largest thing in storage.
- A picture in an imported file is left out when it is not an image or is longer than 400,000 characters;
  its entry is kept.
- A logo is shrunk until its data URL is under 40 KB; one from a backup file is accepted up to 60 KB.
- A typed amount with paise is not saved; an imported one is kept exactly, so balances and the total are the
  exact sum of the entries. Stored amounts with paise can be rounded to whole rupees in one tap, with Undo.

## Shop file and exports

- [The shop file](schema/shop-file.schema.json): the JSON that "Load shop" reads, and the rules for what is
  skipped.
- [The exports](schema/export-entries.csv.md): the two CSV files, the backup file and reading a CSV. The
  backup file holds no screenshots, no `hisaab.wa` answers and no other shop. `hisaab-<shop>-with-pictures.json` is the
  same file with each entry's `shot`.
- `hisaab-<shop>.json`, the backup file: `shop`, `upi`, `customers` (`name`, `phone`, `name_hi`, `name_te`),
  `entries` (`phone`, `type`, `amount`, `date`, `note`), and `owner`, `address`, `logo` when set. "Load shop"
  also reads `shop_name` or `name` for the shop, `upi_id` for the UPI ID, and `shot` and `name` in an entry.
- The backup file also carries `rounds`, each customer's `routeId` and `kindId`, each entry's `itemId`, `item`,
  `unit`, `qty`, `price` and `mode`, and `changes`, where an edited entry is named by its place in the file.
  "Load shop" reads them back. A route or type that the file's set-up does not have is dropped. A file without
  a set-up leaves the shop's own set-up in place, and customers the shop already knows keep their route.
- `hisaab-unread-<date>.txt`: the text of a stored ledger that could not be read, exactly as it was.
- `hisaab-<shop>-entries.csv`: `date`, `name`, `phone`, `type`, `amount`, `note`, `has_screenshot` (`yes` or
  `no`), one row per entry.
- `hisaab-<shop>-balances.csv`: `name`, `phone`, `total_credit`, `total_payment`, `balance`, `last_payment`,
  one row per customer, and a last row `TOTAL OUTSTANDING`.
- [The stored state](schema/stored-state.schema.json), [the links](schema/links.md) and
  [the quick entry result](schema/quick-entry-result.schema.json).

# Test results

Hisaab, checked at [hisaab-hazel.vercel.app](https://hisaab-hazel.vercel.app/) on 3 December 2026. **13 of 13 checks hold.**

Each check ran in a fresh browser with nothing stored. "What the page showed" is read from the page at that moment, and the screen was taken then.

| No | Check | Expected | What the page showed | Result |
| --- | --- | --- | --- | --- |
| 1 | [Add a customer](#add-a-customer) | Ravi Kumar is on the list with a balance of ₹0 | The list holds 1 customer: R Ravi Kumar 9000000101 · 0 entries ₹0 | Holds |
| 2 | [A wrong phone number is refused](#a-wrong-phone-number-is-refused) | A message, and nobody is added | Message: "Enter a 10 digit phone number, digits only.". Customers added: 0 | Holds |
| 3 | [Goods on credit](#goods-on-credit) | The balance of Ravi and the total both read ₹250 | Ravi: ₹250. Total outstanding: ₹250 | Holds |
| 4 | [Kept after a reload](#kept-after-a-reload) | Still ₹250 | After the reload, Ravi: ₹250 | Holds |
| 5 | [The sample shop, in one click](#the-sample-shop-in-one-click) | 8 customers, a total of ₹11,820, Ravi at ₹670 | Customers: 8. Total outstanding: ₹11,820. Ravi: ₹670 | Holds |
| 6 | [Newest entry first](#newest-entry-first) | The payment of ₹1,500 on 25 October is above the credit of ₹180 on 23 October | The ₹1,500 payment is entry 1 and the ₹180 credit is entry 2 of 6 | Holds |
| 7 | [A payment with its screenshot](#a-payment-with-its-screenshot) | The picture is still there and Ravi owes ₹570 | After the reload, Ravi: ₹570. The picture is shown with the entry | Holds |
| 8 | [WhatsApp reminder](#whatsapp-reminder) | It opens WhatsApp to 91 9000000101 with the customer name and Rs 670 in the message | https://wa.me/919000000101 with the message: Namaste Ravi Kumar, this is a reminder from Lakshmi Provision Store (fictional). Your balance is Rs 670. UPI pay link: https://hisaab-hazel.vercel.app/pay.html#pn=Lakshmi%20Provision%20Store%20%28fictional%29&tn=Hisaab%20Ravi%20Kumar&pa=hisaab.demo%40upi&am=670.00 Pay by UPI: upi://pay?pa=hisaab.demo%40upi&am=670.00&pn=Lakshmi%20Provision%20Store%20(fictional)&cu=INR&tn=Hisaab%20Ravi%20Kumar Thank you. | Holds |
| 9 | [Another shop](#another-shop) | Only that shop is shown: total ₹300, the second customer at ₹0 | Customers: 2. Total outstanding: ₹300. Kiran Das: ₹0 | Holds |
| 10 | [On a phone](#on-a-phone) | Nothing scrolls sideways; the total and the customers are on the first screen | The page is 375 px wide. Total outstanding: ₹11,820 | Holds |
| 11 | [Overdue list](#overdue-list) | The people who owe, the longest without paying first | 79 days Prakash Rao30+ days Last paid 15 Sept 2026 ₹230 62 days Anjali Reddy30+ days Last paid 2 Oct 2026 ₹1,260 61 days Kavitha S30+ days Last paid 3 Oct 2026 ₹300 60 days Sunita Devi30+ days Last paid 4 Oct 2026 ₹3,470 45 days Fatima Begum30+ days Last paid | Holds |
| 12 | [Entries as a CSV file](#entries-as-a-csv-file) | A CSV file with every entry | hisaab-lakshmi-provision-store-fictional-entries.csv, 38 entries (the shop has 38), first line: date,name,phone,type,amount,note,has_screenshot | Holds |
| 13 | [In Hindi](#in-hindi) | The labels are in Hindi and the amounts stay the same | Total: ₹11,820. The menu reads: सारांश लिखें ग्राहक 8 देर से भुगतान 8 हाल की एंट्री ग्राहक जोड़ें दुकान की फ़ाइल दुकान की सेटिंग आपका खाता इसी फ़ोन में | Holds |

## Add a customer

- **Done:** On an empty shop, add "Ravi Kumar" with the phone number 9000000101
- **Expected:** Ravi Kumar is on the list with a balance of ₹0
- **What the page showed:** The list holds 1 customer: R Ravi Kumar 9000000101 · 0 entries ₹0
- **Result:** holds

![Add a customer](evidence/results/r01.png)

## A wrong phone number is refused

- **Done:** Add a customer with the 9-digit number 900000010
- **Expected:** A message, and nobody is added
- **What the page showed:** Message: "Enter a 10 digit phone number, digits only.". Customers added: 0
- **Result:** holds

![A wrong phone number is refused](evidence/results/r02.png)

## Goods on credit

- **Done:** Add Ravi Kumar, then save ₹250 of goods on credit
- **Expected:** The balance of Ravi and the total both read ₹250
- **What the page showed:** Ravi: ₹250. Total outstanding: ₹250
- **Result:** holds

![Goods on credit](evidence/results/r03.png)

## Kept after a reload

- **Done:** The same entry, then reload the page
- **Expected:** Still ₹250
- **What the page showed:** After the reload, Ravi: ₹250
- **Result:** holds

![Kept after a reload](evidence/results/r04.png)

## The sample shop, in one click

- **Done:** Open the link and press "Load sample shop" in the top bar
- **Expected:** 8 customers, a total of ₹11,820, Ravi at ₹670
- **What the page showed:** Customers: 8. Total outstanding: ₹11,820. Ravi: ₹670
- **Result:** holds

![The sample shop, in one click](evidence/results/r05.png)

## Newest entry first

- **Done:** Open the page of Ravi Kumar in the sample shop
- **Expected:** The payment of ₹1,500 on 25 October is above the credit of ₹180 on 23 October
- **What the page showed:** The ₹1,500 payment is entry 1 and the ₹180 credit is entry 2 of 6
- **Result:** holds

![Newest entry first](evidence/results/r06.png)

## A payment with its screenshot

- **Done:** In the sample shop, save a payment of ₹100 from Ravi with a picture, then reload
- **Expected:** The picture is still there and Ravi owes ₹570
- **What the page showed:** After the reload, Ravi: ₹570. The picture is shown with the entry
- **Result:** holds

![A payment with its screenshot](evidence/results/r07.png)

## WhatsApp reminder

- **Done:** Read the Remind link of Ravi in the sample shop
- **Expected:** It opens WhatsApp to 91 9000000101 with the customer name and Rs 670 in the message
- **What the page showed:** https://wa.me/919000000101 with the message: Namaste Ravi Kumar, this is a reminder from Lakshmi Provision Store (fictional). Your balance is Rs 670. UPI pay link: https://hisaab-hazel.vercel.app/pay.html#pn=Lakshmi%20Provision%20Store%20%28fictional%29&tn=Hisaab%20Ravi%20Kumar&pa=hisaab.demo%40upi&am=670.00 Pay by UPI: upi://pay?pa=hisaab.demo%40upi&am=670.00&pn=Lakshmi%20Provision%20Store%20(fictional)&cu=INR&tn=Hisaab%20Ravi%20Kumar Thank you.
- **Result:** holds

![WhatsApp reminder](evidence/results/r08.png)

## Another shop

- **Done:** Paste a different shop into Shop file: one customer who owes ₹300 and one with no entries
- **Expected:** Only that shop is shown: total ₹300, the second customer at ₹0
- **What the page showed:** Customers: 2. Total outstanding: ₹300. Kiran Das: ₹0
- **Result:** holds

![Another shop](evidence/results/r09.png)

## On a phone

- **Done:** Open the link at 375 px wide and press "Load sample shop"
- **Expected:** Nothing scrolls sideways; the total and the customers are on the first screen
- **What the page showed:** The page is 375 px wide. Total outstanding: ₹11,820
- **Result:** holds

![On a phone](evidence/results/r10.png)

## Overdue list

- **Done:** Open Overdue in the sample shop
- **Expected:** The people who owe, the longest without paying first
- **What the page showed:** 79 days Prakash Rao30+ days Last paid 15 Sept 2026 ₹230 62 days Anjali Reddy30+ days Last paid 2 Oct 2026 ₹1,260 61 days Kavitha S30+ days Last paid 3 Oct 2026 ₹300 60 days Sunita Devi30+ days Last paid 4 Oct 2026 ₹3,470 45 days Fatima Begum30+ days Last paid
- **Result:** holds

![Overdue list](evidence/results/r11.png)

## Entries as a CSV file

- **Done:** Press Export entries in the sample shop
- **Expected:** A CSV file with every entry
- **What the page showed:** hisaab-lakshmi-provision-store-fictional-entries.csv, 38 entries (the shop has 38), first line: date,name,phone,type,amount,note,has_screenshot
- **Result:** holds

![Entries as a CSV file](evidence/results/r12.png)

## In Hindi

- **Done:** Choose Hindi in the sample shop
- **Expected:** The labels are in Hindi and the amounts stay the same
- **What the page showed:** Total: ₹11,820. The menu reads: सारांश लिखें ग्राहक 8 देर से भुगतान 8 हाल की एंट्री ग्राहक जोड़ें दुकान की फ़ाइल दुकान की सेटिंग आपका खाता इसी फ़ोन में
- **Result:** holds

![In Hindi](evidence/results/r13.png)

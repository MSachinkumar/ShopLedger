# ShopLedger

ShopLedger is a retail and wholesale billing application that tracks inventory, generates GST invoices, and manages customer credit accounts (Khata).

## My contributions

During the **Build with Codex** workshop by **GeeksforGeeks in collaboration with OpenAI**, I worked on three defects in the existing [ShopLedger application by JayanGupta](https://github.com/JayanGupta/ShopLedger). The `shopledger-complete` branch brings my fixes together for integration testing.

### Ticket 1 · Invoice and GST reconciliation · [PR #591](https://github.com/JayanGupta/ShopLedger/pull/591)

The invoice calculated tax separately from checkout. It could fall back to 18% GST, tax the full price before discounts, and ignore coupon caps. I switched invoices to the checkout pricing function, which applies coupon limits, allocates discounts across items, and calculates GST on each discounted line using its HSN rate.

### Ticket 2 · Order history and Khata settlements · [PR #593](https://github.com/JayanGupta/ShopLedger/pull/593)

Comparing `DD/MM/YYYY` strings sorted orders by day before month and year. Settlement amounts supplied as strings could concatenate with ledger totals. I introduced `YYYY-MM-DD` comparison keys for sorting and filtering, then added numeric conversion, validation, and currency rounding before ledger updates.

### Ticket 3 · Stock availability and cancellation · [PR #594](https://github.com/JayanGupta/ShopLedger/pull/594)

Stock checks rejected purchases equal to sellable stock and evaluated duplicate lines separately. Cancellation used the wrong product identifier and reduced reservations. I grouped requested quantities by product, allowed purchases up to physical stock minus reservations, and restored physical stock by item ID when cancelling.

## Regression results

| Area | Before | After |
| --- | --- | --- |
| Invoice reconciliation | ₹612.01 GST discrepancy | ₹0.00 discrepancy, 8/8 invoices balanced |
| Order history and Khata | Incorrect date ordering and unreliable string payments | 48/48 tests passed. All 8 orders sorted newest first. February 2022 returned only #1006 and #1005, in that order. |
| Inventory | Last-unit sales blocked, duplicate quantities unchecked, incorrect stock restoration | 22/22 tests passed. Excess quantities were rejected and cancellation restored exact stock without changing reservations. |

## Combined HTTP validation

**59/59 HTTP requests validated with zero failed assertions.** All mutation tests used a temporary application copy and an isolated database. The original `data/db.json` remained unchanged.

A new Khata order using `SAVE10` produced identical checkout and invoice totals of **₹2,097.42** (₹2,090.00 subtotal − ₹150.00 discount + ₹157.42 GST).

| Check | Before checkout | After checkout | After cancellation |
| --- | ---: | ---: | ---: |
| Customer balance | ₹1,232.01 | ₹3,329.43 | ₹1,232.01 |
| Product #11 physical stock | 4 | 3 | 4 |
| Product #11 reserved stock | 3 | 3 | 3 |
| GST mismatches / orders checked | 0/8 | 0/9 | 0/8 |

Cancellation reversed the debit, restored all four products, and set the order status to `cancelled`. A second cancellation and invalid settlements returned HTTP 400 without changing the database.

**Testing limitations.** The combined run used a temporary Node.js harness. The repository has no configured automated test suite. Browser UI, concurrency, and load testing were outside the scope of this validation.

## Technology stack

- **Backend** — Node.js, Express, body-parser
- **Frontend** — HTML, CSS, vanilla JavaScript
- **Storage** — Local JSON file

## Run locally

With Node.js and npm installed, run the following commands.

```sh
git clone --branch shopledger-complete https://github.com/MSachinkumar/ShopLedger.git
cd ShopLedger
npm install
npm start
```

Open [localhost:3000](http://localhost:3000). Set `PORT` to use a different port. Orders and settlements write directly to `data/db.json`, so use a separate copy for mutation tests.

## Project structure

```text
ShopLedger/
├── config.js       Shop settings, GST rates, coupons, and inventory defaults
├── data/db.json    Products, orders, customers, settlements, and audit log
├── lib/            Pricing, invoices, inventory, ledger, dates, and reports
├── public/         Browser interface, styles, and scripts
├── routes/         Express API endpoints
├── package.json    Dependencies and startup script
└── server.js       Application entry point
```

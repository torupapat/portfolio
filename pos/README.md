# Offline-first point of sale and inventory

[Back to the overview](../README.md)

- **What:** a point-of-sale and stock system for a wholesale and retail shop that sells by piece, pack and carton, and keeps selling when the internet drops.
- **My role:** only developer: requirements, design, Android app, server and deployment. I turned a meeting in Thai with the owner into an English specification and data model. Built with Claude Code; I checked every pull request.
- **Outcome:** deployed to production on the client's server. About 155 test files and CI on every pull request; nightly encrypted off-site backups, with a tested restore.

## Context

The owner of a wholesale and retail shop could not find one app that did everything he needed. He asked for a basic POS and stock system that also had the features he liked in several other apps, all in one place. The shop sells the same product by piece, pack and carton, at different prices for different customers.

## What it solved for the client

**The internet drops, and the counter cannot stop selling**
- **Problem:** a cloud-only register stops when the line goes down. The owner did not ask for offline use; I found the risk and designed for it.
- **Built:** the register keeps everything it needs to sell on the device and syncs when the line is back. Receiving goods on phones works offline too.
- **Result:** a sale never waits for the network.

**One product, three units, two price lists**
- **Problem:** the same item sells by piece, pack and carton, at retail and wholesale prices.
- **Built:** each unit has its own barcode and price, and stock is counted in pieces. Scanning enough of one item switches it to the wholesale price on its own.
- **Result:** the cashier just scans; the right unit and price come up.

**Catch supplier price changes, and receive new items without stopping**
- **Problem:** the shop asked for both: supplier prices change without notice, and new items arrive that are not in the system yet.
- **Built:** the receiving screen shows the last price paid for each item, and an unknown barcode opens a quick "add product" form without leaving the page. Freight on the supplier's invoice is spread over each line.
- **Result:** price changes show up at receiving, and every item's cost includes its freight.

**Shelf labels in Thai**
- **Problem:** the label printer's fonts cannot print Thai.
- **Built:** labels print over Bluetooth from receiving or the product list, with Thai names drawn as an image.
- **Result:** labels print correctly in Thai.

## Screenshots

Real app screens, drawn by the golden tests with made-up data. The app is in Thai.

| Register: a sale with wholesale price and low-stock tags | Owner's dashboard: sales, cash drawer, low stock |
|---|---|
| <img src="../screenshots/pos-register-sale.png" alt="Register sale screen" width="100%"> | <img src="../screenshots/pos-dashboard.png" alt="Owner dashboard" width="100%"> |

<p align="center"><img src="../screenshots/pos-receiving-offline.png" alt="Receiving goods on a phone while offline, by the carton, with freight spread over each line" width="300"><br><em>Receiving goods on a phone while offline: counted by the carton, freight spread over each line.</em></p>

## How it works

<p align="center"><img src="../diagrams/pos-offline-sync.svg" alt="Offline sync: the register writes sales locally, uploads them when online, the server computes cost and stock, and changes sync back to every device" width="100%"></p>

<p align="center"><img src="../diagrams/pos-architecture.svg" alt="Parts: Flutter app with encrypted SQLite on the register and phones, PowerSync, Fastify API, PostgreSQL, Caddy, encrypted backups and uptime alerts" width="100%"></p>

The register is an Android touchscreen with a built-in receipt printer; phones and tablets receive goods. Each device keeps an encrypted SQLite copy of its data, kept in step by a self-hosted PowerSync service. A Fastify API checks every upload and owns the cost calculations.

## Key decisions

**1. Only the server computes the average cost**
- **Why:** quantities add up the same in any order; a moving average does not. Devices come back online in an order no single device saw.
- **How:** the server applies stock movements in the order it receives them and sets the average cost and the cost of each sale. The purchase price comes from the receiving device.

**2. Stock is a ledger, not a number**
- **How:** every sale, receipt and adjustment adds a row to an append-only table, in pieces. Stock on hand is the sum, and the "current stock" table can be rebuilt at any time. Every sale line keeps a copy of the unit and price it used.
- **Why:** history never changes, and stock can always be checked against it.

**3. Offline writes cannot conflict**
- **How:** sales and receipts are insert-only rows with IDs made on the device. Invoice numbers are a gapless series per device. Product edits are last-write-wins with an audit row.
- **Trade-off:** refunds need the server online, on purpose, because they move money back.

**4. Review the design before writing code**
- **How:** eight drafting agents wrote parts of the design, then six reviewer agents attacked it and raised 35 findings. I decided which to fix before the build.
- **After:** every later choice went into a decision log, 73 entries by the end.

## What I learned

**1. Research guesses are not the shop's rules**
- **Found:** the owner corrected four of my assumptions: cash rounds to 0.25 baht, the shop is not VAT-registered, freight comes on the supplier's invoice with partial deliveries, and weighed goods are not sold.
- **Fix:** I check my guesses with the client before they reach the data model.

**2. Turn each kind of silent bug into a CI check**
- **Found:** a field that devices may edit needs four matching changes. Three fail loudly when missed; the server's allow-list did not. An edit saved on the device, then quietly disappeared after sync. Twice.
- **Fix:** a CI audit that catches it on every pull request, not just the one-line change.

**3. Plan for a server that hangs, not only one that dies**
- **Found:** the server froze twice and still looked "up", and the register kept showing "synced".
- **Fix:** timeouts, a count of unsent changes on screen, an email after 6 minutes of silence, and a nightly restart. These now go in the first version.

## Stack

| Area | Used |
|---|---|
| App | `Flutter` `Dart` `Android` `SQLite` `SQLCipher` |
| Sync | `PowerSync (self-hosted)` |
| Server | `TypeScript` `Fastify` `PostgreSQL` |
| Ops | `Docker Compose` `Caddy` `GitHub Actions` `age encryption` `off-site object storage` `healthchecks.io` |

[Back to the overview](../README.md)

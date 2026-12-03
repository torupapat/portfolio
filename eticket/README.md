# E-ticketing with offline gate check-in

[Back to the overview](../README.md)

- **What:** online ticket sales paid by bank transfer, with automatic payment-slip checks, and a gate app that checks tickets with no network.
- **My role:** only developer, end to end: design, API, web shop, slip checker, gate app and AWS setup. Built with AI coding agents (Cursor and Claude); I reviewed what they wrote.
- **Outcome:** ran through a two-day event on the staff's own phones. An event-day bug was fixed and deployed the same day.

## Context

An event needed to sell tickets online and check them at the gate. Buyers pay by PromptPay bank transfer, so every slip must be checked before a ticket is issued. At the gate, a crowd of phones in one place share the same cell towers and Wi-Fi channels, so the network slows down or drops when the gate is busiest.

## What it solved for the client

**Bangkok Bank's slips could not be checked for the first 2-5 minutes**
- **Problem:** the slip-checking service gets that bank's transfer data later than other banks', so an automatic check said "not found" for a real payment.
- **Built:** those slips go to the client's accountant in Telegram, with the slip photo and Approve / Reject buttons, one chat topic per day.
- **Result:** the payment page tells buyers up front, so they wait instead of paying twice.

**The network drops when the crowd arrives**
- **Problem:** a gate that needs the network stops when it is needed most.
- **Built:** each staff phone downloads the full ticket list before the doors open and checks every ticket on the phone, including one-day and multi-day rules.
- **Result:** a scan never waits for the network; check-ins sync whenever a signal gets through.

## Screenshots

From a local demo run of the real code with made-up data. The event name, logo and bank account were replaced with demo values.

| Choose tickets | Pay by PromptPay QR, then upload the slip | The issued ticket |
|---|---|---|
| <img src="../screenshots/eticket-buy.png" alt="Event page with one-day, two-day and VIP passes" width="100%"> | <img src="../screenshots/eticket-pay.png" alt="Payment page with total, a note that one bank's slips are reviewed by a person, the PromptPay QR and the slip upload" width="100%"> | <img src="../screenshots/eticket-ticket.png" alt="A two-day pass with its QR code" width="100%"> |

At the gate, on a staff phone with no network:

| Valid | Wrong day | Already used |
|---|---|---|
| <img src="../screenshots/eticket-gate-valid.png" alt="Gate app: ticket valid, mark as used" width="100%"> | <img src="../screenshots/eticket-gate-wrong-day.png" alt="Gate app: ticket is for another day" width="100%"> | <img src="../screenshots/eticket-gate-used.png" alt="Gate app: ticket already used" width="100%"> |

## How it works

<p align="center"><img src="../diagrams/eticket-ticket-flow.svg" alt="A ticket's path: order, slip upload, queue, slip check, ticket issued, offline scan at the gate, sync" width="100%"></p>

<p align="center"><img src="../diagrams/eticket-architecture.svg" alt="Parts: web shop on Amplify and CloudFront, API on App Runner, PostgreSQL on RDS, Valkey, S3, SQS, Lambda slip checker, Telegram review, gate app with local SQLite" width="100%"></p>

Five parts: a React web shop, a Node.js API, a slip-checking worker on Lambda, an admin dashboard, and a React Native gate app.

## Key decisions

**1. Offline gate on the staff's own phones**
- **Options I offered:** a native Android app on phones the client would manage; a laptop server at the venue with wired scanner stations; an app on the staff's own phones.
- **Chosen:** the staff's own phones. A web app was the first plan, but iOS can delete a web app's stored data, and that data is the ticket list. So it became a store app on iOS and Android, about 150 USD more in developer accounts.
- **How:** the ticket list is checked with a SHA-256 hash and kept in SQLite. Check-ins are pushed every 30 seconds with idempotency keys, so a retry never counts twice.
- **Trade-off:** two phones that are both offline could accept the same ticket before they sync. The server keeps one entry per ticket per day.

**2. Slip checks run apart from the buyer's request**
- **How:** the browser uploads the slip straight to S3 with a short-lived link from the API. The API queues it on SQS, and a Lambda worker checks it with a slip-verification service: amount within 1 baht, time within 24 hours.
- **Why:** a slow or failing outside service never blocks the buyer, and an odd but real payment goes to a person instead of being rejected by a rule.

**3. Log in with LINE, profile only**
- **Why:** buyers already use LINE, so there is no password to forget.
- **Data kept:** the LINE ID, display name and picture only. No phone numbers, emails or passwords.

**4. Pay for what the traffic needs**
- **How:** one small NAT instance instead of a managed NAT gateway (about 32 USD a month), with a script to switch if traffic grows. Campaign pages are cached in CloudFront and Valkey.

## What I learned

Reading the code again after the event, I found these. Each is a rule I now apply from the start.

**1. Trust only what the server checks**
- **Found:** two order endpoints took the LINE ID from the request body instead of the signed login. The repeat-slip check trusts a fingerprint that the browser computes.
- **Fix:** take the user from the verified session, and compute the slip fingerprint on the server.

**2. Rules files do not enforce themselves**
- **Found:** the agents' instructions said stock checks use row locks; the code did not. Two buyers could take the last ticket at the same moment.
- **Fix:** `SELECT ... FOR UPDATE` in the order transaction, and a test that runs two orders at once. I now check agent code against the rules instead of trusting the rules.

**3. OAuth `state` must be random**
- **Found:** it was a fixed value, which leaves the login callback open to cross-site request forgery.
- **Fix:** a random value tied to the browser session.

**4. Test the money path first**
- **Found:** about 150 tests covered login, validation and admin settings, but not the slip worker, refunds or gate sync.
- **Fix:** on later projects, the risky logic gets tests first.

## Stack

| Area | Used |
|---|---|
| Front end | `React` `React Native` `Expo` `SQLite` |
| Back end | `Node.js` `Express` `PostgreSQL` `Valkey` |
| AWS | `Amplify` `CloudFront` `App Runner` `RDS` `ElastiCache` `S3` `SQS` `Lambda` `EventBridge` `SSM` `Secrets Manager` |
| Services | `LINE Login` `PromptPay QR` `Telegram Bot API` |

[Back to the overview](../README.md)

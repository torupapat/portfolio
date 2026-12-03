# Papatphol Boonchuay

Software engineer | Freelance System & Security Consultant | AI-assisted development.

## How I work

<p align="center"><img src="diagrams/how-i-work.svg" alt="The loop I follow on every project: learn the workflow, design, agents build and test, I review, ship, and what went wrong shapes the next design" width="100%"></p>

1. **Learn the real workflow first.** I talk with the people who will use the system, write down how they actually work, and check my guesses with them before I design anything.
2. **Design before code.** I write the design and keep a decision log: what was chosen, what else was considered, and why.
3. **Agents write, I review.** AI coding agents do most of the typing. Every change comes as a pull request that I check before it is merged.
4. **Tests decide what ships.** Risky logic gets tests first. CI runs them on every pull request.
5. **Write down what went wrong.** Each case study below ends with what I would do differently now.

## Projects

### [E-ticketing with offline gate check-in](eticket/)

Online ticket sales paid by bank transfer, with automatic payment-slip checks, and a gate app that keeps checking tickets when the network drops. Built on AWS.

**Staff phones checked tickets with no network and synced in the background.**

### [Offline-first point of sale and inventory](pos/)

A point-of-sale and stock system for a wholesale and retail shop, with the features the owner wanted from several apps in one place. It sells by piece, pack and carton, and keeps working when the internet is down.

**About 155 test files, CI on every pull request, 73 logged design decisions.**

### [Running AI coding agents safely](hub/)

The setup I work in every day: agents run inside an OS sandbox, reach only listed hosts, and hand over code only as pull requests that I review.

**In daily use across all my projects; about 480 tests in its core tool.**

## Personal tools

Each one started as a problem of my own.

- **Build planner for Linux (Rust).** The community's character build planner for a game I play is a Windows program. I built a native Linux app that runs its open-source calculation engine in a sandbox.
- **Strategy research with fixed rules (Python).** I wanted to know whether simple, mechanical trading rules hold up, without fooling myself. Each test plan was fixed before I looked at the data. Five strategies were rejected. One passed its held-out test and moved on to a paper-trading test with a fixed stop rule.
- **Tray counter for a laser station (ESP32).** Operators counted marked trays by hand. An ESP32 now counts each laser run from the machine's own job events and shows the batch total on a small screen.

## Other experience

- **IT for a trading company, 15-20 staff.** As managing director I was also the only IT person: Microsoft 365 accounts, licences and MFA, a PowerShell script that maps cloud storage as a drive on company PCs, CCTV and door access.
- **English-Japanese interpreter at Honda Automobile (Thailand).** Meetings between Japanese engineers and suppliers, and technical document translation.
- **Languages:** Thai (native), English (TOEIC 950), Japanese (JLPT N2).
- **Certificate:** Google Cybersecurity Professional Certificate.

## Stack

| Area | Used in these projects |
|---|---|
| Languages | `TypeScript` `JavaScript` `Dart` `Rust` `Python` `SQL` |
| Front end | `React` `Flutter` `React Native` `Expo` |
| Back end | `Node.js` `Express` `Fastify` `PostgreSQL` `SQLite` `PowerSync` `Valkey` |
| Cloud (AWS) | `Amplify` `App Runner` `RDS` `ElastiCache` `S3` `CloudFront` `Lambda` `SQS` `EventBridge` `SSM` `Secrets Manager` |
| Ops | `Docker` `Podman` `Caddy` `systemd` `Linux (Ubuntu, Arch)` `encrypted off-site backups` `uptime alerts` |
| AI tools | `Claude Code` `Cursor` |

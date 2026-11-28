# Keeps Help Desk (KHD)

**A multi-tenant help desk and PSA-lite for managed service providers (MSPs).**
Live in production at **[keepshelpdesk.com](https://keepshelpdesk.com)**, with a free trial and real payments.

> This repository is a showcase: screenshots, architecture and what went into building it.
> The product's source code is private.

![A ticket in KHD: the client's message, an internal note, the reply, the SLA clock and the client's details](screenshots/ticket.webp)

---

## What it is

IT companies that look after other businesses juggle email, spreadsheets and expensive, heavyweight PSA tools. KHD puts the essentials in one calm place, sold per technician per month with no contract:

- **Email becomes tickets.** Connect a Microsoft 365 mailbox in one click, or Gmail, Google Workspace and others over IMAP; emails are matched to the right client by sender domain, replies thread back, and auto-replies and bounces are filtered out.
- **Built around clients.** Each client has its contacts, email domains, service level, business hours, prepaid hour blocks, knowledge base and password vault.
- **SLAs that keep you honest.** Response and resolution targets per service level, counted in business hours, paused while waiting on the client, with warnings before anything goes overdue.
- **Client portal.** Contacts sign in with a one-time emailed link (or Microsoft) to see their requests and replies; internal notes never leave the team.
- **Time and billing.** Timers, approvals, hourly rates, prepaid blocks, and invoice exports for QuickBooks Online and Xero.
- **Password vault.** Client credentials encrypted at rest, revealed one at a time, every reveal audited.
- **Automation.** Monitoring webhooks (Cisco Meraki or generic JSON) open and de-duplicate tickets; recurring tickets; rules that set priority, assignee and category.
- **AI assistant, included.** Thread summaries, "Quick ticket" (rough notes in, structured ticket out) and reply drafts, with a monthly allowance per technician and per-company or per-client opt-out.
- **Self-serve SaaS.** Sign-up (email, Google or Microsoft), free trial, Stripe subscriptions with limited-time founding pricing, data import from Zendesk and Freshdesk (by API) or CSV, full data export, and account closure with a 30-day restore window.
- **Platform console** for running the service: companies, plans, support requests, help center content and alerts.
- **Works on a phone.** Every screen is laid out for 390px wide, with no sideways scrolling.

## Screenshots

*All data shown is fictional.*

| One page per client | The client portal |
|---|---|
| ![A client's page: open tickets with SLA clocks, hours used this month, contacts](screenshots/client.webp) | ![The client portal: the client sees the reply, never the internal note](screenshots/portal.webp) |

| Ticket queue | On a phone |
|---|---|
| ![The ticket list with status, priority, SLA clocks and assignees](screenshots/tickets.webp) | <img src="screenshots/ticket-phone.webp" alt="A ticket on a phone" width="260"> |

## Tech stack

| Area | Choices |
|---|---|
| App | **Next.js 16** (App Router, Server Components, Server Actions), **React 19**, **TypeScript** |
| Data | **PostgreSQL** with **row-level security**, **Prisma** ORM, 60 models |
| Auth | Auth.js; passwords + **TOTP** two-step verification; **Microsoft Entra** and **Google** OpenID Connect; **WebAuthn** security keys for operators |
| Payments | **Stripe** Checkout, Billing and Customer Portal, with signed webhooks |
| AI | **Anthropic Claude API** (a fast model for summaries, a stronger one for drafts) |
| UI | **Tailwind CSS 4**, a small in-house component set, WCAG AA contrast |
| Testing | **Vitest** against a real embedded PostgreSQL |
| Running it | **Docker Compose** (app, background worker, database), behind **Cloudflare** (TLS, WAF and rate limits, Zero Trust access for the operator console), nightly backups |

More detail: [docs/architecture.md](docs/architecture.md).

## Engineering highlights

- **Tenant isolation in the database, not just the app.** Every company-owned table carries the company ID, and PostgreSQL row-level security policies restrict each request to its own company. Even a bug in a query can't read another company's data.
- **Least privilege everywhere.** The web app connects as a restricted database role; operator access to a company's help desk needs the company's own time-limited, audited permission.
- **Secrets encrypted at rest** (vault passwords, API keys, integration credentials) with keys kept outside the database, and key rotation support.
- **Payments you can trust.** Webhook signatures are verified, prices only ever come from the server, and subscription state is always re-read from Stripe, so out-of-order events can't corrupt billing.
- **Abuse resistance on public forms:** honeypots, signed form timing, per-network and global rate limits, and nothing is created until an email address is confirmed.
- **Background worker** for mail polling, SLA clocks, billing reminders, scheduled tickets and alerts, separate from the web process.
- **Tested:** 38 test files and over 450 tests run against a real PostgreSQL, including the security rules (isolation, permissions, signatures, rate limits).
- **Operations:** one-command deploys with a pre-deploy backup, migrations and health checks; uptime and failure alerts to the operator; nightly off-machine backup copies.

## By the numbers

| | |
|---|---|
| TypeScript source | ~39,000 lines in 376 files |
| Database | 60 models, 31 migrations |
| Tests | 38 files, 450+ tests |
| Time from first commit to production | about a week |

## How it was built

I designed, built and run KHD with an AI pair programmer (Claude Code). I owned the product: deciding what to build and for whom, the pricing and launch plan, the security and privacy model, the design language, and every review, test and deploy. I also set up and operate the infrastructure: the server, Docker, Cloudflare, Stripe, the Microsoft and Google identity apps, email and backups.

## Contact

Interested in the product? Visit [keepshelpdesk.com](https://keepshelpdesk.com) or use its [contact form](https://keepshelpdesk.com/contact).

---

© 2026 Keeps Help Desk. All rights reserved. Screenshots and text may not be reused without permission.

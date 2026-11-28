# Architecture

A high-level view of how Keeps Help Desk fits together. Implementation details, configuration and infrastructure specifics are deliberately left out.

## Overview

```mermaid
flowchart LR
  subgraph Users
    Staff["MSP staff<br/>(browser or phone)"]
    Clients["Their clients<br/>(portal)"]
    Operator["KHD operator<br/>(platform console)"]
  end

  subgraph Edge["Cloudflare"]
    TLS["TLS, WAF, rate limits"]
    Access["Zero Trust access<br/>(operator console only)"]
  end

  subgraph App["Docker Compose"]
    Web["Next.js web app<br/>Server Components + Actions"]
    Worker["Background worker"]
    DB[("PostgreSQL<br/>row-level security")]
  end

  subgraph Services["Outside services"]
    Mail["Microsoft 365 / Gmail / IMAP"]
    Stripe["Stripe"]
    Claude["Anthropic Claude API"]
    IdP["Microsoft Entra / Google sign-in"]
  end

  Staff --> TLS --> Web
  Clients --> TLS
  Operator --> Access --> Web
  Web <--> DB
  Worker <--> DB
  Worker <--> Mail
  Web --> Stripe
  Stripe -- signed webhooks --> Web
  Web --> Claude
  Web <--> IdP
```

## Multi-tenancy

- Every company-owned row carries its company ID.
- Each request runs inside a transaction that sets the current company and user; **PostgreSQL row-level security** policies only let that transaction see and change its own company's rows.
- The web app connects as a **restricted role** that can't bypass these policies. A small, separate set of trusted code paths (sign-in, billing webhooks, the operator console) uses a system role, and only for what they need.
- Technicians can be limited to certain clients; that limit is enforced the same way.

## Requests and permissions

- Pages are React Server Components; changes go through Server Actions.
- Every action re-loads the signed-in person and checks a named permission (for example "reply to tickets" or "manage clients") before touching data.
- Sign-in methods: password plus an authenticator app (always on), or Microsoft / Google single sign-on when a company allows it. The client portal uses one-time emailed links and signed, short-lived sessions.

## The background worker

A separate process from the web app, so slow work never blocks a page:

- polls connected mailboxes and turns new mail into tickets (or replies on existing ones),
- sends outgoing email from a queue, with retries,
- keeps SLA clocks and warnings up to date,
- opens recurring tickets and processes monitoring alerts,
- runs billing reminders, trial expiry and seat syncing with Stripe,
- sends weekly client summaries,
- alerts the operator when something needs attention (failed backups, failing mailboxes, the worker itself stopping).

## Payments

- Plans are priced per technician per month, with optional limited offers (a number of companies, a seat cap, and a lock-in period before moving to the standard price).
- Companies subscribe through Stripe Checkout and manage cards and invoices in Stripe's Customer Portal.
- Stripe reports changes through **signed webhooks**. The app never trusts the browser about payments, and re-reads the subscription from Stripe on each event, so events arriving out of order can't leave a company in the wrong state.
- Unpaid companies get reminders, then a grace period, then a pause: nothing is deleted, and paying unlocks it immediately.

## AI features

- Only the ticket being worked on is sent to the model, and only when someone clicks an AI button. Nothing is used to train models.
- A fast, inexpensive model handles summaries and quick tickets; a stronger model writes reply drafts that a person reviews before sending.
- Usage is metered per company against a monthly allowance; companies can bring their own API key for unlimited use, and AI can be turned off per company or per client.

## Security practices

- Secrets (vault passwords, API keys, integration credentials) are **encrypted at rest**, with keys kept outside the database and support for rotating them.
- Strict security headers (Content Security Policy, HSTS, no framing) and secure, HTTP-only cookies.
- Public forms are protected by honeypots, signed form timing and layered rate limits.
- Every sensitive action is written to a per-company **audit log**; password reveals are rate-limited and flagged.
- Operator access to a company's data needs that company's explicit, time-limited permission, and is fully logged.
- Dependencies are kept current and audited.

## Running it

- One command deploys: back up, build, migrate, restart, health-check.
- The database is backed up nightly, and the backups are copied off the server.
- Cloudflare sits in front for TLS, filtering and rate limits; the server itself exposes no public ports.

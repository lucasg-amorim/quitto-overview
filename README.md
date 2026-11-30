# Quitto

**Receivables recovery over WhatsApp, with Pix payments and a human in the loop.**

Multi-tenant platform that helps small clinics and businesses collect overdue payments, fill cancelled appointment slots and win back inactive customers, all through the channel their customers actually answer: WhatsApp.

`PostgreSQL 16` · `n8n (queue mode)` · `Python` · `WhatsApp Cloud API` · `Pix`

> Source code is private. This page describes the design. I'm happy to walk through the implementation in an interview.

---

## Highlights

- **Tenant isolation enforced by the database.** Row-level security on 29 tables, fail-closed: a query without a tenant bound to the session returns zero rows.
- **Ten send-time gates.** Every message passes consent, open balance, suppression, time window, frequency cap, recent reply, minimum amount, account status, template approval and a global kill switch, checked at send time, not at scheduling time.
- **Payment in the conversation.** Each reminder carries a Pix copy-and-paste code. When the payment lands, one transaction records it, updates the balance, cancels pending reminders and suppresses the contact.
- **Webhooks are a shortcut, polling is the guarantee.** An hourly sweep reconciles with the payment provider, so a lost webhook never means charging someone who already paid. Reprocessing is idempotent.
- **Secrets the app role cannot read.** Provider API keys are encrypted under a master key. The role used by workflows has no `SELECT` on the table that stores them.
- **Automation never lowers the price.** Discounts, installments and escalations go to the business owner over WhatsApp, with expiring confirmations on every destructive action.
- **Immutable migrations.** Each applied migration is checksummed; the runner stops if one changes.

## Architecture

```mermaid
flowchart LR
  C[Customer] <--> W[WhatsApp Cloud API]
  O[Business owner] <--> W
  W --> R[Receiver<br/>HMAC, dedup, routing]
  R --> DB[(PostgreSQL 16<br/>RLS per tenant)]
  R --> K[Owner console]
  K --> DB
  P[Hourly planner] --> DB
  DB --> G{10 gates}
  G --> S[Dispatcher] --> W
  A[Payment provider · Pix] --> V[Reconciliation sweep] --> DB
  DB --> M[Monthly PDF report]
```

## By the numbers

| | |
|---|---|
| Automated checks | 595, across 7 pure-SQL test suites |
| Migrations | 18 |
| n8n workflows | 12 |
| Tables under RLS | 29 |

## Stack

PostgreSQL 16 · n8n in queue mode · Python (standard library only) · Docker Compose · Caddy · WhatsApp Cloud API · Pix via payment provider API

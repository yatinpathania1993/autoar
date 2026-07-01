# AutoAR — Accounts Receivable, automated

A working prototype that automates a generic **Accounts Receivable (AR)** process end to end. Instead of a person manually chasing invoices in a spreadsheet, AutoAR ages the whole book, prioritizes who to contact, drafts the right email for each account, flags the risky ones for a human, and keeps the AR metrics live.

**Modeled on a healthcare book of business** — the customers are clinics and health systems billed for services (net-30 terms).

---

## The manual AR process it replaces

A typical AR clerk does this by hand, every week:

1. Open the invoice list and figure out which invoices are overdue and by how many days.
2. Sort them by how late / how much money is at stake.
3. Decide the right tone for each (gentle nudge vs. firm vs. final notice).
4. Write and send each email one at a time.
5. Escalate the worst ones to a manager or collections.
6. Re-tally the totals (outstanding, overdue, DSO) for the finance update.

AutoAR does all six automatically.

---

## What it does

- **Auto-ages the book** into standard buckets (Current, 1–30, 31–60, 61–90, 90+) by amount.
- **Live AR metrics** — Total Outstanding, Overdue, At-Risk (90+ days), and **DSO** (weighted average days outstanding) — all computed from the data, not typed in.
- **Auto-prioritized collections worklist** — every open invoice sorted highest-risk-first, each tagged with a **stage** and a **next action** from transparent rules:

  | Days overdue | Stage | Action |
  |---|---|---|
  | Not due | Monitor | No action |
  | 1–15 | Friendly | Send friendly reminder |
  | 16–45 | Firm | Send firm reminder |
  | 46–90 | Final notice | Send final notice |
  | 90+ | Escalate | Route to collections / human review |

- **AI-drafted outreach** — clicking **Draft** generates a complete, personalized collection email (subject + body) with the tone matched to the account's stage, the customer name, invoice number, amount, days overdue, and a payment-link placeholder. One click, ready to review and send.
- **"What the system did"** — a plain-language summary of every decision the automation made in that run, so nothing is a black box.

---

## Tools used to build it

| Layer | Tool | Why |
|---|---|---|
| **App** | A single self-contained **HTML file** — HTML + CSS + vanilla **JavaScript** | No framework, no build step, no dependencies. Opens in any browser and hosts anywhere in seconds. |
| **AI** | **Anthropic Claude API** (Claude Sonnet) | Drafts each collection email from the invoice's stage and details. Falls back to a built-in template if the API isn't reachable, so the app works offline. |
| **Charts / UI** | Hand-built with **SVG + CSS** | No chart library — keeps it dependency-free, fast, and easy to read. |
| **Built with** | **Claude** as the pair-programmer | The prototype itself was built AI-first — the same way I'd approach automating real ops work. |

**Automation logic** (aging, stage rules, escalation thresholds, DSO) is all deterministic and lives in ~150 lines of JavaScript, so the "why" behind every action is auditable.

---

## Run it

- **Open** `autoar.html` in any browser, **or** host the file on Vercel / Netlify / GitHub Pages.
- Click **Draft** on any account to generate a collection email.
- Click **Run automation** to re-age the book and rebuild the queue.

> Prototype with sample data. Payment links are placeholders.

---

## What a production version would add

- Pull live invoices from the billing system (Stripe, QuickBooks, NetSuite) instead of sample data.
- **Payment reconciliation** — match incoming payments to invoices and auto-close them.
- Scheduled sending with an **approval gate** for anything past the "firm" stage.
- A logged **touch history** per account and CRM sync.
- Learn the best send-time and cadence per customer over time — the personal library of automations gets smarter the longer it runs.

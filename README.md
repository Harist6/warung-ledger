# WarungLedger

**Cashflow & credit readiness for Indonesia's micro shops.**

Live demo: https://harist6.github.io/warung-ledger/

## The problem

Indonesia has tens of millions of micro businesses. A typical *warung* (neighbourhood kiosk) runs on cash and memory: sales in a notebook, customer credit (*bon*) in the owner's head. When the owner applies for a small loan, the shop looks invisible — no records, no score, no credit — even when the business is healthy.

## The solution

WarungLedger turns a 10-second daily habit into a lender-readable financial record:

- **Daily cash book** — sales, expenses, *bon* issued and repaid, recorded in seconds.
- **Cashflow dashboard** — today vs. the last 14/30 days, net cashflow, outstanding customer credit.
- **Transparent credit-readiness score (0–100)** — a published formula over the shop's own records, no black box:
  - Recording consistency (share of days with entries) — 30 pts
  - Cashflow margin (net ÷ sales) — 25 pts
  - Bon repayment rate (repaid ÷ issued) — 25 pts
  - Revenue stability (1 − coefficient of variation of daily sales) — 20 pts
- **Stock watch** — fast movers below par level flagged before the shelf goes empty.
- **Shareable proof** — one-tap WhatsApp summary for a lender/cooperative and full CSV export a lender can audit.

## Design choices

- **Offline-first, no account, no card.** Everything runs in the browser and persists in `localStorage`. A warung with zero signal still works; the owner's data never leaves the phone.
- **Honest scoring.** The score is a *readiness indicator*, not a lending decision, and every input is visible and auditable. The owner can see exactly which habit moves the score.
- **Zero dependencies.** One HTML file, vanilla JS, canvas chart. Loads fast on low-end Android phones, the device class this market actually uses.

## Demo data

The app seeds 30 days of realistic, deterministic demo data for “Warung Bu Sari, Losari” so judges see a living record immediately. Add your own entries — every KPI, chart and score factor recomputes instantly. Demo data is illustrative, not real customer data.

## Tech stack

HTML5, CSS, vanilla JavaScript, Canvas 2D, localStorage. Hosted on GitHub Pages.

## Roadmap

- WhatsApp-based entry (send “jual 150rb” to a bot) for owners who won't open an app
- Cooperative/lender view with consent-based record sharing
- Multi-shop support for small chains and market stalls

Built for BeyondTomorrow Summit Chapter 02 — FinTech track.

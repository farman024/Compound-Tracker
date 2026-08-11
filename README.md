# Falcon's Vault — Wealth Builder

A dark, gold-themed compound-interest calculator and wealth tracker. Model a "hunt" (your compounding campaign), see when you hit milestones, then log your real monthly results and watch the actuals line up against the projection.

## Features

### The Command Center
Set the rules of the hunt and forge the projection:

- **Vault Seed ($)** — starting balance
- **Hunt Yield (%)** — expected monthly compound rate
- **Gold Poured In ($)** — optional monthly injections
- **Hunt Length (Months)** — how long the projection runs
- **The Firm's Cut of Gains (%)** — fee skimmed off gains each month
- **Cash Out Starting Month** — when you start withdrawing

### Projection & Ledger
- Growth chart (gold projection line) with the **Projection On/Off** toggle
- Actual logged balances overlaid as a green dashed line
- Full month-by-month ledger table with gain %, balance, and milestone badges
- **Show All** to view every month, not just the first N
- **Export CSV** to download the ledger

### Tiers / Milestones
Progress bars toward each vault milestone ($500, $1k, $2.5k, $5k, $10k …) with the projected month you'll cross it.

### Hunt Log
Track reality against the plan:

- Log each month's **organic** growth and **injected** capital (firm payouts)
- Running balance + monthly % computed automatically
- Edit (pencil) or delete (✕) any entry — balances recompute from the anchor
- All-time totals plus a **THIS YEAR** summary strip
- **Backup / Restore** (JSON) and **Clear All**

## Persistence

Everything is saved in your browser's local storage — no accounts, no server. Open the page, and your configuration and logs come right back.

## Run Locally

The app is a single self-contained `index.html` (no build step). Just open it in a browser:

```
start index.html
```

Or serve it from any static server for a proper PWA install experience:

```
npx serve .
```

## Deployment

Live on GitHub Pages:

```
https://farman024.github.io/Compound-Tracker/
```

## Tech

- Vanilla HTML / CSS / JS — no frameworks, no dependencies
- `manifest.json` for PWA installability
- **Gilded Obsidian** theme — dark UI in DM Mono / Bebas Neue with a gold-on-obsidian palette

> *"Wealth is a hunt. Lay the bait, track the trail, bank the gold."*

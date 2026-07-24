# Money Management Dashboard

A private, offline, **single-file** dashboard for managing your money by hand — net worth, account balances, asset allocation, a deployment plan, and subscriptions. Manual weekly entry means **no Plaid, no linked accounts, and no monthly fees**.

Built to replace paid tools like Monarch or Copilot with something you own and control.

## Features

- **Net worth over time** — save a weekly balance snapshot and watch it chart your growth.
- **Accounts** — track balances across your banks and brokerages (Chase, VIO, Climate First, Fidelity, …), including credit cards and loans as liabilities.
- **Allocation** — see your actual split vs. three target funds, with the exact dollars to add or trim to rebalance.
- **October (deployment) plan** — track a capital-deployment plan item-by-item with progress bars.
- **Subscriptions** — every recurring charge, normalized to monthly/annual totals, with renewal highlighting and a **calendar (`.ics`) export** so reminders land in your real calendar.
- **Light / dark mode** and a clean, responsive layout.

## Getting started

1. Download or clone this repo.
2. Open **`index.html`** in any web browser (just double-click it). No install, no server, no sign-in.
3. On the **Accounts** tab, enter your current balances.
4. On **Overview**, click **Save weekly snapshot** each week — that's what builds your growth chart.
5. On **Allocation**, rename the three funds to your real targets and set each target %.
6. On **Subscriptions**, add your recurring charges and click **Export reminders (.ics)**.

## Privacy & backups

All data is stored **locally in your browser** (`localStorage`) — nothing is ever uploaded anywhere. The app makes no network requests.

Because the data lives in one browser on one device, back it up regularly:

- **Data → Export** saves everything to a JSON file.
- **Data → Import** restores it, or moves it to another browser or computer.

## Tech

Plain HTML, CSS, and JavaScript in a single self-contained file — no dependencies, no build step, works fully offline.

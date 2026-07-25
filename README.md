# Life Dashboard

One private, **offline, single-file** dashboard for every part of your life — money, food & macros, fitness, habits, and goals. Open `index.html` in any browser; no install, no account, no fees, and **zero network requests**.

## Modules

- **💰 Money** — net worth over time (weekly check-in flow with per-account history), accounts across your banks/brokerages, a **manual stock portfolio tracker** (holdings, cost basis, gain/loss, position weights, a check-in-style price updater, and optional linking so your brokerage account balance mirrors the portfolio), allocation vs. three fund targets with exact rebalance amounts, a capital-deployment plan tracker, and a subscription tracker with renewal highlighting + calendar (`.ics`) reminders.
- **🍽 Food** — describe what you ate in plain English (“half a lb of ground beef, 2 eggs and a handful of cheese”) and a built-in **offline nutrition database (~130 foods)** computes the macros — no lookups ever leave your device. Teach it any food it doesn't know once and it remembers. Daily calorie & macro meters vs. your targets, a saved-meal library for one-tap logging, a grocery checklist, and a weekly prep planner that **generates your week** from your grocery list and the meals you actually eat — cheat meals included at your usual rate.
- **💪 Fitness** — 5-second workout logging, a weekly goal ring, streaks, a 16-week activity heatmap, planned-vs-attended rate from calendar gym events (with one-tap "log it?" prompts on Home), and a free-slot finder that suggests workout times in your calendar gaps.
- **✅ Habits** — daily checklist with streaks and 7-day history dots.
- **🎯 Goals** — anything with a number: target, progress bar, due date.
- **📅 Calendar** — import your Google Calendar `.ics` exports (multiple files at once, fully offline) into a month grid + 14-day agenda. Repeating events are expanded, work shifts are detected by keyword, big upcoming events become countdown chips on Home, the dashboard's own renewal/plan/goal dates overlay automatically, and **Export my dates** produces one `.ics` (renewals, plan dates, goal deadlines, meal-prep day) to import into Google Calendar for phone reminders.
- **💵 Income & forecast** (Money → Income) — income sources (hourly/salary/per-shift), expected pay computed from calendar shifts × your wage with a month-by-month scheduled-income breakdown, **tax estimation for all 50 states + DC** (federal brackets, FICA, state rules; filing status) so the forecast runs on take-home pay, expected monthly outflow, net-per-month, 3/6/12-month projections, and an ETA for your net-worth goal.
- **🏠 Home** — a true command center: a **universal quick-add bar** (press `/` anywhere — type "2 eggs and toast", "legs 45", "buy chicken, rice", "VOO 530", or a habit name and it routes to the right module with a live preview), a **Today strip** merging every module's day (shifts with pay, planned prep meals with one-tap logging, renewals, habits left), a **Last Week in Review** cross-module scorecard, countdown chips, and per-module summary cards.
- **🔗 Interlinks everywhere** — goals can **auto-track** live values (net worth, account balances, portfolio, workout days, habit streaks); habits can **auto-complete** when the linked action happens (log a meal, log a workout, do a check-in, hit protein, clear groceries); training days **bump your calorie/protein targets** automatically; the prep plan feeds one-tap meal logging; and provenance chips show exactly which module a borrowed number came from.

Hide any module you don't use in **Settings → Modules** — the nav only shows what you keep.

## Security & privacy

- **Fully offline by design** — a strict Content-Security-Policy blocks all network traffic; the app makes zero requests.
- **Optional app lock** — set a passcode in Settings → Security and your data is encrypted at rest (AES-256-GCM, PBKDF2-derived key). Without the passcode — or a JSON backup — the data is unrecoverable, so remember it.
- **Privacy mode** — one click replaces every dollar amount with dashes; nothing is revealed on hover, and the real numbers aren't even in the page until you toggle the eye back off.
- Data lives only in your browser's local storage and in backups you export yourself.
- Note: when opened as a local file, other local HTML files opened in the same browser can share that storage — enable the app lock for true at-rest protection, or serve the file from a dedicated browser profile.

## Getting started

1. Download or clone this repo and open **`index.html`** (double-click).
2. **Money → Accounts**: enter your balances, then hit **Weekly check-in** — one guided pass that updates every balance and snapshots your net worth. Repeat weekly; the chart builds itself.
3. **Settings**: set your macro targets, workout goal, net worth goal, and toggle modules.
4. **Back up** from Settings → Data (JSON export/import, plus a net-worth CSV for spreadsheets). Browser storage can be cleared by the browser — export regularly.

## Design

Every module carries its own identity color (from the validated accessible palette) across the nav, ambient glow, buttons, and focus rings — switching modules re-tints the whole environment while chart data colors stay untouched. Cross-module data wears a provenance chip in its source module's color.

## Tech

Plain HTML/CSS/JS in one self-contained file. No dependencies, no build step, works from `file://` fully offline. Light & dark themes, mobile-friendly layout, accessible validated chart palette.

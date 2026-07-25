# Project conventions

## Delivery naming
- The canonical file in this repo is always `index.html`.
- Every build delivered to the user (file attachment) must be named `indexN.html`, where N increments by 1 each delivery. The user tracks versions by filename.
- Current: the user has `index6.html`. The next delivered build is `index7.html`, then `index8.html`, and so on.

## Project facts
- Single self-contained offline HTML app ("Life Dashboard"): Money (net worth, accounts, stocks, income/forecast, allocation, plan, subscriptions), Calendar (.ics import), Food (parser + prep generator), Fitness, Habits, Goals, Settings.
- Hard constraints: one file, zero network requests (strict CSP), localStorage key `mmd.v1` with lossless migrate(), optional AES-GCM app lock, privacy mode masks amounts as dashes (no hover reveal).
- After every change: syntax-check the extracted script with `node --check`, verify in headless Chromium (Playwright at `/opt/pw-browsers/chromium-1194/chrome-linux/chrome`), commit here AND sync `index.html` to the `3318` repo working copy, then send the user the new `indexN.html`.
- Pushes to GitHub currently fail with 403 (integration is read-only); keep committing locally and attempt one push per session milestone.

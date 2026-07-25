# Security notes (Life Dashboard)

This app was reviewed against a formal security work order. Because it is a **single self-contained offline HTML file** — no server, no database, no ports, no dependencies, no `.env`, no network (enforced by a strict Content-Security-Policy) — several work-order sections are satisfied by the architecture itself, and the rest are implemented in-app.

## How the app satisfies the work order

- **Local only / no public surface (S1):** the app is a file opened in a browser. There is no dev server, no `0.0.0.0` bind, no tunnel, no hosted database. For phone access use Tailscale + a tiny static file share, or just copy the file to the phone — never a public URL.
- **No sensitive identifiers stored (S2):** the app stores balances, categories, dates, and **aliased** account names only. The seed ships neutral aliases (`CHK_1`, `SAV_1`, `BROK_1`). The institution field is optional and flagged; **Settings → Security → Anonymize account names** rewrites existing accounts to aliases, clears institution fields, and shows the mapping once (never stored).
- **Application-layer encryption (S3):** optional app lock encrypts the entire state at rest with **AES-256-GCM**, key derived from a passcode via **PBKDF2 (210k, SHA-256)**, unique random IV per write, GCM auth tag verified on decrypt (fails loudly). The key lives in memory only; a reload requires re-entering the passcode. Verified: raw storage shows only ciphertext, no readable balances or names.
- **Secrets / repo hygiene (S4):** there are no secrets, tokens, or `.env` files in this architecture. The repo contains no institution names (checked). Keep the repo private regardless.
- **Manual data entry only (S5):** manual entry / natural-language logging only. No bank APIs, no Plaid, no aggregator tokens. CSV support (if added) parses locally and never uploads.
- **Backups (S7):** with the lock on, **Export backup** writes ciphertext (`.backup.json`, `{enc:1,...}`); import detects it and asks for that backup's passcode. A separate, confirmed **Export decrypted copy** exists only for deliberate migration. Restore tested end-to-end.

## What is still on the user (machine hygiene — S6, and the local threat model)

The app is exactly as safe as the laptop it runs on. Do the S6 checklist: full-disk encryption (BitLocker), real login password + short lock timeout, audit browser extensions (a top infostealer vector — and note browsers share `localStorage` across local files, so the app lock matters), no pirated software, keep OS/browser updated. Store the passcode in a password manager — losing it means the encrypted data is unrecoverable by design.

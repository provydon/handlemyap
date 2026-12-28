# handlemyap — project guide

An **AI accounts-payable inbox**. A vendor invoice arrives (public link, dashboard upload, REST
API, or MCP) → Claude reads and normalises it → it waits in a review queue → a human clicks
**Pay with PayPal** and pays the vendor (the `payee`) from their own PayPal. Nothing is
auto-paid; the platform takes no cut and holds no funds — it's a pass-through.

**Stack:** Laravel 13 · PHP 8.3 · SQLite (local + tests) · Postgres in prod (Render) ·
Sanctum · Vite frontend. Payments via PayPal. AI extraction via Claude.

## Everyday commands

```bash
composer install && npm install
cp .env.example .env && php artisan key:generate
php artisan migrate --seed       # SQLite — no DB server needed locally
php artisan serve                # http://localhost:8000
npm run dev                      # Vite assets

php artisan test                 # test suite (uses a fake gateway + stub extractor)
vendor/bin/pint                  # PHP formatting — run before pushing
```

New here? Read **CONTRIBUTING.md** for full setup and the PR workflow.

## Key docs
- **CONTRIBUTING.md** — setup + branch→PR→self-merge workflow + definition of done
- **REVIEW.md** — the bar every PR must meet (the automated review enforces it)
- **docs/business-rules.md** — how the product actually works (invoices, intake doors, AI
  extraction, PayPal pay flow, payouts) — read before touching the pay/capture path
- **docs/deploy.md** — deploy runbook (merge to `main` → Render auto-deploys)

## Review bar
Every PR must meet **REVIEW.md**; the automated review enforces it. A PR is mergeable only when
CI is green and you've resolved the review. Merging to `main` deploys to prod (see deploy doc).

## Conventions & gotchas (grounded in the code)
- **Payments must be idempotent.** The same PayPal order can be captured by both the SDK
  `capture()` and the redirect `return()`; the only guard today is a `status === paid` check,
  and `markPaidByCheckout` has no lock/unique constraint — **don't add pay paths without a
  real idempotency guard** (see `docs/business-rules.md` open questions).
- **Never pay an invoice with no `payee`.** The pay gate currently checks only amount+currency,
  so a payee-less invoice can be paid and the money settles to the *platform* PayPal, not the
  vendor. Treat a missing payee as unpayable.
- Money is `decimal(15,2)` / cast `decimal:2` throughout — keep it that way, never float.
- Side effects should be queued, not inline in a request.
- Tests must assert the real flow (an invoice actually marked paid, a payout recorded), not
  just that code ran.
- Migrations must have a working `down()`.

## Where things live
- Models: `app/Models` · Controllers: `app/Http/Controllers` (+ `Api`) · Jobs: `app/Jobs`
- MCP intake: `app/Mcp` (or the MCP surface) · Migrations: `database/migrations`
- Tests: `tests/Feature`, `tests/Unit` (gateway faked via `HANDLEMYAP_GATEWAY=fake`)

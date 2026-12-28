# Contributing to handlemyap

From a fresh machine to a merged pull request. Read it once end to end. The workflow is built
so you can ship on your own — CI and an automated review check your work before anything merges.

handlemyap moves real money (PayPal), so read §4 before your first deploy.

---

## 1. One-time setup

**You'll need:** PHP 8.3+, Composer, Node 18+, and Git. **No database server needed** — local
dev and tests use SQLite.

**Secrets you get from the maintainer** (not in the repo): PayPal and Claude/Anthropic **test**
credentials, for the pay flow and AI extraction.

```bash
git clone https://github.com/provydon/handlemyap.git
cd handlemyap

composer install
npm install

cp .env.example .env
php artisan key:generate
# Edit .env: add the PayPal + Claude test keys the maintainer gives you.

php artisan migrate --seed       # SQLite file — no DB server to run
php artisan serve                # http://localhost:8000
npm run dev                      # Vite assets, hot reload
```

For queued work locally: `php artisan queue:work` (queue uses the database driver).

---

## 2. Before you write code

- Read **CLAUDE.md** (stack, commands, gotchas) and **REVIEW.md** (the bar your PR must meet).
- Read **docs/business-rules.md** before touching the invoice pay/capture path — the payment
  idempotency and "no payee" rules there are load-bearing.

---

## 3. The workflow (branch → PR → self-merge)

```bash
git checkout main && git pull
git checkout -b <yourname>/<short-description>

# ... make the change ...

vendor/bin/pint        # format PHP
php artisan test       # run the suite — add/adjust tests for your change

git add -p
git commit -m "feat(invoices): block paying an invoice with no payee"
git push -u origin HEAD
gh pr create --fill --base main
```

Commit messages: `type(scope): summary` (`feat`, `fix`, `chore`, `perf`, `refactor`, `test`,
`docs`). Keep PRs small and single-purpose.

---

## 4. What "done" means — and how deploy works

A PR is ready when **all three** hold:

1. ✅ **CI is green** — `laravel-tests` (the suite) and `linter` (Pint).
2. ✅ **The automated Claude review is resolved** — address each inline comment or reply why
   it's fine. Don't merge over unaddressed findings.
3. ✅ **You've self-checked against REVIEW.md** — especially §2 (schema/money) and, for pay
   changes, idempotency.

When those hold, **you merge your own PR.** `main` is protected so you can't merge red.

**Deploying = merging to `main`.** Render auto-deploys on push to `main`; the container start
script runs migrations (and seeds demo data) then serves. See **docs/deploy.md** for watching a
deploy, rollback, and money-flow safety.

> Never disable a test to go green, and never merge a change to the pay/capture path without a
> test proving it can't double-pay.

---

## 5. Getting unblocked

- Re-run the review on a PR by commenting **`@claude review`**.
- Setup trouble (PayPal/Claude keys, a failing seed) is a maintainer question — ask early.
- Found a bug outside your ticket? Open a Linear issue in the **handlemyap** project rather than
  fixing it inline.

# Deploy runbook — handlemyap

How handlemyap gets to production, and how you ship safely on your own. It moves real money
(PayPal), so read §4 before your first deploy.

---

## 1. TL;DR — how you deploy

**Deploying = merging a green, reviewed PR into `main`.** There is no separate deploy step —
Render watches `main` and auto-deploys on every push.

1. Open your PR (see CONTRIBUTING.md).
2. CI green (`laravel-tests`, `linter`) + Claude review resolved.
3. Merge to `main`.
4. Render builds and deploys automatically. Watch it (§3).

`main` is branch-protected, so you can't merge something red — that's the net that lets you
deploy without a gatekeeper.

---

## 2. What's running in production

Defined in [`render.yaml`](../render.yaml) — Render, Docker runtime, branch `main`:

| Service | Type | Notes |
|---------|------|-------|
| `handlemyap` | web | The app |
| `handlemyap-db` | database | Render-managed **PostgreSQL** (prod DB; local dev uses SQLite) |

**On each deploy** the container start script (see `Dockerfile`) **migrates, seeds demo data,
caches config, and serves**. So your migrations apply automatically on deploy.

> Note the start script also **seeds demo data** on boot — keep seeders idempotent/safe to
> re-run, and don't let a seeder clobber real data.

---

## 3. Watching a deploy

- **Render dashboard** → the `handlemyap` service → **Events** (deploy status) and **Logs**.
- A deploy is done when the service shows **Live** with your commit SHA.

---

## 4. Safety — read before shipping (this app pays vendors)

- **Never push directly to `main`** — always via a PR (it's protected anyway).
- **Never merge red CI** to get something out.
- **The pay/capture path is the dangerous part.** A change there must be idempotent — the same
  PayPal order can arrive via both the SDK capture and the redirect return. A regression can
  double-pay a vendor. Require a test proving it can't. See `docs/business-rules.md`.
- **Never allow paying an invoice with no `payee`** — the money would settle to the platform
  PayPal, not the vendor.
- **Migrations run on live data** — reversible `down()`, no destructive changes without a
  backfill plan.
- **Secrets/config** (PayPal, Claude keys) live in **Render environment groups**, never in the
  repo.

---

## 5. Rolling back

1. **Fastest:** Render dashboard → `handlemyap` → **Manual Deploy → Rollback** to the last
   known-good commit.
2. **Via git:** `git revert` the bad PR, merge — Render auto-deploys the revert.

A rollback of the image does **not** undo a bad migration — you may need its `down()` or a
fix-forward. Don't guess on the production database; ask a maintainer.

---

## 6. First-time access checklist

- [ ] You can merge to `main` (write access + protection lets you self-merge when green).
- [ ] You can see the Render dashboard for `handlemyap`.
- [ ] You know where the prod env group is (PayPal/Claude keys).
- [ ] You've shipped one tiny safe change end-to-end and watched it go Live.

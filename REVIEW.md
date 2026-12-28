# Review bar

The checklist every PR clears before it merges, written so a reviewer — human or the
automated Claude review — can check it without re-deriving "good judgment" each time.
Stack is Laravel 13 + Inertia (Vue) + Postgres; Stripe + Paystack for money.

## 0. PR hygiene — makes review possible
- [ ] **Single purpose.** One concern per PR. Split refactor + feature + migration.
- [ ] **Description says what, why, and how it was verified** (the command you ran, what you
      tested on staging). "Added endpoint" is not verification.
- [ ] **Schema changes called out**, migration linked.
- [ ] **UI changes include a screenshot or screen recording** (before/after). No image → the
      UI section below is assumed *not* done.

## 1. Correctness — does it actually work
- [ ] **Tests cover the changed behavior**, including the path that was broken. Tests must
      assert the real user flow (the charge happened, the redirect 200s, the scan checks in) —
      not merely that code ran without error.
- [ ] **The three non-happy paths exist:** empty input, failure, and the slow/pending case.
- [ ] **No N+1.** Eager-load relations (`with()`); don't query inside a loop. Check the count.
- [ ] **Migrations reversible** — `down()` works, or the PR says why it can't.
- [ ] Nothing hardcoded that belongs in env/config. Errors handled, not swallowed.

## 2. Database schema — the expensive-to-undo decisions
- [ ] **Every foreign key has an index** and a deliberate `onDelete`. Postgres does **not**
      auto-index FKs; `foreignId()->nullable()` without `constrained()` gives neither.
- [ ] **Money is `decimal` (or integer minor units), never `float`.**
- [ ] **Nullable vs NOT NULL is a decision, not a dodge.** Default to NOT NULL + a real default.
- [ ] **Status/type columns constrained** (enum cast / check / FK), not free-text that drifts.
- [ ] **No derived/duplicated data stored** without a reason + a sync story (a `total` that can
      disagree with its line items is a trap).
- [ ] **Multi-tenant tables carry the event/owner key**, and every query is scoped to it. One
      missing scope is a cross-event data leak.
- [ ] **Don't leak sequential integer IDs** for tenant-owned resources in URLs/APIs.
- [ ] `created_at`/`updated_at` present; soft deletes where history matters; indexes match the
      queries the feature runs.

## 3. System design — judgment that compounds
- [ ] **New dependency justified** vs framework/stdlib.
- [ ] **Side effects queued, not inline** — email (SES), external API calls → a job.
- [ ] **Anything that charges money or sends a message is idempotent** (dedup / status guard).
      Double-submits and retries will happen.
- [ ] **Business logic isn't in the controller or the Vue component.** Controllers coordinate;
      services/actions/models hold the rules; components render.
- [ ] **Authorization is checked**, scoped to the event owner/admin — not just "is logged in"
      or "has an event in session."
- [ ] API/contract changes are backwards-compatible or versioned. Failure paths are designed.

## 4. UI/UX — taste made checkable
- [ ] **Loading, empty, and error states all exist.** A fetch with no `catch` that renders
      "nothing here" on failure is a bug, not an empty state.
- [ ] **Forms behave:** inline validation, submit disabled while submitting (no double-charge),
      errors next to the field that caused them, a clear success state.
- [ ] **Mobile actually opened** — this is a B2C product; phone is primary.
- [ ] **Consistent with the rest of the app** — reuses spacing/type/color, not one-off styling.
- [ ] **Accessible basics:** labelled inputs, visible focus, real contrast, keyboard-navigable.
- [ ] **Destructive actions confirm.** No lorem/dev-speak/raw error dumps shown to users.

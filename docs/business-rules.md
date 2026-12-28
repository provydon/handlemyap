# handlemyap Business Rules

The rules the handlemyap platform lives by, written down so a new engineer (or an AI agent) working
on this codebase does not have to rediscover them by reading every model and controller.

handlemyap is an **accounts-payable inbox**. A vendor's invoice arrives in any format — a PDF, a
photo, a screenshot, plain text, or structured JSON — through one of four doors (a public intake
link, a dashboard upload, the REST API, or the MCP server). **Claude reads each one** and normalises
it into structured, payable fields. Every invoice then waits in a review queue until a human presses
**Pay with PayPal**, which opens PayPal Checkout; the operator logs into *their own* PayPal and pays
the vendor (the vendor is the `payee`) from their own balance or card. Nothing is auto-paid and
nothing is funded from a platform balance. It was built for the "Build What's Next with PayPal and
AI" hackathon (`README.md`, `SUBMISSION.md`).

**How to use this file**

- Read the sections that touch what you are changing — invoices, extraction, vendors, the PayPal
  flow, payouts, money, tenancy, the three API surfaces — before you write code.
- Each rule names **where it lives** in code so you can verify it and find the blast radius. Rules
  are stated the way the code actually behaves, not the way a feature was once described.
- Where the code is genuinely ambiguous, half-built, or carries vestigial churn, the rule is **not**
  asserted — it is logged under **Open questions** at the end.

A note on vocabulary. **"Account" / "operator" / "owner"** means the `User` — the accounts-payable
person who signs in, owns a queue of invoices, and pays them. **"Vendor" / "payee"** means a
`Vendor` row: the person or business being paid; a vendor has *no* login. **"Integrator"** means an
external system (the README's running example is NotaryDash) that pushes payables in over the REST
API or MCP with its own Sanctum token. There is no admin/staff role and no platform back office —
see §9.

A note on legacy churn. The product briefly modelled payouts over **Dwolla ACH**, then **Stripe**,
then **Paystack**, before settling on **PayPal Checkout as the only live rail**. Those earlier rails
survive only as dropped-column migrations and as stale wording in some docblocks and in the
`vendor_payout_methods` table comment. Treat any mention of Dwolla / Stripe / Paystack / "platform
Payouts batch" in code comments as dead history; the only rail the running code uses is `paypal`
(migrations `2026_10_28_*`, `2026_11_09_000001_drop_dwolla_columns`,
`2026_11_09_000002_drop_auto_pay_machinery`).

---

## 1. Accounts, handles & authentication

**1.1 An account is a `User`, and everything belongs to one.** Invoices, vendors and payouts all
carry a `user_id` and hang off the owner (`User::invoices/vendors/payouts`, each table's
`foreignId('user_id')->constrained()->cascadeOnDelete()`). There is no team, organization or
cross-account sharing — the `User` *is* the tenant (§8).

**1.2 Registration creates a user and auto-assigns a public handle.** `AuthController::register`
validates name/email/unique-email/confirmed-password, creates the user, then force-fills `handle`
from `User::makeHandle($name)`. `makeHandle` slugs the base and appends `1, 2, …` until it is unique,
falling back to `'user'` for an empty slug. The handle is the slug in the public intake URL
`/u/{handle}` (§3.1).

**1.3 A handle is user-editable and globally unique.** `SettingsController::updateHandle` accepts
`^[a-z0-9][a-z0-9-]*$`, max 40 chars, unique across `users` (ignoring the current user). Changing it
changes the account's intake link.

**1.4 Each account has a default currency, USD until changed.** The `users.default_currency` column
defaults to `'USD'` (migration `2026_10_25_000001`). `SettingsController::updateCurrency` upper-cases
and stores a 3-letter value. It is the fallback currency for an invoice that arrives without one
(§2.5) and for a newly-created vendor (§4.3).

**1.5 Two authentication worlds, one identity.** The browser dashboard uses session auth
(`Auth::attempt`, `web` middleware). The REST API and MCP server use **Sanctum bearer tokens**
(`User` uses `HasApiTokens`; `routes/api.php` is behind `auth:sanctum`; `McpController::authenticate`
resolves the bearer via `PersonalAccessToken::findToken`). A user mints and revokes named tokens in
Settings (`SettingsController::createToken` / `deleteToken`); the plaintext token is shown exactly
once.

**1.6 The dashboard dogfoods its own REST API with an ephemeral token.**
`DashboardController::index` deletes any prior token named `dashboard` and mints a fresh one on every
page load, handing it to the Blade view so the in-browser UI calls `/api/v1` exactly as an external
integrator would. Exactly one `dashboard` token is kept per user so they don't pile up.

---

## 2. Invoices & their lifecycle

**2.1 An invoice is the unit of work; its lifecycle runs through `status`.** The statuses are string
constants on `Invoice`: `received` (just arrived), `extracting` (AI reading), `needs_review`
(waiting on a human), `approved`, `scheduled`, `paying`, `paid`, `held`, `rejected`, `failed`. In
the **live code paths only `received`, `extracting`, `needs_review`, `paid`, `held` and `rejected`
are ever set** — `approved`, `scheduled`, `paying` and `failed` are declared but unused leftovers
from the dropped auto-pay design (see Open questions). `due_date=scheduled` wording in the constant
is aspirational only.

**2.2 `isTerminal()` is paid / rejected / failed.** `Invoice::isTerminal()`. Note `held` is **not**
terminal (a held invoice can still be paid), and `needs_review` is the normal resting state.

**2.3 Every invoice arrives through one of four sources and is processed by one orchestrator.**
`source` is one of `intake` (public link), `upload` (dashboard file), `api`, `mcp`, or `manual`
(dashboard quick-entry). The dashboard, the REST API and the MCP server are all thin callers of
`PayablesOrchestrator` — the "transport-agnostic heart" — so every door behaves identically:
**ingest → extract/normalise → match vendor → park for review** (`PayablesOrchestrator` class
docblock; `IntakeController`, `DashboardController::store`, `Api\V1\InvoiceController::store`,
`McpController::submitInvoice`).

**2.4 There are two ingest shapes: a document to read, or structured data to normalise.**
  - **Document** (`receiveUpload` → `processExtraction`, or the one-shot `ingestUpload`): stores the
    file to the `invoices` disk path immediately, parks the invoice as `extracting`, and returns at
    once so the uploader gets an instant confirmation; the AI read happens afterwards (synchronously
    in `ingestUpload`, or in the background via the `ExtractInvoice` job when deferred — §3.4).
  - **Structured data** (`ingestData`): used by the manual forms, the REST JSON body and every MCP
    `submit_invoice`. It skips extraction and takes the caller's fields as given, defaulting
    `confidence` to 100.

**2.5 Extraction never leaves an invoice without a currency.** After a read, if `currency` is still
blank `finalize()` sets it to the account's `default_currency`, else `'USD'`
(`PayablesOrchestrator::finalize`).

**2.6 Every invoice routes to `needs_review` — there is no auto-pay.** `PayablesOrchestrator::route`
unconditionally sets `status = needs_review` and clears `review_reasons`. The orchestrator docblock
and `IntakeController` both state the rule plainly: "Nothing is paid automatically." This is why the
public intake endpoint is safe to leave unauthenticated (§3.1). The AI's `confidence` score is stored
but **not** used to branch routing, and `review_reasons` is always left null (see Open questions).

**2.7 `external_ref` is the idempotency key for structured ingest.** In `ingestData`, when
`external_ref` is present and the account already has an invoice with that ref, the existing invoice
is returned unchanged — so an integrator (or an MCP agent) can safely retry a `submit_invoice`
(`PayablesOrchestrator::ingestData`; `README` "REST API"; MCP `submit_invoice` schema). The
per-user `(user_id, external_ref)` index backs this. **Document ingest has no such dedup** — a
re-uploaded file creates a new invoice.

**2.8 `isPayable()` is a three-part gate.** `Invoice::isPayable()` = `amount > 0` **and** a filled
`currency` **and** `vendor?->isPayable()` (the vendor has an email, §4.4). Note this method is a
helper and is **not** what the pay flow actually enforces — the PayPal "start" checks only amount and
currency (§5.2), so an invoice with no payee can still be "paid" (to the platform account). See Open
questions.

**2.9 An invoice's stored document is owner-only and served via a short-lived URL.**
`DashboardController::file` aborts unless the requester owns the invoice and the file exists, then
redirects to a 5-minute `Storage::temporaryUrl` (private S3) or, when the disk can't sign (local
dev), streams the download through the app.

---

## 3. The four intake doors

**3.1 Public intake (`/u/{handle}`) is unauthenticated by design.** `IntakeController` resolves the
owner by handle (`firstOrFail`), accepts either a file upload or manual fields, and writes straight
into that owner's queue with `source = intake`. It is rate-limited to **15 requests/minute**
(`throttle:15,1` in `routes/web.php`) and file uploads are capped at **10 MB** (`file|max:10240`).
Manual intake requires a vendor email (so the owner can actually pay them); dashboard manual entry
does not (§3.2). Safety comes from the no-auto-pay rule (§2.6), not from auth.

**3.2 Dashboard upload / manual entry.** `DashboardController::store` takes a file (→ `ingestUpload`,
read synchronously) or manual fields (`vendor_name`, optional `vendor_email`, `amount`, 3-letter
`currency`, optional `due_date`) → `ingestData` with `source = manual`.

**3.3 REST API (`POST /api/v1/invoices`).** `Api\V1\InvoiceController::store` accepts a multipart
`file` or a JSON body, scoped to the token's user. `source` is sanitised to the allowed set, else
`api`. A file upload defaults to synchronous read unless `defer=true`, in which case it stores the
file, returns immediately at `extracting`, and queues `ExtractInvoice`. Returns the invoice `201`.

**3.4 Deferred extraction runs in a background job.** `ExtractInvoice` (`$tries = 3`) loads the
invoice by id and calls `processExtraction`, which is **idempotent** — it no-ops unless status is
`received`/`extracting`, so a retry or a double-dispatch can't re-read an already-routed invoice
(`ExtractInvoice::handle`, `PayablesOrchestrator::processExtraction`). The public intake upload path
also defers via this job.

**3.5 MCP server (`POST /mcp`).** `McpController` is a self-contained JSON-RPC 2.0 endpoint speaking
MCP protocol `2025-06-18`. `initialize` and `ping` need no auth; every other method requires the
Sanctum bearer and is scoped to that user. Tools: `submit_invoice` (→ `ingestData`, `source = mcp`,
idempotent on `external_ref`), `list_invoices`, `get_invoice`, `list_payouts`. Tool-level errors are
returned inside the result as `isError: true` text (not JSON-RPC errors) so the agent can read them.
`submit_invoice` requires `vendor_name` and a numeric `amount`; currency defaults to `USD`.

---

## 4. AI extraction & vendor matching

**4.1 AI is confined to one step: reading the document.** The `InvoiceExtractor` interface has a
single method, `extract(Invoice): array`. Everything downstream (vendor matching, routing, the
PayPal flow) is deterministic and auditable (`InvoiceExtractor` docblock,
`PayablesOrchestrator` docblock). The concrete extractor is chosen at bind time in
`AppServiceProvider`: `AiInvoiceExtractor` when `handlemyap.extractor === 'ai'`, or `=== 'auto'`
**and** an `ANTHROPIC_API_KEY` is set; otherwise the offline `StubExtractor`. So the app and its
tests run with zero keys.

**4.2 The AI reader is vision-capable and asks for strict JSON.** `AiInvoiceExtractor` calls the
Anthropic Messages API directly over HTTP (default model `claude-sonnet-4-5`, `config/handlemyap.php`)
with the document as a `document` block (PDF), an `image` block (png/jpg/jpeg/gif/webp), or a `text`
block (anything else), plus a prompt demanding exactly the invoice JSON schema — vendor, email,
number, amount, currency, dates, PO ref, every line item, a `payment` object (method / `paypal_email`
/ bank / instructions), `notes`, and a 0–100 `confidence`. The prompt tells the model to use `null`
rather than guess.

**4.3 Any extraction failure degrades to confidence 0, never an exception.** A missing document, a
failed HTTP call, a thrown error, or unparseable output all return `['confidence' => 0]` (logged at
warning level). The invoice still lands in `needs_review` — "AI does the reading, humans authorise
the money" (`AiInvoiceExtractor`, `SUBMISSION.md`).

**4.4 A named PayPal address on the invoice overrides the vendor email.** Because payouts settle to a
PayPal address, both extractors, when the document names a `payment.paypal_email`, copy it into
`vendor_email` so it becomes the address money is actually sent to (`AiInvoiceExtractor::parse`,
`StubExtractor::fromArray`). The full structured read (`payment`, `notes`) is preserved on
`invoice.metadata` even where there's no dedicated column (`PayablesOrchestrator::applyExtracted`).

**4.5 The offline stub understands JSON and "Label: value" text.** `StubExtractor`: a JSON file maps
directly (confidence 100); a plain-text invoice is scraped by labelled regex with a confidence scaled
to how many of vendor/amount/due-date it recognised (85/65/45/20). It exists so the whole pipeline —
and the test suite — is demonstrable with no external call.

**4.6 Vendor matching is email-first, then case-insensitive name, then create.**
`PayablesOrchestrator::matchVendor` (skipped if the invoice already has a `vendor_id`): match within
the account by `email`, else by `LOWER(name)`, else **create** a new vendor for the account carrying
the name, email and the invoice's currency (or the account default, else USD). A matched vendor with
no email is backfilled from the extracted email. Matching is always scoped to the invoice's owner —
vendors never cross accounts (§8).

---

## 5. Paying an invoice — PayPal Checkout

The entire payment experience is **PayPal Checkout / Orders v2** (`PayPalCheckout`,
`InvoicePaymentController`). This is the *pay-in* side of PayPal — the operator pays — not a platform
Payouts batch.

**5.1 Payment is human-initiated and dashboard-only.** There is **no** pay endpoint on the REST API
or MCP server; the only ways to settle are the web routes under `/app/invoices/{invoice}/pay/paypal/*`,
all behind session `auth`. The orchestrator and every surface's docblock state it: "a human pays each
vendor with PayPal from the dashboard."

**5.2 Starting a payment checks amount and currency, then routes to the vendor as `payee`.**
`InvoicePaymentController::start` (and the SDK's `order`) abort unless the caller owns the invoice,
reject an already-paid invoice, and reject `amount <= 0` or a blank currency. `createOrder` builds a
single purchase unit (currency, `amount` formatted to 2 dp, a description, `custom_id = invoice-{id}`)
with `intent = CAPTURE`. The `payee.email_address` is the vendor's `paypal` payout method
`recipient_ref`, else the vendor's `email` (`payeeEmail()`); when neither is known the money settles
to the platform account ("fine for a sandbox demo").

**5.3 There are two approval UIs over the same order, plus a demo bypass.**
  - **In-page smart buttons** (PayPal JS SDK): `order()` returns just the order id to the SDK's
    `createOrder` callback; on approval the SDK calls `capture()` with `order_id`.
  - **Full-page redirect fallback**: `start()` sends the browser to PayPal's approve URL; PayPal
    returns to `return()` with `?token={orderId}`, which captures.
  - **Demo mode**: when PayPal is not configured **or** `handlemyap.gateway === 'fake'`, `start()`
    skips PayPal entirely and settles the invoice immediately via `markPaidByCheckout(..., demo:
    true)` so the whole flow is clickable with no credentials.

**5.4 A capture is only "paid" when PayPal reports `COMPLETED`.** `PayPalCheckout::captureOrder`
posts an explicit `{}` body (PayPal rejects an empty JSON body), and treats the capture as ok only
when `status === 'COMPLETED'`, pulling the capture id from
`purchase_units.0.payments.captures.0.id`. The capture id is PayPal's transaction id.

**5.5 Recording a paid invoice is one method and it both logs the payout and flips the invoice.**
`PayablesOrchestrator::markPaidByCheckout` creates a `Payout` (`rail = paypal`, `status = paid`,
`provider_ref = orderId`, `provider_item_ref = captureId`, `provider_status = COMPLETED` or
`DEMO_CAPTURE`, `scheduled_for`/`paid_at = now`) and updates the invoice to `paid`, stamping
`approved_at` if unset and clearing `review_reasons`. It busts the `payout_balances:{user_id}` cache
key. The money has already moved at PayPal; this is the local record of it.

**5.6 Already-paid is guarded at every entry, but capture itself is not transaction-locked.** Each
of `start`, `order`, `capture` and `return` short-circuits when the invoice is already `paid`
(`capture` returns `{ok, already:true}`). This is the dedup for the money step. There is no
row-lock around capture + record, and the same order can be reached by both the SDK `capture()` and
the redirect `return()` — the status guard is the only thing preventing a second `Payout` row (see
Open questions).

**5.7 Removing a payment is a local reversal, not a PayPal refund.**
`DashboardController::removePayment` → `PayablesOrchestrator::removePayment` deletes the invoice's
payout(s), resets it to `needs_review`, and clears `approved_at`/`approved_by`. The controller and
the flash message are explicit: **no PayPal refund is issued** — this only clears handlemyap's
record.

**5.8 Hold and reject are plain status flips.** `hold()` sets `held`; `reject()` sets `rejected`
(`PayablesOrchestrator`, exposed on the dashboard and the REST API). Neither touches money. A held
invoice can still be paid later; a rejected one is terminal (§2.2).

---

## 6. Payouts (the money-movement record)

**6.1 A `Payout` is the record of a settled PayPal payment, scoped to invoice, vendor and user.**
`Payout` belongs to a `User`, an `Invoice` and (nullably) a `Vendor`; `amount` is `decimal:2`;
statuses are `pending | processing | paid | failed`. In the live flow **only `paid` is ever written**
(`markPaidByCheckout`) — the other statuses, `scheduled_for`, and `failure_reason` are carried over
from the dropped asynchronous-payout design and are currently vestigial (migration
`2026_11_09_000002_drop_auto_pay_machinery`; see Open questions).

**6.2 Provider references are rail-neutral columns.** `provider_ref` (the PayPal order id),
`provider_item_ref` (the capture id) and `provider_status` were renamed from the original
`paypal_batch_id` / `paypal_item_id` / `paypal_status` so the row isn't PayPal-specific on paper
(migration `2026_10_28_000003_rename_payout_provider_columns`). `rail` is always `'paypal'` in
practice.

**6.3 A paid invoice links out to the real PayPal transaction, except in demo mode.**
`DashboardController::paymentUrl` builds a `.../activity/payment/{captureId}` link on
sandbox vs live host (by `handlemyap.paypal.env`), but returns null for a `DEMO_CAPTURE`, a non-PayPal
rail, or a missing reference — those carry a `payment_demo` flag instead of a link.

**6.4 There is no scheduled payout run and no PayPal webhook.** Payment is fully synchronous: the
capture happens in the request, the record is written in the same call, and there is no cron, no
queue-driven settlement, and no inbound webhook route (confirmed: `routes/` has no webhook,
`routes/console.php` is the stock `inspire` command). Contrast larger payment platforms — here status
never converges asynchronously.

---

## 7. Money & currency — principles

**7.1 Money is stored as `decimal(15,2)` in major units, and cast as `decimal:2`.**
`invoices.amount` and `payouts.amount` are both `decimal(15,2)` columns cast to `decimal:2`
(`Invoice`/`Payout` casts, create migrations). There is **no** money-cast-to-float bug here (unlike
some sibling projects). Serializers coerce to float for JSON output and the dashboard search casts
amount to text for `LIKE` matching, but storage is decimal throughout.

**7.2 handlemyap takes no cut — it computes no fees, no margin, no platform revenue.** There is no
fee calculator anywhere in the codebase. The PayPal order's `value` is exactly the invoice `amount`
(`PayPalCheckout::createOrder`), and the recorded `Payout.amount` equals the invoice amount
(`markPaidByCheckout`). The operator pays the vendor directly from their own PayPal; the platform is
a pass-through that never holds or skims funds. (PayPal's own processing fees are borne at PayPal and
not modelled here.)

**7.3 Currency is 3-letter ISO, per-invoice, defaulted from the account.** Forms validate
`size:3`; the PayPal order upper-cases and falls back to `USD`. An invoice with no extracted currency
inherits the account default (§2.5); a new vendor inherits the invoice's currency or the account
default (§4.6).

**7.4 Amounts are never trusted to be present to pay — amount and currency are hard-gated at the
PayPal boundary.** `start`/`order` reject `amount <= 0` or blank currency before creating an order
(§5.2). But note the payee/vendor-payable check is *not* enforced there (§2.8, Open questions).

---

## 8. Multi-tenancy & who sees what

**8.1 The `User` is the whole tenant; every record is scoped to `user_id`.** Invoices, vendors,
payouts and tokens all belong to one user. Every read is scoped through the relationship
(`$request->user()->invoices()/vendors()/payouts()` in all controllers, the REST API, and the MCP
tools), and every write-by-id re-checks ownership — web controllers via `authorizeOwner`
(`abort_unless($invoice->user_id === $request->user()->id, 403)`), the API/MCP via
`$user->invoices()->findOrFail()`. There is no cross-account data and no global/shared resource.

**8.2 There are no roles, no staff and no admin surface.** Unlike larger platforms, handlemyap has
no `role_id`, no permissions, no Nova/back office, and no team pivot. "Who sees what" is simply: an
account sees and acts on its own invoices/vendors/payouts, through any of its authenticated surfaces
(session or Sanctum token); an integrator's token sees only that integrator's account's data.

**8.3 The one unauthenticated surface writes into a named account but reads nothing back.** Public
intake (`/u/{handle}`) lets anyone *submit* an invoice into a specific owner's queue, but exposes no
listing, status, or any other account data — it returns only a generic "sent" confirmation
(`IntakeController`). It is rate-limited (§3.1).

**8.4 Vendors and payout destinations are per-account, per-rail.** A `Vendor` belongs to one user
(§4). Its payout destinations live in `vendor_payout_methods`, **one row per rail**, unique on
`(vendor_id, rail)` — the only rail ever written is `paypal`, via `VendorController::storeBank`,
which stores the lower-cased PayPal email as `recipient_ref` and stamps `verified_at = now()`
(no actual verification is performed).

---

## 9. The three programmatic surfaces at a glance

**9.1 Dashboard (session auth).** The full UI: queue (`/app/queue`, filtered + paginated in the DB,
vendor & payouts eager-loaded), summary metrics (`/app/summary`, a grouped COUNT/SUM aggregate —
never loads rows to count), single-invoice page, upload/manual add, hold/reject, the PayPal pay
flow, remove-payment, vendor management, settings and tokens.

**9.2 REST API `/api/v1` (Sanctum bearer).** `me`, invoices (`index` ≤200, `store`, `show`,
`extract`, `hold`, `reject`), vendors (`index` ≤500, `store`), payouts (`index` ≤200, `show`). Read
endpoints return Eloquent models directly as JSON. This is the integrator door (the README's example:
NotaryDash posting payables).

**9.3 MCP server `/mcp` (Sanctum bearer).** JSON-RPC 2.0; tools `submit_invoice`, `list_invoices`,
`get_invoice`, `list_payouts` (§3.5). `summarize()` gives agents a compact view with a plain-English
`decision` line per invoice; `list_invoices`/`list_payouts` clamp `limit` to 1–100 (default 25).

All three are the same `PayablesOrchestrator` core, so behaviour is identical across them (§2.3).

---

## Open questions

These are places where the code is genuinely ambiguous, half-built, or carries unsettled decisions.
They are **not** asserted as rules above.

- **Unused invoice statuses.** `approved`, `scheduled`, `paying` and `failed` are declared on
  `Invoice` but never set by any live path (they were the auto-pay / async-payout design, removed in
  `2026_11_09_000002`). Should they be deleted, or is a payment-in-flight / failure state meant to
  come back? As it stands, `isTerminal()` references a `failed` status nothing produces.

- **`confidence` and `review_reasons` are captured but unused for routing.** Every invoice goes to
  `needs_review` regardless of the AI's confidence, and `route()` always sets `review_reasons = null`,
  so the "reasons" column (and the `reasons`/`decision` text the dashboard and MCP surface) is always
  empty. Was confidence-based triage (e.g. low-confidence → flagged) intended? The schema and the UI
  are built for it; the logic isn't wired.

- **`Invoice::isPayable()` is dead relative to the actual pay gate.** The pay flow checks only
  `amount > 0` and a currency (§5.2); it never calls `isPayable()`, so an invoice whose vendor has no
  payout email *can* be paid — and with no `payee` the money settles to the **platform** PayPal
  account, not the vendor (`PayPalCheckout::createOrder` comment acknowledges this). Is paying-without-
  a-payee acceptable outside a sandbox demo, or should the payee be required before "Pay with PayPal"
  is offered?

- **Double-capture / double-payout risk.** The same PayPal order can be captured by both the in-page
  SDK `capture()` and the redirect `return()`. The only guard is the `status === paid` short-circuit;
  there is no row-lock or unique constraint tying one invoice to one `paid` payout. A race (or a
  PayPal retry) could, in principle, record two payouts or attempt a second capture. `markPaidByCheckout`
  is not itself idempotent — it always inserts a new `Payout`.

- **Payout settlement statuses are vestigial.** `pending/processing/failed`, `scheduled_for` and
  `failure_reason` exist on `payouts` but, with synchronous capture and no webhook/cron, nothing ever
  writes anything but `paid`. Dead schema, or placeholder for a future asynchronous rail?

- **`vendor_payout_methods` is modelled multi-rail but only `paypal` is used.** The table, its
  `unique(vendor_id, rail)`, `recipient_ref` and `Vendor::payoutMethod($rail)` all anticipate several
  rails (its docblock still names Dwolla/Paystack). Today only `VendorController::storeBank` writes,
  and only `rail = 'paypal'`. `verified_at` is stamped without any verification.

- **Vendor email vs. PayPal payout method as payee.** A vendor's plain `email` doubles as a payout
  address (`isPayable()`, `payeeEmail()` falls back to it), yet the Vendors page stores PayPal
  separately in `vendor_payout_methods`. The two can diverge; `payeeEmail()` prefers the payout method
  but auto-matching (§4.6) only ever sets the `email`. Which is canonical for "where the money goes"?

- **QBO integration is planned, not built.** `docs/qbo-integration-plan.md` describes syncing
  approved invoices to QuickBooks as Bills and payouts as Bill Payments, provider-agnostic. No
  `AccountingSync` contract or code exists yet — treat it as a roadmap doc.

- **Seeder mismatch.** `DatabaseSeeder` creates only the demo user and explicitly says "No sample
  invoices," while `README` says `migrate --seed` "seeds a demo workspace" and `DemoSeeder` (not wired
  into `DatabaseSeeder`; run only on the deployed demo) populates sample invoices. A local `--seed`
  therefore yields an empty queue, contrary to the README.

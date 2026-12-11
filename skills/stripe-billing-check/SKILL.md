---
name: stripe-billing-check
description: Review a Stripe integration (Checkout, subscriptions, webhooks, customer portal) for correctness and safety. Use before launching paid plans, when subscriptions get out of sync with the database, when webhooks fail signature verification, or when reviewing an AI-generated billing flow. Not for other payment providers, tax or accounting questions, or setting up Stripe from scratch.
---

# Stripe billing check

Review how an app takes money and keeps access in sync with Stripe. Report findings first; change code only after approval.

## Inputs to gather first

- The webhook route(s) and the code that creates Checkout Sessions or subscriptions.
- Which Stripe events the app handles, and where subscription state is stored.
- Whether the app is in test mode or live mode, and where keys are configured.

## Checklist

### 1. Source of truth
- Access to paid features must be decided by webhook-driven state in the app's database, not by the success redirect URL. A user can open `/success` without paying.
- Subscription state, plan and period end should be written only by the webhook handler (server side, with the service role). Users must not be able to write those columns.

### 2. Webhook endpoint
- The signature is verified with the endpoint secret, using the **raw request body** (`stripe.webhooks.constructEvent`). Parsing JSON first breaks verification. This is the most common production failure: it verifies on a laptop, then fails after deploy because a framework, middleware or serverless platform already parsed or altered the body. In a Next.js App Router handler, read the body with `await req.text()`.
- Each endpoint has its own signing secret. Test mode, live mode and the Stripe CLI (`stripe listen`) all use different secrets. A "signature verification failed" error is very often the wrong secret for that environment.
- The endpoint secret and secret API key come from server environment variables, never from client code.
- Respond with 2xx quickly. Do slow work after acknowledging, or in a queue. Stripe retries failed deliveries.
- Handlers are idempotent: store processed `event.id` values, or make writes safe to repeat. Events can arrive more than once and out of order.
- Do not assume order. For example, `customer.subscription.updated` can arrive before `checkout.session.completed`. Prefer fetching the latest object from Stripe when state matters.

### 3. Events normally worth handling
- `checkout.session.completed`
- `customer.subscription.created`, `customer.subscription.updated`, `customer.subscription.deleted`
- `invoice.paid` and `invoice.payment_failed`
- Add others only if the product needs them (refunds, disputes, trial ending).

Check the current Stripe docs for the exact event list and object shapes before relying on memory.

### 4. Linking Stripe to your users
- Create or reuse one Stripe Customer per user and store `stripe_customer_id`.
- Pass your own user id in `client_reference_id` or `metadata` on the Checkout Session so the webhook can match it.
- Do not match users by email alone.

### 5. Money logic
- Prices come from Stripe Price ids stored in configuration, not from amounts sent by the browser.
- Free trials and credits are granted once per customer, not once per signup. Check for a loop where cancelling and re-subscribing, or creating a new account, gives a new trial or fresh credits.
- Check redirect URLs passed to Checkout and the portal (`success_url`, `return_url`): they should be built server side from known paths, not copied from request parameters.
- Use idempotency keys on create calls that must not run twice.
- Plan changes, proration, cancellation at period end and failed-payment (dunning) behaviour are decided on purpose, not left to defaults.
- If usage or credits are tied to a plan, check the reset logic runs on the paid invoice, not on page load.

### 6. Customer self-service
- The Customer Portal is configured so users can update payment methods and cancel.
- Cancelling in the portal flows back through the webhook and removes access at the right time.

### 7. Environments and secrets
- Test and live keys, endpoint secrets and Price ids are kept separate per environment.
- No live secret key in the repo, the client bundle, logs or error reports.
- A webhook endpoint exists for each environment, with its own secret.

### 8. Stripe Connect (only if used)
- Know which charge type is used (direct, destination, separate charges and transfers) and who bears fees and refunds.
- Connected accounts' onboarding status is checked before payouts or payments are routed to them.

## Output format

| Severity | Where | Problem | Fix |
|---|---|---|---|

- **Critical:** users can get paid access without paying, or secrets are exposed.
- **High:** state can drift from Stripe (no idempotency, no signature check, missing events).
- **Medium / Low:** edge cases and hygiene.

Finish with the first three fixes. For a Next.js project, compare the existing handler with [references/webhook-handler-nextjs.md](references/webhook-handler-nextjs.md) and adapt the skeleton to the project's own language and framework. Say "not verified" for anything you could not see.

## Rules

- Never ask for or print live secret keys. Use placeholders.
- Test with Stripe test mode and the Stripe CLI (`stripe listen`, `stripe trigger`) rather than real charges.

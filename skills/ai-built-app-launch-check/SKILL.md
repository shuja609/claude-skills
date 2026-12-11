---
name: ai-built-app-launch-check
description: Produce a pass/fail launch check and a written list of what blocks launch for an app built with an AI tool (Lovable, Replit, Cursor, Bolt, v0 and similar). Use when a prototype works in the builder's preview but must go to real users, or when asked "is this ready for production?". Not for greenfield design, pure UI polish, or apps with no backend.
---

# AI-built app launch check

AI tools get an app to a working demo fast. This skill finds what stops it surviving real users. It runs checks in five areas, marks each pass, fail or not verified, then writes a short list split into "blocks launch" and "can wait". Fix only what the owner approves.

## Inputs to gather first

- Repo access (or a zip), the stack, and where it is deployed or meant to be.
- What the app does with money or sensitive data: payments, personal data, uploads, messaging.
- Expected users and traffic at launch.

## The five areas

For each check, record **Pass**, **Fail** or **Not verified**, with one line of evidence (file and line, or what you tested).

### A. Data access and row-level security
- Every table exposed to the browser has access rules (Supabase RLS, Firebase rules, or server-side checks). Tables created by AI-generated SQL migrations often have none.
- Test, do not assume: call the API with only the public key and confirm private data is not returned. The dashboard SQL editor bypasses RLS, so a query that works there proves nothing.
- A second test user cannot read or edit the first user's rows by changing an id.
- Use the `supabase-rls-audit` skill for a full pass when Supabase is used.

### B. Sign-in and roles
- Every API route, server action and database table checks who is calling, on the server. Hiding a button is not access control.
- Roles (admin, staff, user) are enforced in the backend or database, not only in the UI. Roles are not read from user-editable data such as `user_metadata`.
- Sign-up, email confirmation, password reset and logout work end to end.
- Redirect targets after login (`next`, `redirectTo`) are checked against an allow-list. Open redirects are a common find.

### C. Secrets and keys
- Search the repo and git history for API keys, tokens and `.env` files.
- Anything with a `NEXT_PUBLIC_`, `VITE_` or similar prefix ships to every browser. Nothing secret may use one. The Supabase service-role key must never be in client code or the built bundle.
- If a secret was ever committed or exposed, treat it as leaked and rotate it. Deleting it from the latest commit is not enough.
- Third-party access tokens stored in the database (broker, calendar, CRM) are encrypted at rest.
- Paid third-party calls (AI, SMS, email) cannot be triggered without limit by an anonymous visitor: rate limits, bot protection, server-side keys only.

### D. Payments and webhooks
- Access to paid features is granted from webhook-driven state, not from a success page. Only the webhook handler may change subscription state.
- Webhook signatures are verified with the raw body, handlers are idempotent, and test and live secrets are separate.
- Trials and credits cannot be farmed by re-subscribing or creating new accounts.
- Use the `stripe-billing-check` skill for a full pass when Stripe is used.

### E. Build, errors and deploy
- A clean install and production build pass from scratch (`npm ci && npm run build`), without relying on the AI tool's preview.
- Failures return a useful message to the user and a log line to the owner. No raw stack traces in the browser. Someone will actually read the logs or error reports.
- Inputs are validated on the server. File uploads have type and size limits and a private location unless meant to be public.
- Environment variables are documented and set per environment. Lockfile present; high and critical `npm audit` items reviewed.
- The owner controls the repo, hosting, domain and database accounts, not only the person who built it.
- Backups exist and a restore has been tried once. Domain, SSL and mail records (SPF, DKIM) are set if the app sends email.
- Privacy policy and terms pages exist if personal data or payments are involved. Cookie consent if analytics load. A README explains how to run and deploy.

## Output format

1. **Verdict:** one sentence. Ready, ready after fixes, or not ready.
2. **Scorecard:** a table with the five areas and Pass / Fail / Not verified counts.
3. **Blocks launch:** numbered, each with where, why it matters and the fix. Lead with anything that could leak data or cost money.
4. **Fix soon:** fine for a first week, not for a first month.
5. **Looks fine:** what was checked and held up, so the owner knows what was covered.
6. **Not verified:** what could not be checked without access.

Keep each item to a few lines in plain language. If asked, give a price or time estimate per fix before touching code.

## Rules

- Do not rewrite the app. The goal is a prioritised list the owner can approve.
- Redact any secret you find in the report and recommend rotation.
- Be honest when something is fine. Do not pad the list.

---
name: ai-built-app-launch-check
description: Produce a written list of what blocks launch for an app built with an AI tool (Lovable, Replit, Cursor, Bolt, v0 and similar). Use when a prototype works on the builder's preview but must go to real users, or when asked "is this ready for production?".
---

# AI-built app launch check

AI tools get an app to a working demo fast. This skill finds what stops it surviving real users. Output is a written list split into "blocks launch" and "can wait". Fix only what the owner approves.

## Inputs to gather first

- Repo access (or a zip), the stack, and where it is deployed or meant to be.
- What the app does for money or sensitive data: payments, personal data, uploads, messaging.
- How many users and what traffic is expected at launch.

## Checklist

### 1. Secrets
- Search the repo and git history for API keys, tokens, `.env` files and service-role keys (`git log -p -S` on suspicious strings).
- Anything with a `NEXT_PUBLIC_`, `VITE_` or similar prefix ships to every browser. Confirm nothing secret uses one.
- If a secret was ever committed or exposed, treat it as leaked: rotate it. Removing it from the latest commit is not enough.

### 2. Auth and access
- Every API route, server action and database table checks who is calling, on the server. Hiding a button is not access control.
- Roles (admin, staff, user) are enforced in the backend or database rules.
- Password reset, email confirmation and logout actually work end to end.
- Test as a second user: can they read or edit the first user's data by changing an id in a URL or request?

### 3. Database rules
- If Supabase or Firebase is used, run the dedicated rules audit (Row Level Security or security rules). Default-open tables are the most common serious finding.

### 4. Payments
- Access is granted from webhook state, not from a success page. Run a billing review if Stripe is used.

### 5. Input and abuse
- Server-side validation on every form and API input, not only in the UI.
- Rate limits or bot protection on signup, login, contact forms and anything that sends email or calls a paid API.
- File uploads: type and size limits, and a private location unless files are meant to be public.
- Paid third-party calls (AI, SMS, email) cannot be triggered unlimited by an anonymous visitor.

### 6. Errors and visibility
- Failures return a useful message to the user and a log line to the owner. No raw stack traces in the browser.
- There is error monitoring or at least platform logs someone will actually read.
- A 404 page, and a not-signed-in state, exist.

### 7. Build and deploy
- A clean install and production build pass from scratch (`npm ci && npm run build`), with no reliance on the AI tool's preview environment.
- Dependencies are pinned by a lockfile, and `npm audit` high or critical items are reviewed.
- Environment variables are documented and set per environment (development, staging, production).
- The owner controls the repository, hosting, domain and database accounts, not only the person who built it.

### 8. Operations
- Database backups exist and a restore has been tried at least once.
- Domain, SSL, and email sending records (SPF, DKIM) are set up if the app sends mail.
- A short README: how to run, how to deploy, where the env vars come from.

### 9. Legal and basics
- Privacy policy and terms pages if personal data or payments are involved.
- Cookie consent if analytics or marketing scripts load.
- Title, description and social preview are set; the favicon is not the builder's default.

## Output format

1. **Verdict:** one sentence. Ready, ready after fixes, or not ready.
2. **Blocks launch:** numbered, each with where, why it matters, and the fix.
3. **Fix soon:** things that are fine for a first week but not a first month.
4. **Looks fine:** what was checked and held up, so the owner knows what was covered.
5. **Not verified:** what could not be checked without access.

Keep each item to a few lines in plain language. Lead with the items that could cost money or leak data.

## Rules

- Do not rewrite the app. The goal is a prioritised list the owner can approve.
- Redact any secret you find in the report; recommend rotation.
- Be honest when something is fine. Do not pad the list.

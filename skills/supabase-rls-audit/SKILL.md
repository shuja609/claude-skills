---
name: supabase-rls-audit
description: Audit a Supabase project's Row Level Security, auth and key handling. Use when reviewing an app built with Lovable, Replit, Cursor or similar tools, before launch, or when asked whether a Supabase backend is safe. Reports findings by severity and does not change anything without approval. Not for Firebase, plain Postgres without Supabase, or writing new features.
---

# Supabase RLS audit

Review how a Supabase backend protects data. Read-only: report findings, propose fixes, and wait for approval before changing policies, migrations or keys.

## Inputs to gather first

- The migrations folder or a schema dump (`supabase/migrations`, `supabase db dump --schema public`).
- The client code that calls Supabase (`createClient`, `.from(`, `.rpc(`, `.storage`).
- Which roles exist in the app (anonymous visitor, signed-in user, admin, staff, etc.).
- If you cannot see the schema, ask for it. Do not guess policies.

## Why this matters

Missing RLS is the most common serious finding in AI-built apps. Public write-ups of a 2025 incident (CVE-2025-48757) describe 170+ Lovable apps whose tables were readable with the public anon key. The pattern is simple: tools generate SQL migrations that create tables without enabling RLS, and nobody notices because the app works. Another common pattern: RLS gets enabled with no policies, everything breaks, and someone switches it off "temporarily" and ships it that way.

## Checklist

### 1. RLS is on everywhere it matters
- Every table in an exposed schema (default `public`) has `ENABLE ROW LEVEL SECURITY`.
- A table with RLS enabled and no policies denies all access. That is safe but may be a bug; note it. Never recommend switching RLS off to fix an error. Write the policy.
- Tables created through SQL migrations do not get RLS automatically. Compare the live table list with the migrations to catch tables created by hand.
- Run the Supabase Security Advisor (dashboard) and read its findings, such as RLS disabled in public or RLS enabled with no policy. Treat it as a starting point, not the whole audit.

### 2. Policy quality
- Flag `USING (true)` and `WITH CHECK (true)` on anything that is not intentionally public.
- `UPDATE` needs both `USING` (which rows can be touched) and `WITH CHECK` (what the row may become). A missing `WITH CHECK` can let a user reassign a row to someone else.
- `INSERT` policies need `WITH CHECK` that ties `user_id` to `auth.uid()`.
- Policies should name roles explicitly (`TO authenticated`) instead of leaving them open to `anon`.
- Check ownership columns: does a user ever get to write `user_id`, `role`, `is_admin`, `plan` or `tenant_id` themselves?
- For performance, prefer `(select auth.uid())` over bare `auth.uid()` inside policies so it is evaluated once per query.

### 3. Trusting the wrong claims
- `user_metadata` in the JWT can be edited by the user. Never use it for authorization. Roles belong in `app_metadata` or in a table only the server can write.
- Role checks done only in the frontend are not security. The database must enforce them.

### 4. Keys and clients
- The `service_role` key must never appear in client code, `NEXT_PUBLIC_*` variables, a Vite `VITE_*` variable, a public repo or the built bundle. Search for it.
- Only the `anon`/publishable key belongs in the browser.
- If a service-role client is used on the server, check every route that uses it: it bypasses RLS completely, so the route must do its own authorization.

### 5. Functions, views and storage
- `SECURITY DEFINER` functions run with the owner's rights. Check that they set a fixed `search_path`, validate inputs and do not leak other users' rows.
- Views bypass RLS by default in Postgres. In Postgres 15+ use `security_invoker = true`, or do not expose the view.
- Storage buckets: check whether each is public, and whether `storage.objects` policies restrict reads and writes by path or owner.
- RPC functions exposed to `anon` should be intentional.

### 6. Auth settings worth a glance
- Email confirmation setting matches the product.
- Redirect URL allow-list does not contain wildcards you do not need.
- Password and OTP rate limits are not disabled.

### 7. Prove it, do not just read it
- The SQL editor in the dashboard runs with elevated rights and bypasses RLS, so a query that "works" there proves nothing about what a visitor can do.
- Test the way an attacker would: call the REST API with only the anon key and confirm protected tables return no rows or an error. Use the project's own URL and key, as placeholders in your report, and only on the project you were asked to audit. See [references/policy-examples.md](references/policy-examples.md) for a test command and example policies.
- Test as a second signed-in user: can they read or edit the first user's rows?

### 8. Other leaks that RLS does not cover
- Third-party tokens stored in tables (broker, calendar, CRM access tokens) should be encrypted at rest, not stored as plain text.
- Open redirects after login (`?next=` or `redirectTo` taken from the URL without a check) and trial or credit abuse loops (a new account getting free credits every time) are logic bugs worth a look in the same pass.

## Output format

Give a short table, most serious first:

| Severity | Where | Problem | Fix |
|---|---|---|---|

Severity levels: **Critical** (data readable or writable by anyone), **High** (cross-user access, privilege escalation), **Medium** (weak but not directly exploitable), **Low** (hygiene).

End with the three changes that should happen first, and an example policy for each Critical or High item. Mark anything you could not verify as "not verified" instead of assuming it is fine.

## Rules

- Do not run write queries against a live database.
- Do not paste real keys, tokens or user data into the report. Redact them.
- Verify behaviour against the current Supabase docs when unsure; defaults change between versions.

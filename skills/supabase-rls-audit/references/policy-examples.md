# Policy examples and a test command

Examples only. Adapt table and column names, and check them against the current Supabase docs.

## Owner-only table

```sql
alter table public.notes enable row level security;

create policy "notes: owner can read"
  on public.notes for select to authenticated
  using ((select auth.uid()) = user_id);

create policy "notes: owner can insert"
  on public.notes for insert to authenticated
  with check ((select auth.uid()) = user_id);

create policy "notes: owner can update"
  on public.notes for update to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);

create policy "notes: owner can delete"
  on public.notes for delete to authenticated
  using ((select auth.uid()) = user_id);
```

## Public read, owner write

```sql
create policy "posts: anyone can read published"
  on public.posts for select to anon, authenticated
  using (published = true);
```

## Admin check from a table the user cannot edit

```sql
create policy "orders: admins can read all"
  on public.orders for select to authenticated
  using (exists (
    select 1 from public.profiles p
    where p.id = (select auth.uid()) and p.role = 'admin'
  ));
```

The `profiles` table must not let users change their own `role`. If a policy on `profiles` reads `profiles`, watch for recursion and consider a `SECURITY DEFINER` helper with a fixed `search_path`.

## View that respects RLS (Postgres 15+)

```sql
create view public.my_notes with (security_invoker = true) as
  select id, title, user_id from public.notes;
```

## Test with only the anon key

Replace the placeholders with the audited project's values. Expect an empty array or an error for protected tables.

```bash
curl "$SUPABASE_URL/rest/v1/notes?select=*&limit=1" \
  -H "apikey: $SUPABASE_ANON_KEY" \
  -H "Authorization: Bearer $SUPABASE_ANON_KEY"
```

If this returns real rows, that is a Critical finding. Redact the rows in your report.

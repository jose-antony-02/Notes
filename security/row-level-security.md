# Row-Level Security (RLS)

> **In one sentence:** Row-Level Security is a database rule that decides, row by row, which data each signed-in user may see or change, so the database itself refuses to hand out anyone else's data.

## In simple terms

Imagine a **bank's safe-deposit room**. Everyone walks through the same door, but each person's key opens **only their own box**. Even if someone asks the staff for "all the boxes", they only ever get theirs.

RLS is that rule, built into the database.

## How it works

Each row has an owner column (for example `user_id`). A **policy** says who can see or change a row:

```sql
alter table transactions enable row level security;

create policy "Own transactions" on transactions
  for all to authenticated
  using (user_id = auth.uid())          -- which rows you can see and change
  with check (user_id = auth.uid());    -- which rows you're allowed to create
```

- `auth.uid()` is the signed-in user's id, filled in by the database from their login. The app can't fake it.
- Someone asking for "all transactions" gets **only their own**.
- Someone **not signed in** gets nothing (and you can make that explicit by revoking access from the anonymous role).
- **Without RLS**, anyone with the app's public key could read the whole table.

## How I used it

- Every table in a finance app (profiles, ledgers, categories, transactions) has an RLS policy like the one above.
- Added a stricter rule: a transaction can only point at a ledger **you own**.
- Tested it from outside the app with only the public key: reading and writing both returned **"permission denied"**.
- Found an old prototype table whose rows **anyone could read without signing in**. A good reminder to check RLS on every table.

## Common questions

**Q: Why not just check permissions in the app?**
A: In apps that talk to the database directly (like with Supabase), the app's code runs on the user's device and can be changed. The database is the only place a rule can't be bypassed.

**Q: Does RLS slow things down?**
A: Slightly. Writing `(select auth.uid())` in policies and indexing the `user_id` column keeps it fast.

## Alternatives

- **Your own server (API) checks access**: every request goes through code you write, which decides what each user may see. Choose it for complex rules or when the database is never exposed to apps. Flexible, but more to build and host.
- **Firebase Security Rules**: the same idea as RLS, written in Firebase's own rule language. Choose them if you use Firestore.
- **Separate databases or schemas per customer**: strong isolation for business apps with many customers, but harder to manage.
- **Query filters in an ORM or service layer** (such as Prisma): add "where user = me" in code. Easy, but one forgotten filter leaks data.
- **Checks only in the app**: hiding data in the screen code. **Not real security**, because anyone can call the database directly.

I used RLS because the app talks straight to the database with no server in between, so the rules have to live in the database. See also [choosing a cloud database](../cloud/choosing-a-database.md).

## Learn more

- [Supabase: Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)

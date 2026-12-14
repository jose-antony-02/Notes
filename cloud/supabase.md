# Supabase

> **In one sentence:** Supabase is an open-source "back end in a box": a real Postgres database plus sign-in, file storage and an automatic API, so an app can save data without you writing a server.

## In simple terms

Building an app normally needs a **kitchen** (a server) behind the restaurant (the app). Supabase is like **renting a fully equipped kitchen**: the fridge (database), the door lock (sign-in) and the waiters (the API that carries data back and forth) are all there. You just cook.

## How it works

```
 Phone / PC (the app) ──► Supabase API ──► Postgres database
        │                      ▲
        └── sign-in (email code) ┘   Row-Level Security decides which rows each user sees
```

- **Database:** a full Postgres database. You create tables with SQL in the dashboard's SQL Editor.
- **Auth:** sign-in by email code, magic link, password, Google, and others. You can close sign-ups so only accounts you create can log in.
- **Auto API:** every table can be read and written from the app with a small JavaScript library, with no server code.
- **Security:** because the app talks to the database directly, security lives **in the database** through [Row-Level Security](../security/row-level-security.md).
- **Keys:** the app uses a **publishable key**, which is safe to be public. The **secret key** must never be in an app. See [api-keys.md](../security/api-keys.md).

## How I used it

- Stored a finance app's ledgers and transactions so they **sync between phone and computer**.
- Wrote the database setup as **migration files** (numbered `.sql` files) kept in Git, and ran them in the SQL Editor.
- Turned on **Row-Level Security**, then tested it: without signing in, reads and writes both got "permission denied".
- Used **email one-time codes** for sign-in and turned **sign-ups off**, so nobody else can create an account (see [one-time-codes.md](../security/one-time-codes.md)).

## Common questions

**Q: Is it free?**
A: The free plan is enough for personal apps. One catch: a free project **pauses after a week without use** (one click to restore).

**Q: Supabase vs Firebase?**
A: Both are "back end in a box". Supabase uses a **standard SQL database** (Postgres) and is open source. Firebase uses Google's own NoSQL database.

**Q: If anyone can see the public key, can anyone read my data?**
A: No. The key only lets requests in. Row-Level Security then shows each user **only their own rows**, and shows nothing to someone not signed in.

## Alternatives

- **Neon**: Postgres database only, with no built-in sign-in.
- **Firebase (Firestore)**: a NoSQL database plus sign-in, from Google.
- **MongoDB Atlas**: a NoSQL document database.
- **PocketBase**: free and open source, but you run the server yourself.
- **Appwrite**: open source "back end in a box" like Supabase, with its own database; choose it if you prefer its tools or want to self-host.
- **AWS Amplify**: choose it when you're already deep in AWS; more setup.

I picked Supabase because a real SQL database, sign-in and Row-Level Security come together. Prices and free plans: [choosing a cloud database](choosing-a-database.md).

## Learn more

- [Supabase docs](https://supabase.com/docs)

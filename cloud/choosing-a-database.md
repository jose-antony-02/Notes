# Choosing a cloud database

> **Prices checked on: 12 December 2026**, from each provider's own pricing page (sources below). Prices and free plans change. Check the source before deciding.

Databases you can use from an app without running your own server. For what one is, see [Supabase](supabase.md).

## At a glance

| | Type | Free plan | Cheapest paid | Watch out for |
|---|---|---|---|---|
| **Supabase** ⭐ (what I use) | SQL (Postgres) + sign-in + API | 500 MB database, 1 GB files, 5 GB egress, 50,000 users, 2 projects | Pro, from $25/month (8 GB, 100,000 users) | Free projects **pause after 1 week** without use |
| **Neon** | SQL (Postgres) only | 1 GB per project (20 GB total), 100 compute-hours per project per month, 100 projects | Launch, pay as you go ($0.106/compute-hour, $0.35/GB-month; a small database ≈ $15/month) | Free compute stops for the month if you use up its hours |
| **Firebase (Firestore)** | NoSQL documents + sign-in | 1 GiB stored, 50,000 reads, 20,000 writes, 20,000 deletes **per day** | Blaze, pay as you go (Google Cloud rates) | Free limits reset **daily**, not monthly |
| **MongoDB Atlas** | NoSQL documents | 512 MB (M0), no backups | Flex, up to $30/month (5 GB); dedicated from $56.94/month | Free is small and slow-ish (100 operations/second) |
| **PocketBase** | SQLite + sign-in + API, in one file | Free and open source (MIT) | — (you pay only for the server you run it on) | You host and back it up yourself |

**SQL vs NoSQL in one line:** SQL stores data in tables with fixed columns and relationships (good for money, orders, anything structured). NoSQL stores flexible "documents" (good for varied or fast-changing data).

## How to choose

- **App with users, sign-in and structured data:** Supabase. Database, sign-in and security rules come together.
- **You only need a database** (you have your own server or sign-in): Neon.
- **Real-time mobile app in Google's world:** Firebase.
- **Flexible, document-shaped data:** MongoDB Atlas.
- **Full control and zero cost, and you're happy running a server:** PocketBase.

## Why I chose Supabase

- A real SQL database, which suits money: exact numbers and clear relationships between ledgers and transactions.
- Sign-in and [Row-Level Security](../security/row-level-security.md) built in, so no server code.
- The free plan easily covers a personal app. The only catch is the pause after a week without use.

## Sources (checked 12 Dec 2026)

- [Supabase pricing](https://supabase.com/pricing)
- [Neon pricing](https://neon.com/pricing)
- [Firebase pricing](https://firebase.google.com/pricing)
- [MongoDB Atlas pricing](https://www.mongodb.com/pricing)
- [PocketBase](https://pocketbase.io)

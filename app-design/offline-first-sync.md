# Offline-first apps and syncing between devices

> **In one sentence:** an offline-first app saves every change on the device straight away, then quietly uploads it when there's a connection and downloads changes made elsewhere, so it works with bad Wi-Fi and stays the same on phone and computer.

## In simple terms

It's like writing letters in a **notebook with an outbox tray**. You write whenever you like. When the postman comes (you're online), everything in the tray goes out, and any letters for you come in. You never wait for the postman to keep writing.

## How it works

```
You add an expense
   ① saved instantly on the device (works offline)
   ② added to the OUTBOX (kept even if the browser closes)
          │ when online
   ③ outbox uploaded ──► database stamps each row with "updated_at"
   ④ other devices ask: "anything changed since my last sync?"
```

The tricky parts:

| Problem | Solution I used |
|---|---|
| Phone clocks can be wrong | The **database's clock** stamps `updated_at` |
| Deleting on one device | **Soft delete**: mark the row `deleted = true`, so other devices hear about it |
| Same item edited in two places | An **unsent local change wins** over an older cloud copy |
| Edited again while uploading | Each outbox entry has a **sequence number**, and only what was sent is cleared |
| Rows committed a moment late | Download with a few seconds of **overlap** |
| Upload order | Ledgers before transactions, because a transaction needs its ledger to exist |

## How I used it

- Built this sync for a finance app on top of Supabase, with a status badge ("Synced", "Offline · 3 waiting").
- Tested it against an **in-memory fake database** that also mimics the security rules. That caught a test bug where a second account could see the first account's rows.
- Signing out removes the data from that device (it's safe in the cloud).

## Common questions

**Q: Why not just always load from the server?**
A: Then the app is useless on a weak connection, and every tap waits for the network.

**Q: Is "last write wins" always right?**
A: It's simple and fine for one person's data. Collaborative apps (like shared documents) need smarter merging (CRDTs).

## Alternatives

- **Online-only**: every action talks to the server. Simplest, but the app is useless without a connection. Choose it when the data is always live, like a chat or a booking site.
- **Built-in real-time sync** (Firebase Firestore, Realm): the service caches data and syncs it for you. Choose it to skip writing sync code, at the cost of being tied to that service.
- **Sync engines** (PowerSync, ElectricSQL): keep a local database in step with a server database such as Postgres. Choose one when many devices or lots of data make a hand-built outbox too fragile.
- **CRDT libraries** (Yjs, Automerge): merge edits from many people automatically. Choose them for shared documents edited by several people at once.
- **PouchDB with CouchDB**: a long-standing pair that syncs a browser database with a server. Choose it for simple document data.

I built a small outbox myself because the app is simple (one person, few devices) and it keeps full control of the data. See also [choosing a cloud database](../cloud/choosing-a-database.md).

## Learn more

- [Local-first software (Ink & Switch)](https://www.inkandswitch.com/local-first/)

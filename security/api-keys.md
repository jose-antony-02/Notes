# API keys: public vs secret

> **In one sentence:** some keys are designed to sit inside an app where anyone can see them (public or publishable keys), and others unlock everything and must never leave a server or a password manager (secret keys).

## In simple terms

A **public key** is like a **building's street address**: everyone can know it, and it only gets you to the front desk, where security checks who you are.

A **secret key** is the **master key to every room**. If it leaks, anyone can walk in anywhere.

## How it works

| | Public / publishable key | Secret / service key |
|---|---|---|
| Where it lives | Inside the app (website, phone app) | Only on a server, or in a password manager |
| What it can do | Only what the security rules allow for that user | **Everything**, bypassing all rules |
| If someone sees it | Fine, it's designed for that | Change it immediately |

- Anything inside a website is visible to anyone: open the browser's developer tools and the key is right there. So a website can **only** ever hold public keys.
- The real protection comes from **rules on the server**, such as [Row-Level Security](row-level-security.md).
- Keys are kept out of Git with a `.env.local` file (ignored by Git), and given to hosting as **environment variables**.

## How I used it

- A finance app uses Supabase's **publishable key**. It's safe that it's in the app, because Row-Level Security protects the data.
- The **secret key** and the database password were never put in the code or shared in chat.
- A meeting-notes tool kept its optional API key in a `.env` file that Git ignores, with a `.env.example` showing which settings exist but no real values.

## Common questions

**Q: I accidentally committed a secret key. Is deleting the file enough?**
A: No. It stays in the Git history, and bots scan GitHub for keys within minutes. **Revoke it and create a new one** straight away.

**Q: Then why hide public keys in `.env` files at all?**
A: Mostly for convenience: different values for test and live, and one place to change them.

## Alternatives

- **A small server or "edge function" holds the secret**: the app calls your function, and the function calls the service. Needed whenever a key must stay secret.
- **Sign-in tokens**: after signing in, each user gets their own short-lived token, so access is per person instead of one shared key.
- **Short-lived or restricted keys**: keys that expire, or only work from certain websites, limit the damage if one leaks.
- **Secret managers** (1Password, Doppler, AWS Secrets Manager, HashiCorp Vault): store and hand out secrets safely. Choose one when several people or servers need the same secrets.
- **Environment variables and CI secrets** (GitHub Actions secrets): keep keys out of the code. The simplest choice for one small project.

In my apps, only the **public** key goes into the browser, and RLS decides what it can reach. Secret keys never leave the server side.

## Learn more

- [GitHub: secret scanning](https://docs.github.com/en/code-security/secret-scanning)

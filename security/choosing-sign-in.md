# Choosing a sign-in method and provider

> **Prices checked on: 12 December 2026**, from each provider's own pricing page (sources below). Prices and free plans change. Check the source before deciding.

Two separate choices: **how** people sign in (the method), and **who** runs it (the provider).

## Methods

| Method | How it works | Good | Not so good |
|---|---|---|---|
| **Email code** ⭐ (what I use) | A 6-digit code is emailed to you | No password to forget or leak; works well on phones | Depends on email arriving; senders have limits |
| **Magic link** | A sign-in link is emailed to you | One tap | On phones it can open in the email app's browser and sign you in **in the wrong place** |
| **Password** | Email + password | Familiar, no email needed each time | People reuse weak passwords; needs reset flows |
| **Social sign-in** | "Continue with Google / Apple" | Fastest for users | Depends on another company |
| **Passkeys** | Your phone's fingerprint or face unlock | Most secure, nothing to type | Newer; not every device or provider supports it yet |

More detail: [one-time codes](one-time-codes.md).

## Providers

| | Free plan | Cheapest paid | Watch out for |
|---|---|---|---|
| **Supabase Auth** ⭐ (what I use) | 50,000 monthly active users | Pro, from $25/month (100,000 users, then $0.00325 each) | The built-in email sender allows only **2 emails per hour**; add your own email service for real use |
| **Firebase Auth** | 50,000 monthly active users (with Identity Platform) | Blaze, pay as you go (Google Cloud rates); SMS billed per message | On the free plan, email sign-in links are capped at 5 a day |
| **Clerk** | 50,000 monthly retained users per app | Pro, $25/month ($20 if paid yearly), then $0.02 per user | Free has no passkeys, no 2-step verification, and 7-day sessions |
| **Auth0** | 25,000 monthly active users | Essentials, from $35/month (500 users), and rising steeply ($350/month at 5,000) | Free lacks 2-step factors and custom sign-up pages; 1-day logs |

## How to choose

- **Already using Supabase or Firebase** for data: use its built-in sign-in. One less service.
- **Want ready-made sign-in screens** in a React app: Clerk.
- **Business customers who need company sign-in (SSO):** Auth0.
- **Method:** email codes for phone-first apps; add passkeys when the provider supports them.

## Why I chose Supabase Auth with email codes

- It comes with the database, and [Row-Level Security](row-level-security.md) knows who's signed in.
- Codes work better than magic links on Android.
- Sign-ups are closed, so only accounts I create can sign in.

## Sources (checked 12 Dec 2026)

- [Supabase pricing](https://supabase.com/pricing) · [Supabase email rate limits](https://supabase.com/docs/guides/auth/rate-limits)
- [Firebase pricing](https://firebase.google.com/pricing) · [Firebase Auth limits](https://firebase.google.com/docs/auth/limits)
- [Clerk pricing](https://clerk.com/pricing)
- [Auth0 pricing](https://auth0.com/pricing)

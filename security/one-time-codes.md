# Sign-in with one-time codes (OTP)

> **In one sentence:** instead of a password, the app emails you a short code that works once and expires, and typing it proves you own that email address.

## In simple terms

It's like a **delivery driver asking for the code** that was texted to you. There's no password to remember or steal: whoever can read your inbox right now is you.

## How it works

```
1. You type your email ──► 2. Server emails a 6-digit code (valid ~1 hour, works once)
                                              │
4. You're signed in ◄── 3. You type the code ─┘
```

- The device then keeps you signed in (a **session**), so you only do this occasionally.
- **Magic links** are the same idea with a link instead of a code. On phones, links often open in the email app's own browser instead of Chrome, which signs you in **in the wrong place**. Codes avoid that.
- **Closing sign-ups** means the code is only sent to accounts that already exist, so strangers can't create one.
- Built-in email senders are **rate-limited** (Supabase's allows only 2 emails an hour). Real apps connect their own email service.

## How I used it

- A finance app signs in with a 6-digit code. In Supabase, the email template shows the code with the `{{ .Token }}` placeholder.
- Sign-ups are closed: an attempt to create a new account is refused with "Signups not allowed".
- Error messages are friendly: "That code is wrong or has expired", "Too many tries, wait a few minutes".

## Common questions

**Q: Is it safer than a password?**
A: Usually. There's no password to reuse or leak. Your security becomes your **email account's** security, so protect that with two-step verification.

**Q: What's the difference between OTP and 2FA?**
A: Here, the code **is** the sign-in. With 2FA, a code is an **extra** step after a password.

## Alternatives

- **Magic links**: one tap, but on phones they can open in the wrong browser.
- **Passwords**: familiar, but people reuse weak ones.
- **Social sign-in** ("Continue with Google"): fastest for users, but depends on another company.
- **Passkeys**: fingerprint or face unlock; the most secure, but newer.

I picked email codes because they work reliably on Android. Methods, providers and prices: [choosing a sign-in method](choosing-sign-in.md).

## Learn more

- [Supabase: passwordless email login](https://supabase.com/docs/guides/auth/auth-email-passwordless)

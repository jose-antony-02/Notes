# Content Security Policy (CSP) and security headers

> **In one sentence:** security headers are instructions a website sends to the browser, like "only run my own code, only talk to these servers, never let other sites frame me", so the browser blocks attacks even if something slips through.

## In simple terms

It's a **guest list at the door**. The website tells the browser: "these are the only places my page may load code from or send data to." Anything not on the list is turned away, even if it somehow got inside.

## How it works

The headers are sent with every page. On Cloudflare Pages they go in a `_headers` file:

```
/*
  Content-Security-Policy: default-src 'self'; script-src 'self';
    connect-src 'self' https://*.supabase.co https://cdn.jsdelivr.net;
    frame-ancestors 'none'; object-src 'none'
  X-Frame-Options: DENY
  Permissions-Policy: camera=(), microphone=(), geolocation=()
```

| Header | Stops |
|---|---|
| `Content-Security-Policy` | Injected scripts running, or the page sending data to unknown servers |
| `frame-ancestors 'none'` / `X-Frame-Options: DENY` | **Clickjacking**: another site loading yours invisibly and tricking you into clicking |
| `Permissions-Policy` | Pages asking for the camera, microphone or location the app never uses |
| `X-Content-Type-Options: nosniff` | Browsers guessing file types in unsafe ways |

**The catch:** the list must include **every** service the app really uses. Forget one, and the browser blocks it and the feature silently breaks. So test it in a real browser before going live.

## How I used it

- Added a CSP to a finance app that allows only its own code, the database (Supabase) and the exchange-rate service.
- Tested it before publishing: served the real build with the headers and checked in a browser that sign-in loaded, the database and both rate servers were reachable, and **any other site was blocked**.
- Wrote in the README: "if you add a new online service, add it to the policy".

## Common questions

**Q: Doesn't React already prevent injected code?**
A: React escapes text, which prevents most injection. CSP is a **second layer** for the cases that slip through.

**Q: How do I check a site's headers?**
A: Browser developer tools → Network → click the page → Response Headers. Or the free [securityheaders.com](https://securityheaders.com).

## Alternatives

- **A `<meta>` tag in the HTML** instead of a header: works for most rules, but not all (for example, it can't block the page being framed). Choose it when you can't set headers.
- **Report-only mode**: the browser reports what *would* be blocked without blocking it. A safe way to try a new policy first.
- **Hosting settings** (Netlify's `_headers` or `netlify.toml`, Vercel's `vercel.json`) instead of Cloudflare's `_headers` file. Choose the one that matches where the site is hosted.
- **Server or framework middleware** (Helmet for Node, or Next.js headers): set headers in code. Choose it when the server builds pages itself.
- **A web application firewall** (such as Cloudflare WAF): blocks bad requests before they arrive. It complements CSP rather than replacing it.

I used a `_headers` file because the site is on Cloudflare Pages and the rules sit in the repo next to the code.

## Learn more

- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)

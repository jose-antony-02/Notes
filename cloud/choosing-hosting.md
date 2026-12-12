# Choosing website hosting

> **Prices checked on: 12 December 2026**, from each provider's own pricing page (sources below). Prices and free plans change. Check the source before deciding.

Hosting for **static sites and front-end apps** (like a React app after `npm run build`). For what hosting is, see [Cloudflare](cloudflare.md).

## At a glance

| | Free plan | Cheapest paid | Watch out for |
|---|---|---|---|
| **Cloudflare Pages** ⭐ (what I use) | 500 builds/month (1 at a time), 100 projects, 100 custom domains per project, 20,000 files per site; static bandwidth not capped | Workers Paid, $5/month (more builds, 100,000 files) | One build at a time on free |
| **Vercel** | 100 GB data transfer, 1M requests, 1M function calls per month | Pro, $20/month per developer | Free (Hobby) can't buy extra usage: it stops at the caps. Meant for personal, non-commercial use |
| **Netlify** | 300 credits/month (a deploy = 15 credits, 1 GB bandwidth = 20 credits) | Personal, $9/month (1,000 credits) | Credits run out fast: about 15 deploys **or** 15 GB in a month |
| **GitHub Pages** | Free: 1 GB site, about 100 GB/month bandwidth, about 10 builds/hour | — | Not allowed for online businesses, shops or SaaS |
| **Firebase Hosting** | 10 GB storage, 360 MB/day transfer (about 10 GB/month) | Blaze, pay as you go: $0.026/GB stored, $0.15/GB transferred | The free transfer limit is **per day** |

## How to choose

- **Personal project or side app, free:** Cloudflare Pages (the most generous free plan) or GitHub Pages (simplest, if the repo is public and it isn't a business).
- **Next.js app with server features:** Vercel, made by the Next.js team.
- **Already using Firebase** for the database and sign-in: Firebase Hosting keeps it all in one place.
- **Business site on a budget:** Cloudflare Pages, or Netlify Personal.

## Why I chose Cloudflare Pages

- The best free plan for a phone-first app: bandwidth isn't capped, and there are 500 builds a month.
- A preview link for every branch, which I used to review a redesign before it went live.
- Simple security headers through a `_headers` file.

## Sources (checked 12 Dec 2026)

- [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/)
- [Vercel pricing](https://vercel.com/pricing)
- [Netlify pricing](https://www.netlify.com/pricing/)
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [Firebase pricing](https://firebase.google.com/pricing)

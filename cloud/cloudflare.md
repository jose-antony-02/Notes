# Cloudflare

> **In one sentence:** Cloudflare runs a huge network of servers in 300+ cities that delivers websites quickly and safely, and can host a website for you.

## In simple terms

Think of your website as a **book**.

- **GitHub** is where the manuscript is written and kept.
- **Cloudflare Pages** is the **printer plus a bookshop in every city**. It prints the book and puts a copy in shops everywhere.
- Your **phone** walks into the **nearest shop** (Doha, Mumbai, London…) and picks up a copy, which is why it loads fast.

When the manuscript changes, Cloudflare reprints it automatically and every shop gets the new edition.

## How it works

Cloudflare offers many services. The ones I've used:

| Service | What it does |
|---|---|
| **Pages** | Hosts a website built from files (HTML, CSS, JavaScript). Connects to GitHub and rebuilds on every push |
| **CDN** (content delivery network) | Keeps copies of your site in cities around the world, so each visitor gets it from nearby |
| **Access** | A "security guard" in front of a site: only approved email addresses get in |
| **Workers** | Runs your own code on Cloudflare's servers (for apps that need a back end) |

How a deploy works with Pages:

```
git push ──► GitHub ──► Cloudflare builds the site (npm run build)
                                   │
                                   ▼
                     copies go to servers in 300+ cities
                                   │
                visitor opens the link ◄── served from the nearest city
```

- Every branch gets its own **preview link**, so you can try changes before they go live.
- Settings like API addresses are given to the build as **environment variables**, not stored in the code.
- A `_headers` file can add **security headers** to every page.

**Pages vs Workers:** Pages is for websites made of files (a React app after it's built). Workers is for running code on the server. If a site needs no server code, Pages is the simpler choice.

## How I used it

- Hosted a personal finance web app on **Cloudflare Pages** (free). It's live 24/7 without my laptop, and every push to GitHub updates it within about a minute.
- Used **branch previews** to show a redesign on its own link before switching the live app over.
- Added security headers (a Content Security Policy, see [content-security-policy.md](../security/content-security-policy.md)) through a `_headers` file.
- Checked a response header (`cf-ray: …-DOH`) and saw the page was served from Cloudflare's **Doha** location, close to me.

## Common questions

**Q: Is it free?**
A: Pages has a generous free plan: unlimited sites and bandwidth for normal use.

**Q: Is Cloudflare a database?**
A: No. Pages hosts the **app's files**. The data lives somewhere else (I used [Supabase](supabase.md)).

**Q: How is it different from GitHub?**
A: GitHub **stores the code**. Cloudflare **runs and serves the website** built from that code.

**Q: How is it different from Vercel or Netlify?**
A: They do the same job (hosting sites from Git). Cloudflare's network is one of the largest, and its free plan is very generous.

## Alternatives

- **Vercel**: great for Next.js apps; the free plan is for personal use and stops at its limits.
- **Netlify**: easy and popular; the free plan uses credits that run out quickly.
- **GitHub Pages**: simplest for a public repo; not allowed for businesses.
- **Firebase Hosting**: a good fit if the rest of the app is already on Firebase.
- **AWS (Amplify, CloudFront) and Azure Static Web Apps**: choose them when the rest of the system already lives in that cloud; more setup.
- **Render and Fly.io**: choose them when you need a long-running server, not just static files and edge functions.

I picked Cloudflare Pages for the generous free plan and a preview link for every branch. Prices and free plans: [choosing website hosting](choosing-hosting.md).

## Learn more

- [Cloudflare Pages docs](https://developers.cloudflare.com/pages/)
- [What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

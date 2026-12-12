# 📝 Notes

Clear, practical explanations of the tech I use to build real projects: cloud hosting, security, Git, testing and app design. Each topic covers **what it is, how it works, and how I've used it**.

Every note follows the same [structure](TEMPLATE.md): a one-sentence answer, a simple explanation, how it works, real examples from my projects, common questions, and the alternatives.

## Index

<!-- One line per note: [Topic](path) followed by its one-sentence answer -->

### ☁️ Cloud
- [Cloudflare](cloud/cloudflare.md): a worldwide network of servers that delivers and hosts websites fast and safely
- [Supabase](cloud/supabase.md): an open-source "back end in a box", with a database, sign-in and an automatic API

### 🔒 Security
- [Row-Level Security](security/row-level-security.md): database rules so each user can only see and change their own rows
- [API keys: public vs secret](security/api-keys.md): which keys can sit in an app, and which must never leave a server
- [Sign-in with one-time codes](security/one-time-codes.md): a code emailed to you instead of a password
- [Content Security Policy](security/content-security-policy.md): a guest list telling the browser what a page may load and talk to

### 🌿 Git and GitHub
- [Branches and pull requests](git-and-github/branches-and-pull-requests.md): work on a copy, then ask to merge it in after checks
- [CI with GitHub Actions](git-and-github/ci-github-actions.md): every push is built and tested automatically
- [Branch protection](git-and-github/branch-protection.md): rules that stop force-pushes, deletion and untested merges

### 🧪 Testing
- [Unit vs end-to-end tests](testing/unit-vs-end-to-end-tests.md): checking the parts vs test-driving the whole app
- [Accessibility and colour contrast](testing/accessibility-and-contrast.md): making apps usable for everyone, starting with readable text

### 🧩 App design
- [Money as whole numbers](app-design/money-in-minor-units.md): store QAR 12.50 as `1250`, because computers can't do exact decimals
- [Offline-first and sync](app-design/offline-first-sync.md): save on the device first, sync when online

## Comparisons

Side-by-side options with real prices and free plans. Each page shows the date its prices were checked.

- [Choosing website hosting](cloud/choosing-hosting.md): Cloudflare Pages, Vercel, Netlify, GitHub Pages, Firebase Hosting
- [Choosing a cloud database](cloud/choosing-a-database.md): Supabase, Neon, Firebase, MongoDB Atlas, PocketBase
- [Choosing a sign-in method and provider](security/choosing-sign-in.md): email codes, magic links, passkeys; Supabase Auth, Firebase Auth, Clerk, Auth0
- [Choosing a CI service](git-and-github/choosing-ci.md): GitHub Actions, GitLab CI, CircleCI
- [Choosing test tools](testing/choosing-test-tools.md): Vitest, Jest, Playwright, Cypress

## Adding a note

Copy [TEMPLATE.md](TEMPLATE.md) into the right folder, fill in each part, and add a line to the index above.

# CI with GitHub Actions

> **In one sentence:** CI (continuous integration) means every change you push is automatically built and tested on a fresh machine, so you find out straight away if something broke.

## In simple terms

It's a **quality inspector at the factory door**. Every time you send out a new batch (push code), the inspector runs every check. A green ✅ means good to ship, and a red ❌ means something broke, and here's what.

## How it works

A YAML file in `.github/workflows/` tells GitHub what to run:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm test
      - run: npm run build
```

- GitHub starts a **clean virtual machine**, installs everything, and runs the steps.
- The result shows as ✅ or ❌ on the commit and on the pull request.
- A **badge** in the README shows the latest result.
- It's free for public repos, with free monthly minutes for private ones.

## How I used it

- A finance app runs **unit tests, a build, and end-to-end browser tests on phone and desktop** for every push and PR (see [unit-vs-end-to-end-tests.md](../testing/unit-vs-end-to-end-tests.md)).
- When a check fails, the Playwright report is saved for 14 days so I can see exactly what broke.
- Watched runs from the terminal with `gh run watch`.

## Common questions

**Q: What's the difference between CI and CD?**
A: **CI** checks every change. **CD** (continuous deployment) automatically puts the change live. Cloudflare Pages does the CD part for my app.

**Q: Can CI stop a broken change from going live?**
A: Yes, with **branch protection**: "require these checks to pass before merging". It's free on public repos. On private repos it needs a paid GitHub plan.

## Alternatives

- **GitLab CI**: built into GitLab; the free plan has 400 minutes a month.
- **CircleCI**: fast machine options for big builds.
- **Jenkins**: self-hosted and very flexible; choose it when you must run CI on your own machines, but you maintain it.
- **Bitbucket Pipelines and Azure Pipelines**: choose them if the code or team already lives on Atlassian or Azure.
- **Running tests in the hosting build**: the host runs the tests before publishing, so a failing build never goes live.

I picked GitHub Actions because the code already lives on GitHub and public repos run free. Prices and free plans: [choosing a CI service](choosing-ci.md).

## Learn more

- [GitHub Actions docs](https://docs.github.com/en/actions)

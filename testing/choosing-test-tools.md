# Choosing test tools

> **Prices checked on: 12 December 2026**, from each tool's own website (sources below). Prices change. Check the source before deciding.

For the difference between the two kinds of test, see [unit vs end-to-end tests](unit-vs-end-to-end-tests.md).

## Unit test runners

| | Cost | Good for | Notes |
|---|---|---|---|
| **Vitest** ⭐ (what I use) | Free, open source (MIT) | Apps built with **Vite** | Very fast; same settings as the app; Jest-style syntax |
| **Jest** | Free, open source (MIT) | Any JavaScript project, especially older ones | The long-time standard; slower and needs more setup with modern tools |

## End-to-end (browser) test tools

| | Cost | Good for | Notes |
|---|---|---|---|
| **Playwright** ⭐ (what I use) | Free, open source (Apache 2.0), by Microsoft | Testing in Chrome, Firefox and Safari engines, and **phone screen sizes** | Runs tests in parallel; built-in phone emulation; works with axe for accessibility |
| **Cypress** | The test app is free (MIT). **Cypress Cloud** (dashboard, recordings): Starter free (500 test results/month); Team $799/year (≈ $67/month); Business $3,199/year (≈ $267/month) | Watching tests run step by step while you write them | Running tests in parallel needs the paid Cloud; historically weaker on multiple tabs and Safari |

## How to choose

- **Vite app:** Vitest for unit tests. With another setup, Jest.
- **Browser tests:** Playwright for free parallel runs, phone sizes and multiple browsers. Cypress if you like its interactive runner and the paid dashboard fits your budget.

## Why I chose Vitest + Playwright

- Vitest works with the app's existing Vite settings, with no extra configuration.
- Playwright tests the app at **phone size and desktop**, scans every page for accessibility problems, and runs free on GitHub Actions.

## Sources (checked 12 Dec 2026)

- [Vitest](https://vitest.dev) · [Jest](https://jestjs.io) · [Playwright](https://playwright.dev)
- [Cypress pricing](https://www.cypress.io/pricing)

# Unit tests vs end-to-end tests

> **In one sentence:** unit tests check small pieces of code on their own (fast, exact), while end-to-end tests drive the real app in a browser like a person would (slower, but they catch what users actually hit).

## In simple terms

Building a car:

- **Unit tests** check each part on the bench: does the brake pad grip, does the bulb light?
- **End-to-end tests** are the **test drive**: start the car, drive round the block, park.

You need both. Perfect parts can still make a car that won't start.

## How it works

| | Unit tests | End-to-end (E2E) tests |
|---|---|---|
| Tool I used | Vitest (+ Testing Library) | Playwright (+ axe for accessibility) |
| Tests | One function or component | Whole flows: sign up, add an expense, check it saved |
| Speed | Milliseconds | Seconds |
| Catches | Wrong maths, edge cases | Broken buttons, layout bugs, pages that don't load |

```js
// Unit: is 0.1 + 0.2 exact when money is stored in cents?
expect(toMinor('0.1', 'USD') + toMinor('0.2', 'USD')).toBe(30)

// E2E: a real browser, phone-sized
await page.getByLabel('Amount (QAR)').fill('42.75')
await page.getByRole('button', { name: 'Add' }).click()
await expect(page.getByText('Expense added')).toBeVisible()
```

## How I used it

In a finance app, about 60 unit tests and 29 end-to-end tests run on every push (see [ci-github-actions.md](../git-and-github/ci-github-actions.md)). Real bugs they caught:

- a **rate request that cancelled itself**, so the form would have shown "loading" forever,
- pages becoming **wider than the phone screen** when a note was long,
- **two dialogs sharing one title**, so the confirmation was announced as the wrong dialog,
- **25 places with text too faint to read** (found by the accessibility scan; see [accessibility-and-contrast.md](accessibility-and-contrast.md)).

A lesson: **a test can be wrong too.** The width check compared against the browser's viewport, which phones quietly widen to fit wide content, so it missed real overflow. It now compares against the real screen width, and I proved the fix by running it against the old, broken layout.

## Common questions

**Q: How many tests is enough?**
A: Enough that you'd trust a change without clicking through everything yourself. Test the risky parts (money, sync, security) most.

**Q: Why run tests on a fake database?**
A: So tests never touch real data. Mine used an in-memory stand-in that even mimics the real security rules.

## Alternatives

- **Jest** instead of Vitest: the long-time standard unit test runner; slower with modern tools.
- **Cypress** instead of Playwright: a friendly interactive runner; parallel runs need its paid Cloud.
- **Selenium** and **WebdriverIO** instead of Playwright: older browser-driving tools; choose them for legacy suites or unusual browser needs.
- **Integration tests**: a middle layer that tests a few parts working together, without a full browser.

I picked Vitest and Playwright. Details and prices: [choosing test tools](choosing-test-tools.md).

## Learn more

- [Vitest](https://vitest.dev) · [Playwright](https://playwright.dev)

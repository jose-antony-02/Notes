# Choosing a CI service

> **Prices checked on: 12 December 2026**, from each provider's own pricing page (sources below). Prices and free plans change. Check the source before deciding.

Services that build and test your code on every push. For what CI is, see [CI with GitHub Actions](ci-github-actions.md).

## At a glance

| | Free plan | Cheapest paid | Watch out for |
|---|---|---|---|
| **GitHub Actions** ⭐ (what I use) | **Public repos: unlimited.** Private: 2,000 minutes/month (billed as a $12 monthly allowance; Linux is $0.006/minute) | Comes with GitHub Team ($4 per user/month): 3,000 minutes | Without a payment method, private-repo runs stop when the allowance is used up |
| **GitLab CI** | 400 minutes per group per month | Premium, $29 per user/month (10,000 minutes); extra minutes $10 per 1,000 | Free private groups are limited to 5 users |
| **CircleCI** | 30,000 credits/month (about 3,000–6,000 minutes, depending on machine size) | Performance, from $15/month | Credits expire monthly; up to 5 active users on free |

**Running your own runner** (your own computer or server doing the builds) is free on all three, but you look after the machine.

## How to choose

- **Code already on GitHub:** GitHub Actions. Nothing extra to set up, and it's free for public repos.
- **Code on GitLab:** GitLab CI.
- **Big or complex builds** where speed matters: CircleCI's machine options.

## Related: branch protection on private repos

Making GitHub **require tests to pass before merging** into a private repo needs a paid plan. GitHub's pricing page lists repository rules for private repos from **Team, $4 per user/month**. On the free plan they work on **public** repos only. See [branch protection](branch-protection.md).

## Why I chose GitHub Actions

- The code already lives on GitHub.
- The finance app's tests (unit, build, and browser tests on phone and desktop) fit comfortably in the free allowance.

## Sources (checked 12 Dec 2026)

- [GitHub Actions billing](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions) · [GitHub pricing](https://github.com/pricing)
- [GitLab pricing](https://about.gitlab.com/pricing/)
- [CircleCI pricing](https://circleci.com/pricing/)

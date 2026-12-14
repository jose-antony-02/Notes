# Branch protection

> **In one sentence:** branch protection is a set of GitHub rules on an important branch (usually `main`), such as "no force-pushes", "no deleting" and "tests must pass before merging", so mistakes can't wreck the version that matters.

## In simple terms

It's the **lock on the master copy**. You can still propose changes, but nobody can tear out pages (force-push), throw the book away (delete), or add pages that failed inspection (failing tests).

## How it works

| Rule | Protects against |
|---|---|
| Block **force-pushes** | Rewriting history and losing other people's work |
| Block **deletion** | Deleting `main` by accident |
| **Require status checks** | Merging changes whose tests fail |
| **Require pull requests** | Changes that skip review |
| **Include administrators** | The rules applying to everyone, including the owner |

It can be set in **Settings → Branches**, or with the API:

```bash
gh api -X PUT repos/OWNER/REPO/branches/main/protection --input rules.json
```

**Cost:** free on **public** repos. On **private** repos it needs a **paid plan**: the API answers "Upgrade to GitHub Pro or make this repository public", and GitHub's pricing page lists it from **Team**. Prices: [choosing a CI service](choosing-ci.md#related-branch-protection-on-private-repos).

## How I used it

- This **Notes** repo is public, so `main` is protected for free: no force-pushes, no deletion.
- For a private app repo, protection would have needed a paid plan. The free alternatives were:
  - a working rule: changes go through PRs, and merge only with green tests,
  - the hosting build running the tests first, so a failing build never replaces the live version.

## Common questions

**Q: What is a force-push?**
A: Pushing a history that **replaces** what's on GitHub instead of adding to it. It can delete commits. Sometimes it's useful on your own branch, but it's dangerous on `main`.

## Alternatives

- **Rulesets**: GitHub's newer, more flexible version of branch rules, which can cover many branches at once. Choose them when you manage several branches or repos.
- **A team habit**: "only merge through a PR with green tests". Free, but nothing enforces it. Fine for a solo project.
- **The hosting build runs the tests**: a failing build never replaces the live site. Choose it as a backstop, since it doesn't stop bad code being merged.
- **GitLab protected branches and Bitbucket branch restrictions**: the same idea on other platforms. Choose them if the code lives there.
- **Git hooks** (such as Husky): checks that run on your own machine before a commit or push. Quick feedback, but anyone can skip them.

Plan costs: [choosing a CI service](choosing-ci.md#related-branch-protection-on-private-repos).

## Learn more

- [GitHub: About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

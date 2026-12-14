# Branches and pull requests

> **In one sentence:** a branch is a separate copy of the project where you can make changes safely, and a pull request (PR) is a request to bring those changes into the main version, where they can be reviewed and tested first.

## In simple terms

`main` is the **published book**. A branch is a **photocopy** you scribble on. When your edits are good, a pull request says: "please put my edits into the real book". Someone (or an automatic check) reads them first, and only then do they go in.

## How it works

```
main      ●───●───────────────●  (merge)
               \             /
redesign        ●───●───●───●     ← work happens here; tests run on the PR
```

- **Each branch has its own copy of every file.** If you update a file on `main`, a branch created earlier still has the old version until you **merge `main` into the branch**.
- A **merge** combines two branches. A **conflict** happens only when both changed the same lines.
- A PR shows the changes, runs the automatic tests (see [ci-github-actions.md](ci-github-actions.md)), and merges with one click.
- With hosting like Cloudflare Pages, each branch gets its own **preview link**, so you can see a change before it goes live.

Useful commands:

```bash
git switch -c my-change            # new branch
git commit -m "Describe the change" # save a change
git push -u origin my-change       # send the branch to GitHub
git merge main                     # bring main's newer changes into this branch
```

## How I used it

- Built an app redesign on a `redesign` branch with a **draft PR**. The live app stayed untouched while I reviewed it on the preview link.
- Learned the hard way that a branch doesn't see later changes on `main`. The README looked "old" in the editor because the folder was on the `redesign` branch. Merging `main` into it fixed that.
- Committed **one change per commit** ("Add note: Supabase", "Fix totals cut off on phones"), so the history reads like a changelog.

## Common questions

**Q: Why not just change `main` directly?**
A: Then every mistake goes live straight away. A branch and PR give you a place to test and review first.

**Q: What's a "draft" PR?**
A: A PR marked as not ready to merge yet. It's useful for showing work in progress.

## Alternatives

- **Committing straight to `main`**: fine for a solo scratch project, risky for anything live.
- **Trunk-based development**: very short-lived branches merged several times a day, often behind feature switches. Choose it for fast-moving teams with strong automated tests.
- **Gitflow**: long-lived develop and release branches. Choose it when you ship numbered versions and support several at once.
- **GitLab merge requests / Bitbucket pull requests**: the same idea on other platforms. Choose them if the code lives there.
- **Pair or mob programming**: review happens live while writing, so there is less need for a separate PR.

I use branches and PRs so every change can be reviewed and tested before it reaches `main`.

## Learn more

- [GitHub: About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

# Branching model

This page explains how our team uses branches in Git, so five people can work at the same time without breaking each other's work.

## The branches

| Branch | What it is | Who writes to it |
| --- | --- | --- |
| `main` | The released version: what the end user gets. Always works. | Only through a pull request from `dev` or a `hotfix/` branch |
| `dev` | The shared work-in-progress version. All finished features meet here. | Only through a pull request |
| `<issue-number>-<short-name>` | One feature or task, e.g. `35-dhl-health-endpoint`. Lives for a few days. | One person (or a pair) |
| `hotfix/<version>` | An urgent fix for something already released, e.g. `hotfix/0.1.1` | The person fixing it |

Nobody pushes straight to `main` or `dev`. GitHub blocks it.

## The picture

(In the picture the branch names are simplified. Real feature branches start with the issue number, e.g. `35-dhl-health`, and hotfix branches are named like `hotfix/0.1.1`.)

```mermaid
gitGraph
  commit id: "start"
  branch dev
  checkout dev
  commit id: "dev setup"
  branch feature_dhl
  checkout feature_dhl
  commit id: "DHL health endpoint"
  checkout dev
  branch feature_webshop
  checkout feature_webshop
  commit id: "Webshop health endpoint"
  checkout dev
  merge feature_dhl
  merge feature_webshop
  checkout main
  merge dev tag: "v0.1.0"
  branch hotfix
  checkout hotfix
  commit id: "fix bug"
  checkout main
  merge hotfix tag: "v0.1.1"
  checkout dev
  merge main
```

## 1. Working on a feature

1. Every piece of work starts as a GitHub issue.
2. Make a branch from the latest `dev`, named after the issue: `git checkout dev && git pull && git checkout -b 35-dhl-health`.
3. Commit and push to your branch as often as you like. The CI pipeline checks every push.
4. When it's done, open a pull request (PR) into `dev` and write `Closes #35` in the description.
5. A teammate reviews it. It can be merged when the review is approved **and** CI is green.

Because everyone works on their own branch, five features can be built at the same time. They only meet in `dev`, after review and tests.

## 2. Making a release

A release is a version of the software we hand to the end user (for example at a sprint demo).

1. Make sure `dev` is green in CI and everything in it is reviewed.
2. Open a PR from `dev` into `main` called "Release v0.1.0". A teammate reviews it, then merge it.
3. Put a version label (a **tag**) on that point of `main`: on GitHub go to Releases → "Draft a new release" → tag `v0.1.0` → write which user stories are in it → Publish.
4. Smoke test the released version (start it and check the main screens and `/health` endpoints).

Version numbers: `v<major>.<minor>.<patch>`. A new sprint release raises the middle number (`v0.1.0` → `v0.2.0`). A hotfix raises the last number (`v0.1.0` → `v0.1.1`). Because every release has its own tag, we can always go back to, or fix, an older release.

## 3. Fixing a bug in released software (hotfix)

Sometimes a bug is found in what's on `main`, while `dev` already contains new, unfinished work. We can't release `dev` yet, so we fix `main` directly:

1. Make a branch from `main`: `git checkout main && git pull && git checkout -b hotfix/0.1.1`.
2. Fix only the bug. Push and open a PR into `main`. It's reviewed and CI must be green, as always.
3. Merge it, and tag `main` as `v0.1.1` (GitHub Releases, same as above).
4. Bring the fix into `dev` too, otherwise the bug comes back in the next release: open a PR from `main` into `dev` and merge it.

## Rules in short

- No direct pushes to `main` or `dev`. Everything goes through a pull request.
- Every PR needs one approving review from a teammate and a green CI run.
- One issue → one branch → one PR, with `Closes #<issue>` in the PR.
- Delete your feature branch after it's merged.

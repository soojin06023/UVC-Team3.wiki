# Demonstrate the branching model once (for CIN)

Goal: real evidence in GitHub that our branching model works. Two features built in parallel, one release, one hotfix. It takes about an hour. Screenshot each PR and the Releases page for the report.

Do this after the `remove-uve-fix` PR and the CI pipeline PR are merged into `dev`.

## Before you start

- Branch protection on `main` and `dev`: Settings → Branches → require a pull request with 1 approval (and the CI check if it's set up).
- Two people are needed, so one can review the other's PR. Example: you (DHL) and Bozhidara or Richard (Webshop).

## Step 1: two features at the same time

Person A (DHL):
```bash
git checkout dev && git pull
git checkout -b 35-dhl-readme        # use a real issue number
# make a small, real change, e.g. add code/backend/dhl-service/README.md
git add . && git commit -m "Add DHL service README"
git push -u origin 35-dhl-readme
```
Person B (Webshop) does the same at the same time on `34-webshop-readme`.

On GitHub, each person opens a PR into **dev** with `Closes #<issue>` in the description. Each person reviews the other's PR (Files changed → Review changes → Approve). Merge both once CI is green.

✅ Evidence: two PRs, each with a review, merged into `dev` (Branching 1.1, 2.1, 2.2).

## Step 2: release v0.1.0

1. On GitHub, open a PR with base `main` and compare `dev`. Title: "Release v0.1.0".
2. A teammate approves it, then merge it.
3. Go to Releases → Draft a new release → "Choose a tag" → type `v0.1.0` → target `main` → title "v0.1.0" → click "Generate release notes" → Publish.

✅ Evidence: a tagged release on `main` with release notes (Branching 2.3, Release 2.1, 2.2).

## Step 3: hotfix v0.1.1

Pretend a bug was found in v0.1.0, for example a typo in a README or a wrong port in `.env.example`.

```bash
git checkout main && git pull
git checkout -b hotfix/0.1.1
# fix the small bug
git add . && git commit -m "Fix <the bug>"
git push -u origin hotfix/0.1.1
```
1. Open a PR into **main**. Get it reviewed and merge it.
2. Releases → Draft a new release → tag `v0.1.1` on `main` → Publish.
3. Open a PR with base `dev` and compare `main`, titled "Bring hotfix 0.1.1 into dev", and merge it.

✅ Evidence: hotfix on released software, merged into both `main` and `dev` (Branching 2.4).

## Step 4: put it in the report

Screenshot or link the following: the two feature PRs, the release PR, the v0.1.0 and v0.1.1 releases, the hotfix PR, the back-merge PR, and the network graph (Insights → Network), which shows all the branches in one picture.

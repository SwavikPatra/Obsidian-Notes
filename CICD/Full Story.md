# TripSquad Backend: CI/CD Setup

> [!summary] Go backend on Render. Work happens on feature branches, a PR into `main` triggers GitHub Actions (build, vet, test), and Render auto-deploys from `main` only after CI passes. One deploy path, verified end to end.

## 1. The stack

|Piece|What it is|
|---|---|
|Repo|`SwavikPatra/tripsquad_backend` (private, GitHub)|
|Language|Go|
|CI|GitHub Actions, workflow `Backend CI`, job `Build and check`|
|CD|Render Web Service `tripsquad_backend`, branch `main`|
|Gate|GitHub ruleset on `main` (PR required, `Build and check` required)|
|Frontend|Separate repo `tripsquad_frontend`, a Render **Static Site**, Auto-Deploy "On Commit", no CI. Not part of this pipeline|

**CI** = automated build and test on every change (GitHub Actions). **CD** = automated release (Render).

---

## 2. The `ci.yml` file

Path: `.github/workflows/ci.yml`

```yaml
name: Backend CI

on:
  push:
    branches:
      - main            # merge commits get a check, which Render's gate waits for
  pull_request:
    branches:
      - main            # PRs into main get checked once

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true   # a newer push cancels the older run on the same ref

permissions:
  contents: read             # least privilege: CI only needs to read the code

jobs:
  build-and-check:
    name: Build and check    # this name is what the ruleset requires
    runs-on: ubuntu-latest   # fresh VM every run
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version-file: go.mod   # Go version comes from go.mod
          cache: true               # caches modules and build cache

      - name: Download dependencies
        run: go mod download

      - name: Build all packages
        run: go build ./...

      - name: Build server binary
        run: go build -o bin/server ./cmd/server

      - name: Vet
        run: go vet ./...

      - name: Test
        run: go test ./...
```

### How to read it

- **`on:`** is the trigger. `pull_request` checks a PR before merge. `push` to `main` checks the merge commit.
- **Any step that exits non-zero fails the job**, shown as a red X on the PR.
- **`concurrency`** cancels superseded runs so old pushes don't waste minutes.
- **`permissions: contents: read`** limits what the workflow token can do.
- **`runs-on: ubuntu-latest`** is a clean, ephemeral VM, so it catches "works on my machine" bugs.

> [!note] Original vs final trigger The original file had `push` on `branches: ["**"]` (every branch), so a feature branch with an open PR ran CI twice per commit. The final version limits `push` to `main`. That trigger **must stay**, otherwise no check runs on the merge commit and Render's "After CI Checks Pass" has nothing to wait for.

---

## 3. Steps we followed

1. **Added `ci.yml`** and pushed it to `main`.
2. **Opened a throwaway PR** so the workflow ran once. GitHub only lists a check in the ruleset dropdown after it has run.
3. **Created a branch ruleset** on `main` (Settings, Rules, Rulesets).
4. **Found the existing Render service** (Projects, My project, Production, `tripsquad_backend`; I first opened the frontend static site by mistake).
5. **Changed Render Auto-Deploy** from "On Commit" to "After CI Checks Pass".
6. **Ran the full loop** with a real change (PR #23).
7. **Noticed a double deploy** and removed the redundant `deploy.yml` (PR #24).
8. **Verified** one merge now produces exactly one Render deploy.

---

## 4. What changed where

### GitHub

**Ruleset `protect-main`**

- Enforcement status: **Active**
- Target: **Include default branch** (`main`)
- On: Restrict deletions, Block force pushes, Require a pull request (**0 approvals**, since GitHub doesn't let you approve your own PR), Require status checks (**`Build and check`**, picked from the suggestions with the GitHub Actions label, not "add manually")
- Deliberately **off**: Restrict creations, **Restrict updates** (it blocks PR merges too, which would stop deploys), linear history, Copilot options, code scanning, coverage, signed commits, "up to date" requirement

**Workflows:** added `ci.yml`, removed `deploy.yml`.

> [!warning] Enforcement caveat GitHub showed: "Your rulesets won't be enforced on this private repository until you move to GitHub Team organization account." The ruleset is saved but **not enforced** on a free private repo. CI still runs and shows green/red, but nothing blocks a merge. A public repo would enforce it for free. Be honest about this in interviews.

### Render (Web Service `tripsquad_backend`, Go, Free plan)

|Setting|Value|Changed?|
|---|---|---|
|Branch|`main`|no|
|Build Command|`go build -tags netgo -ldflags '-s -w' -o app ./cmd/server`|no|
|Start Command|`./app`|no|
|Auto-Deploy|~~On Commit~~ **After CI Checks Pass**|**yes**|
|Health Check Path|empty|no (optional)|
|Environment variables|already set (secrets live here, never in the repo)|no|

The app also needed to honor Render's `PORT` env var and serve `/health` without a redirect (the fix in PR #23).

---

## 5. Current flow

```
feature branch --> push --> open PR into main
                               |
                  GitHub Actions: Build and check
                     (build, vet, test)
                               |
                  merge to main (after green)
                               |
          Actions runs again on the merge commit
                               |
     Render Auto-Deploy "After CI Checks Pass" waits for it
                               |
     Render: build -> start -> health check -> traffic switches
                               |
          old version keeps serving if the deploy fails
```

- `main` stays deployable because every change is tested on a branch first.
- Rollback: redeploy a previous deploy in Render, or `git revert` and let the pipeline redeploy.

---

## 6. The double-deploy issue (good interview detail)

**What happened:** a second workflow, `deploy.yml`, listened for `Backend CI` to complete (`workflow_run`) and, if it succeeded on `main`, POSTed to a Render **deploy hook** (`RENDER_DEPLOY_HOOK_URL` secret). Render's own Auto-Deploy also fired, so PR #23's merge produced **two** entries in Render's Events: **Auto-Deploy** (1m 17s, the real build) and **Deploy Hook** (6.8s).

**Why runs were skipped:** its condition `head_branch == 'main'` was false for feature-branch runs, shown as grey skipped runs.

**Fix:** deleted `deploy.yml` through the normal PR flow (PR #24). Render then showed a single Auto-Deploy.

**Leftover:** delete the unused `RENDER_DEPLOY_HOOK_URL` secret (Settings, Secrets and variables, Actions).

**Alternative design:** keep `deploy.yml` and turn Render Auto-Deploy **off**, so GitHub Actions is the only deployer. More explicit CI to CD, but you lose Render's built-in wait for checks.

---

## 7. 30-second story

"My backend is a Go service on Render. I work on a feature branch and open a PR into `main`. That triggers a GitHub Actions workflow that builds the code, runs `go vet`, and runs the tests. I set up a ruleset on `main` that requires a PR and that check to pass before merging. Once I merge, the same workflow runs on the merge commit, and Render's auto-deploy is set to 'After CI Checks Pass', so it waits for that result and deploys. I originally had a second workflow calling a Render deploy hook, noticed it caused double deploys, and removed it so there's one deploy path."

---

## 8. Interview questions and answers

**1. What does your CI do?** Checks out the code, sets up Go from `go.mod` with caching, builds everything, builds the server binary, runs `go vet`, then `go test`. Any failing step fails the job.

**2. Why a feature branch and PR if you're the only developer?** It keeps `main` always deployable, and the PR is what triggers the checks before code reaches production.

**3. How do you stop broken code reaching `main`?** A ruleset requiring a PR and the `Build and check` status. Caveat: GitHub doesn't enforce rulesets on private repos on the free plan, so I follow it by discipline. On a public repo or team plan it would disable the merge button until checks pass.

**4. How does deployment work?** Render watches `main`. With Auto-Deploy on "After CI Checks Pass", it waits for the GitHub check on the commit, runs the build command, starts the binary, passes the health check, then switches traffic.

**5. What happens if a deploy fails?** The old version keeps serving. I can roll back in Render, or `git revert` and let the pipeline redeploy.

**6. Where do secrets live?** Render environment variables for runtime, never in the repo. GitHub Secrets only if CI needs them (mine doesn't, other than the removed deploy hook).

**7. What was the double-deploy issue?** A `workflow_run` workflow hit a Render deploy hook while Render's auto-deploy also fired. I saw two entries for one commit in Render's Events tab and removed the redundant workflow.

**8. Why does CI also run on pushes to `main`, not just PRs?** Render's gate needs a check on the merge commit. With only the PR trigger there'd be nothing for it to wait for.

**9. CI vs CD?** CI is automated build and test on every change (GitHub Actions). CD is automated release (Render).

**10. Why 0 required approvals?** GitHub doesn't let you approve your own PR, so on a solo project it would block every merge. On a team I'd require a reviewer, plus CODEOWNERS.

**11. Why a ruleset instead of classic branch protection?** GitHub recommends rulesets; they offer more (bypass lists, org-level enforcement, required deployments).

**12. Why not "Restrict updates"?** It blocks every push to `main` from anyone not on the bypass list, and a PR merge counts. It would stop deploys.

**13. Why `concurrency` and `permissions: contents: read`?** `concurrency` cancels superseded runs to save time. Read-only permissions are least privilege: a compromised step can't write to the repo.

**14. Why `go vet` and tests, not only the build?** A build only proves it compiles. Vet catches suspicious constructs, and tests catch behavior regressions.

**15. Tests pass in CI but break in prod. What then?** Likely environment or config differences. Mitigations: a staging environment, health checks, quick rollback, structured logs.

**16. How would this change on a team?** Required reviewers, CODEOWNERS, enforced rulesets, a staging environment, and possibly deploy approvals.

**17. What would you improve?** A Render Health Check Path, a staging environment, enforced rulesets, Docker for identical environments, `golangci-lint`, and `go test -race`. Blue-green and canary deployments are worth knowing (interview-relevant).

**18. Static site vs web service on Render?** A static site serves prebuilt files (no start command or health check). A web service runs a long-lived process on `$PORT`. My frontend is a static site, my backend is a web service.

---

## 9. Still optional

- [ ] Delete the unused `RENDER_DEPLOY_HOOK_URL` GitHub secret
- [ ] Set a Render Health Check Path (e.g. `/health`)
- [ ] Make the repo public or upgrade so the ruleset is enforced
- [ ] Add `go test -race` and a linter to CI
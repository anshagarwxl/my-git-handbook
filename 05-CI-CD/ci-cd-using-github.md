# CI/CD using GitHub

CI/CD = automating build + test + release so changes can ship safely and fast.

## CI (Continuous Integration)

- Every change is integrated frequently using small commits
- Automatically runs lint + tests + build
- Goal: catch bugs early and keep `main` stable

## CD (Continuous Delivery / Deployment)

### Continuous Delivery
Build is always ready to deploy with manual approval.

### Continuous Deployment
Automatically deploys to production after passing checks.

Goal: ship reliably with minimal manual work.

## Why GitHub Actions?

- Built-in CI/CD inside GitHub
- Runs workflows on push / pull request / manual trigger
- Integrates with environments, secrets, approvals, and artifacts

---

## Basic Flow

1. Developer pushes code to GitHub
2. GitHub Actions runs CI pipeline
3. If CI passes, create an artifact
4. Deploy to staging (optional)
5. Deploy to production

---

## Key Terms

- Workflow → Full automation pipeline
- Job → A set of steps running on a runner
- Step → Individual command/task
- Runner → Machine executing workflow
- Artifact → Saved build output

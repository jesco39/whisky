# whisky
======

A countdown clock for Whisky Wednesday.

Currently the countdown is set to every Wednesday at 5 PM Eastern and resets the counter at midnight Thursday morning.

## Deployment

Merges to `main` automatically build and deploy to `dunnage` (`https://whisky.jesco39.com`) via GitHub Actions (`.github/workflows/ci.yml`) using GCP Workload Identity Federation (OIDC), with no secrets stored in GitHub. You can also trigger a deploy manually via `workflow_dispatch` on `main`.

- One-time GCP WIF/IAM setup (idempotent): `bash deploy/setup-oidc.sh`
- Manual deploy fallback: `./deploy.sh https://whisky.jesco39.com`

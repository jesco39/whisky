# whisky — agent notes

Quick reference for AI assistants.

A countdown web app to Whisky Wednesday at 5 PM Eastern. Shows days/hours/minutes/seconds with a CSS flip animation. Standard library only — no external Go or JS dependencies.

## Running

```bash
go run .
```

Listens on `http://localhost:8082` (reads `PORT` env var, defaults to `8082`).

## Architecture

| File | Purpose |
|------|---------|
| **main.go** | Server entry point; embeds templates and static files; routes `GET /` and `GET /api/status` |
| **time.go** | `getStatus()` and `nextWednesdayAt5PM()` — DST-correct via `time.LoadLocation("America/New_York")` |
| **handlers.go** | `handleIndex` (server-renders page with countdown state) and `handleStatus` (JSON API) |
| **templates/index.html** | Page template; injects server state via a JSON `<script>` data island |
| **static/app.js** | Vanilla JS countdown; ticks every second, reloads on state transition |
| **static/app.css** | Dark theme styles for the countdown display |

## API Routes

- `GET /` — serves the countdown page
- `GET /api/status` — returns `{"active": bool, "secondsUntil": int}`

## Deploy

### Automatic deploy (GitHub Actions + GCP OIDC)

Merging to `main` automatically deploys `whisky` to `dunnage` via the `deploy` job in `.github/workflows/ci.yml` once the `build` job passes. It can also be triggered manually from the Actions tab via `workflow_dispatch` on `main`.

- **Authentication:** GCP Workload Identity Federation (OIDC) — **zero GitHub secrets** are stored.
- **Scope:** The `github-actions` WIF pool/provider is owner-scoped (`jesco39`) so sibling apps (`nhl-stats`, `cask`, `guest-stay`) can reuse it, while the `whisky-deployer` SA binding is strictly restricted to `jesco39/whisky` on `refs/heads/main`. Instance metadata write permissions (`whiskyDeployerInstance`) are bound only on `dunnage`, and project-level permissions (`whiskyDeployer`) are limited to read-only metadata and `compute.zoneOperations.get` polling.
- **Binary:** Cross-compiles `GOOS=linux GOARCH=amd64 go build` (self-contained since `main.go` embeds `templates/*`, `static/*` via `//go:embed`, and `time/tzdata`), uploads to `~/whisky-linux` (avoiding `/tmp` collisions with manual `./deploy.sh`) via `gcloud compute scp` with `--ssh-key-expire-after=5m`, atomically installs to `/opt/whisky/whisky`, restarts `whisky`, and runs a health check against `https://whisky.jesco39.com/`.
- **One-time GCP setup:** Run `bash deploy/setup-oidc.sh` (idempotent). Do **not** enable `enable-oslogin=TRUE` on `dunnage` without migrating existing local SSH keys used by `nhl-stats`, `cask`, `whisky`, and `guest-stay` (accepted trade-off: metadata-based SSH grants `whisky-deploy` membership in `google-sudoers` on `dunnage`).

### Manual deploy (fallback)

```bash
./deploy.sh https://whisky.jesco39.com
```

The script accepts a URL, hostname, or IP:
- **SSH key:** auto-loads `~/.ssh/google_compute_engine`
- **SSH user:** defaults to `jesco`
- **App dir:** `/opt/whisky` on the VM

### Finding the VM

```bash
gcloud config set project jesco39-com
gcloud compute instances list
```

Same VM as `cask` and `guest-stay` (named `dunnage`, zone `us-central1-a`, GCP project `jesco39-com`).

### What deploy.sh does

1. Cross-compiles the Go binary for `linux/amd64`.
2. `scp`s the binary, `templates/`, and `static/` to `/tmp` on the VM.
3. `sudo mv`s them into `/opt/whisky` and fixes ownership.
4. `sudo systemctl restart whisky`.

### First-time VM prep

Run once before the first `deploy.sh`:

```bash
ssh <vm-ip> 'bash -s' < deploy/setup-vm.sh
```

Also ensure `whisky.jesco39.com` has an `A` record pointing at the VM's external IP.

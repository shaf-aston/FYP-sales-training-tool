# Setup and workflow

## Everyday commands

| Command | What it does |
|---|---|
| `make setup` | Install Python + web dependencies |
| `make check` | Run everything CI runs |
| `make test-real` | Script tests with the real embedding model |
| `make dev` | Run the API locally |

## How a change reaches users

branch → PR (template: problem, fix, proof, risk) → **ci** green → merge to `master` → **deploy** → live check

- **ci** (`.github/workflows/ci.yml`): Python lint + tests, web check + build. Runs on every PR.
- **deploy** (`.github/workflows/deploy.yml`): runs only after ci passes on `master`.
  Updates the VM, redeploys Vercel, then checks `/api/health` reports the new commit.
  Skips itself until the setup below is done. Manual run: Actions → deploy → Run workflow.

## One-time setup

### 1. Protect `master` (GitHub → Settings → Branches → Add rule)
- Require a pull request before merging
- Require status checks: `python`, `web`
- Block force pushes

### 2. Secrets and variables (GitHub → Settings → Secrets and variables → Actions)

| Name | Kind | Value |
|---|---|---|
| `VM_HOST` | secret | `140.238.102.50` |
| `VM_USER` | secret | `ubuntu` |
| `VM_SSH_KEY` | secret | private key the VM accepts (an authorized `authorized_keys` entry for `ubuntu`) |
| `VERCEL_TOKEN` | secret | vercel.com/account/tokens → Create (scope: ShafBiz team) |
| `VM_APP_DIR` | variable | `/opt/eloquence` (git repo, runs as `eloquence.service`) |
| `VM_RESTART` | variable | `sudo systemctl restart eloquence` (`ubuntu` has passwordless sudo) |
| `SITE_URL` | variable | `https://eloquence-sales.vercel.app` |

The VM runs the API via gunicorn on `127.0.0.1:8000` under systemd unit `eloquence.service`.
`vm-run.yml` (Actions → vm-run) runs any one command on the VM and prints its output.

### 3. Vercel
Settings → Git → Production Branch = `master`.

### 4. Netlify (not used)
`netlify.toml` tells the linked Netlify site to skip every build, so it no longer fails PR checks.
To remove it completely: Netlify → fyp-sales → Site configuration → Build & deploy → Unlink repository
(or delete the site), then delete `netlify.toml`.

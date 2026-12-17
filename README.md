# server-demploiment (portfolio server workflows)

Two manual GitHub Actions workflows that deploy and check my self-hosted portfolio server over SSH. This repo holds only the workflows, not the site code.

## Workflows

| Workflow | File | What it does |
|---|---|---|
| Deploy portfolio | `.github/workflows/deploy-portfolio.yml` | Connects to the server over SSH and runs the deploy steps |
| Verify portfolio | `.github/workflows/verify-portfolio.yml` | Checks the live sites, the `kashefi-portfolio` container, the `edge-caddy` reverse proxy, and the TLS certificates |

Both workflows use `workflow_dispatch`. They run only when you start them from **Actions → Run workflow**. They never run on push.

## Required secrets

Set these in **Settings → Secrets and variables → Actions**:

| Secret | Used by | Purpose |
|---|---|---|
| `SSH_HOST` | both | Server address |
| `SSH_USER` | both | SSH user |
| `SSH_PASSWORD` | both | SSH password (the workflows use `sshpass`) |
| `REPO_TOKEN` | deploy | Token the deploy workflow passes to the server |

## What the verify workflow prints

- Status and ports of the `kashefi-portfolio` Docker container
- HTTP status and redirect for `kashefimajiddev.com`, `www.kashefimajiddev.com`, and `electrical-calculator.ir`
- The Caddy certificate folder for Let's Encrypt
- Recent Caddy log lines for the portfolio site
- DNS records as seen from the server

## Run it

1. Open the repo on GitHub and click **Actions**.
2. Pick **Deploy portfolio** or **Verify portfolio** in the left list.
3. Click **Run workflow**, keep branch `main`, and click **Run workflow**.
4. Open the run and read the job log.

## Notes

- Password login with `sshpass` is simple, but an SSH key in GitHub secrets is safer.
- The repo name has a typo ("demploiment"). You can rename the repo on GitHub. Old links will still work.

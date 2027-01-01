# kenny000666-apps Monorepo

This repository tracks the kenny000666-apps GitHub org's application workloads as root-level git submodules. Each module owns its own repo and ships its own README; this root repo records the pointers and org-wide conventions.

## Quick start
- Clone with submodules: `git clone --recurse-submodules git@github.com:kenny000666-apps/apps-monorepo.git`
- Initialize/update later: `git submodule update --init --recursive`
- Refresh remotes (optional): `git submodule sync --recursive`

## Modules (pinned to `main`)

| Module | Repo | Branch |
|--------|------|--------|
| sops-portal | `git@github.com:kenny000666-apps/sops-portal.git` | main |
| clawhub-resolver | `git@github.com:kenny000666-apps/clawhub-resolver.git` | main |
| reconcile-finance | `git@github.com:kenny000666-apps/reconcile-finance.git` | main |
| odds-scraper | `git@github.com:kenny000666-apps/odds-scraper.git` | main |
| fava-dashboards | `git@github.com:kenny000666-apps/fava-dashboards.git` | main |
| odds-portal | `git@github.com:kenny000666-apps/odds-portal.git` | main |
| MakersVault | `git@github.com:kenny000666-apps/MakersVault.git` | main |
| whatsapp-archive-reader | `git@github.com:kenny000666-apps/whatsapp-archive-reader.git` | main |
| whatsapp-archive-api | `git@github.com:kenny000666-apps/whatsapp-archive-api.git` | main |
| hydroponics_controller | `git@github.com:kenny000666-apps/hydroponics_controller.git` | main |
| ch-filing-portal | `git@github.com:kenny000666-apps/ch-filing-portal.git` | main |
| sainsburys-portal | `git@github.com:kenny000666-apps/sainsburys-portal.git` | main |
| odds-connector-matchbook | `git@github.com:kenny000666-apps/odds-connector-matchbook.git` | main |
| odds-connector-betfair | `git@github.com:kenny000666-apps/odds-connector-betfair.git` | main |
| chromesync-history-service | `git@github.com:kenny000666-apps/chromesync-history-service.git` | main |
| einhell-mower | `git@github.com:kenny000666-apps/einhell-mower.git` | main |
| agy-bridge | `git@github.com:kenny000666-apps/agy-bridge.git` | main |
| ai | `git@github.com:kenny000666-apps/ai.git` | main |

## Working with submodules
1. Make changes **inside the module repo** (e.g., `cd sops-portal`), commit, and push to that module on `main`.
2. Return here, stage the module path (`git add sops-portal`) and commit to update the pointer.
3. Never edit generated artifacts by hand.

## Deployment and PR policy
- Changes to shared modules must go through pull requests.
- Deployment process:
  1. Validate the change locally, push its topic branch, and open a PR targeting `main`.
  2. Send the PR to the PR agent for review and the normal approval/merge workflow. Use the `zeroclaw-connect` skill for the correct transport and endpoint. Do not self-approve, bypass branch protection, override failed checks, or merge directly.
  3. After the PR agent reports the merge, monitor for the merged revision and verify the affected workloads are healthy before calling the deployment complete.
- Do not auto-merge PRs by default unless explicitly enabled by repository policy.
- Do not perform direct long-lived mutations (`kubectl apply`, `kubectl patch`, `kubectl edit`).
- Local validation commands are allowed (render, lint, dry-run).

## Submodule workflow
- Make changes in the module repo first — in a dedicated worktree inside the module repo — then update submodule pointers in the parent repo.
- After the module PR merges, bump the pointer in the superproject and open a PR for the pointer bump so reconciliation proceeds normally: `git submodule update --remote -- <name>`, then commit the pointer and open a PR.

## Secrets and safety
- Never commit credentials, API keys, or private keys.
- Store sensitive values in Kubernetes Secrets or approved external secret systems.

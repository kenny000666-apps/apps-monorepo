Kenny000666-apps Monorepo — Apps & Services

This repository tracks the kenny000666-apps GitHub org's **apps and services we are responsible for building** as root-level git submodules. Each app repo owns its own source, builds its own artifacts (container images, binaries, static bundles), and publishes them from CI into that repo (e.g. GitHub Releases, GHCR images, or tagged artifacts consumed by Flux/kustomize image digests). The root repo records the submodule pointers and org-wide conventions.

## Quick start
- Clone with submodules: `git clone --recurse-submodules git@github.com:kenny000666-apps/apps-monorepo.git`
- Initialize/update later: `git submodule update --init --recursive`
- Refresh remotes (optional): `git submodule sync --recursive`

## Apps (pinned to `main`)

| App | Repo | Namespace |
|-----|------|-----------|
| sops-portal | `git@github.com:kenny000666-apps/sops-portal.git` | apps |
| clawhub-resolver | `git@github.com:kenny000666-apps/clawhub-resolver.git` | apps |
| reconcile-finance | `git@github.com:kenny000666-apps/reconcile-finance.git` | apps |
| odds-scraper | `git@github.com:kenny000666-apps/odds-scraper.git` | apps |
| fava-dashboards | `git@github.com:kenny000666-apps/fava-dashboards.git` | apps |
| odds-portal | `git@github.com:kenny000666-apps/odds-portal.git` | apps |
| MakersVault | `git@github.com:kenny000666-apps/MakersVault.git` | apps |
| whatsapp-archive-reader | `git@github.com:kenny000666-apps/whatsapp-archive-reader.git` | apps |
| whatsapp-archive-api | `git@github.com:kenny000666-apps/whatsapp-archive-api.git` | apps |
| hydroponics_controller | `git@github.com:kenny000666-apps/hydroponics_controller.git` | apps |
| ch-filing-portal | `git@github.com:kenny000666-apps/ch-filing-portal.git` | apps |
| sainsburys-portal | `git@github.com:kenny000666-apps/sainsburys-portal.git` | apps |
| odds-connector-matchbook | `git@github.com:kenny000666-apps/odds-connector-matchbook.git` | apps |
| odds-connector-betfair | `git@github.com:kenny000666-apps/odds-connector-betfair.git` | apps |
| chromesync-history-service | `git@github.com:kenny000666-apps/chromesync-history-service.git` | apps |
| einhell-mower | `git@github.com:kenny000666-apps/einhell-mower.git` | apps |
| agy-bridge | `git@github.com:kenny000666-apps/agy-bridge.git` | apps |
| ai | `git@github.com:kenny000666-apps/ai.git` | apps |

## Working with submodules
1. Make changes **inside the app repo**, commit, and push to that app on `main`.
2. Return here, stage the app path (`git add sops-portal`) and commit to update the pointer.
3. Never edit generated artifacts by hand.

## Deployment and PR policy
- Changes to apps and services must go through pull requests.
- Deployment process:
  1. Validate the change locally, push its topic branch, and open a PR targeting `main` in the app repo.
  2. Send the PR to the PR agent for review and the normal approval/merge workflow. Use the `zeroclaw-connect` skill. Do not self-approve, bypass branch protection, override failed checks, or merge directly.
  3. After the PR agent reports the merge, confirm the new artifact is built and the app's Flux/kustomize image pin advances, then verify the workload is healthy before calling the deployment complete.
- Do not auto-merge PRs by default unless explicitly enabled by repository policy.
- Do not perform direct long-lived mutations (`kubectl apply`, `kubectl patch`, `kubectl edit`) against app namespaces.
- Local validation commands are allowed (render, lint, dry-run, build).

## Submodule workflow
- Make changes in the app repo first — in a dedicated worktree inside the app repo — then update submodule pointers in the parent repo.
- After the app PR merges, bump the pointer in the superproject and open a PR for the pointer bump: `git submodule update --remote -- <name>`, then commit the pointer and open a PR.
- Pointer bumps can be automated via the `auto-bump-submodule-pointers` GitHub Actions workflow.

## Secrets and safety
- Never commit credentials, API keys, or private keys.
- Store sensitive values in Kubernetes Secrets or approved external secret systems.

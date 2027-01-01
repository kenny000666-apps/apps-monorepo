Kenny000666-apps Monorepo — Apps & Services

Scope
- This is the org-level policy file for the `kenny000666-apps` monorepo.
- The monorepo tracks **apps and services we are responsible for building** as git submodules. Each app repo owns its own source, builds its own artifacts (container images, binaries, static bundles), and publishes them from CI into that repo (e.g. GitHub Releases, GHCR images, or tagged artifacts consumed by Flux/kustomize image digests).
- Module-level `AGENTS.md` files can add local detail, but they must not conflict with this file.

App ownership
- Each app repo is responsible for building its own artifacts. The monorepo does not build or release on behalf of apps — it only records submodule pointers.
- When an app ships a new artifact, update its repo, then bump the submodule pointer here so the cluster (Flux/kustomize image pin) consumes the new version.

Deployment and PR policy
- Changes to apps and services must go through pull requests.
- Deployment process:
  1. Validate the change locally, push its topic branch, and open a PR targeting `main` in the **app repo**.
  2. Send the PR to the PR agent for review and the normal approval/merge workflow. Use the `zeroclaw-connect` skill for the correct transport and endpoint. Do not self-approve, bypass branch protection, override failed checks, or merge directly.
  3. After the PR agent reports the merge, confirm the new artifact is built and the app's Flux/kustomize image pin advances, then verify the workload is healthy before calling the deployment complete.
- Do not auto-merge PRs by default unless explicitly enabled by repository policy.
- Do not perform direct long-lived mutations (`kubectl apply`, `kubectl patch`, `kubectl edit`) against app namespaces.
- Local validation commands are allowed (render, lint, dry-run, build).

Worktree isolation (session isolation)
- This section is the **single source of truth** for worktree policy. Module `AGENTS.md` files must not inline their own copy — they should point here.
- **MANDATORY** for all change work: never edit, commit, or switch branches in a shared repository checkout that another agent session may be using. Shared checkouts under `Dev/` are read-only references and integration points; do all real work in a dedicated worktree.
- Before touching any branch, verify ownership and state: `git worktree list` and `git status`. If the shared checkout is not on the expected branch or has uncommitted changes, leave it for the owning session and create your own worktree.
- Create one worktree per task **inside the repo under a gitignored directory**: `git worktree add .worktrees/<task> -b <task-branch> origin/main`. One session = one branch = one worktree.
- **Canonical root:** `<repo>/.worktrees/<task>`. Banned roots: `~/worktrees/...`, `/zeroclaw-data/worktrees/...`, `/data/dev/*worktrees*`, `/tmp`, sibling directories, and the legacy singular `<repo>/.worktree/`. Never nest a worktree inside another worktree.
- Never create worktrees as siblings of the checkout (e.g. `../<repo>-<task>`). Every repo that hosts worktrees must ignore `.worktrees/` (and legacy `.worktree/` while it exists) in its `.gitignore`.
- **TTL (max 5 days, inactivity-gated):** worktrees are short-lived. A worktree with no activity for **more than 5 days** is reclaimed automatically. Activity is the newest of the last commit, HEAD reflog entry, and worktree directory mtime. Clean up immediately after merge/close and never leave a worktree dirty.
- Name branches so ownership is clear: `session/<task>` or `feat/...` / `fix/...`.
- Do all edits, local validation, and commits in the worktree. Rebase onto latest `main` before pushing: `git fetch origin main && git rebase origin/main`. Push early: `git push -u origin <task-branch>`.
- Merge via PR targeting `main`. Never push or merge directly to `main`.
- Read-only inspection of a shared checkout is fine; never `git checkout`, `git stash`, `git reset`, or `git commit` there.
- Submodules: superproject worktrees do NOT isolate submodule work. For changes inside an app, create the worktree inside that app's own repository.
- Cleanup after merge: `git worktree remove .worktrees/<task>` (`--force` if needed) and `git worktree prune`. Never remove a worktree while another session is active on it. Run `git worktree prune` periodically to drop orphaned entries.

- Git sync before work: Before starting any task boundary, always update your local branch from the remote: `git pull --rebase` (preferred) or `git pull`.

GitOps posture
- The monorepo itself tracks submodule pointers, not cluster manifests. Flux/GitOps reconciliation applies inside each app repo (see that app's `AGENTS.md` and Flux `Kustomization` / kustomize image pin).
- After an app PR merges and its pointer is bumped here, confirm the submodule pointer in this repo advances to the merged revision; a merged app PR alone does not update this monorepo until the pointer PR merges.

Secrets and safety
- Never commit credentials, API keys, or private keys.
- Store sensitive values in Kubernetes Secrets or approved external secret systems.

Storage permissions standard (UID/GID 1000)
- **Every workload that mounts `/mnt/data` (hostPath or PV backed by it) MUST set a pod-level `securityContext` with `runAsUser: 1000`, `runAsGroup: 1000`, and `fsGroup: 1000`** unless the upstream image requires a specific UID.
- **Forbidden GIDs:** never use `fsGroup`, `runAsGroup`, or `supplementalGroups` values below 1000 — in particular `65534` (nobody) and `10000`.
- **Enforcement:** enforced automatically by the `storage-gid-check` GitHub Actions workflow on every PR in this repo and in every module repo.

No recursive chowns (NFS/GlusterFS)
- **No recursive chowns. Ever.** Never run `chown -R`/`chmod -R` in init containers, entrypoints, Jobs, or manually on NFS/GlusterFS volumes.
- Use `securityContext.fsGroup: 1000` with `fsGroupChangePolicy: OnRootMismatch` (NOT `Always`) for NFS-backed and large/existing volumes.

Submodule workflow
- Make changes in the app repo first — in a dedicated worktree inside the app repo — then update submodule pointers in the parent repo.
- After the app PR merges, bump the pointer in the superproject and open a PR for the pointer bump: `git -C <monorepo> submodule update --remote -- <name>`, then commit the pointer and open a PR.
- Pointer bumps can also be automated via the `auto-bump-submodule-pointers` GitHub Actions workflow (`.github/workflows/auto-bump-submodule-pointers.yml`), which runs hourly and on `repository_dispatch` (`submodule-merged`) to advance submodule pointers to latest `main`.

Status
- Root policy for change workflow (PR policy, worktree/session isolation, GitOps posture) formalized; module-level `AGENTS.md` files may add local detail but must not conflict with this file.

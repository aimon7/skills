---
name: merge-pr
description: Merge a PR, verify it is live in production, then remove its local worktree and branch and archive the current workspace or thread. Use when the user requests this full workflow.
---

# merge-PR

Run all three steps when the user invokes this skill or requests the full workflow. A request to merge alone authorizes only step 1.

## 1. Merge the intended PR

Resolve the supplied PR URL or number, or find the unique PR for the current repository and head branch. Ask if the target is ambiguous. Record the PR URL, base, head repository, head branch and SHA, current worktree path, and current workspace or thread ID when available.

Use the repository's merge policy and required checks. Pin the merge to the recorded head SHA, respect the merge queue, and leave branch cleanup for step 3. If the head changes, stop and identify the new revision. For an already merged PR, resume from its merge record.

Wait until the host confirms the PR is merged and gives the resulting commit on the base branch. Use that commit for deployment tracking, including after a squash or rebase.

## 2. Verify production

Identify the affected production targets from the project's release configuration. Follow the deployment for the merged commit through any promotion and rollout stages. Keep watching while work is queued or running. If a newer deployment supersedes it, follow the replacement.

Verify both conditions for every affected target.

- The rollout completed successfully and the release is serving production traffic.
- The active release maps to the merge commit or a verified descendant that still includes the change. Use deployment metadata, artifact provenance, or a live version endpoint. A green build, preview, or healthy URL alone is insufficient.

If merging or deployment fails, needs intervention, or cannot be verified, stop before cleanup. Report the blocker and relevant links. Resume from the last confirmed state on retry.

## 3. Clean up and archive

Use `git worktree list --porcelain` to identify this task's linked worktree and the separate checkout of origin's default branch (`main` or `master`). Verify the task branch still points to the original PR head SHA. Preserve the primary checkout, shared branches, and remote branches. Treat already removed items as complete.

### Preserve local configuration and pull

Inventory untracked and ignored files, including nested paths. Transfer local configuration such as `paseo.json`, every `.env` and `.env.*` file, and `.codex/config.toml`. Leave generated caches and build outputs behind. Stop for tracked edits, other unsaved work, or another session using the task checkout.

1. Copy each file to the same relative path in the default checkout. Reuse identical files. If a destination differs or is tracked, leave it untouched and save the incoming file in a private, unique backup directory under `git rev-parse --git-common-dir`. Report backup paths. Keep file contents out of logs, staging, and commits.
2. From the default checkout, fetch `origin` and check for incoming paths that would overwrite local files, including ignored ones. If safe, run `git pull --ff-only origin <main-or-master>`. On conflict or failure, stop with the source files and worktree intact.
3. After the pull, verify every saved copy matches its source byte for byte. Only then remove the verified source files from the task worktree. Recheck its path, branch, head SHA, and clean status before removal.

### Remove the worktree and archive

If the host archives and removes both items in one action, use it once as the final step. Otherwise, run these steps from the default checkout.

1. Remove the clean linked worktree with `git worktree remove` and verify its absence with `git worktree list`.
2. Confirm the branch tip still matches the original head SHA and run `git branch -d -- <branch>`. If Git refuses solely because a squash or rebase changed ancestry, verify no worktree uses the branch and delete it conditionally with `git update-ref -d refs/heads/<branch> <original-head-sha>`. Verify the local ref is gone.

If cleanup is unsafe or incomplete, keep the workspace open and report what remains. Otherwise, report the PR link, merge SHA, production evidence, and cleanup status before the host's archive action can end the session. Archive only this workspace or thread. If archiving is unavailable or fails, say so.

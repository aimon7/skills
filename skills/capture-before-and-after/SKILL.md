---
name: capture-before-and-after
description: Capture paired before/after screenshots and GIFs via a cheap subagent and commit them to an orphan branch for a PR description.
disable-model-invocation: true
---

# Capture Before and After

Delegate visual before/after capture to a subagent so the resulting assets are ready to embed in a PR description later.

## Skills used

| Skill | Source |
| --- | --- |
| `/browser-testing-with-devtools` | https://github.com/addyosmani/agent-skills/tree/main/skills/browser-testing-with-devtools |

## 1. Spawn a cheap subagent

Launch a subagent on the cheapest fast model available in the current harness (for example, `composer-2.5` in Cursor or the lowest-cost fast model in Copilot).

Pass a self-contained brief containing:
- The before and after states to compare (git refs, branches, or URLs) and how to run or reach each.
- The target routes, viewport sizes, and user flows to capture.
- Steps 2–4 below.

## 2. Capture paired before/after media

Inside the subagent, load and follow [`/browser-testing-with-devtools`](https://github.com/addyosmani/agent-skills/tree/main/skills/browser-testing-with-devtools).

- Capture the before state (for example, base branch in a clean worktree) and the after state (current branch/working tree), keeping uncommitted work intact.
- For every target view and flow, record paired captures using the identical URL, viewport, and interaction sequence:
  - Still screenshots saved as `before-<slug>.png` and `after-<slug>.png`.
  - Video recordings of the flow converted to compact `.gif` files saved as `before-<slug>.gif` and `after-<slug>.gif` (using `ffmpeg` with palette generation to keep sizes PR-friendly).
- Stage all captures in a temporary directory outside the working tree until every before/after pair is visually verified.

## 3. Commit assets to an orphan branch

Create a dedicated orphan branch (empty git history with no parent commits, for example `pr-assets/<change-slug>`) in a temporary worktree so the active working branch stays untouched.

- Copy only the final `.png` screenshots and `.gif` animations into the orphan branch root and commit them.
- Remove temporary capture directories and temporary worktrees.

## 4. Handoff for PR description

Complete once every target view and flow has verified paired `before-` and `after-` `.png` and `.gif` files committed on the orphan branch, temporary artifacts are cleaned up, and the active branch is unchanged.

Return:
- Orphan branch name and commit SHA
- Paired `before` and `after` filenames ready to embed in the PR description
- Route and viewport used for each pair

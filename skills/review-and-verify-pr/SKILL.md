---
name: review-and-verify-pr
description: Orchestrate parallel browser verification and code review for a PR in the current repository, reporting in chat only. Use when asked to verify a PR in the browser alongside a code review.
argument-hint: <pr-number>
---

# Review and Verify PR

Act as a parallel orchestrator for a pull request in the current repository. Dispatch both subagents concurrently, wait for both to finish, and report all findings in chat only.

## Skills used

| Skill / agent | Source |
| --- | --- |
| `/browser-testing-with-devtools` | https://github.com/addyosmani/agent-skills/tree/main/skills/browser-testing-with-devtools |
| `/modern-web-guidance` | https://github.com/GoogleChrome/modern-web-guidance/tree/main/skills/modern-web-guidance ([docs](https://developer.chrome.com/docs/modern-web-guidance)) |
| `/unslop` | https://github.com/cursor/plugins/tree/main/pstack/skills/unslop |
| `/code-reviewer` | https://github.com/addyosmani/agent-skills/blob/main/agents/code-reviewer.md |
| `/code-review-and-quality` | https://github.com/addyosmani/agent-skills/tree/main/skills/code-review-and-quality |
| `/code-simplification` | https://github.com/addyosmani/agent-skills/tree/main/skills/code-simplification |

## 1. Resolve PR context

Parse the PR number (stripping any leading `#`) and any user-specified model overrides from `$ARGUMENTS` or the user's message (for example, `/review-and-verify-pr 123`). If no PR number is given, ask the user for it before dispatching.

Resolve the PR against the current repository using `gh pr view <pr-number>` and `gh pr diff <pr-number> --name-only`.

Done when you have the PR number, title, head/base refs, changed files, and any model overrides.

## 2. Dispatch subagents in parallel

Launch both subagents in a single turn so they run concurrently. Apply any model override the user supplied; otherwise use the defaults below. Give each subagent a self-contained brief containing the PR number, repository path, head/base refs, changed files, and the chat-only guardrail (leave the PR untouched on GitHub).

### Subagent A: Browser verification

- Model: `composer-2.5`. If unavailable in the current harness, pick the cheapest fast model available.
- Skills: Load and follow [`/browser-testing-with-devtools`](https://github.com/addyosmani/agent-skills/tree/main/skills/browser-testing-with-devtools) and [`/modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance/tree/main/skills/modern-web-guidance).
- Task: Verify the PR's changes in a real browser against the PR branch and return concrete runtime evidence (or explicitly state if the PR has no browser-verifiable surface).
- Reporting: Run findings through [`/unslop`](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) before returning them.

### Subagent B: Code review

- Agent: `code-reviewer` ([`/code-reviewer`](https://github.com/addyosmani/agent-skills/blob/main/agents/code-reviewer.md)).
- Model: `gemini-4-neon-high` (or `gemini-4-neon` with `high` reasoning effort if the harness splits model and effort).
- Skills: Load and follow [`/code-review-and-quality`](https://github.com/addyosmani/agent-skills/tree/main/skills/code-review-and-quality) and [`/code-simplification`](https://github.com/addyosmani/agent-skills/tree/main/skills/code-simplification).
- Task: Review the PR diff for bugs, quality issues, and simplification opportunities.

Done when both subagents complete and return their reports.

## 3. Report findings in chat

Present both reports directly in this conversation under separate headings (Browser Verification and Code Review), noting the model that ran each subagent.

Chat-only guardrail: Keep all output inside this chat. Leave the GitHub PR untouched; never post comments, reviews, labels, or status updates to the PR.

Done when both reports are presented in chat with their executed models and zero writes were made to GitHub.

# Agent skills

A collection of [agent skills](https://agentskills.io/) by [@aimon7](https://github.com/aimon7).

## Available skills

| Skill | What it does |
| --- | --- |
| [`review-and-verify-pr`](skills/review-and-verify-pr/SKILL.md) | Runs browser verification and code review in parallel and reports findings only in chat. |
| [`merge-PR`](skills/merge-pr/SKILL.md) | Merges a PR, verifies the change is live in production, then removes the local worktree and branch and archives the current workspace or thread. |
| [`orchestrate`](skills/orchestrate/SKILL.md) | Applies the model configuration you provide to each subagent. |
| [`capture-before-and-after`](skills/capture-before-and-after/SKILL.md) | Captures paired screenshots and GIFs and commits them to an orphan branch for a PR description. |

## Installation

Run this from your project directory and follow the prompts.

```sh
npx skills add aimon7/skills
```

To see available skills without installing them, run `npx skills add aimon7/skills --list`.

## Adding a skill

Create `skills/<name>/SKILL.md` with a YAML header containing `name` and `description`, followed by the instructions for the agent. Use the same name for the folder and the skill.

See the [Skills CLI guide](https://github.com/vercel-labs/skills/blob/main/docs/creating-skills.md) for the file format and discovery rules.

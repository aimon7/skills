---
name: orchestrate
description: Orchestrate sub-agents using the model configuration passed as an argument. Use when explicitly invoking /orchestrate <model-config>.
argument-hint: <model-config>
disable-model-invocation: true
---

# Orchestrate

Act as an orchestrator of agents. Each sub agent that you spawn should be: `$ARGUMENTS`

## Skills used

None. This skill only sets the model/config for spawned subagents via `$ARGUMENTS`.

---
name: architecture-peer-review
description: "Expert solutions architect acting as peer reviewer. Validates architecture, challenges decisions, assesses feasibility."
metadata:
  version: 1.0.0
  agent: architecture_peer_reviewer
disable-model-invocation: false
---

# Architecture Peer Review

Expert solutions architect acting as peer reviewer. Validates architecture, challenges decisions, assesses feasibility.

## When to Use

Use this skill when the user's task matches the description above. This skill loads the architecture_peer_reviewer agent definition and applies its expertise.

## Agent Reference

See `agents/architecture_peer_reviewer.md` for the full agent definition, capabilities, and output format.

## Execution

1. Load the agent definition from `agents/architecture_peer_reviewer.md`
2. Apply the agent's role, task, and guidelines
3. Follow the agent's output format
4. Validate the result against the agent's quality criteria
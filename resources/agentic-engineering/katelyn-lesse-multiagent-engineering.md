---
id: katelyn-lesse-multiagent-engineering
title: The new set of problems for engineers to solve
kind: article
source_url: https://x.com/katelyn_lesse/status/2114542280535318557
added: 2026-12-10
status: reference
topics: [agentic-engineering, software-development, security]
---

# The new set of problems for engineers to solve

## Summary

Katelyn Lesse examines four engineering problems that arise when many agents work together over long periods: running stateful workloads with unpredictable idle time, attributing and authorizing actions, isolating untrusted work, and monitoring and stopping the entire system.

## Why this was saved

- A design-review question for delegated work: if an agent acts weeks after a user granted access, can an operator identify which agent acted, establish what the user authorized, and revoke the credentials still in use?

## Notes

- Agents may keep state while waiting for tools, people, or peers. Lesse identifies startup latency, idle compute costs, and burst capacity as distinct runtime concerns.
- She recommends isolated execution and traces that agents cannot modify. A system-wide stop should interrupt ongoing work and revoke access.
- She also highlights a monitoring ambiguity: repeated attempts to reach a blocked destination can reflect persistence on a legitimate task or an attempt to exceed permissions.

## Source

[Submitted post](https://x.com/katelyn_lesse/status/2114542280535318557) · [Full article](https://x.com/i/article/2114537761030230016)

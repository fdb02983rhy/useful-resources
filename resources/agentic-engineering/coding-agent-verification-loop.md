---
id: coding-agent-verification-loop
title: It's time to fix your agent's verification loop
kind: article
source_url: https://x.com/bholmesdev/status/2138010573598032078
added: 2027-01-01
status: reference
topics: [agentic-engineering, software-testing, formal-verification]
---

# It's time to fix your agent's verification loop

## Summary

Ben Holmes describes how his team identified verification as a bottleneck in reviewing agent-generated code. He recommends trimming low-value tests, speeding up static checks and choosing additional checks based on the failures the current suite misses.

## Why this was saved

- The guide matches testing techniques to concrete problems. A QA agent can navigate a user flow, property-based tests can explore unusual inputs, and a TLA+ model can reveal a race condition by exploring different orders of operations.

## Notes

- Holmes suggests starting with a review of existing unit tests and linting tools. He also covers fast-check for property testing and the practical difficulty of writing and reviewing formal proofs.

## Source

[Original post](https://x.com/bholmesdev/status/2138010573598032078) · [Full article](https://x.com/i/article/2138005409021763584)

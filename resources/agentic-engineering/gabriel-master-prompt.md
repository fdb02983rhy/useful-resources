---
id: gabriel-master-prompt
title: The master prompt (fix any vibecoded project)
kind: article
source_url: https://x.com/gabriel1/status/2130749150522114306
added: 2026-12-12
status: reference
topics: [agentic-engineering, software-development]
---

# The master prompt (fix any vibecoded project)

## Summary

@gabriel1 shares a reusable prompt for revisiting a project after many rounds of AI-assisted changes. It asks the agent to reconstruct the user's goals from project conversations, compare alternative designs, identify accumulated complexity, and demonstrate that the simpler version still works.

## Why this was saved

- A practical question for a rewrite review: which existing behaviors should tests capture before removing a branch, dependency, or abstraction?

## Notes

- The author suggests comparing several substantially different designs and proving one small end-to-end slice before expanding it.
- For rewrites, the prompt recommends testing expected behavior first and separating later bug fixes so reviewers can tell what changed.
- The post presents a tenfold reduction in complexity as an expectation. It provides no measured result for that figure.

## Source

[Original post](https://x.com/gabriel1/status/2130749150522114306) · [Full prompt](https://x.com/i/article/2130486839446556672)

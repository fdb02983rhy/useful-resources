---
id: poteto-agent-instruction-audit
title: Auditing repository instructions for coding agents
kind: web
source_url: https://x.com/poteto/status/2128595523787431957
added: 2026-12-04
status: reference
topics: [agentic-engineering, software-development, testing]
---

# Auditing repository instructions for coding agents

## Summary

@poteto shares a prompt for reviewing the instructions a repository gives coding agents. It asks the agent to identify prose that duplicates code, encode enforceable rules in types or automated checks, and measure how much the remaining guidance helps on real tasks.

## Why this was saved

- A repeatable experiment for deciding which parts of a growing AGENTS.md or skill library justify their use of the model's context window.

## Notes

- The proposed experiment compares three versions of the same repository: full instructions, domain guidance, and minimal root instructions. The author suggests three independent runs per version on one or two tasks.
- Set the scoring rubric and removal threshold in advance. Record which instruction files the agent actually reads, then have a separate evaluator grade anonymized changes and built artifacts alongside automated checks.
- The post supplies an evaluation design. It does not report measured results.

## Source

[Original post by @poteto](https://x.com/poteto/status/2128595523787431957)

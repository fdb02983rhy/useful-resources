---
id: unhobbling-agent-harnesses
title: Unhobbling agent harnesses
kind: article
source_url: https://claude.dev/blog/unhobbling-agent-harnesses/
added: 2026-12-09
status: reference
topics: [agentic-engineering, software-development, testing]
---

# Unhobbling agent harnesses

## Summary

Lance Martin examines how rules added to compensate for earlier Claude models can persist after an upgrade. He recommends testing whether each instruction, tool, or review step still improves results, giving the agent accurate time and token budgets, and checking finished work against explicit criteria.

## Why this was saved

- A guide for deciding which checks to keep after a model upgrade. Compare task scores and cost on the same workload before and after simplifying the harness.

## Notes

- In a 44-ticket support-desk benchmark, the author reports that having a reviewer inspect every tool call raised average cost per ticket by about 89% without improving accuracy.
- The article introduces prompt and harness audits. Their reported savings come from experiments with deliberately planted problems, so the author recommends measuring changes on the reader's own tasks.

## Source

[Original article by Lance Martin, published December 8, 2026](https://claude.dev/blog/unhobbling-agent-harnesses/)

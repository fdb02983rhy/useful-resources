---
id: evals-how-to-know-whether-an-ai-system-works
title: "Evals: how to know whether an AI system actually works"
kind: article
source_url: https://x.com/sermakarevich/status/2106453816757354947
added: 2026-12-31
status: reference
topics: [model-evaluation, artificial-intelligence, software-development]
---

# Evals: how to know whether an AI system actually works

## Summary

Sergii Makarevych walks through evaluating an LLM application, starting with a single support ticket. He explains how to select representative inputs, identify recurring failures, choose graders and interpret results for systems with multiple components.

## Why this was saved

- The guide helps teams decide what to test before shipping. A public benchmark can help compare models, while examples from the product reveal whether the full application handles the cases customers encounter.

## Notes

- Makarevych recommends reviewing 100 outputs before writing graders. Use the observed failures to decide which checks to automate.
- For criteria that require judgment, he suggests asking a model focused yes-or-no questions, requiring evidence and checking its decisions against human labels.

## Source

[Original post](https://x.com/sermakarevich/status/2106453816757354947) · [Full article](https://x.com/i/article/2106452411397165056)

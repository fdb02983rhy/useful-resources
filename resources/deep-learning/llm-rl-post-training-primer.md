---
id: llm-rl-post-training-primer
title: A Primer on RL-Post-Training for LLMs !
kind: article
source_url: https://x.com/gauravisnotme/status/2135783379501240609
added: 2026-12-29
status: reference
topics: [deep-learning, reinforcement-learning, large-language-models]
---

# A Primer on RL-Post-Training for LLMs !

## Summary

Gaurav traces how language models learn from feedback after pretraining. The article compares reinforcement learning from human feedback (RLHF) with direct preference optimization (DPO), then covers verifiable rewards, group relative policy optimization (GRPO) and training agents on multi-step tasks.

## Why this was saved

- A useful way to compare the methods is to ask where the feedback comes from. A human might rank two answers, while a test suite can score several code samples for the same problem.

## Notes

- The final case study describes how Kimi K3 combines specialist models through multi-teacher distillation. Gaurav explains how the student generates its own responses and receives feedback from a teacher selected for the task and reasoning effort.

## Source

[Original post](https://x.com/gauravisnotme/status/2135783379501240609) · [Full article](https://x.com/i/article/2135629148018429952)

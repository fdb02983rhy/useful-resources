---
id: google-cloud-production-agent-loops
title: How Google engineers build production AI agent loops
kind: article
source_url: https://x.com/googlecloudtech/status/2129999268446400616
added: 2026-12-08
status: reference
topics: [agentic-engineering, software-development, testing]
---

# How Google engineers build production AI agent loops

## Summary

Google Cloud describes four layers around a coding agent's tool-use loop. Learn supplies relevant context and remembers progress. Guard runs the code against deterministic checks. Review brings in an independent critic and visual inspection. Score evaluates the harness across tasks as its instructions, tools, or model change.

## Why this was saved

- A guide for diagnosing agent failures: an off-screen button can survive a DOM test but show up in a screenshot, while a session trace can reveal whether the agent ran the test at all.

## Notes

- The authors recommend short repository maps, plans stored on disk, and loading specialist instructions when the task calls for them.
- For harness changes, they pair end-to-end task benchmarks with checks on observable behavior in tool-call traces.

## Source

[Submitted Google Cloud Tech post](https://x.com/googlecloudtech/status/2129999268446400616) · [Full X article](https://x.com/i/article/2129997522328342528)

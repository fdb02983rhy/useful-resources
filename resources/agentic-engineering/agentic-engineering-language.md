---
id: agentic-engineering-language
title: Agentic Engineering Language (AEL)
kind: repository
source_url: https://github.com/0xff-ai/ael
added: 2026-12-22
status: reference
topics: [agentic-engineering, software-architecture, developer-tools]
---

# Agentic Engineering Language (AEL)

## Summary

AEL lets teams record a repository's intent, architecture, expected behavior, and design rationale in typed KCL files under `.ael/`. It links those specifications to source files, symbols, labeled sections, and tests so coding agents can look up the rules for a change and check for drift.

## Why this was saved

- A way to keep a design decision close to the code it governs. For example, a team can document why two components must stay independent and check whether an edit introduces a forbidden dependency.

## Notes

- The README describes `ael contract <file>` for retrieving applicable decisions before an edit and `ael check` for detecting structural changes without calling a language model.
- The Workbench displays the system map alongside the specification. The project provides examples for SQLite, Redis, Tokio, and Preact.

## Source

[Repository](https://github.com/0xff-ai/ael) · [Inspected README](https://github.com/0xff-ai/ael/blob/4601933ebd962638d8a6786d136166516876c675/README.md) · [SQLite example](https://ael.sh/w/sqlite)

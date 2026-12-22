---
id: tla-ts
title: TLA-ts
kind: repository
source_url: https://github.com/aidenybai/tla-ts
added: 2026-12-22
status: reference
topics: [developer-tools, formal-verification, typescript]
---

# TLA-ts

## Summary

TLA-ts translates TypeScript and JavaScript into TLA+ and checks whether a sequence of operations can violate a stated property.

## Why this was saved

- The README pairs a short TypeScript program with its generated TLA+ model, making it easy to see how a function becomes a state transition.

## Notes

- Run `npx tla counter.ts` on the README example. Starting from zero, three increments violate the invariant `count < 3`.

## Source

[Repository](https://github.com/aidenybai/tla-ts) · [Inspected README](https://github.com/aidenybai/tla-ts/blob/c299615e61c85629264bd0cc36378c44f9bc1824/README.md)

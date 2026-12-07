---
id: liquid-glass-ui
title: Liquid Glass UI
kind: repository
source_url: https://github.com/bilalgursen/liquid-glass
added: 2026-12-07
status: reference
topics: [frontend-development, design, react]
---

# Liquid Glass UI

## Summary

A collection of React components that render glass effects with WebGL2. Each component pairs a visual effect with an interaction: a lens moves between tabs, a thumb slides to confirm an action, and an async button merges its arrow into the button body while work runs.

## Why this was saved

- A concrete example of how to pair custom rendering with the interaction behaviors provided by [Vercel UI SDK](vercel-ui-sdk.md).

## Notes

- The README lists React 19, Tailwind CSS v4, and an `@/` import alias as prerequisites. Components can be copied into a project or added through the shadcn registry.
- Several controls, including tabs, menus, and the button toolbar, use the UI SDK core and React packages. The toolbar is documented as one tab stop with arrow-key navigation.

## Source

[Repository](https://github.com/bilalgursen/liquid-glass) · [Inspected README](https://github.com/bilalgursen/liquid-glass/blob/6dedc5d0e7f54b04740bf250d82dab23f9f0a72e/README.md) · [Component demos](https://liquidglass.onemorethink.dev)

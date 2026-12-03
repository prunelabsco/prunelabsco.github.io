---
title: "Anatomy: Explanations You Can Click"
summary: "A Claude skill that explains a technical idea by building a working object. It's slow on purpose, and it isn't a chart library."
published: 2026-12-10
category: Repos
---

- Repo: [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy)

About 29.8K stars on GitHub (as of Nov 30, 2026), MIT licensed. I haven't tested it. This comes from the README.

## How it works

You ask for a figure that explains a technical idea. Claude invents a physical object whose working is the idea. In the README's example, a cache key becomes a pin-tumbler lock that only turns when every pin matches. It builds the figure from many small parts, makes it respond to your pointer and keyboard, and zooms in on the joints to check its own work.

## Install

```bash
npx skills add wheresryan22/anatomy -g
```

Then, in Claude Code:

```text
/anatomy explain how a token bucket rate limiter works, interactive
```

## Limits

- It isn't a chart library.
- It draws machines, instruments, tools and furniture. An idea with no mechanism comes out weaker.
- It's slow on purpose. One figure takes a long session.

## My take

For a docs page or a landing page, a machine you can poke beats another boxes-and-arrows diagram.

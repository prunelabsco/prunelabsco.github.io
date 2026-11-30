---
title: "Beads: A Task Graph for Your Coding Agent"
summary: "Beads turns your agent's to-do list into linked issues, so it only picks up tasks with nothing blocking them. Check what bd init changes first."
published: 2026-12-19
category: Repos
---

- Repo: [gastownhall/beads](https://github.com/gastownhall/beads)

About 29K stars on GitHub (as of Nov 30, 2026), MIT licensed. I haven't tested it. This comes from the README.

## How it works

- Every task is a small issue with a short ID (like `bd-a1b2`) and the tasks it depends on.
- `bd ready` lists tasks with no open blockers. The agent claims one, closes it, and the next one unlocks.
- `bd remember` stores a fact, and `bd prime` gives it back later.
- Old closed tasks get summarized to save context.

## Before you run it

By default, `bd init` creates or edits your `AGENTS.md` and installs integrations for Claude Code, Codex and Cursor. To leave your repo untouched, use stealth mode:

```bash
bd init --stealth
```

## My take

For one task at a time, a markdown file is fine. Once tasks depend on each other, use a graph.

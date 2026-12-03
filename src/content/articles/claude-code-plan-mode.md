---
title: "Claude Code Plan Mode: Review Before Edits"
summary: "In plan mode, Claude reads and plans but doesn't edit your source until you approve."
published: 2026-12-12
category: Claude Code
---

- Docs: [Claude Code permission modes](https://code.claude.com/docs/en/permission-modes)

This comes from the docs, read on Nov 30, 2026. I didn't run a test for it.

## Turn it on

Press `Shift+Tab` until the mode says plan. For a single prompt, start it with `/plan`. You can also start a session with it:

```bash
claude --permission-mode plan
```

## What Claude can do

It reads files, runs shell commands to explore, and writes a plan. It doesn't edit your source until you approve. The docs list one exception: terminal sessions where bypass permissions is available.

## When the plan is ready

You can let Claude run, approve each edit yourself, or keep planning. `Ctrl+G` opens the plan in your text editor so you can change it first.

## Make it the default

In your project's `.claude/settings.json`:

```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

## My take

A rule in `CLAUDE.md` asks nicely. Plan mode blocks the edit.

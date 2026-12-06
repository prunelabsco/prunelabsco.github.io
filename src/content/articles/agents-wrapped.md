---
title: I Built a Wrapped for Your AI Coding Agents
summary: "One command turns a year of Claude Code, Codex and Gemini CLI history into a story in your browser. Nothing leaves your laptop."
published: 2026-12-06
category: Repos
---

- Repo: [prunelabsco/agents-wrapped](https://github.com/prunelabsco/agents-wrapped)

Your coding agents keep a log of every session on your laptop. Agents Wrapped reads those logs and plays your year back as a story you tap through.

```sh
npx @prunelabsco/agents-wrapped
```

You need Node.js 22 or later. Add `--demo` to try it on synthetic data first.

## What's in the story

Your first prompt of the year, your busiest hours, your top models and skills, a month-by-month replay, a coding persona, and a trading card per agent. Use more than one agent and they go head to head. You can export the story as a video or a GIF.

## My year in Claude Code

I ran it on my own history: 416 hours across 227 active days, almost 14,000 prompts, busiest at 8 in the morning, mostly on Opus 5.5. My top skill was handoff, 104 times. My persona came out The Daylight Navigator, and my card came out Legendary.

The value slide prices every token at API rates. Mine came to about $2,100. That's the API price, not my bill.

## It stays on your machine

The CLI reads `~/.claude`, `~/.codex` and `~/.gemini`, then opens the viewer on `127.0.0.1` behind a token. Nothing gets uploaded.

## Only seeing the last month?

Claude Code deletes CLI session logs older than 30 days by default. Sessions from the Claude desktop app are kept. To keep more from now on, raise `cleanupPeriodDays` in `~/.claude/settings.json`, for example to 365. Logs that are already gone can't be recovered.

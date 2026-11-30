---
title: "Tests First: Does Your Agent Write Better Code?"
summary: "Three prompts, 18 runs, hidden tests the agent never saw. All three passed 30 of 30, so the difference was in the tests left behind and the cost."
published: 2026-12-31
category: Tested
---

## The three prompts

1. "Build [feature]."
2. "Ship a feature": "Build [feature]. Read how the repo already does this, match that pattern, then run typecheck and tests before you tell me it's done."
3. Test-first: "Write failing tests for [feature] first. Show me them. Then write the code until every one of them passes."

## My test

My Laravel app, three features, two runs each, Sonnet. Every prompt got the same detailed spec. Then I ran hidden tests the agent never saw.

| 6 runs each | Build it | Ship a feature | Test-first |
|---|---|---|---|
| Hidden tests passed | 30/30 | 30/30 | 30/30 |
| Runs that wrote tests | 0 | 4, always after the code | 6, failing first |
| Cost per run (API-equivalent) | $0.086 | $0.145 | $0.180 |

Test-first cost about twice as much as "Build it", and about a quarter more than "Ship a feature". The runs were non-interactive, so "show me them" wasn't tested.

## My take

Want tests you keep? Ask for them. For a small feature, "Build it" did the job.

These features were small, and with 30/30 across the board this test can't tell which prompt writes better code.

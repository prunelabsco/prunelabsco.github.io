---
title: Does the Claude Code Cache Die After 5 Minutes?
summary: "Ten sessions with timed breaks on my subscription. The cache was still warm at 55 minutes and mostly gone at 65."
published: 2026-12-25
category: Tested
---

- Docs: [Prompt caching in Claude Code](https://code.claude.com/docs/en/prompt-caching)

## My test

Ten sessions on my Laravel app. Each one read my service files, waited, then got one more question.

| Break | Cache |
|---|---|
| 4 minutes | warm |
| 6 minutes | warm |
| 55 minutes | warm |
| 65 minutes | mostly gone |

On my subscription, Claude Code wrote the cache with a one-hour lifetime. At 65 minutes the same follow-up question cost about 11 times more: $0.123 to $0.133, against $0.011 to $0.012 when warm. Those are API-equivalent dollars, not a subscription bill. I didn't measure where between 55 and 65 minutes it drops.

## I also tried a keeper

It pinged every 4 minutes for 65 minutes, 16 pings. The total came to $0.109 to $0.110, which saved about two cents compared with rebuilding the cache. For breaks under an hour, it saves nothing.

## Not on a subscription?

I only tested a subscription. The docs (checked Nov 30, 2026) say the one-hour lifetime applies to the main conversation on a subscription within your plan's quota. API keys, cloud providers and usage credits get 5 minutes. So if you run out of quota and continue on usage credits, your cache drops to 5 minutes too. I didn't test any of those.

## My take

Take your break. After an hour, expect one pricier turn.

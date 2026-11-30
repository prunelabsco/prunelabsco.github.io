---
title: I Ran RTK 18 Times. Did My Token Bill Drop?
summary: "RTK trims command output before your agent reads it. On my Laravel app, its own counter reported 2,361 tokens saved while Claude read about 1.49 million."
published: 2026-12-21
category: Tested
---

- Repo: [rtk-ai/rtk](https://github.com/rtk-ai/rtk)

RTK trims command output before your agent reads it. Its claim is 60-90% fewer tokens on common dev commands. About 88K stars on GitHub (as of Nov 30, 2026), licensed Apache-2.0 and BUSL-1.1.

## My test

My Laravel app, three tasks, with and without RTK, three runs each. Eighteen runs, Sonnet, RTK v1.2.1.

| 9 runs each | Without RTK | With RTK |
|---|---|---|
| Cost (API-equivalent) | $0.705 | $0.729 |
| Input tokens | 1,411,771 | 1,491,816 |

Every answer got full marks from two blind AI graders, both ways. The cost direction flipped between run pairs, so I couldn't prove any difference in the bill.

## What RTK's counter said

`rtk gain` over the nine RTK runs: 39 commands, 22,284 tokens touched, 2,361 saved. That's about 11% of what it touched, and under 0.2% of what Claude read.

Claude usually piped the test command into `tail`, and RTK left those commands alone. So the test suite output went through untouched.

RTK's own README also says a 90% cut in command output is not a 90% cut in cost.

## My take

Check `rtk gain` before you expect a smaller bill.

One repo, short tasks, Sonnet only. I didn't test other models, other repos, or RTK's pipeline and proxy features.

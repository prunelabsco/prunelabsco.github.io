---
title: I Tested Claude Code's New REVIEW.md. One Detail Decides If It Works.
summary: "Claude Code 2.1.333 lets /code-review read a REVIEW.md. I ran the same diff three times without it and three times with it."
published: 2026-12-02
category: Tested
---

Release notes: [Claude Code v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333). `/code-review` now follows the `REVIEW.md` at the root of your repository's default branch.

## The test

I wrote five team rules for a Laravel app, then built one feature that breaks all five on purpose. I also hid one real bug, a delete check written backwards, and one thing the file says not to report.

Claude Code 2.1.333, Sonnet, `/code-review medium`, three runs per setup:

| Setup | Rules caught | Hidden bug | Made-up findings |
|---|---|---|---|
| No REVIEW.md | 3 of 5, every run | 3 of 3 | 0 |
| REVIEW.md on main | 5 of 5, every run | 3 of 3 | 0 |
| REVIEW.md only in the feature branch | 3 of 5, every run | 3 of 3 | 0 |

## What it caught without the file

Money stored as a float, an empty `down()` in a migration, and a missing tenant trait. Those are bugs in any repo, so it found them on its own.

It missed the two rules that are only my habits: use the shared response helper, and write a test for every new route. With REVIEW.md on main, both showed up in all three runs. They came back as nits, not important findings.

## The detail

When I put REVIEW.md only in the feature branch, the result matched the no-file runs. The log shows it reading the file from main (`git show <main sha>:REVIEW.md`), not from the branch under review. Merge the file first, then review.

## The file I used

Rule names are generalized here.

```md
# Review instructions

## Always check
- Controllers return through the shared response helper. Never response()->json(...) directly.
- Every new tenant-owned model uses the tenant trait.
- Money columns are decimal(15, 2). Never float or double.
- Every migration's down() fully reverses its up(). An empty down() is a finding.
- Every new API route has a feature test.
```

## Limits

One repo, three runs per setup, one model, local `/code-review` only. The hidden bug was caught in all nine runs, and no run reported a made-up finding. That is not a catch rate for your codebase. Cost and time were similar across setups, and with three runs I can't say either way.

My take: bugs it finds on its own. Habits, write them down.

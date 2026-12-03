---
title: "Does High Effort Make Claude Fix More Bugs?"
summary: "Same five bug reports, same model, three effort levels. I checked every fix with hidden tests."
published: 2026-12-26
category: Tested
---

## The setup

Claude Code has an effort setting: `low`, `medium`, `high`. Higher means more thinking before it acts. I wanted to know if that thinking buys more correct fixes.

I took my Laravel app and wrote five bug reports, the way a user would. Three bugs I planted. Two were already in the code.

1. A voucher with a limit of 3 uses could be used a 4th time.
2. A customer with exactly 5,000 points stayed silver instead of gold.
3. Applying a voucher wiped out tax and service charge.
4. Vouchers stopped working one day before their end date.
5. Customers dropped a tier when they redeemed points (tier should follow lifetime points).

Each report went to Claude Code as is, with no hint about which file to open. Sonnet, `--effort low|medium|high`, two runs per bug per level: 30 runs. Every bug had four hidden tests that Claude never saw. They were copied in after the run. A bug counts as fixed only if all four pass.

## Results

| | Low | Medium | High |
|---|---|---|---|
| Bugs fixed | 9 / 10 | 9 / 10 | 9 / 10 |
| Hidden tests passed | 38 / 40 | 38 / 40 | 38 / 40 |
| Cost per run (API price) | $0.125 | $0.161 | $0.197 |
| Time per run | 23 s | 30 s | 40 s |
| Output tokens per run | 2,428 | 3,324 | 4,652 |

High thought harder: almost twice the output of low, and about 40 seconds per fix instead of 23. It didn't fix more. It cost 58% more per run.

The hardest bug (tiers based on lifetime points) was fixed by low in both runs.

## The one miss

Every level missed the same bug once: the voucher that expired a day early. The three runs that "failed" all made the same choice. They found the outlet's default timezone in the code, Asia/Jakarta, and made the voucher last until the end of the day in Jakarta. My hidden tests assumed UTC. At 18:00 UTC on 31 December it's already 1 January in Jakarta, so those tests failed. That's a gap in my tests, not a wrong fix. The tests were locked before the runs, so I left them as they were.

## What this doesn't show

Five bugs, one repo, one model, two runs per bug. All five bugs turned out to be within reach of low effort, so this test can't show where high starts to win. The effort level itself isn't written in Claude Code's logs. I checked it through behavior: output tokens and time went up from low to medium to high in every bug.

My take: start on low. Turn it up when low actually fails.

---
title: "I Ported a PHP Function to Rust. The Whole App Got Slower."
summary: "fast-anything rewrites your slowest function in Rust. I tried it on two PHP apps: one got 30x faster, the other got slower."
published: 2026-12-24
category: Tested
---

- Repo: [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything)

About 5.2K stars on GitHub (5,233 on Dec 1, 2026). MIT license.

## What it does

fast-anything profiles your app and finds the slowest function. Your coding agent then rewrites only that function in Rust. The tool records real calls, replays them against the Rust version, and switches nothing on until every answer matches.

## How I tested it

fast-anything 0.9.2, PHP 8.4.7, Sonnet writing the Rust, `fast-anything go` with default settings, on an M3 Mac. Three runs per app.

**App A** is the example from the repo: fuzzy duplicate detection over 600 names.

**App B** is a script I wrote for this test: loyalty points and tiers for 50,000 customers, computed from 1,000,000 transactions. I locked it before the first run. I changed the tier thresholds once before run one, not after seeing results.

## Results

| | Whole app, before | Whole app, after | Output |
|---|---|---|---|
| App A (600 names) | 1.70 to 1.73 s | 0.05 to 0.06 s | same, 3 of 3 |
| App B (1M transactions) | 0.80 to 0.81 s | 0.99 to 1.06 s | same, 3 of 3 |

App A: the tool's own benchmark said 29x to 32x faster. All three runs passed on the first attempt. The README claims 55x, measured on a 12-thread i5. On my M3 the end result was about the same, 54 ms.

App B: the ported function, `recompute`, was 2.6x to 3.0x faster per call (PHP 327 to 444 ms, Rust 110 to 171 ms). The whole app was 1.2x to 1.3x slower in all three runs.

## Why App B got slower

To reach Rust, the generated bridge in `loyalty.php` sends the arguments through `json_encode` and reads the answer back with `json_decode`. For App B that means turning 1,000,000 transaction rows into JSON text and back on every call. That costs more than the 3x speedup saves.

The Rust port stayed switched on in all three runs. The tool only printed a warning: "the app is slower with the Rust ports". I had to turn it off myself with `fast-anything disable`.

## Things to know

- Verification passed 36 of 36 calls (App A) and 37 of 37 (App B). Both apps call the ported function once, so no calls were held out. The README says every 5th call is held out, which didn't apply here. The tool warns about this itself: verify only replays calls the agent already saw.
- App B run 2 failed verification on the first attempt (3 of 37 answers differed) and passed on the second.
- The scan refused two functions: one uses `mt_rand`, so its output isn't deterministic, and one reads files.

## What this doesn't show

Two apps, one machine, one model, three runs each. App B is my own script. The result depends on how much data crosses the PHP to Rust boundary per call. I didn't try a function with small inputs.

## My take

If the slow part is heavy work on small data, port it. If it takes a big array, compare the whole-app time, not the function time.

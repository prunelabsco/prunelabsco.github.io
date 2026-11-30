---
title: "\"You Are a Senior Engineer\": Does the Line Help?"
summary: "I added one role line to five code questions and compared the answers over 26 runs."
published: 2026-12-18
category: Tested
---

## The test

I asked Sonnet five questions about my Laravel + Next.js app, in Claude Code 2.1.332. Half the runs got the question alone. The other half got `You are a senior software engineer.` on top of the same prompt, not in a system prompt.

Each question ran twice per version, and the first three got a third run, for 26 runs in total. Two AI graders scored every answer blind against an answer key written before the runs. The key was written by Claude from reading the code. The code was read, not executed, during grading. Both graders gave the same scores.

## Results

| 13 runs each | Question only | With the role line |
|---|---|---|
| Key facts found | 55 of 58 | 56 of 58 |
| Answers with a wrong statement | 3 of 13 | 3 of 13 |
| Average answer length | 486 words | 519 words |
| Average cost per run (API price) | $0.181 | $0.187 |

After 20 runs the role line looked 16% more expensive. After 26 runs the gap was 3%. The extra runs only covered three of the five questions, and the direction changed from question to question.

## What this doesn't show

This was one codebase, one model, one role sentence, and questions about code only, with no coding tasks. Scores started at 95% or higher, so there was little room to improve. A one-fact difference doesn't show that the line makes answers more accurate, and this test doesn't show that role prompts never help.

My take: that line won't check the answer for you. You still have to.

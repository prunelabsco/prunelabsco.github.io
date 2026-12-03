---
title: "Can Claude Find Your Next Skill?"
summary: "I asked Claude to find my repeated tasks in my recent sessions, three times with the same prompt."
published: 2026-12-20
category: Tested
---

## The prompt

```
The folder ./projects holds my Claude Code session transcripts from the last 30 days (one .jsonl file per session, grouped by project folder).

Look through them and find the tasks I keep repeating that would be worth turning into a skill.

For each suggestion give: a short skill name, one sentence on what it would do, how many separate sessions the task showed up in, and the full list of those session IDs (the file names) as evidence.
```

`./projects` was a frozen copy of my Claude Code transcripts. Claude Code keeps them in `~/.claude/projects`. I tested the copy, inside a sandbox with no network, not the original folder. Transcripts can hold passwords, keys, and private data, and what Claude reads goes to the model, so check what's in yours first.

## The test

I copied every main session file touched in the last 30 days: 684 files. Some of those sessions started earlier than that. I ran the prompt three times on Sonnet, in Claude Code 2.1.332.

## Results

| | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| Skill suggestions | 7 | 7 | 6 |
| Cost (API price) | $0.88 | $0.68 | $0.71 |
| Time | 3.1 min | 2.3 min | 2.1 min |

Six jobs showed up in all three runs. The top one every time was picking up work from my project log, with 128, 135, and 131 sessions.

A script checked all 822 session IDs the runs cited. Every one existed in the copy, and none were automated runs. In a sample check done by a Claude model, each of the 20 suggestions had at least three sessions that matched.

## Where the counts split

For the push job, the three runs reported 11, 129, and 94 sessions. They didn't count the same thing. Run 2 counted sessions where Claude ran `git push`, and said so in its answer. Run 1 described a narrower job: listing uncommitted and unpushed work, then splitting commits when asked.

## What this doesn't show

This is one person's history, one model, one prompt, and three runs. Not every cited session was read, so passing the three-session bar doesn't mean the session counts are right.

My take: let it find the habit. Check the count yourself.

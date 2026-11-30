---
title: My Best Hook and a 190-View Hook Got the Same Score
summary: "I scored 31 of my old video hooks with a Claude skill and compared the scores with their YouTube views. The link between them was weak."
published: 2026-12-27
category: Repos
---

- Repo: [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)

Thirteen Claude skills for Instagram: reels, captions, carousels, comments, DMs, an audit and more. About 10K stars on GitHub (as of Nov 30, 2026), MIT licensed. The skills write, you post: nothing goes out until you say yes.

## My check

I ran the repo's hook scorer on 31 hooks I had already published, then compared the scores with their YouTube views (snapshot from Nov 24, 2026).

| Hook | Score | Views |
|---|---|---|
| My most viewed | 83 | 1,309 |
| Another one | 83 | 190 |

The 10 most viewed videos averaged a score of 55. The bottom 10 averaged 42. The rank correlation was 0.19, which is weak.

## Limits

Only 31 hooks and one snapshot. Titles, thumbnails and timing also affect views. The scorer reads text only, and it's built for Reels while my views come from YouTube. I only checked the hook scorer, not the other skills.

The README itself says it does not pick winners.

## My take

Use it to catch weak hooks, not to predict views.

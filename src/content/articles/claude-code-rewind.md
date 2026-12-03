---
title: "Claude Code Rewind: Go Back Instead of Arguing"
summary: "Rewind restores your code and chat to before a bad prompt, so the wrong turn leaves the conversation."
published: 2026-12-08
category: Claude Code
---

- Docs: [Claude Code checkpointing](https://code.claude.com/docs/en/checkpointing)

## How to rewind

With the prompt input empty, press `Esc` twice, or run `/rewind`. Pick the prompt where things went wrong, then choose **Restore code and conversation**. Your old prompt comes back in the input, so you can fix it and send it again. If the input still has text, double `Esc` clears it instead of opening the menu.

## My test

Both runs started with the same prompt, `Create dates.js with a function that formats a date.` The default came out as `YYYY-MM-DD`, and I wanted `DD/MM/YYYY`. I ran each method once, on Claude Code 2.1.322 with Sonnet 5.5 at medium effort, in safe mode.

| `/context` | Corrected in chat | Rewound, prompt fixed |
|---|---|---|
| Messages | 7.3k | 5.9k |

Both versions printed `05/01/2026` for January 5, 2026. This is one small test with a small gap, so don't read it as a typical saving. I left the total context out because the two sessions loaded different amounts of system tools.

## What rewind won't undo

A file changed only by bash commands isn't tracked. Restoring code can also discard later edits to a file, including ones you made yourself. Rewind doesn't replace git.

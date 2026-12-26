---
name: pr-description
description: How to write the description of a pull request or merge request. Use whenever you open or edit a PR or MR, in this repo or in the repos the UI audit fixes.
---

# PR and MR descriptions

A reviewer should be able to decide from the description alone whether the
change is worth merging. Write it in English, in plain sentences, and keep
it short.

## Sections, in this order

**Why:** the reason the change exists, before anything about the code.

- Who runs into the problem, and what it costs them today: "students on
  phones can't read the footer address", "a failed run sends no alert".
- Why it's worth changing now, and not left as it is.
- If the change is a judgement call (a brand colour, a design choice,
  a trade-off between two goods), say so plainly and name what is given up,
  so the reviewer can say no.
- If you can't write a Why a reviewer would agree with, don't open the PR.

**What:** what changed, and why it's done this way rather than the
obvious alternative. One or two sentences, or a short list for several
parts.

**Checked:** what you ran or looked at to know it works, and what you did
not check.

Add other sections only when they help the reviewer: a before/after table
of screenshots for visual changes, steps to apply on the server, follow-ups
left out on purpose.

## Don'ts

- Don't restate the diff line by line.
- Don't claim checks you didn't run.
- No filler ("This PR aims to…", "Hope this helps").

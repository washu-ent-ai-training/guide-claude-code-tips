---
name: review-changes
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed, wants a commit message, or asks to review their diff.
argument-hint: "[optional focus, e.g. security]"
disable-model-invocation: true
allowed-tools: Bash(git diff *), Bash(git status *)
---

<!-- Save as .claude/skills/review-changes/SKILL.md, then run: /review-changes security -->

## Current status

!`git status --short`

## Current changes

!`git diff HEAD`

## Instructions

Summarize the changes above in two or three bullet points, then list any risks
you notice, such as missing error handling, hardcoded values, secrets, or tests
that need updating. If a focus was given, pay extra attention to it: $ARGUMENTS

If the diff is empty, say there are no uncommitted changes.

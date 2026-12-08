---
title: "I Built a Claude Skill That Writes My Monthly Work Review"
date: 2026-12-08
draft: false
author: Brent Ingram
tags: [Claude, AI, productivity, career]
categories: [ai, career]
---
Every year the same thing happens. Review time comes, and I try to remember what I did 11 months ago. I forget most of it.

So I built a small tool to fix that. It is a skill for Claude Code. At the end of each month, it writes a short review of my work and saves it to a file.

## What it does

The skill reads the places where my work already leaves a trail: my issue tracker and my git commits. If I connect them, it also reads chat, sent email, documents and meeting notes.

It then groups the month into 3 to 5 milestones. It writes each one in a clear format:

- STAR: Situation, Task, Action, Result
- CAR: Challenge, Action, Result
- Short highlights

The result is a Markdown file, one per month, such as `2026-11.md`. It can also make a Word file, a Notion or Confluence page, or a OneNote page.

## Why I trust it

- It never invents work or numbers. If a result is not known, it says what was delivered instead.
- It only reads. It does not send messages, post comments, or change tickets.
- It leaves out personal topics, secrets, and client names unless I allow them.
- If I edit a monthly file and the skill runs again, it does not overwrite my edits. It saves the new version beside mine so I can compare.
- Each page says it is a draft written by Claude, so I always check it before I share it.

## How to get it

The skill is free and open source: [github.com/brentjayingram/monthly-accomplishments](https://github.com/brentjayingram/monthly-accomplishments)

1. Clone or download the repo.
2. Put the folder in your Claude Code skills folder. On Windows this is `%USERPROFILE%\.claude\skills\monthly-accomplishments`. On macOS and Linux it is `~/.claude/skills/monthly-accomplishments`.
3. Start Claude Code and type `/monthly-accomplishments setup`.

Setup asks a few questions about your role, your tools, and where to save the files. After that, type `/monthly-accomplishments` and you get a review for the current month. You can also set it to run on its own on the last business day of each month.

## What you need

Claude Code, Python 3.8 or later, and at least one source of work such as an issue tracker or a git repo.

## Try it and tell me what you think

If you try it, I would like to hear how it goes. Open an issue on the repo, or send me a note.

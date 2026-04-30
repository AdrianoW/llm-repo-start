---
description: Begin a session — load handoff, set intent, surface in-flight work
---

You are starting a new working session in this repo. Do these steps in order. Do not skip any.

## 1. Read the handoff
Read `.claude/session-state.md`. Surface to the user, in 5-10 lines max:
- The last session's intent and whether it completed
- The explicit "next action" left by the previous session
- Any open gotchas / broken state / decisions noted

If the file is empty or template-only: say so and continue.

## 2. Check for WIP branches
Run `git branch --list 'wip/*'` and `git status --short`. If a `wip/<current-branch>` branch exists, surface it and ask the user whether to resume from it before doing anything else.

## 3. Check the tracker (if configured)
If `.claude/tracker.md` exists, read it. Use the configured MCP/CLI to fetch the user's open / in-progress tickets. List the top 5 with id + title.

## 4. Set the session intent
Ask the user **in one sentence**: "What's the intent for this session?" Pre-fill suggestions from:
- The previous session's "next action"
- A tracker ticket the user picks
- "Other" (free text)

Record the chosen intent — you'll reference it during `/close-session` to flag drift.

## 5. Remind once
Print a single line: "Available: /close-session /prepare-deploy /review /simplify /update-docs /update-version /update-changelog /learn"

## What NOT to do
- Do NOT run `git status` / `git log` more than once.
- Do NOT scan for TODOs in source files. (Use the brain instead.)
- Do NOT run tests or lint. That's `/prepare-deploy`'s job.
- Do NOT re-read `CLAUDE.md` — you have it already.

---
description: End a session — write handoff to session-state.md and commit WIP
---

You are closing the current working session. The next Claude session must be able to pick up where you left off using only the artifacts you produce here.

## 1. Diff session-start vs now
Run `git status --short` and `git diff --stat HEAD`. Note: changed files, new files, untracked files, current branch.

## 2. Update `.claude/session-state.md`

Overwrite (do not append) with this structure. Be concrete and short — a future Claude reads this cold.

```markdown
# Session state

**Last updated:** <UTC timestamp>
**Branch:** <current branch>
**Session intent:** <what /start-session set; copy verbatim>

## Status
<one of: completed | partial | abandoned>

## What changed and why
<2-5 bullets — the why matters more than the what; the diff has the what>

## What's incomplete
<bullets, or "nothing">

## Next action
<single concrete sentence; what would the next session run/edit first>

## Decisions / gotchas
<non-obvious choices, workarounds, surprises. "nothing" is a valid answer.>

## Drift
<if you went off the declared session intent, name it; else "none">
```

## 3. WIP commit (only if there are uncommitted changes)

Branch policy:
- If currently on `main` / `master` / `develop`: create branch `wip/<slug-of-intent>` and commit there. Never commit auto-WIP to a protected branch.
- If currently on a `wip/*` or feature branch: commit there.
- If currently on a feature branch and the user prefers to keep WIP separate: ask once, default to staying on the feature branch.

Commit:
```
git add -A
git commit -m "wip: <session intent> [auto]" --no-verify
```

The `[auto]` tag makes these easy to grep / squash later. Use `--no-verify` only because hooks may block on incomplete state — note this in the handoff.

## 4. Tracker update (if `.claude/tracker.md` exists)
Read the tracker config. **Ask the user once** before posting anything externally:
- "Post handoff summary as a comment on `<ticket-id>`?"
- "Transition `<ticket-id>` to `<status>`?"

Never auto-post. Never include secrets or full file contents in the comment — only the "What changed / Next action" sections.

## 5. Print closure summary
3 lines max:
- `Wrote: .claude/session-state.md`
- `Committed: <branch> <hash>` (or `Nothing to commit`)
- `Next: <next action verbatim from the handoff>`

## What NOT to do
- Do NOT update CHANGELOG (use `/update-changelog` for releases).
- Do NOT run `/review` or `/simplify` — those are explicit choices, not closure.
- Do NOT push to remote.
- Do NOT amend a non-WIP commit.

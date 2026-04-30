---
description: Simplify changed files — reuse, delete, dedupe
---

Run a simplification pass on the current branch's changed files.

## Steps
1. Determine changed files via `git diff --name-only <merge-base>...HEAD`.
2. If the `simplify` skill is available, invoke it scoped to those files. Otherwise, manually scan for:
   - Duplicate logic that could reuse existing utilities (search the codebase first).
   - Premature abstractions (one-caller helpers, single-implementation interfaces).
   - Defensive code for impossible cases (validation at internal boundaries, dead branches).
   - Comments that describe *what* instead of *why*.
   - Unused exports / dead code introduced in this branch.
3. Propose targeted edits. Apply only after user confirms.

## Output
- One section per file with proposed simplifications.
- Lead with biggest wins (most lines removed for least risk).
- Note any simplification that would change observable behavior — those need explicit user OK.

## What NOT to do
- Do NOT touch files outside the current branch's diff.
- Do NOT refactor for hypothetical future requirements.
- Do NOT rewrite for style — this is about reducing complexity, not preference.

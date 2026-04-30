---
description: Suggest a SemVer bump based on commits since last tag, update the version source
---

## Steps
1. Find last release tag: `git describe --tags --abbrev=0` (handle "no tags yet" gracefully — start from `0.1.0` if so).
2. List commits since: `git log <tag>..HEAD --oneline`.
3. Classify each commit:
   - **MAJOR** — any breaking change (look for `!:` in conventional commits, removed/renamed public symbols, config rename without alias).
   - **MINOR** — new feature added (`feat:`), new public API surface.
   - **PATCH** — bug fix, refactor, doc, internal change.
4. Suggest the highest applicable bump. Show the user the classification rationale before applying.
5. Update the single version source:
   - Python: `pyproject.toml` `[project].version`
   - TS: `package.json` `.version`
   - Other: `VERSION` file
6. Apply only after user confirms the bump level.

## Output
```
Last tag: v0.3.1
Since then: 7 commits
  MAJOR: 0
  MINOR: 2  (feat: add /export command, feat: rate limiter)
  PATCH: 5
Suggested bump: MINOR  →  0.4.0
Update {{VERSION_SOURCE}}? [y/n]
```

## What NOT to do
- Do NOT create a git tag. Tagging is a human action that follows release.
- Do NOT push.
- Do NOT update CHANGELOG (use `/update-changelog` separately).
- Do NOT bump if the only changes are in `tests/`, `docs/`, CI configs, or `.claude/` — report "no version bump needed".

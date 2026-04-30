---
description: Generate Keep-a-Changelog entries in the Unreleased section from commits since last release
---

## Steps
1. Find last release tag (`git describe --tags --abbrev=0`).
2. List commits since: `git log <tag>..HEAD --oneline`.
3. If `.claude/tracker.md` exists and ticket ids appear in commit subjects, fetch ticket titles via the configured tracker and prefer them over raw commit subjects when more descriptive.
4. Classify each commit into Keep-a-Changelog groups:
   - **Added** — new features
   - **Changed** — changes to existing behavior
   - **Deprecated** — soon-to-be removed
   - **Removed** — removed features
   - **Fixed** — bug fixes
   - **Security** — vulnerabilities
5. Write entries into the `## [Unreleased]` section of `CHANGELOG.md`, merging with anything already there (don't overwrite). Keep existing entries unless duplicates.
6. Show the diff to the user before saving.

## On release
If the user explicitly says "this is the release commit" or "cut version X":
- Move `## [Unreleased]` content to a new `## [X] - YYYY-MM-DD` section.
- Re-add an empty `## [Unreleased]` block above it.
- Update version comparison links at the bottom of the file.
- Ask before writing.

## What NOT to do
- Do NOT include internal-only commits (test refactors, CI tweaks, `chore:`) unless they're user-visible.
- Do NOT invent entries for commits with vague messages — surface them and ask the user how to describe them.
- Do NOT create a git tag.

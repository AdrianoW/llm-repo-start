---
description: Pre-flight gate before merging or releasing — runs checks, does not deploy
---

You are running the pre-deploy gate. Report each check as PASS / FAIL / SKIP with one-line context. **Do not auto-fix.** Do not push, tag, merge, or deploy. Suggest the relevant `/update-*` commands when something is missing.

Start with: `git fetch --tags 2>/dev/null` and identify the last release tag (or "no releases yet"). Identify the merge base against `main` (or the configured default branch).

## Checks

### 1. Tests
Run the project's test command (read from `pyproject.toml`, `package.json`, or ask once if undetectable). If tests take >2 minutes and recent CI exists, prefer reading CI status (`gh run list -L 1`).

### 2. Lint / format / types
Run the configured commands. Report each separately. SKIP cleanly if not configured (don't fail for absence).

### 3. Version
- Read `{{VERSION_SOURCE}}` (or `pyproject.toml` `[project].version` / `package.json` `.version`).
- Compare to last tag.
- PASS if bumped or no user-visible changes since last tag. FAIL with "Run `/update-version`" otherwise.
- "User-visible" = changes outside `tests/`, `docs/`, CI configs, and `.claude/`.

### 4. CHANGELOG
- Read `CHANGELOG.md`.
- PASS if `Unreleased` section has entries OR no user-visible changes since last release.
- FAIL with "Run `/update-changelog`" otherwise.

### 5. Docs drift
- Compare changed public symbols / CLI flags / endpoints against `README.md` and `docs/`.
- FAIL with "Run `/update-docs`" if mismatches found. Be specific (which symbol, which doc line).

### 6. Block markers
Grep changed files for `TODO(deploy)`, `FIXME(blocker)`, `XXX(blocker)`. Any hit = FAIL.

### 7. Breaking-change scan
Compare public API surface vs last tag (exported symbols, CLI flags, REST routes, schema fields). List any removed or signature-changed items. WARN (not FAIL) — surface for human judgment.

### 8. Migrations / config flags
List any changed files under `migrations/`, `alembic/`, `terraform/`, `*.config.*`, `*.env.example`. WARN — these need human review before deploy.

### 9. Tracker (if `.claude/tracker.md` exists)
- Read tracker config.
- Verify the current branch / open PR title matches the configured ticket-id regex.
- Fetch the referenced ticket(s); FAIL if any are not in an expected pre-release status.

### 10. WIP cleanup
FAIL if `wip:` commits exist in the diff vs `main`. Suggest squashing.

## Output format

```
PASS  Tests
PASS  Lint
FAIL  Version — bump needed (last tag v0.3.1; no version change). Run /update-version.
FAIL  CHANGELOG — Unreleased is empty. Run /update-changelog.
PASS  Docs
PASS  Block markers
WARN  Breaking — `cli.run()` signature changed (added required arg `mode`).
PASS  Migrations
PASS  Tracker — branch references MLE-1234.
FAIL  WIP — 3 `wip:` commits in diff. Squash before merging.

Summary: 3 FAIL, 1 WARN. Do not merge until FAILs are resolved or explicitly waived.
```

## What NOT to do
- Do NOT run `git push`, `git tag`, `git merge`.
- Do NOT auto-bump version, auto-write changelog, auto-fix lint.
- Do NOT post to the tracker (read-only here).

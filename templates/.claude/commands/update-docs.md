---
description: Reconcile docs with code — find drift, propose targeted edits
---

Find and fix documentation drift caused by recent code changes.

## Steps
1. Determine changed public surface in the current branch:
   - Exported functions / classes / types whose signatures changed
   - CLI commands / flags added / removed / renamed
   - HTTP routes / GraphQL fields added / removed / renamed
   - Config keys / env vars
   - User-visible behavior changes
2. Scan documentation for references to anything in step 1:
   - `README.md` — examples, usage snippets
   - `docs/**/*.md` — narrative docs, API references
   - Docstrings on changed symbols
   - Code blocks that purport to be runnable examples (verify they still parse / type-check if cheap)
3. For each drift, propose a targeted edit (file:line, before → after).
4. Apply only after user confirms.

## Output
- One section per drift: location, what's wrong, proposed fix.
- Group by severity: BROKEN (example would fail), STALE (still works but misleading), MINOR (formatting/wording).

## What NOT to do
- Do NOT rewrite docs wholesale.
- Do NOT add new docs the user didn't ask for.
- Do NOT touch `CHANGELOG.md` (use `/update-changelog`).
- Do NOT touch ADRs in `docs/decisions/` — those are immutable history.

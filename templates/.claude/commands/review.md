---
description: Code review for the current branch's diff vs main
---

Run a focused code review on the current branch's changes.

## Steps
1. Determine the merge base: `git merge-base HEAD origin/main` (fall back to `main` / `master`).
2. Diff: `git diff <merge-base>...HEAD`.
3. If the `code-review:code-review` skill is available, invoke it. Otherwise, do a structured review yourself covering: correctness, error handling, naming, simplicity, hidden coupling, test coverage gaps.
4. **Cross-check against session intent.** Read `.claude/session-state.md` and flag anything in the diff that does not serve the declared intent — that is scope creep, not progress.
5. **Cross-check against repo brain.** If the diff touches anything referenced in `.claude/knowledge/INDEX.md` or `.claude/playbooks/INDEX.md`, read the relevant entry and verify the change is consistent with what's recorded. If it isn't, that's either a bug in the change or a brain entry that needs updating via `/learn`.

## Output
- Findings grouped: BLOCKERS / SHOULD-FIX / NITS / OUT-OF-SCOPE.
- For each finding: file:line, what's wrong, what to do.
- Final line: count + recommendation (`merge as-is` / `address blockers first` / `decompose — too much off-intent`).

## What NOT to do
- Do NOT auto-edit files. Recommend, don't act.
- Do NOT review files outside the diff.
